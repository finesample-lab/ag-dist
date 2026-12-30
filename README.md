# AccessGate 2

**Continuous authentication and identity threat detection for people and AI agents.**

**The sign-in was genuine. Who is about to move the money, grant access or redirect the shipment?**

AccessGate checks whether the person who signed in still appears to be in control. When an AI agent acts for someone, it can verify the agent’s identity and the authority that person granted. Your application gets a recommendation while it can still pause the action.

A bank requires approval for an assistant’s payment. The customer confirms $800. The amount changes to $8,000. The assistant still has a valid session and permission to initiate payments. **The original approval applies once, to the $800 request.** With approval checks configured, the bank can pause the revised request before any money moves.

[How AccessGate works](ARCHITECTURE.md) · [Get started](INSTALL.md) · [Download AccessGate](https://github.com/finesample-lab/ag-dist/releases/tag/v2.0.0-rc.1) · [Talk to fineSample](mailto:hello@finesample.com)

## Where it helps

| Moment | What your application can check |
|---|---|
| A customer makes a first transfer to a new payee | Has the session changed enough to warrant confirmation on a trusted device? |
| An administrator requests permanent access | Before applying your approval policy, does the activity still fit the person who signed in? |
| A logistics assistant changes a delivery destination | Can the agent prove who delegated the work and that rerouting is permitted? |
| A service starts accessing unfamiliar resources | Is this consistent with its usual workload? |

## What you gain between sign-in and action

**A starting point for the first visit.** With compatible browser signals, AccessGate can compare a new session with learned patterns of human and automated activity. You can start with backend events alone for action and authority checks. No customer profiles are required at installation.

**A personal baseline that changes with the customer.** A fast series of actions may be routine for one customer and unusual for another. AccessGate learns from eligible visits, considers changes within the current session and can correct personal history when a later investigation confirms misuse.

**Accountability for delegated work.** Keep the agent, the person it represents and the action they approved distinct. A reviewer can connect a payment request with the additional check it prompted, the customer’s answer and your application’s execution record.

**A measurable case for intervention.** Compare AccessGate with your current controls in shadow mode. At the same rate of extra checks for genuine customers, how many additional confirmed incidents would your team have seen before completion? [Plan a comparison](BENCHMARKS.md#measure-the-value-in-your-workflow).

## See it work

AccessGate runs on Linux AMD64 or ARM64 with Docker Compose and PostgreSQL. Try three fictional events on a fresh installation.

| Action | Recommendation | Why |
|---|---|---|
| Read a balance | `allow` | The ordinary inquiry can continue. |
| Pay a new recipient | `step_up` | There is too little evidence yet to establish who is making a sensitive request. |
| Submit a payment through an unverified agent | `step_up` | The assistant names a customer but provides no proof of authority to pay. |

These examples show the initial recommendation. Your application still checks permissions and transaction limits. The [approval walkthrough](ARCHITECTURE.md#what-an-approval-covers) explains how a verified assistant can resume work. The example configuration starts in shadow mode. The same image supports live deployments under a production agreement. Your application stays in control. The examples move no money and send no challenges.

## Measured performance

At a cutoff chosen offline on FP-Agent, the automation score flagged **98.6% of 7,182 agent sessions** and **5 of 546 human sessions**. In a paired test, substituting human typing and pointer summaries reduced detection from **99.0% to 12.0%** across the same 1,440 sessions. That gap is why agent identity, permissions and the action itself matter.

A [separate first-visit test](BENCHMARKS.md#how-much-can-the-first-visit-tell-us) held out each agent type in turn. With the default classifier, 9 of 786 human observations were classified as automation (1.15%). Measure the effect on genuine users before enabling intervention.

In a separate local service test at **802 requests per second**, 95% of requests finished within **39.5 ms**. [See the test conditions, sign-in results and data](BENCHMARKS.md).

## Plan your integration

- [Architecture](ARCHITECTURE.md#one-payment-two-actors) follows the same payment through a customer session and an assistant’s job, from the first check to the recorded outcome.
- [HTTP guide](HTTP-GUIDE.md) and [OpenAPI specification](openapi.json) show how to integrate checks and record outcomes.
- [SDK guide](sdk/README.md) covers browser and mobile interaction summaries. Request the SDK privately from [fineSample](mailto:hello@finesample.com).
- [Security guide](SECURITY.md) covers data handling and private reporting.

## License

AccessGate is proprietary. This distribution contains Linux container images, documentation and examples. The service source and SDK bundle remain private.

The free trial covers up to **31 consecutive calendar days** under the [PolyForm Free Trial License 1.0.0](LICENSE.md). Redistribution is prohibited. [Third-party components](THIRD_PARTY_NOTICES) retain their own licenses.

**After the trial**, fineSample offers organizations with annual revenue of **US$2 million or less** a free extension for evaluation only. Contact [hello@finesample.com](mailto:hello@finesample.com) to obtain the separate extension before continuing. Organizations above US$2 million need a commercial license to continue. **Production use at any revenue level requires a separate agreement** with fineSample.
