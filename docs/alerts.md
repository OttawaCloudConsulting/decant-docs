---
icon: decant/bell
---

# Alert on stale data and policy incidents

Keep `listen.debug` on loopback. The full `/debug/vars` response includes process details. Send only the alert name and status to a receiver.

## Run the example

Run one copy of [the alert filter](https://github.com/OttawaCloudConsulting/decant-server/blob/main/scripts/alerts.py) per Decant process. Replace the address below with that process's debug listener. This example prints notifications locally.

```bash
while true; do
    curl -fsS --max-time 10 http://127.0.0.1:19362/debug/vars | jq -c .
    sleep 60
done | python3 scripts/alerts.py | jq --unbuffered -c '.[]'
```

The filter reads one JSON object per line. It emits an array of changes for each sample. An empty array means no change. The final command prints one line per change.

```json
{"alert":"stalled_queue","status":"firing"}
{"alert":"stalled_queue","status":"resolved"}
```

The first sample checks source health and establishes a baseline for counters. Subsequent samples add positive changes over the last five intervals, about five minutes here. A counter decrease adds zero. An incident fires once when its condition becomes true and resolves once when it clears. A quiet window clears a traffic alert even if a source still needs repair.

Monitor collection failures separately. A missed sample extends the window. If a source returns a null reading, the filter keeps its last known state. Other sources and traffic checks continue to update. The example keeps state in memory. After a restart, check audit history for missed traffic and use the alert name and instance to deduplicate notifications at the receiver.

## Respond to a notification

| Alert | Trigger | First check |
| --- | --- | --- |
| `stale_npm`, `stale_pypi`, `stale_maven`, `stale_nuget`, `stale_go`, `stale_rubygems`, `stale_cargo`, `stale_composer` | A configured Open Source Vulnerabilities (OSV) advisory feed is unavailable or stale (npm, Python Package Index (PyPI), Go, RubyGems, Rust crates (Cargo), and PHP Composer use the 24-hour default freshness limit; Maven and NuGet have longer defaults), and resolves when the feed is available and fresh. | Check the source's `last_success_unix`, `failed_attempts`, and `data_age_seconds`. A successful sync can still serve an old mirror. |
| `stale_trivy` | The database is missing, has reached `NextUpdate`, or exceeds the stricter Open Container Initiative (OCI) or Helm age limit. | Check `findings.scan.db_next_update_unix` and `max_data_age_seconds`. [Refresh the database](registry.md#provision-trivy-for-image-scanning) and verify the revision. |
| `stalled_queue` | Work is pending and the oldest job has waited at least 300 seconds. | Check `findings.scan.failed_attempts`, worker logs, and the database. Verify that `pending_jobs` and `oldest_wait_seconds` return to zero. |
| `fail_open` | At least one artifact passed through with pending, stale, unavailable, or unparseable data in either mode. | Check the fail-open dashboard and the recorded reason. Check scan progress for pending images. |
| `block_spike` | At least five enforced policy refusals. | Check the blocks dashboard for a new rule, advisory, or fail-closed decision. |
| `login_failures` | `identity.sign_in_limited` increased. A source attempted another sign-in after 20 failures within 15 minutes, exceeded its concurrent sign-in limit, or exceeded its break-glass waiting limit. | Inspect `sign_in_failed` events and trusted proxy settings. The limited request itself writes no event. This signal misses smaller bursts. |
| `break_glass` | `identity.break_glass_sign_ins` increased. | Review each `break_glass_used` event and confirm the operator's authorization. Both successful and failed checks count. |

Adjust the traffic thresholds in the filter and the queue threshold with `--stall-seconds`. The example checks both age limits that the scanner publishes. If you serve only one registry ecosystem, use its limit.

## Reconcile a counter with the audit log

Read `gateway.decisions` on the debug listener. Its `enforced` and `report_only` maps count committed artifact decisions by `effect.reason`. Missing keys mean zero. Effects are `allow`, `warn`, and `block`. Unknown reasons share `other`.

For example, `report_only["block.rule_block"]` counts served requests that matched a block rule. Only `enforced["block.rule_block"]` counts refusals under that rule type. A pending fail-open pull can increment `enforced["allow.pass_through_pending"]`.

Each audited request counts once, including HEAD requests, manifests, and admitted blob requests. Counts describe the decision before streaming. They exclude failed audit writes, file delivery failures before the audit receipt, missing blob admissions, metadata, and advisory queries. A single install can make many requests. Use the audit log for individual request IDs.

## Rehearse locally

With Go, Python 3, curl, jq, SQLite, OpenSSL, and [Trivy with a current database](registry.md#provision-trivy-for-image-scanning), run the disposable fixture.

```bash
TRIVY_CACHE_DIR=/path/to/trivy-cache scripts/slice-e2e/alerts.sh
```

The fixture uses loopback ports 19360 through 19363. Set `E2E_ALERT_PORT` to move the first port. It copies the database, shortens the queue threshold to one second, and collects samples without the minute delay. The test checks each notification against diagnostics and audit events, then compares the sent and received messages. No message leaves the host.
