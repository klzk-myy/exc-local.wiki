# Deployments

*Blue-green + canary for Go services · per-shard drain/swap for the C++ core · migrations · what never to mix.*

Authoritative runbooks: `docs/ops/blue-green-deploy.md`,
`docs/ops/shard-binary-swap.md`, `docs/ops/baremetal-provisioning.md`.

## Go services — blue-green (the default)

```sh
deploy/scripts/bluegreen.sh deploy --image-tag v1.2.3
```

The script executes the canonical flow (spec §19.10.1), and **every gate is
enforced — none can be skipped**:

1. **Determine colors** — HAProxy's `active_color.map` via the admin socket is
   authoritative; the repo copy is the staging fallback.
2. **Deploy idle color** — new image tag to the idle Deployment(s), scale to
   the replica floor, wait for `kubectl rollout status` per deployment.
3. **Readiness smoke** — every pod `GET /health/ready` = 200 (R9 schema).
4. **Canary window** — `canary-check.sh` for `CANARY_WINDOW` (default 300s):
   readiness probes + Prometheus 5xx-rate ≤1% + **mandatory synthetic order
   probe** (`--require-synthetic`). Any failure ⇒
   `DEPLOYMENT_AUTOMATED_ROLLBACK`: idle color scaled to 0, exit 1, traffic
   never moved.
5. **Synthetic switch gate** — a final standalone `synthetic-order.sh`
   submit+cancel must pass immediately before the flip. **No passing probe ⇒
   no map change, ever.**
6. **Zero-drop flip** — `set map active_color.map gateway <idle>` on the
   HAProxy admin socket (no reload).
7. **Hold** — old color warm for `HOLD_SECONDS` (default 1800 = 30min), then
   scale to 0 (unless `--keep`).

```sh
deploy/scripts/bluegreen.sh status                 # active color + pods
deploy/scripts/bluegreen.sh gate --to green        # gates only, no flip
deploy/scripts/bluegreen.sh switch --to green      # gated flip
```

### Rollback

```sh
deploy/scripts/rollback.sh --color green      # traffic revert (old color warm — fast path)
deploy/scripts/rollback.sh --image order-gateway-green   # image-level revert
deploy/scripts/rollback.sh --lb-only          # HAProxy map flip without kubectl
```

Post-switch continuous watch with auto-rollback on any gate trip:

```sh
deploy/scripts/canary-check.sh --color green --watch --window 900
```

If the LB host is unreachable: run the `set map …` socat line on the HAProxy
host directly, then `kubectl -n exchange scale deployment/order-gateway-<bad>
--replicas=0`.

## C++ core — per-shard drain/swap (never blue-green)

The matching engine is bare-metal and stateful. Upgrades roll **one shard at a
time** through the 8-step procedure (spec §19.6), ≥60s between shards:

```sh
sudo scripts/deploy/shard-swap.sh --shard 0 \
    --binary /opt/exchange/bin/releases/matching-engine-$(sha256sum new-bin | cut -d' ' -f1)
# rehearse first:
scripts/deploy/shard-swap.sh --shard 0 --binary <path> --dry-run
```

| Step | What happens | Verify |
|---|---|---|
| 1. Pre-flight | sha256, symbols, hugepages ≥2048, isolcpus live, config hash | OK lines |
| 2. Drain | `system:degradation:mode=Maintenance` → gateways 503 new orders | Redis flag; `/health/ready` 503 |
| 3. Quiesce | in-flight window, ingress buffers <3s | ring depth drains |
| 4. Snapshot | final WAL snapshot written + verified | snapshot CRC |
| 5. Swap | symlink flip to the new binary | `readlink` |
| 6. Replay | boot on snapshot + WAL tail | tail seq parity |
| 7. Verify | `verify-shard.sh`: zero lost orders, zero seq skips, zero dup fills | report |
| 8. Reopen | clear Maintenance, watch canary metrics | mode = `Normal` |

**Invariants:** zero order loss, zero sequence skips, zero duplicate
executions. Rollback path is the same script against the previous binary
symlink — drilled by `deploy/scripts/shard_swap_rollback_drill.sh`.

**Preconditions:** host provisioned (`provision-matching-host.sh --check`
clean), new binary staged with symbols, ≥60s since the previous shard.

## Migrations

- **206+ ordered migration pairs** in `services/internal/db/migrations/`.
- CI applies the full set from scratch on ephemeral PG16 in <60s
  (`scripts/ci/apply_migrations.sh`) — that is the reference procedure.
- Production: apply forward-only, in filename order, during a `Maintenance`
  window for any migration touching hot tables; never edit an applied
  migration (append-only index — a new number, never a rewrite).

## Hard rules

1. **Never** run a blue-green flip and a shard swap in the same window.
2. **Never** flip the map file by hand on the LB host — HAProxy reads the
   runtime map; use the admin socket (the file is only the boot seed).
3. **Never** bypass the synthetic-order gate. If it fails, the deploy does not
   happen. Investigate first.
4. **Never** restart a halted engine before WAL state is verified
   (`verify-shard.sh`); an L0 halt means the ladder owns recovery
   (`docs/runbooks/l0-error-observed.md`).
