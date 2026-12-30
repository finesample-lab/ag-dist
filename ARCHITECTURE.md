# AccessGate 2 architecture

A customer signs in, reads a balance and requests an $800 payment to a new recipient. The application knows which account signed in. **What evidence does it have about who is acting now, and whether that actor can make this payment?**

AccessGate checks the action while the application can still pause it. It considers the session so far, what it has learned about the person or agent, and any proof of delegated authority. The application receives a recommendation and an event ID. It keeps control of the funds, the confirmation experience and the decision to proceed.

Consider a logistics assistant that normally reads shipment updates. A request to reroute a delivery may fit the usual session pattern and still fall outside the assistant’s permissions. AccessGate lets the application check both questions before the warehouse acts.

[Trace a payment](#one-payment-two-actors) · [Understand the first request](#what-works-on-the-first-request) · [Plan a rollout](#from-shadow-to-live)

```mermaid
flowchart TB
    person["Person on web or mobile"] --> app["Application backend"]
    agent["AI agent or service"] --> app
    idp["Identity provider"] -->|Sign-in and permissions| app
    subgraph ag["AccessGate"]
        check["Check the requested action"]
        history[("Decisions and history")]
        check <--> history
    end
    app -->|Action and context| check
    check -->|Recommendation and event ID| app
    app -->|After authorization and any confirmation| business["Protected operation"]
    app -.->|Confirmed outcome| check
```

## What runs where

| Component | Responsibility |
|---|---|
| Application backend | Identifies the signed-in account, binds the requested action to the exact resource, calls AccessGate and enforces the result alongside its own permissions. |
| Optional browser or mobile SDK | Summarizes interactions on the device. The application controls consent, collection and delivery. A backend can start with events it already has. |
| AccessGate service | Receives events over HTTP, checks the actor and action against available history and records the recommendation. |
| PostgreSQL | Holds AccessGate's data inside your environment, including decisions, history and reported outcomes. |
| Identity and approval systems | Authenticate the user, establish authority and carry out any additional verification. The protected operation stays in the application. |

The [included configuration](compose.yaml) runs AccessGate in one container alongside PostgreSQL. Ask [fineSample](mailto:hello@finesample.com) about larger deployments.

## Who is acting?

Three identities can appear in one request. The **calling application** is the backend presenting its AccessGate credential. The **principal** is the person, agent or service taking the action. A **delegator** is the person or organization on whose behalf an agent acts.

The credential selects the tenant. Your backend supplies a stable, opaque principal ID from its authenticated context. Give an agent its own ID and identify the customer it represents separately. If every request from an assistant appears under the customer's identity, an investigator loses the distinction between what the customer did and what the assistant did for them.

| Question | Evidence to use | What remains uncertain |
|---|---|---|
| Is this still the person who signed in? | Ordered session activity, device context and comparisons with prior visits | Familiar behavior alone cannot establish identity. |
| Which agent submitted the request? | Verifiable evidence of agent identity | A name supplied in a request is a claim. |
| May that agent perform this action? | Verified delegation, its scope and the application's own permissions | Permission to read invoices says nothing about permission to pay one. |

For an agent, agree on the identity issuer and the scope of delegation before accepting signed requests. Your backend should obtain the acting identity from the authenticated integration and supply the details of the operation that will actually run. A customer name in a payload cannot establish delegation.

## How AccessGate compares behavior

Consider a customer who uses a laptop at work and a phone on the train. A hurried tap on a small screen offers a different kind of evidence from a sequence of mouse movements. The [SDK](sdk/README.md) can infer the device class. When the backend has better information, it can supply that class instead.

AccessGate considers the current visit alongside what it knows about the person and the organization.

A familiar gesture does not prove a customer is present. In a [paired browser study](BENCHMARKS.md#people-and-ai-agents), detection dropped sharply when human interaction summaries were substituted into automated sessions. For high-impact requests, keep an independent way to verify authority over the exact action.

## What works on the first request

AccessGate can check the action and available proof immediately. It can recommend confirmation for a sensitive request even when it has never seen that customer. A successful balance inquiry, by itself, offers little evidence about a later payment.

The same action can call for different checks over time.

| Context | Available | Example |
|---|---|---|
| Current request | Immediately | A payment targets a new recipient. The caller names an assistant and supplies no verifiable delegation. |
| Browser behavior | From the first visit, when the SDK supplies enough activity | The visit looks automated before this customer has any history. |
| Personal history | After repeat visits | An interaction fits the customer's usual mobile visits even though it differs from their desktop activity. |

**What ships with the image.** AccessGate includes a starting model for browser behavior that runs locally in shadow and live mode. The model carries no recorded visits, customer identities or typing samples. Comparisons with an individual's own habits develop from your traffic.

Missing interactions remain unknown. Your backend can still send the action and session context when the customer uses assistive technology, the application has no SDK or the device supplies too few measurements.

For example, an application can require approval for a large transfer from day one. Learning whether the amount is unusual for this customer takes comparable payment history. Keep the application’s transfer limits in force throughout.

## What happens when an action arrives

```mermaid
sequenceDiagram
    participant U as Customer
    participant B as Application
    participant G as AccessGate
    participant P as Payment service
    U->>B: Confirm recipient and amount
    B->>B: Check account permissions
    B->>G: Submit payment context before execution
    G-->>B: Recommendation and event ID
    alt Allow and application checks pass
        B->>P: Submit payment once
    else Additional verification required
        B->>U: Confirm this recipient and amount
        U-->>B: Verification result
        B->>G: Record verified outcome for the event
        B->>B: Recheck authority and payment details
        opt Confirmation and all checks pass
            B->>P: Submit payment once
        end
    else Hold or block
        B->>B: Keep payment pending or refuse it
    else Check unavailable
        B->>B: Apply payment outage procedure
    end
```

1. **Bind the request.** The backend reads the authenticated identity and the final action details. It assigns a session ID and an increasing sequence number. A device hint from the browser remains a hint.
2. **Compare the evidence.** AccessGate considers what the actor is asking to do, the authority presented and the available history.
3. **Return a recommendation.** The backend reads `decision` and retains `event_id`. The reason distinguishes a request for additional identity evidence from a request to verify an agent.
4. **Act on the result.** The application owns execution. If the recipient, amount or other material details change after confirmation, submit the changed request for a new check. Record the outcome against the event that actually received confirmation.

The diagram shows a live integration. In shadow mode the application records the recommendation alongside its existing decision and leaves the customer journey unchanged.

## One payment, two actors

Run the [three HTTP examples](INSTALL.md#3-compare-the-three-decisions) in order. The first event establishes a visit. The next two requests concern the same amount, currency and payee.

```json
{
  "principal": {"kind": "human", "id": "demo-customer"},
  "session": {"id": "demo-visit", "seq": 1},
  "action": "payment",
  "resource": "demo-payee",
  "attributes": {
    "authenticated": true,
    "amount": 800,
    "currency": "USD",
    "payee_new": true
  },
  "context": {"device": {"class": "mobile", "id": "demo-phone"}}
}
```

| Request | Example recommendation | What the application can do |
|---|---|---|
| [Customer reads a balance](examples/balance.json) | `allow` | Display the balance if the customer has access. |
| [Customer requests the payment](examples/payment.json) | `step_up` | Ask the customer to confirm the $800 payment to this recipient through a trusted channel. |
| [Assistant requests the payment](examples/agent.json) | `step_up` | Pause the job. Establish who authorized this assistant and whether the authority covers payment. |

**The same recommendation can answer two different questions.** In the customer case the bank needs more confidence in the person making the request. In the assistant case the bank also needs evidence of agency. These examples illustrate the integration on a new database. They do not establish that either request was fraudulent.

## What an approval covers

Suppose the bank has verified the assistant and its authority to initiate payments. It still requires customer approval for this transfer. The customer sees the proposed $800 payment and its recipient through the bank’s own channel.

| What happens next | What the original approval permits |
|---|---|
| The same assistant submits the unchanged payment while the approval is valid | AccessGate can accept the approval once, subject to the remaining checks. |
| The amount becomes $8,000 or the recipient changes | The earlier approval cannot authorize the revised payment. |
| The job resumes a second time after the approval was used | The approval is spent. The bank also checks its own payment record to prevent a duplicate transfer. |
| The bank receives a block decision | Approval cannot override the block. |

This flow requires a configured approval integration. The [three sample requests](INSTALL.md) stop at the initial recommendation. The bank retains its own payment execution record so an investigator can connect the request, the customer’s answer and the transfer that actually settled.

## When a finding arrives later

A customer can dispute a payment days after it settled. Report the confirmed outcome against the original event ID, and AccessGate can correct what it learned about that person. Your team decides which actions are ready for intervention after comparing recommendations with confirmed outcomes.

## Evidence and data boundaries

A reviewer can use the event ID to connect what AccessGate received, what it recommended and what the application later confirmed. Keep the application's own execution reference alongside it. A recommendation to pause, a successful identity check and a completed payment are three distinct facts.

The backend holds service credentials. It receives a decision, a reason and a reference for review. The review record identifies the actor, action, resource, time and confirmed outcomes. Your application keeps the transaction details, including amount and recipient, with its execution record. Return only the next step the client needs. Send opaque identifiers and fixed action names. The [SDK](sdk/README.md) provides summaries without typed text or raw pointer trails. Optional location and motion measurements require an explicit integration choice and appropriate consent. Restrict access to event records, backups and diagnostic data, and set retention periods before connecting real traffic.

## Latency, concurrency and failure

Place the check immediately before committing a consequential action. Budget for the full round trip, including your application's work, network time and database access. In one local load test, 95% of requests completed within **39.5 ms at 802 requests per second**. The [benchmark conditions](BENCHMARKS.md#how-long-does-a-check-take) matter when sizing a deployment.

| Situation | Application response |
|---|---|
| Two actions arrive for one session | Order the checkpoints at the backend. Preserve the business identifier of each distinct operation. |
| A response times out | Reconcile delivery before retrying. Keep payment execution idempotent independently of the AccessGate request. |
| The service cannot complete a check | Apply the outage behavior chosen for that action. Preserve a returned restriction. A high-impact operation can wait for independent review. |
| A device measurement is missing | Continue with the evidence available. Avoid turning an absent measurement into a zero or treating it as proof of safety. |

## From shadow to live

Start with one decision, such as paying a new recipient or granting a privileged role. Log the recommendation beside the application’s existing response. Check how many confirmed incidents would have been identified **before completion**, how many genuine users would have faced another check and how often there was too little evidence. Break the results down by device, actor and action.

Use the same container image for live operation under a production agreement. Confirm the tenant and operating mode from the backend before enabling enforcement. Keep an explicit path back to observation if customer friction or unavailable checks exceed your operating targets.

[Installation](INSTALL.md) · [HTTP integration](HTTP-GUIDE.md) · [API contract](openapi.json) · [Data handling](SECURITY.md) · [Measure performance](BENCHMARKS.md)
