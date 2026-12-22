# RCBO parish app: getting the Entra client secret in without putting it in the sandbox

The RCBO parish app (`rcbo-parish-app/`) calls `https://apps.rcbo.org`, which
needs an OAuth2 client-credentials token from Microsoft Entra ID. The goal was
to get that token **without the client secret ever existing inside the
sandbox**: not in `.env`, not in an env var, not in a file.

This works now. This page records how, and what made it fail before.

## How it works

```
server/index.js                      sandbox proxy                      Entra ID
POST /oauth2/v2.0/token   ──────►    adds header                ──────► login.microsoftonline.com
  grant_type=client_credentials        Authorization: Basic <groq secret>
  client_id=<CLIENT_ID>                (secret stored on the host)
  scope=<SCOPE>
  (no client_secret)
```

1. `server/.env` holds only the non-secret values: `TENANT_ID`, `CLIENT_ID`,
   `SCOPE`.
2. With no client secret configured, the server sends the token request
   **without** `client_secret`.
3. The kit's `spec.yaml` has a credential rule that tells the sandbox proxy to
   add `Authorization: Basic <value>` to every request to
   `login.microsoftonline.com`. The value is
   `base64("<client-id>:<client-secret>")`, stored as an `sbx` secret on the
   host.
4. Entra accepts HTTP Basic client authentication, so it returns a token. The
   server uses it as a Bearer token against `apps.rcbo.org`.

The relevant part of `spec.yaml`:

```yaml
permissions:
  network:
    allow:
      - login.microsoftonline.com:443
      - apps.rcbo.org:443

credentials:
  - service: groq
    apiKey:
      name: RCBO_ENTRA_BASIC
      inject:
        - domain: login.microsoftonline.com
          header: Authorization
          format: "Basic %s"
```

## The key fix: the service name must be one `sbx` knows

The first version of the rule used a custom service name, `rcbo-entra`. The
kit loaded fine and the proxy intercepted `login.microsoftonline.com`, but
**`sbx secret set` only accepts its built-in service names**, so there was no
way to give `rcbo-entra` a value. The proxy had nothing to inject, and every
token request failed.

The fix (commit `af0392c`) was to borrow a built-in service name that this kit
doesn't otherwise use: `groq`. The value is stored under that name and the
rule injects it as the Basic header. Inside the sandbox this shows up only as
`SBX_CRED_GROQ_MODE=apikey`. The secret itself is never visible.

Because of this, **don't use a real Groq API key in a sandbox made from this
kit**: it would be sent to Microsoft as the Authorization header.

## Setup, in order

On the host:

```bash
# 1. Store the Basic value. $(…) strips the trailing newline base64 prints;
#    a stray newline makes the header invalid.
sbx secret set groq --sandbox <sandbox-name> \
  -t "$(printf '%s:%s' '<client-id>' '<client-secret>' | base64)"

# 2. Restart the sandbox so the proxy picks up the secret and the kit rules.
```

In the sandbox:

```bash
cp rcbo-parish-app/server/.env.example rcbo-parish-app/server/.env
# fill in TENANT_ID, CLIENT_ID, SCOPE. Do NOT add CLIENT_SECRET.

cd rcbo-parish-app/server && npm install && npm start     # :4000
cd rcbo-parish-app/client && npm install && npm run dev   # :5173
```

Publish the UI from the host: `sbx port publish <sandbox-name> 5173:5173`.

## Things that broke it along the way

| Symptom | Cause | Fix |
| --- | --- | --- |
| Token request fails although the rule is in `spec.yaml` | Custom service name (`rcbo-entra`) can't be given a value with `sbx secret set` | Use the built-in `groq` service name |
| Entra rejects the request as authenticating the client twice | `CLIENT_SECRET` set (env var, `.env` or the credentials file) **and** the proxy adds the Basic header | Leave `CLIENT_SECRET` unset in the sandbox |
| Header present but Entra says invalid client | Secret stored with a trailing newline, or not base64 of `id:secret` | Use `$(printf '%s:%s' … \| base64)` exactly as above |
| Secret or rule change has no effect | Sandbox not restarted after `sbx secret set` or kit change | Restart the sandbox |
| 403 from the proxy on `login.microsoftonline.com` / `apps.rcbo.org` | Sandbox made from a kit version before the allow-list entries | Recreate from the current kit, or approve with `sbx policy approval` |
| arm64 image build fails in CI ("Security violation" from `env`) | BuildKit's built-in QEMU drops `argv[0]` | `setup-qemu-action` registers binfmt (commit `70e4cf9`) |

## How to check it's using the proxy, not a local secret

```bash
# No secret in the environment or in server/.env:
env | grep -i secret                          # nothing
grep -c CLIENT_SECRET rcbo-parish-app/server/.env   # 0

# Token request with no client_secret still succeeds (only possible if the
# proxy added the Basic header):
cd rcbo-parish-app/server && set -a && . ./.env && set +a
curl -s -o /dev/null -w '%{http_code}\n' -X POST \
  "https://login.microsoftonline.com/$TENANT_ID/oauth2/v2.0/token" \
  --data-urlencode grant_type=client_credentials \
  --data-urlencode client_id="$CLIENT_ID" \
  --data-urlencode scope="$SCOPE"            # 200
```

Verified 2026-12-21: 200 from the token endpoint and 71 parishes from
`GET /api/parishes`.

Note: on startup the server logs `Reading credentials from
…/.secrets/parish_api_credentials.txt`. It prints that path even when the file
doesn't exist, so it doesn't mean a secret file is in use.
