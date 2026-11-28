# Covalent fork of Apache Doris

This fork carries Covalent's meta-service (cloud) patches on top of upstream releases.
Upstream Doris is unchanged everywhere else: FE and BE run stock upstream images.

## Branches

| Branch | What it is |
|---|---|
| `ms-4.1.5-covalent` | **Source of the production meta-service.** Upstream `4.1.5-release` (917b20be83) + the 3 patches below + this file. |
| `upstream/4.1.5-release` | The upstream base commit, for reference. |
| `steven/fix/recycler-s3-request-timeout` | Earlier recycler fix (S3 client `requestTimeoutMs`); merged upstream as apache/doris#64758, included in 4.1.5. |
| `steven/fix/recycler-abort-expired-or-missing-job` | Recycler: abort expired or missing compaction jobs for prepared rowsets; upstream PR apache/doris#65612 (open at the time of writing). Not part of the production image. |

## Patches on `ms-4.1.5-covalent`

1. `[covalent](recycler) refresh txn before restore-job rowset scan in recycle_tablet` — not upstream as of 4.1.5-release.
2. `[covalent](recycler) DeleteObjects MaxDeleteBatch 1000 -> 250` — smaller multi-object delete batches finish within the S3 request timeout on slow object stores (curl error 28).
3. `[covalent](cloud) make fdb_txn_timeout_ms runtime-mutable` — temporarily raise the FDB transaction timeout to drain a stuck recycle of an oversized tablet, without a restart.

The previous production image (4.1.3 based) carried the same three changes plus two upstream fixes
(#64758, #65550) that are already in 4.1.5, so this branch fully replaces it.

## Build

```bash
# 1. Build doris_cloud (meta-service + recycler) from this branch
docker run --rm -v "$PWD":"$PWD" -w "$PWD" apache/doris:build-env-ldb-toolchain-latest \
  bash -c 'git config --global --add safe.directory "*"; bash build.sh --cloud -j 12'
# (the 4.0-latest build env lacks libraries 4.1.5's build.sh needs)

# 2. Image: stock ms-4.1.5 with the rebuilt binary
cp output/ms/lib/doris_cloud docker/covalent-ms/
docker build -t <registry>/doris:ms-4.1.5-batch250-recyclefix-fdbmut docker/covalent-ms
```

Production tag: `ms-4.1.5-batch250-recyclefix-fdbmut`.

## Updating to a new upstream release

Rebase the three patches onto the new release tag, drop any that landed upstream, rebuild with the
matching build env, and use the matching `apache/doris:ms-<version>` base image.
