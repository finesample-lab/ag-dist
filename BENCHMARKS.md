# What could AccessGate catch in your workflow?

Start with two questions. How often would a check catch a risk your application misses today? How many genuine users would face an additional challenge?

## People and AI agents

| Benchmark | Result | What it tells you |
|---|---|---|
| Public Risk-Based Authentication sign-in replay | **57 of 86** recorded takeovers flagged at a 1% false-positive operating point across 875,132 legitimate sign-ins | Sign-in context can surface suspicious access. This test ends at login. |
| FP-Agent browser sessions | **98.6% of 7,182** automation sessions flagged. **5 of 546** human sessions flagged | Interaction patterns can distinguish many browsing agents from people. |
| FP-Agent paired comparison | **1,425 of 1,440** original sessions flagged. **173 of the same 1,440** flagged after human input substitution | Behavior alone is a poor guarantee of agency. Require verifiable delegation and confirm consequential actions. |

The browser comparison held out human participants across five folds. The 1% operating point was selected from pooled human scores. It describes offline ranking and does not guarantee a 1% interruption rate on new traffic. The paired test substituted human typing and pointer summaries while retaining the original session’s other signals. It reused human examples. Results describe a controlled comparison. They do not measure detection of a person taking over another person’s live session.

### How much can the first visit tell us?

We trained seven versions of the starting model, each time leaving out one browser agent type and a group of people. We then ran the service with no customer history and its default classification settings. It classified **2,392 of 2,394** held-out agent observations and **9 of 786** human observations as automation. Some human sessions appeared in more than one test.

The human classification rate of **1.15%** exceeds a 1% target. This is a different test from the offline comparison above, which chooses a cutoff after seeing the scores. Neither classification tells you how many customers will face a challenge. That depends on the action, available proof and your application’s response. Start in shadow and measure the result on your traffic.

[Download the selected aggregate results](benchmarks.csv)

## How long does a check take?

| Concurrent requests | Requests per second | Median | 95th percentile |
|---:|---:|---:|---:|
| 1 | 117 | 6.7 ms | 14.2 ms |
| 4 | 260 | 10.4 ms | 32.4 ms |
| 8 | 652 | 9.3 ms | 26.3 ms |
| 16 | 802 | 16.4 ms | 39.5 ms |

One local load test used 1,000 accounts, four events per session, two CPUs for the service and PostgreSQL 16 on the same machine with durable commits. Your network, traffic mix and history size affect latency.

The load test measures request handling. The detection tests use historical reference data. The [first-visit walkthrough](ARCHITECTURE.md#what-works-on-the-first-request) shows how AccessGate handles a new account before it has learned your traffic. Measure both detection and latency on your own workload.

## Measure the value in your workflow

Agree on a comparison before the pilot. For example, if the current system prompts 100 of every 10,000 genuine actions, compare both approaches at that same limit. Set thresholds on earlier traffic and freeze them. If either approach exceeds the limit on later traffic, report that result alongside detections.

Pick one protected action. Record AccessGate’s recommendation in shadow alongside your existing decision. Use independently checked outcomes, include routine sessions and reserve a later period for independent testing.

- Count additional confirmed incidents identified before the action completed.
- Count extra checks per 10,000 genuine actions and repeat interruptions per person.
- Report desktop, mobile and agent traffic separately, including the share of requests with insufficient observations.
- Measure end-to-end latency and availability during your busiest interval.

[Plan a pilot with fineSample](mailto:hello@finesample.com?subject=AccessGate%20pilot)
