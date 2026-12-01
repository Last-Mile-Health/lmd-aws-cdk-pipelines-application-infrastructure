# Plan: Cognito auth for lmh-lives-saved-tool (2026-12-01)

Status: proposed, not yet merged.

## Why

`lmh-lives-saved-tool`'s FastAPI backend needs to verify staff/admin sign-in
via Google and issue its own session. The design doc for that app
(`Lives_Saved_Tool_Database_Design_Document.docx`) specifies Cognito as the
identity provider, matching how this org already does Google sign-in for
other apps. The shared `{env}-user-pool` (`lib/cognito_stack.py`) already has
Google federation configured and in use by one other app's client; this adds
a second, dedicated app client to that *same* pool rather than standing up
new infrastructure or new Google OAuth credentials.

## Decisions

| Topic | Decision |
|---|---|
| Pool | Reuse the existing shared `{env}-user-pool` - do not create a second pool. Google federation (client ID + `google-oauth-token` secret) is already configured there and needs no changes. |
| App client | A new, dedicated client (`{env}-lives-saved-client`) on that pool, confidential (has a secret, like the existing client), `supported_identity_providers=[GOOGLE]` only, authorization-code OAuth flow. Callback/logout URLs point at this app's own FastAPI callback (`/api/auth/callback`), not the other app's NextAuth path - `https://{LIVES_SAVED_DOMAIN}/api/auth/callback` per environment, plus `http://localhost:8000/api/auth/callback` for local dev. |
| Backend-for-frontend | The client is confidential (`generate_secret=True`), so the Authorization Code exchange happens server-side in the FastAPI app, which then issues its own short-lived session cookie - the client secret never reaches the browser. |
| Secrets | Two new Secrets Manager secrets per environment, read-granted to the existing `LivesSavedStack` EC2 instance role (same pattern as the existing `{env}/aurora-postgres/lives-saved-tool` DB secret): `{env}/cognito/lives-saved-tool-client` (JSON: `client_id`, `client_secret`, `user_pool_id`, `domain`, `region`) and `{env}/lives-saved-tool/app-session-secret` (a CDK-generated random string - signs the app's own session JWT, unrelated to Cognito). Neither secret value is ever put in a `CfnOutput` (the existing client's secret is, via `.unsafe_unwrap()` - not repeating that here). |
| Partner magic-link | Out of scope for this change - the partner "email a sign-in link" flow bypasses Cognito entirely and only needs SES send permission (reusing the `ADMIN_EMAIL` SES identity `cognito_stack.py` already verifies), which the app repo's own deploy config handles. |

## What this does NOT change

- The existing app client (used by the other, Amplify-hosted app) - untouched.
- The Google IdP federation itself - untouched, just reused.
- `LivesSavedStack`'s EC2 instance, networking, ECR, or GitHub deploy role -
  only adds two `grant_read()` calls for the new secrets.

## Rollout

1. Merge this PR to `main` → the existing self-mutating pipeline deploys the
   new client + secrets to Dev, same mechanism as every other stack change in
   this repo (e.g. `#100`, the Lives Saved EC2 stack itself).
2. In the app repo (`lmh-lives-saved-tool`), update `deploy/deploy.sh` to
   fetch the new `{env}/cognito/lives-saved-tool-client` and
   `{env}/lives-saved-tool/app-session-secret` secrets (same pattern as the
   existing DB secret fetch) and write `COGNITO_*`/`APP_SESSION_SECRET` into
   the generated `.env`; add the corresponding entries to
   `deploy/docker-compose.yml`'s `api` service.
3. Promote `main` → `prod` the same way once Dev is verified.

## Notes

- No new Google Cloud OAuth app or credentials - this reuses the Google
  OAuth client already configured on the shared pool.
- Local development doesn't need real Cognito config to run the rest of the
  app - `apps/api/app/core/config.py`'s Cognito settings default to empty
  strings so the app still boots; only `/api/auth/*` routes need the real
  values.
