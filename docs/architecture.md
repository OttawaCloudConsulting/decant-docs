---
icon: decant/pulse
---

# How a package request works

A single Decant service exposes a gateway for clients and a management API for the web console. The gateway serves npm, PyPI, Maven, NuGet, OCI images and Helm charts. The management API controls access, rules and exceptions.

## From request to response

1. The gateway identifies the consumer and repository. It checks access before serving data.
2. The ecosystem adapter interprets the client request and identifies the package, version or digest.
3. Decant combines locally available findings with the current rules and exceptions. The decision can differ for two consumers requesting the same cached bytes.
4. The gateway applies the decision, records the audit event and serves or refuses the request. Report-only mode records what enforcement would have done.

A cache hit saves an upstream transfer. It does not exempt a request from policy checks.

## Missing findings

Background work synchronizes advisory data and scans images. A request can arrive while a scan is pending or after a feed has gone stale. Check the configured failure mode for each ecosystem. A fail-open policy can permit a pull with incomplete data. A fail-closed policy can interrupt installs until data recovers. Monitor [data freshness](alerts.md) and test both outcomes before cutover.

## State and recovery

SQLite holds configuration state, policy, findings and audit records. A separate blob store holds content. Back up the stopped instance and restore both stores together using the [recovery procedure](recovery.md). An audit export cannot replace a backup.
