## How soon is too soon to retry?

I reported a bug in the **OpenAI Agents SDK for Python**. With a 250 ms delay configured, my test server saw a median gap of just **1.9 ms** between tool requests. I compared four MCP versions, then tested the maintainers’ fix on MCP 2.4.0. The median rose to **253.9 ms**.

[![Median gap over five runs for MCP error -32000. Before the fix, 1.9 ms. After the fix, 253.9 ms. Configured delay, 250 ms.](retry-gap.svg)](https://github.com/openai/openai-agents-python/pull/6842#issuecomment-7894726446)

[My report](https://github.com/openai/openai-agents-python/issues/6840) · [Four versions](https://github.com/openai/openai-agents-python/issues/6840#issuecomment-7893642724) · [Merged fix](https://github.com/openai/openai-agents-python/pull/6842) · [Five-run medians and regression test](https://github.com/openai/openai-agents-python/pull/6842#issuecomment-7894726446)

## OneSend

**An agent calls checkout once. The store says to wait 10 seconds. How many requests reach the store before the app’s error handler runs?**

<details>
<summary>See what the store recorded</summary>

**One by default. Two with one SDK retry enabled.** Both requests carried the same idempotency key. The second arrived early for both the 3 s and 10 s hints.

I used OpenAI Agents Python 0.28.0, MCP 2.4.0 and an in-memory store. Both attempts returned errors. No payments were made.

[Inspect the test](https://github.com/rikkoradcliff/onesend-retry-after/blob/main/test_sdk_retry.py) · [Why timing and permission to retry are separate questions](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/pull/345#issuecomment-7891800758)

</details>

[Run four offline tests](https://github.com/rikkoradcliff/onesend-retry-after#run-locally) · [Checkout discussion](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/issues/344#issuecomment-7891762574) · [Lost-reply demo](https://github.com/openai/openai-agents-python/issues/6735#issuecomment-7872433715)

---

**Got a retry you can’t explain?** I can turn a failure into a regression test and a timeline of what reached the server. [Share a synthetic example](https://github.com/rikkoradcliff/rikkoradcliff/issues/new?title=Retry%20case&body=Please%20use%20made-up%20data%20only.%20This%20issue%20is%20public.%0A%0AExpected%20behavior%0A%0AObserved%20behavior%0A%0ASDK%20and%20version%0A%0ASteps%20to%20reproduce%0A) or [see more work](https://github.com/rikkoradcliff/agent-eval-portfolio).
