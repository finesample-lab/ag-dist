# Add interaction context with the AccessGate SDK

A backend can tell that a customer opened an invoice and requested payment. The SDK adds how the customer moved between those actions, so AccessGate has more than the request itself to go on. Your backend still supplies the authenticated identity and the requested action.

The SDK is optional. You can [run the HTTP examples](../INSTALL.md) without it.

[Request the SDK and integration guide](mailto:hello@finesample.com?subject=AccessGate%20SDK)

## What it collects

The browser SDK summarizes activity on the device. Swift and Android versions summarize touch activity in native applications.

| Category | What a privacy reviewer should know |
|---|---|
| Interaction summaries | Timing and movement statistics from typing, pointer, touch and scrolling activity. |
| Device class | Desktop, phone or tablet, with coarse screen and touch capabilities. Your backend can supply its own classification. |
| Journey | Fixed view names that you choose, with view counts and elapsed time. Keep account numbers and URLs out of these names. |
| Location and motion | Off by default. Each needs a separate integration choice and appropriate consent. Coordinates are rounded to two decimal places and remain sensitive. |

The browser SDK sends no typed text, raw pointer trails or URL history.

## Who controls what

**Your application** owns notice, consent, browser permissions and withdrawal. It decides when collection starts and stops. The SDK passes each summary to your application, which sends it to your own backend.

**Your backend** binds the authenticated person, session, action and resource, then calls the [events endpoint](../HTTP-GUIDE.md). Keep API credentials and decisions there. Return only the next step the client needs, plus any `next_nonce`.

When consent ends or the user signs out, stop collection and discard any pending data. The integration guide covers each step.

## When signals are missing

Some visits produce too little activity to compare. Assistive technology, a denied permission or a short interaction can all leave gaps. Send the action anyway and leave the missing measurements out. AccessGate can still check the request and any proof of authority.

Familiar behavior alone cannot establish identity. Keep an independent way to confirm high-impact actions.
