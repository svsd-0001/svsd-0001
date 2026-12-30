![SV#SD](https://github.com/svsd-0001/svsd-0001/raw/d724c92f16b30d9c153b974ffa3e53293cc50b25/svsd.svg)

**SDK reliability · Python & TypeScript**  
[**Selected work**](https://svsd-0001.github.io/agent-eval-portfolio/work.html) · [Reproductions](https://github.com/svsd-0001/agent-eval-portfolio/tree/main/cases) · [Русский](https://svsd-0001.github.io/agent-eval-portfolio/work.html?lang=ru)

## OpenAI Agents SDK

**Six turns. Twelve messages. The session saved 42.**

I moved `role` to the front of each copy. Same values. Turn three sent the first exchange twice. I retested the fix. Back to 12.

[Replay turn three](https://svsd-0001.github.io/agent-eval-portfolio/work.html?turn=3&once=1&metric=input) · [Before / after](https://github.com/svsd-0001/agent-eval-portfolio/blob/main/cases/README.md#retest-the-fix) · [Report #3212](https://github.com/openai/openai-agents-js/issues/3212) · [Fix #3216](https://github.com/openai/openai-agents-js/pull/3216)

**250 ms configured. 1.74 ms measured.**

Median gap between MCP requests for `-32001` on 0.28.0. I retested the [upstream fix](https://github.com/openai/openai-agents-python/pull/6842) and measured three releases.

[![Median gap in ms for errors -32000, -32001 and control -32603. On version 0.28.0 the gaps were 2.40, 1.74 and 251.55. All three exceeded 250 ms on 0.29.0 and 0.30.0.](https://github.com/svsd-0001/svsd-0001/raw/d724c92f16b30d9c153b974ffa3e53293cc50b25/retry-gap.svg)](https://github.com/svsd-0001/mcp-retry-timing)

[Report #6840](https://github.com/openai/openai-agents-python/issues/6840) · [Retest](https://github.com/openai/openai-agents-python/pull/6842#issuecomment-7894726446) · [0.29.0](https://github.com/openai/openai-agents-python/releases/tag/v0.29.0) · [45 measurements](https://github.com/svsd-0001/mcp-retry-timing/blob/main/samples.txt)

**Install succeeds. Import fails.** Omit optional packages and `MemorySession` fails to load. [Report #3204](https://github.com/openai/openai-agents-js/issues/3204) · [Fix #3208](https://github.com/openai/openai-agents-js/pull/3208)

## [Review Budget](https://svsd-0001.github.io/agent-eval-portfolio/review.html)

**A fixed one more error. B left six fewer.** 100 reviews. 1,000 synthetic tickets. Red marks new errors.

[![Errors left after 100 reviews. A fixed 16 errors and added 8, leaving 92. B fixed 15 and added 1, leaving 86.](https://github.com/svsd-0001/agent-eval-portfolio/raw/1022f1483c51437a1ec79d88c7f1ff2bf1db64ad/cases/review.svg)](https://svsd-0001.github.io/agent-eval-portfolio/review.html)

[Change the budget](https://svsd-0001.github.io/agent-eval-portfolio/review.html?n=200) · [Python](https://github.com/svsd-0001/agent-eval-portfolio/blob/main/cases/review.py) · [Cookbook discussion](https://github.com/openai/openai-cookbook/issues/3954#issuecomment-8219417439)

## Tools and demos

[**OneSend Check**](https://github.com/svsd-0001/onesend-check) · Two orders. Two labels. Both for the same order. [Test a handler](https://github.com/svsd-0001/onesend-check#test-your-handler)

[**Trace Keys**](https://svsd-0001.github.io/agent-eval-portfolio/#ARDABA-latest-6) · Two policies agree for five requests. The sixth breaks the tie. [CLI](https://github.com/svsd-0001/agent-eval-portfolio#check-a-trace-without-installing-packages)

[**Race Lab**](https://svsd-0001.github.io/agent-eval-portfolio/race.html#ABBAAB-local-dedupe-4) · One SQLite row. Two labels in 12 of 20 schedules. [Use the stored key](https://svsd-0001.github.io/agent-eval-portfolio/race.html#ABBAAB-stored-dedupe-6)

[**Checkout replay**](https://github.com/svsd-0001/checkout-replay) · Two $12 charges. One approval or two? [SQLite demo](https://github.com/svsd-0001/checkout-replay/blob/main/demo.py)

## Test notes

- [OpenAI Python](https://github.com/openai/openai-python/issues/4585#issuecomment-8202746077) · Both fields arrived. The parser silently dropped one. [Independent retest](https://github.com/openai/openai-python/issues/4585#issuecomment-8215323995)
- [Upload validation](https://github.com/openai/openai-python/issues/4575#issuecomment-8219412824) · A null byte count is valid. The key is required. [108 calls](https://github.com/svsd-0001/agent-eval-portfolio/blob/main/cases/upload-results.json)
- [Agentic Commerce Protocol](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/pull/349) · 13 references. I reverted each one. The check caught all 13. [Independent retest](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/pull/349#issuecomment-8202193886)
- [Vercel AI SDK](https://github.com/vercel/ai/pull/26829) · Two writes before the first stop check. [Test](https://github.com/svsd-0001/agent-eval-portfolio/blob/main/step-boundary.test.mjs)
- [Stripe](https://github.com/stripe/ai/issues/612#issuecomment-8104155651) · Store only the latest key. A late retry gets a third key. [Test](https://github.com/svsd-0001/agent-eval-portfolio/blob/main/request-identity.test.cjs)

[**Request a review**](https://github.com/svsd-0001/agent-eval-portfolio/issues/new?title=Review%20request&body=Public%20issue.%20Synthetic%20data%20only.%20No%20credentials%2C%20customer%20data%20or%20production%20logs.%0A%0ASDK%20and%20version%0A%0AExpected%20result%0A%0AObserved%20result%0A%0AMinimal%20example%0A) · Public issue. Synthetic examples only.
