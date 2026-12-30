# Integrate AccessGate over HTTP

Start with one decision your backend already makes. A single `POST /v1/events` returns a recommendation and the event ID you can use to investigate the result.

[Follow an action](ARCHITECTURE.md#what-happens-when-an-action-arrives) · [Run the examples](INSTALL.md) · [Import the OpenAPI contract](openapi.json) · [Add browser signals](sdk/README.md)

## Give each integration its own key

Use the `base` and `admin` shell variables from the [local setup](INSTALL.md). Send bearer credentials only from a trusted backend. Keep the administrator key separate from application traffic.

```sh
curl -fsS -H "Authorization: Bearer $admin" \
  -H 'X-AccessGate-Expected-Mode: shadow' \
  -H 'Content-Type: application/json' \
  --data '{"scopes":["score"],"label":"application-backend"}' "$base/v1/keys"
```

The response displays the key once. Run this step privately, save the key in your secret manager and retain its ID for revocation. Supply the key to your backend as `AG_SCORE_KEY`. Use a separate `operate` key for investigators. The local administrator key has all three scopes.

| Operation | Required scope |
|---|---|
| `GET /healthz` and `GET /readyz` | None. Process health and database readiness |
| `GET /v1/credential` | Private key. Check tenant, scopes and shadow mode |
| `POST /v1/events` and `POST /v1/outcomes` | `score` |
| `GET /v1/verdicts/{id}` | `operate` |
| `POST /v1/keys` and `DELETE /v1/keys/{id}` | `admin` |

## Check a customer action

```sh
curl -fsS -H "Authorization: Bearer $AG_SCORE_KEY" \
  -H 'X-AccessGate-Expected-Mode: shadow' \
  -H 'X-AccessGate-Expected-Tenant: local' \
  -H 'Content-Type: application/json' \
  --data-binary @examples/balance.json "$base/v1/events"
```

Use fresh session IDs for a new visit. Keep the same principal and session throughout a visit, increment `session.seq` and send events in order. Reuse a stable, opaque principal ID across visits. Assign a stable `resource` token to the same recipient or object. Keep monetary units consistent across events.

For [delegated work](examples/agent.json), set `principal.kind` to `agent` and identify the delegator with `on_behalf_of`. This example deliberately lacks proof. A verified integration needs a trusted issuer and evidence covering the delegated action. Signed delegation and approvals use a partner contract. [Contact fineSample](mailto:hello@finesample.com) to set one up.

## Read the response

HTTP 200 confirms that AccessGate processed the request. Read `decision` to see the recommendation. The walkthrough uses shadow mode.

| Recommendation | What it means for a production application |
|---|---|
| `allow` | Continue through normal permission checks. |
| `step_up` | Obtain stronger proof. Look at `step_up.human_proof` for suggested methods. |
| `hold` | Wait for an approval. |
| `block` | Withhold the action. |
| `unavailable` | Apply your explicit outage policy. |

Use `decision` for application flow. Keep your own permissions and approval requirements in force. A custom action name alone does not establish its sensitivity. Confirm coverage for each high-impact action before relying on a recommendation. Save `event_id` with your own transaction or job record. The `reason` helps your team choose the right follow-up.

| Example reason | Follow-up |
|---|---|
| `identity_uncertain` | Confirm that the customer is present and intends this action. |
| `agent_unverified` | Establish the agent’s identity and authority before proceeding. |
| `outside_delegation` | The requested action falls outside the authority granted. |
| `automation_indicated` | Verify who authorized the activity. Automation alone does not establish misuse. |
| `approval_required` | Wait for the appropriate person to approve the specific request. |

Clients should tolerate additional response fields. Pass only the necessary next step and any `next_nonce` to the correct client. Keep the rest on your backend.

## Review a decision

Set `event_id` to the ID returned for your example.

```sh
curl -fsS -H "Authorization: Bearer $admin" \
  -H 'X-AccessGate-Expected-Mode: shadow' "$base/v1/verdicts/$event_id"
```

The review record connects the event, recommendation and reported outcomes. Restrict it to authorized reviewers. Only attach an outcome when your application has confirmed it. For example, after a successful independent challenge on a test event, use

```sh
curl -fsS -H "Authorization: Bearer $AG_SCORE_KEY" \
  -H 'X-AccessGate-Expected-Mode: shadow' -H 'Content-Type: application/json' \
  --data "{\"event_id\":\"$event_id\",\"label\":\"step_up_passed\"}" "$base/v1/outcomes"
```

## Handle exceptions

Correct malformed requests (`400`), credentials (`401`), missing scopes (`403`), unknown resources (`404`), tenant or mode mismatches (`412`), oversized bodies (`413`) and invalid action or proof context (`422`) before retrying. Keep requests below 256 KiB. For timeouts or `503`, apply the outage policy for that operation and preserve any returned restriction. Reconcile an uncertain delivery before retrying. Preserve the original request ID for a retry. Your backend owns deduplication and execution of the business action.
