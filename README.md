# nowledge-mem-lzcapp

LazyCat package for NowledgeMem and Nowledge Mem Snap.

## Automated releases

`.github/workflows/lazycat.yml` checks both upstream images daily and can be
started manually. Pull requests run the same inspection in dry-run mode. A new
`mem` version updates the package version, copies both selected Linux amd64
images to the LazyCat Registry, creates tag `v<version>`, and uploads:

```text
community.lazycat.app.nowledge-mem-v<version>.lpk
```

The verified LPK is submitted to both the LazyCat official store and the
MiaoMiao private store. Equal online versions are skipped.

Required GitHub Actions Secrets:

- `LAZYCAT_TOKEN`
- `APPSTORE_URL`
- `APPSTORE_TOKEN`

`PRIVATE_STORE_GROUP_CODES` is optional for group-restricted private apps.
`APP_ID` is not required; private publication finds the application by exact
package ID and uses `NowledgeMem` when it must create the application.

Organization Secrets must authorize this repository. For duplicate names,
Environment overrides Repository, and Repository overrides Organization.

Generated `*.lpk`, `dist/`, and `.lazycat-action/` files are intentionally not
tracked. Download release packages from GitHub Releases.

## Runtime notes

- **Opening the app lands on `/app`.** mem itself only redirects `/` → `/app`
  when the request carries a valid `nmem_api_key` (cookie/header/query); without
  it `/` returns `401` JSON. The `root-redirect-app` request inject always
  answers `302 /app`, so the launcher/domain root works even after the browser
  lost its key.
- **Login key auto-fill.** mem prints the plaintext key to the application log
  (`remote_access_api_key=...`, file
  `/lzcapp/var/data/NowledgeGraph/Logs/app.log`). The `nmem-login-key-source`
  request inject reads it with `ctx.fs` and caches it in `ctx.persist`; the
  `nmem-login-autofill` browser inject fills `#self-hosted-api-key` and clicks
  Connect. Both run only for requests with a platform login (`auth_required`).
- **Do not add `setup_script` to the `mem` service.** With `cap_drop: ALL` the
  lzcinit wrapper panics with `fork/exec /usr/bin/tini: operation not permitted`,
  and when it does run, `chown 1001:1001` on the data dirs makes mem refuse to
  start (`local_storage_ownership_unavailable` / publication journal identity).
  The service runs as `user: root`, so no chown is needed.
