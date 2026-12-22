---
icon: decant/history
---

# Export and retain audit history

## Export a snapshot

Send an authenticated `POST /api/v1/audit/export` with RFC 3339 query parameters
`since` (inclusive) and `until` (exclusive), at most 31 days apart. For example,
`POST /api/v1/audit/export?since=2026-10-01T00:00:00Z&until=2026-11-01T00:00:00Z&limit=500`
starts an October export. The page size defaults to 100 and ranges from 1 to 1,000.

The same permissions and filters apply as for `GET /api/v1/audit`. Developers
can export only their own user events, regardless of `account`. Callers with
`explain_any` can select an account or omit it for all accounts. Set
`ecosystem` and `package` together to restrict the export to one package.

The JSON response contains a `snapshot` ID, an `expires` time, and `events` in
ascending order by event time and ID. The snapshot ID identifies the
`audit_exported` event recording the caller and effective filters. Events
committed later stay out of the snapshot even if their timestamps are older.
The export omits source addresses, credential IDs, group membership and
kind-specific detail. It retains top-level decision facts and account names.
Keep the original database backup if you need the omitted fields.

Save each page and its `next` value together. To resume, repeat the POST as the
same caller with the same filters and `cursor` set to the saved `next` value.
Retrying a cursor returns the same events for the same page size. Stop when the
response omits `next`. After 24 hours start a fresh export and reconcile by event
ID. Starting an export records access, without certifying that a client saved it.

## Enable retention

Omitting `audit_retention` leaves deletion off. Agree on the period and archival
policy before enabling it. Back up the database and verify the archive first.
For example, the following configuration keeps at least 90 complete UTC days
plus today and permits deletion only before the confirmed archive boundary.

```json
{
  "audit_retention": {
    "days": 90,
    "exported_before": "2026-06-01T00:00:00Z"
  }
}
```

The operator supplies and advances `exported_before` after checking coverage,
including late arrivals. Decant trusts this timestamp. Restart the server to
apply changes. If policy explicitly permits deletion without an archive, replace
`exported_before` with `"allow_unexported": true`. The minimum is 30 days to
cover dashboard, pulled and dry-run windows.

The server checks at startup and hourly. It removes up to 100 events per
transaction, pausing 100 ms between full batches. A snapshot protects its
matching events until expiry, even after a restart or a successful download.
Pruning stops at the earliest protected event. The audit, export and pulled
responses include `pruned_before` once any history has expired. Earlier counts
and first-seen dates can be incomplete. Disabling retention stops future
deletions. Recovery of deleted events requires a backup.
