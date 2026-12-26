# whatsapp-sender

Write one message and send each person their own copy over WhatsApp, for testing and
education. Features QR login, CSV or pasted contacts, `{{column}}` variables with a
live preview of what each person will get, checks for bad and repeated numbers, PDF
attachments, a configurable delay, live progress, retry for failed messages and a
CSV of the results.

> ⚠️ **Educational / testing use only.** Only message people who have given
> explicit consent. Spamming via WhatsApp violates WhatsApp's Terms of Service
> and may get your number banned.

## Run locally

```bash
npm install
npm start
# open http://localhost:3000
```

The app auto-detects the Chrome/Chromium binary on macOS and Linux. To force a
specific binary set `PUPPETEER_EXECUTABLE_PATH`.

## Deploy to Railway

This repo ships with a `Dockerfile` and `railway.toml`. Deployment steps:

1. Push your branch to GitHub (the repo is already wired to
   `github.com/aadityamohan/whatsapp-sender`).
2. In [Railway](https://railway.app) → **New Project** → **Deploy from GitHub repo**
   → select `aadityamohan/whatsapp-sender`.
3. Railway will detect `railway.toml` and build via Docker (Node 20 +
   system Chromium).
4. **Add a Volume** (Service → Settings → Volumes):
   - Mount path: `/data`
   - This is where the WhatsApp Web session is persisted across redeploys.
5. Set `APP_PASSWORD` (Service → Variables). The server refuses to start without it,
   because anyone who opens the app can send from the linked phone.
6. Wait for the build to finish, open the generated URL, and scan the QR with
   WhatsApp → **Linked Devices → Link a Device**.

### Environment variables

| Var | Default | Purpose |
|---|---|---|
| `PORT` | `3000` | HTTP port |
| `HOST` | `127.0.0.1` (`0.0.0.0` in Docker) | Bind address |
| `APP_PASSWORD` | none | Required when `HOST` is not localhost. Any username, this password |
| `PUPPETEER_EXECUTABLE_PATH` | `/usr/bin/chromium` (in Docker) | Chrome binary |
| `WA_AUTH_DIR` | `/data/.wwebjs_auth` (in Docker) | Where WhatsApp Web session is stored |

### Health check

`GET /healthz` returns `{ ok: true }` — Railway uses this to
decide if the deployment is healthy.

## Run via Docker locally

```bash
npm run docker:build
npm run docker:run
# open http://localhost:3000
```

The session is stored in a named volume `wa_auth`, so subsequent runs skip the
QR scan.

## Important caveats for hosted deployments

- WhatsApp may flag/ban your number for logging in from a datacenter IP,
  especially if your number is usually used from a different country. Test with
  a throwaway number first.
- The first deploy will require you to scan a fresh QR. After that the volume
  preserves the session.
- `contacts.csv` is gitignored by default — keep PII off of public repos.
