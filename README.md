# Memos Note Hub (memos-sso)

TOS 7 Deb application (iframe / `.sock`): a TOS-authenticated gateway, access-audit portal and
webhook event bridge for Memos.

## Integration points

- **TOS authentication**: platform `Cookie` + `X-Csrf-Token` headers required (HTTP 401 otherwise).
- **Upstream health probe**: `GET /api/status` probes the configured upstream Memos
  `/healthz` endpoint (default `http://127.0.0.1:5230`).
- **Webhook bridge**: `POST /v2/proxy/memos-sso/api/webhook` normalizes Memos event payloads
  (`type`/`action` or `event` strings; `memo`/`comment`/`resource`/`tag`/`user`/`data` blocks):
  - memos: `memo-created`/`memo-updated` (low), `memo-deleted`/`memo-event` (medium), `memo-error` (high)
  - comments: `comment-created`/`comment-updated` (low), `comment-deleted` (medium), `comment-error` (high)
  - resources / tags: `resource-created`/`tag-created` (low), `resource-deleted`/`tag-deleted` (medium), `resource-error` (high)
  - users / auth: `user-created`/`user-updated` (medium), `user-deleted`/`login-failed` (high), `login-success` (low)
- **Audit**: `GET /api/audit` records access and normalized webhook events (JSONL, 2 MB rotation).

## Build / test

```bash
python3 gateway-kit/generate.py --app=memos-sso --name="Memos Note Hub" \
  --adapter=memos --upstream=http://127.0.0.1:5230 \
  --repo=https://github.com/yv-meng/memos-sso --version=1.0.0
python3 test_deb_local.py memos-sso <work_dir>
```

## Runtime permissions

| Permission / path | Purpose |
|---|---|
| Unix socket `/var/api/memos-sso.sock` | TOS platform proxy |
| `/usr/local/memos-sso/data`, `logs` | config + audit logs |
| system user/group `memos-sso` (created by postinst) | isolated runtime |
| Shared Folder: None | no shared folders used |
