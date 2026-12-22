---
icon: decant/database
---

# Restore a single Decant host

Use [recovery.sh](https://github.com/OttawaCloudConsulting/decant-server/blob/main/scripts/slice-e2e/recovery.sh) as the service account on a local Linux filesystem with POSIX locks. The backup and restore commands need Bash and Python 3.11 or later with SQLite. These steps cover a host with a [provisioned Trivy database](registry.md#configure-the-gateway).

## Rehearse without production data

From the repository root, point `TRIVY_CACHE_DIR` at a current scanner cache. Choose a scratch filesystem with space for three copies of its `db` directory. The rehearsal also needs Go, npm, Trivy, curl, jq, OpenSSL, Perl, sqlite3, and GNU coreutils.

```sh
TRIVY_CACHE_DIR=/srv/fixtures/trivy TMPDIR=/var/tmp scripts/slice-e2e/recovery.sh
```

With no arguments the script builds Decant, copies the scanner database and uses loopback ports 18500 through 18502. It creates disposable credentials, an npm package, a blocked version, and an OCI image. It stops the upstream, backs up a stopped instance and starts a replacement in a separate directory on the same machine.

Expect four refusals during the safety checks, then `SQLite=ok`, matching audit IDs, the original block rule ID and a final `PASS`. The script reports payload bytes and elapsed seconds for copying, verification, startup and the first fresh npm install. It removes its own temporary tree on exit.

## Back up the stopped host

1. Record the Decant build, Trivy version, service working directory, and active configuration. Record each `oidc_providers[].client_secret_env` name and its secret store reference separately. Confirm you can retrieve the break-glass password and a pull credential. Keep secret values out of the configuration and backup.
2. Record a successful install, an enforced refusal and a cached image pull. Save the consumer, repository, request and event IDs, rule ID, package versions, and expected digests in the recovery record. An [audit export](audit-history.md) omits fields required for recovery.
3. Drain traffic. Disable automatic restarts, pause scanner updates and stop Decant with SIGTERM. Wait for a clean exit. Keep all writers stopped until the backup finishes. The script takes an exclusive lock on the database. That lock cannot stop independent edits to the configuration, scanner or blob tree.
4. Use a private, encrypted backup volume. Allow space for the payload and a second copy of the SQLite files for verification. Run the command from the service working directory so relative storage paths resolve as they do at startup. Substitute the paths for your host.

```sh
cd /srv/decant
/opt/decant/scripts/slice-e2e/recovery.sh backup /etc/decant/config.json /backup/decant-01
sha256sum /backup/decant-01/sha256.json
```

Only accept a zero exit with `SQLite=ok`. Keep the printed manifest digest in the separate recovery record. Store the backup off-host under the same access restrictions as the database. Resume the original service and scanner updates if this was a scheduled backup.

The backup contains `source.json`, `decant.db`, any `-wal`, `-shm` and `-journal` files, the entire blob tree, `trivy/db`, and a SHA-256 manifest. It preserves account and token records, rules and retained audit history at the stop time. Later changes and already pruned events are outside this snapshot.

## Restore in isolation

1. Prepare a replacement with the recorded software versions and enough space for the same verification copy. Keep it off the client network. Block access to production upstreams and identity providers during a drill. Leave the original data and backup untouched.
2. Compare the manifest digest with the separate trusted record before restoring. Stop on any mismatch. Use a new or empty destination under a private existing parent. Keep it outside the backup. Use regular files and directories without symlinks.

   ```sh
   sha256sum /mnt/backup/decant-01/sha256.json
   /opt/decant/scripts/slice-e2e/recovery.sh restore /mnt/backup/decant-01 /srv/replacement
   ```

3. Require `SQLite=ok` and the expected blob count. The script compares the copied files with the manifest, checks SQLite integrity and foreign keys, and verifies the size and SHA-256 of each distinct blob in both cache catalogs. It publishes the directory only after verification. On failure, keep traffic off, correct the input or select another trusted backup, and retry into an empty directory.
4. Inspect `/srv/replacement/config.json`. The script rewrites `database`, `blob_dir` and `trivy_cache_dir` to absolute paths under the destination. Check the listeners, `public_url`, `gateway_url`, trusted proxies, provider callbacks, upstreams and audit retention before starting. Use isolated endpoints for rehearsal. Restore the provider environment variables from the secret store. Leave `DECANT_BOOTSTRAP_TOKEN` unset. If startup requests bootstrap, stop and check the database path and backup.
5. Start the replacement with the restored configuration. Opening the blob store clears its staging directory.

```sh
decant serve -config /srv/replacement/config.json
```

## Verify before routing traffic

1. Sign in with an existing account. Check its roles, the rules and the recorded requests in the console. Compare the retained event IDs and decisions with your recovery record.
2. Sign in with the designated local break-glass Admin in a separate session. Confirm a new `break_glass_used` audit event. The disposable rehearsal also tests `break_glass_only`. Keep the host's configured sign-in policy unchanged.
3. Use the recorded consumer with an empty client cache. Install the allowed version and request the blocked artifact directly. Check the installed bytes, the enforced refusal and the original rule ID on the new audit events.
4. [Log in to the registry again](registry.md#issue-tokens-and-pull-through-decant) to exchange the pull credential for a fresh bearer token. Pull the cached image by digest. Compare the manifest and layer hashes. Check scanner freshness and advisory sync before accepting traffic.
5. If a check fails, stop the replacement. Keep the original host available for rollback. For a real recovery, fence the old host before switching traffic and resume scheduled updates on the replacement. Review any account revocations and policy changes made after the backup before reopening access.
