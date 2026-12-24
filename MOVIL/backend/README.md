# Mobile app backend

FastAPI API consumed by the Flutter app, with native email and password authentication. Creating an account (`/mobile-auth/register`) does **not** verify the email: the account is ready at once, with no roles, until an administrator approves it, and the first account on an empty system is the administrator. Emailed codes (SMTP or Brevo, below) are only used by the verification and password recovery endpoints, which the app no longer offers.

## Email over HTTPS (Brevo)

Use it when the host **blocks SMTP ports** (Render's free plan does, according to its documentation): Gmail over SMTP fails with `OSError` and `smtp_code=None`. The API travels over HTTPS (port 443), which is not blocked.

1. Create a Brevo account (free plan).
2. Under *Senders, Domains & Dedicated IPs → Senders*, add and **verify** the sender address (Brevo emails a confirmation link). No domain of your own is needed.
3. Under *SMTP & API → API Keys*, create an **API key** and copy it (it is shown once).
4. Set these variables on the service (never in the repository):

| Variable | Value |
| --- | --- |
| `BREVO_API_KEY` | The Brevo API key |
| `EMAIL_FROM` | The sender verified in Brevo (`Name <account@domain>` is accepted). Falls back to `SMTP_FROM` |

- With `BREVO_API_KEY` set, **SMTP is not used**; without it, the SMTP section below applies.
- Startup logs a warning if the sender is missing. A failed send does not change the API response and is logged with the HTTP status (`http_status`), without the key or the code, and with the address masked.
- The free Brevo account has a daily quota; the sending limiter below also applies.

## Email over SMTP (Gmail)

For **development or demos** only. A personal account has a daily quota and may be blocked if abused. Production needs a provider with a verified domain.

### Preparing the Gmail account

1. Turn on **2-Step Verification** in your Google account (Security → 2-Step Verification).
2. Create an **app password** (Security → App passwords). Google shows 16 characters, sometimes in groups: copy them **without spaces**.
3. Do not use your normal Google password: it does not work over SMTP.

### Variables (only in `backend/.env`, which Git ignores)

| Variable | Value |
| --- | --- |
| `SMTP_HOST` | `smtp.gmail.com` |
| `SMTP_PORT` | `587` (STARTTLS) |
| `SMTP_USERNAME` | The full Gmail address |
| `SMTP_PASSWORD` | The 16-character app password, without spaces |
| `SMTP_FROM` | The **same** account as `SMTP_USERNAME` (`Name <account@gmail.com>` is accepted) |

There are no defaults. Never commit `.env` or paste the password into messages, issues or screenshots. `docker compose` passes `.env` to the container through `env_file`, so nothing goes into the compose file.

### Behavior

- STARTTLS is mandatory, with certificate verification and a 15 s timeout. If the server does not offer STARTTLS, nothing is sent.
- If a variable is missing or `SMTP_FROM` does not match the account, startup logs a warning and sending fails with a specific error. The API keeps working.
- A failed send **never changes the response**: `register`, `resend-verification` and `forgot-password` answer the same (202). The error is logged without the code or the password, and with the address masked (`a***@gmail.com`).
- Sending limits, in a single limiter: at least **60 s** between emails to one account, **5 per hour** per account and **60 per hour** for the whole system. Past them no new code is issued (the current code and its attempts are untouched) and the response is still 202.
- **Limitation:** counters live in process memory. They reset on restart and are not shared between processes or replicas. Fine for a demo; production would need a shared store.

## API limits

- Whole API: `RATE_LIMIT_PER_MINUTE` per IP (120 by default), in process memory.
- `/mobile-auth/*`: in addition, **20 requests per minute per IP**.
- Behind a reverse proxy, every request arrives with the proxy's IP and shares one counter. Start `uvicorn` with `--proxy-headers` and set `FORWARDED_ALLOW_IPS` to the proxy's IP so the real client IP is used. Without a proxy nothing is needed.

## Sessions and revocation

- The access token is a JWT lasting 480 minutes by default (`MOBILE_ACCESS_TOKEN_MINUTES`). There is no refresh.
- Each token carries the account's session version (`users.token_version`). `POST /mobile-auth/logout` (with the token in `Authorization: Bearer`) and `reset-password` increment it, and every earlier token of that account stops working, on all devices.
- Migration `a7b8c9d0e1f2_user_token_version.py` adds the column with value 0. Tokens issued before it carry no version and count as version 0, so they remain valid until the first sign-out or password reset.
- The app calls `/mobile-auth/logout` on sign-out, before deleting the local token, and signs out even if the call fails. Signing out on one device signs out on all of them.

## Registration and password

- `verify-email` takes the email, the code **and the password**: the password is set by whoever holds the code in their inbox. Someone who pre-registered another person's address with a different password does not keep it once the owner verifies, whoever registered last.
- If someone registers again an address that is still unverified, the latest password replaces the previous one and the previous code stops working. `verify-email` then replaces that provisional password.

## Tests

Tests never send email or open SMTP connections (`tests/conftest.py` prevents it). Those that use a database require `TEST_DATABASE_URL` pointing to a **local** database whose name ends in `_test`; with any other URL they refuse to run. Never point them at a shared database or at Neon.
