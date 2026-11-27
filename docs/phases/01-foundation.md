# Phase 1: Foundation (secure skeleton)

| | |
|---|---|
| **Status** | Not started |
| **Depends on** | Phase 0 |
| **Design refs** | project.md §3, §4.1, §4.2, §4.3 (host app), §6.2 rows 1, 4, 5, 12, 15, 16, §6.3 |

## Goal
A running, empty app that is **secure by construction**. It has:
- two listeners (host 8001, guest 8000)
- exact Host and Origin checks
- full security headers with CSP and Trusted Types
- a single-use host bootstrap
- redacted logging
- a launcher whose child processes can never outlive it

No features yet.

## Tasks

### Project and settings
- [ ] Django project `wewatch/` and app `room/`.
- [ ] `settings.py`:
  - `DEBUG=False`
  - no DB, admin, auth or sessions apps
  - `SECRET_KEY` from a per-launch env var
  - `ALLOWED_HOSTS = ["localhost", "127.0.0.1"]` (the exact tunnel host is appended at runtime in phase 6; no wildcards)
  - `CSRF_COOKIE_NAME="__Host-ww_host_csrf"`, `CSRF_COOKIE_SECURE=True`, `CSRF_COOKIE_SAMESITE="Strict"`. Only the host app uses CSRF cookies.
  - `DATA_UPLOAD_MAX_MEMORY_SIZE=131072`
  - template autoescape on
- [ ] **Two ASGI apps** (`host_asgi.py`, `guest_asgi.py`):
  - Each wraps Django's ASGI handler and tags `scope["wewatch_app"]`.
  - `AppUrlconfMiddleware` sets `request.urlconf` to `urls_host` or `urls_guest`, so the guest app's URLconf contains **no host routes**.
  - WebSocket routing is per app, wrapped in `ExactOriginValidator`.

### Middleware and security
- [ ] `ExactHostMiddleware`:
  - Host app: only `localhost:8001`, and **any `Cf-*` header → 403**.
  - Guest app: only the current tunnel host (none yet). `127.0.0.1:8000` is accepted only when `DEV_ALLOW_LOCAL_GUEST=1`.
  - Why two different hosts: **cookies aren't isolated by port**. With the host on `localhost` and the DEV guest on `127.0.0.1`, each app has its own cookie jar even in one browser profile.
- [ ] `room/origin.py`: `ExactOriginValidator`. The Origin must exactly equal the app's origin. A missing Origin is refused.
- [ ] `SecurityHeadersMiddleware`: per-app CSP with Trusted Types, Permissions-Policy, nosniff, Referrer-Policy, COOP, CORP, X-Robots-Tag. HSTS on the guest app only (§6.3).
- [ ] `NoStoreMiddleware`: `Cache-Control: no-store` on HTML and API responses.
- [ ] `room/static_serve.py`: allowlisted static files per app (`static/host/`, `static/guest/`). An SRI hash manifest is computed at startup and injected into templates.
- [ ] Generic 404/400/403 pages that reveal nothing.

### Host bootstrap
- [ ] `GET /host?key=`:
  - Constant-time compare against the **single-use** bootstrap key.
  - Set `__Host-ww_host` (32 random bytes, stored hashed; Secure, HttpOnly, SameSite=Strict, Path=/).
  - Invalidate the key and redirect to `/host`.
- [ ] `host_required` decorator and the host WS auth (cookie → host).
- [ ] Placeholder `/host` page. Its JS creates the Trusted Types policy `wewatch` (which rejects HTML) and opens the host WS.

### Launcher (`python manage.py wewatch`)
- [ ] Generate the per-launch secrets: `SECRET_KEY`, bootstrap key, `HEALTH_NONCE`.
- [ ] Pre-flight checks: ports 8000 and 8001 free, `DEV_ALLOW_LOCAL_GUEST` reported.
- [ ] `room/jobobject.py`: Windows Job Object with `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`, plus PID file and stale-process cleanup at startup.
- [ ] Two `uvicorn.Server` instances in one asyncio loop (`proxy_headers=False`, `server_header=False`, `access_log=False`, `ws_max_size=65536`), with graceful Ctrl+C shutdown.
- [ ] `GET /healthz` on the guest app returns `HEALTH_NONCE`. The launcher checks it after start-up.
- [ ] Open `http://localhost:8001/host?key=…` in the default browser.

### Logging
- [ ] Logging config with a **redaction filter**: it masks invite tokens, `#k=` values, PINs, the bootstrap key and cookies.
- [ ] `room/audit.py`: JSON-lines `logs/audit.log`, daily rotation, `backupCount=7`.

## Files created
`manage.py`, `wewatch/{settings,host_asgi,guest_asgi,urls_host,urls_guest,middleware}.py`, `room/{origin,static_serve,jobobject,audit}.py`, `room/management/commands/wewatch.py`, `room/templates/room/{host,error}.html`, `static/host/js/host.js`, `room/tests/test_foundation.py`

## Security deliverables
- Listener separation.
- Exact Host and Origin checks.
- Full headers with CSP and Trusted Types.
- Single-use bootstrap.
- `__Host-` cookies.
- Log redaction.
- Job Object cleanup.
- Nonce health check.

## Tests
- [ ] Every host route returns 404 on the guest app (8000).
- [ ] Host app: Host `evil.com` or `127.0.0.1:8001` → 400/403. A `Cf-Connecting-IP` header → 403.
- [ ] Guest app: Host `127.0.0.1:8000` is refused unless `DEV_ALLOW_LOCAL_GUEST=1`. `localhost:8000` is always refused.
- [ ] WS: wrong Origin, missing Origin, or a sibling `https://x.trycloudflare.com` origin → refused.
- [ ] The bootstrap key works once. Its second use → 403.
- [ ] Cookie attributes: `__Host-` prefix, Secure, HttpOnly, SameSite=Strict, Path=/, no Domain. Names are `__Host-ww_host` and `__Host-ww_host_csrf`, and the guest app sets no CSRF cookie.
- [ ] Every response carries the expected headers. The CSP includes `require-trusted-types-for 'script'`.
- [ ] The redaction filter masks tokens, keys and PINs in log output.
- [ ] Killing the launcher process (Task Manager) also kills a dummy child started in the Job Object.
- [ ] Manual: Chrome DevTools console shows **no CSP or Trusted Types violations** on `/host`.

## Exit criteria
- [ ] `python manage.py wewatch` starts both listeners and opens the host page. Ctrl+C stops everything cleanly.
- [ ] All tests above pass.

## Results
*(fill in during the phase)*
