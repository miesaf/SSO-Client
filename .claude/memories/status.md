# Status

- Moved to a fresh **Laravel 13.44** skeleton on 2026-11-26 (PR #7). Only the SSO client routes, `welcome.blade.php`,
  the `auth.passport` config and the `SSO_*` env keys were kept.
- `APP_URL` uses port 8001 so it doesn't clash with SSO-Server on 8000. `SsoLoginTest` covers the redirect, state,
  code swap and the 401 case.
- Some stale Dependabot alerts that would not rescan were dismissed as `inaccurate` after the fix (the owner's call).
  0 open alerts on 2026-11-28.
- Dependabot status across all of the owner's repos is kept in `miesaf/dimensikini-laravel`, `.claude/memories/github-repos.md`.
