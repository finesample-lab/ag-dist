# Run AccessGate on your machine

Try a balance inquiry and two payment requests with fictional identities. The local setup runs in shadow mode and stores its own history locally. It requires no connection to a bank, identity provider or SDK.

You need Docker with Linux containers, Docker Compose v2 with `--wait`, Git, curl, OpenSSL and either `shasum` or `sha256sum`. The commands below use Bash or Zsh. Review the [license terms](LICENSE.md) first.

## 1. Get the matching release

```sh
git clone --depth 1 --branch v2.0.0-rc.1 https://github.com/finesample-lab/ag-dist.git
cd ag-dist
```

Run this block in the new directory. It selects the Docker server’s architecture, verifies the archive against the release checksum and loads the image. The first startup also downloads PostgreSQL 16 if needed.

```sh
(
  set -eu
  case "$(docker info --format '{{.Architecture}}')" in
    aarch64|arm64) arch=arm64 ;;
    x86_64|amd64) arch=amd64 ;;
    *) echo "Use a Linux ARM64 or AMD64 Docker server"; exit 1 ;;
  esac
  file="accessgate-2.0.0-rc.1-linux-$arch.tar.gz"
  curl -fL -o "$file" "https://github.com/finesample-lab/ag-dist/releases/download/v2.0.0-rc.1/$file"
  grep -F "  $file" SHA256SUMS > "$file.sha256"
  if command -v shasum >/dev/null; then
    shasum -a 256 -c "$file.sha256"
  else
    sha256sum -c "$file.sha256"
  fi
  docker load --input "$file"
  if [ ! -e .env ]; then
    umask 077
    admin=$(openssl rand -hex 32)
    password=$(openssl rand -hex 24)
    printf 'AG_ARCH=%s\nAG_ADMIN_KEY=%s\nAG_DB_PASSWORD=%s\n' "$arch" "$admin" "$password" > .env
  fi
  docker compose up -d --wait --wait-timeout 120
)
```

If any command fails, resolve it before proceeding. Keep `.env` private and reuse it with the same database. The service binds to `127.0.0.1:18081`. PostgreSQL has no published port.

## 2. Check service readiness

```sh
base=http://127.0.0.1:18081
admin=$(sed -n 's/^AG_ADMIN_KEY=//p' .env)
curl -fsS "$base/readyz"
curl -fsS -H "Authorization: Bearer $admin" -H 'X-AccessGate-Expected-Mode: shadow' "$base/v1/credential"
```

Look for `"ok":true`, tenant `local` and `"shadow":true`. Use the local administrator key only for this walkthrough. Create a [scoped key](HTTP-GUIDE.md#give-each-integration-its-own-key) for your backend.

## 3. Compare the three decisions

Stay in the same terminal. Run the examples once, in order, against a fresh database.

```sh
for step in balance payment agent; do
  printf '\n%s\n' "$step"
  curl -fsS -H "Authorization: Bearer $admin" \
    -H 'X-AccessGate-Expected-Mode: shadow' \
    -H 'Content-Type: application/json' \
    --data-binary "@examples/$step.json" "$base/v1/events" || break
  printf '\n'
done
```

| Example | `decision` | What to verify |
|---|---|---|
| [Balance](examples/balance.json) | `allow` | The balance request can proceed through normal permission checks. |
| [Payment](examples/payment.json) | `step_up` | The customer needs to confirm the payment. |
| [Assistant](examples/agent.json) | `step_up` | The assistant has yet to prove its authority. |

The two payment requests have the same amount and recipient. Compare their reasons, `identity_uncertain` for the customer and `agent_unverified` for the assistant. The first needs more evidence about the person. The second needs evidence about the automation. Both recommend an extra check. Your application decides how to respond.

The examples use backend events only. Both modes load the same behavioral model at startup. Include [interaction summaries](sdk/README.md) to compare supported browser activity from the first visit. See [what works on the first request](ARCHITECTURE.md#what-works-on-the-first-request). The examples demonstrate the decision flow. To measure detection, [compare recommendations with known outcomes](BENCHMARKS.md#measure-the-value-in-your-workflow).

## 4. Review an event and stop

Copy an `event_id` into the [HTTP walkthrough](HTTP-GUIDE.md#review-a-decision). Keep the same terminal open while reviewing. When finished, run

```sh
unset admin
docker compose down
```

The database volume keeps your history. To resume, run `docker compose up -d --wait`. For a new journey use fresh session IDs and restart their sequence numbers. Replaying the same IDs can affect the result.

If the service fails to start, check `docker compose ps`, then `docker compose logs --tail 30 accessgate` locally. A missing image usually means the archive was loaded into a different Docker context. A busy port can be changed with `AG_PORT` in `.env`. Update `base` accordingly. Keep logs and credentials private.

## Deployment modes

The same image supports shadow and live operation. Compose starts in shadow mode. Your backend can record recommendations while your existing controls continue to handle requests.

For a licensed production deployment, configure an isolated database, tenant, credentials, TLS and your application's response to an unavailable check. Set `AG_SHADOW_ONLY=false` in the deployment environment. Confirm the tenant and mode with `GET /v1/credential` and send `X-AccessGate-Expected-Mode: live` from the backend. The application decides how to act on a recommendation. Changing the setting does not grant production rights.

Before enabling live checks, confirm how your application handles unfamiliar actions, missing signals and service outages. Test each critical action with the permissions and approval requirements you intend to enforce.
