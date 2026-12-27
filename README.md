![SV#SD](https://github.com/svsd-0001/svsd-0001/raw/d724c92f16b30d9c153b974ffa3e53293cc50b25/svsd.svg)

## [OneSend Check](https://github.com/svsd-0001/onesend-check) · Retry testing for Python and TypeScript

Two orders, two labels, both for the same order. A total of two looks correct. OneSend Check shows **A = 2, B = 0** and gives you a replay command.

[Run it locally](https://github.com/svsd-0001/onesend-check#quick-start) · [Test your handler](https://github.com/svsd-0001/onesend-check#test-your-handler) · [Python and Node checks](https://github.com/svsd-0001/onesend-check/actions/workflows/check.yml)

## [Trace Keys](https://svsd-0001.github.io/agent-eval-portfolio/) · Interactive retry demo

Two ways to store idempotency keys agree for five requests. The sixth changes the answer. [Replay the last step](https://svsd-0001.github.io/agent-eval-portfolio/#ARDABA-latest-5), then [switch to a key per approval](https://svsd-0001.github.io/agent-eval-portfolio/#ARDABA-stored-6) to see four conflicts disappear.

[**Launch demo**](https://svsd-0001.github.io/agent-eval-portfolio/) · [Offline kit](https://github.com/svsd-0001/agent-eval-portfolio/releases/download/trace-keys-v0.1.0/trace-keys-0.1.0.zip) · [Source and tests](https://github.com/svsd-0001/agent-eval-portfolio) · [CLI](https://github.com/svsd-0001/agent-eval-portfolio#check-a-trace-without-installing-packages) · [Русский](https://github.com/svsd-0001/agent-eval-portfolio/blob/main/TRACE-RU.md)

## [Race Lab](https://svsd-0001.github.io/agent-eval-portfolio/race.html) · One order, two labels?

Two workers leave one row in SQLite and send two requests. With a printer that remembers keys, sending local keys prints twice in **12 of 20** schedules. Reading the stored key brings that to **0 of 20**. Make the printer ignore keys and [all 20 print twice](https://svsd-0001.github.io/agent-eval-portfolio/race.html#ABBAAB-stored-all-6).

[**Watch the losing worker send first**](https://svsd-0001.github.io/agent-eval-portfolio/race.html#ABBAAB-local-dedupe-4) · [Reproduce with Node 24](https://github.com/svsd-0001/agent-eval-portfolio#two-workers-one-order) · [480 steps checked](https://github.com/svsd-0001/agent-eval-portfolio/blob/main/race.test.cjs)

## OpenAI Agents SDK · MCP retries

**svsd-0001** [reported the early retry](https://github.com/openai/openai-agents-python/issues/6840), [checked four MCP versions](https://github.com/openai/openai-agents-python/issues/6840#issuecomment-7893642724) and [retested the patch](https://github.com/openai/openai-agents-python/pull/6842#issuecomment-7894726446). With 250 ms configured, the median gaps changed from **1.9 to 253.9 ms** and **2.3 to 255.4 ms**.

[markstuart-oai’s fix](https://github.com/openai/openai-agents-python/pull/6842) shipped in [0.29.0](https://github.com/openai/openai-agents-python/releases/tag/v0.29.0). [GitHub Actions reproduced the change](https://github.com/svsd-0001/onesend-retry-after/actions/runs/52017584637) across three releases.

[![Median gap in ms for errors -32000, -32001 and control -32603. On version 0.28.0 the gaps were 2.40, 1.74 and 251.55. All three exceeded 250 ms on 0.29.0 and 0.30.0.](https://github.com/svsd-0001/svsd-0001/raw/d724c92f16b30d9c153b974ffa3e53293cc50b25/retry-gap.svg)](https://github.com/svsd-0001/onesend-retry-after)

[Maintainer response](https://github.com/openai/openai-agents-python/issues/6840#issuecomment-7899872880) · [45 release measurements](https://github.com/svsd-0001/onesend-retry-after/blob/a48ab063712c3b7db95e3d27ecd7e449e780641f/samples.txt) · [Reproduce](https://github.com/svsd-0001/onesend-retry-after#reproduce-the-comparison)

## [OneSend](https://github.com/svsd-0001/OneSend) · Lost replies

The mock store records a $12 purchase. The worker exits before the reply. Is the next request a retry or a new purchase?

Each call carries the same amount. Each letter identifies an approved purchase.

| Calls | Blind retry | OneSend |
| :--- | ---: | ---: |
| `AA` · retry | $24 | **$12** |
| `AB` · new sale | $24 | **$24** |
| `ABA` · late retry | $36 | **$24** |

[30 s replay](https://github.com/svsd-0001/OneSend/blob/main/assets/OneSend-Restart.mp4) · [4,140 patterns, one crash schedule](https://github.com/svsd-0001/OneSend/blob/main/evidence/README.md#scope-of-the-counts) · [Check the export](https://github.com/svsd-0001/OneSend/blob/main/check.py)

## Test notes

- [Stripe](https://github.com/stripe/ai/issues/612#issuecomment-8104155651) · Which retries reuse the original request key?
- [Vercel AI SDK](https://github.com/vercel/ai/issues/26220#issuecomment-8095035123) · Two writes before the first stop check. [Documentation PR](https://github.com/vercel/ai/pull/26829) · [Test](https://github.com/svsd-0001/agent-eval-portfolio/blob/main/step-boundary.test.mjs)
- [Agentic Commerce Protocol](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/issues/344#issuecomment-8095074016) · When to check a session after a checkout error.
- [OpenAI Cookbook](https://github.com/openai/openai-cookbook/issues/3332#issuecomment-7874517085) · Ten offline tests on a local patch for keyword extraction and trace timestamps.

[Checkout fixture](https://github.com/svsd-0001/onesend-retry-after) · [Experiment log](https://github.com/svsd-0001/agent-eval-portfolio)
