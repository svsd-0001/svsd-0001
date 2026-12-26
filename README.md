## OpenAI Agents SDK · MCP

Two MCP errors triggered early retries. With **250 ms** configured, the median gaps were **1.9 ms** and **2.3 ms** on the stock client.

[![Median gap between tool requests over five runs on MCP 2.4.0. For error -32000 the gap changed from 1.9 to 253.9 ms. For -32001 it changed from 2.3 to 255.4 ms.](retry-gap.svg)](https://github.com/openai/openai-agents-python/pull/6842#issuecomment-7894726446)

[Report](https://github.com/openai/openai-agents-python/issues/6840) · [Versions](https://github.com/openai/openai-agents-python/issues/6840#issuecomment-7893642724) · [Maintainer’s fix](https://github.com/openai/openai-agents-python/pull/6842) · [Retest](https://github.com/openai/openai-agents-python/pull/6842#issuecomment-7894726446)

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

- [Stripe](https://github.com/stripe/ai/issues/612#issuecomment-8095082238) · Which retries reuse the original request key?
- [Vercel AI SDK](https://github.com/vercel/ai/issues/26220#issuecomment-8095035123) · Two tool calls in a single step, with one approval or two.
- [Agentic Commerce Protocol](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/issues/344#issuecomment-8095074016) · When to check a session after a checkout error.
- [OpenAI Cookbook](https://github.com/openai/openai-cookbook/issues/3332#issuecomment-7874517085) · Ten offline tests on a local patch for keyword extraction and trace timestamps.

[Checkout fixture](https://github.com/svsd-0001/onesend-retry-after) · [Experiment log](https://github.com/svsd-0001/agent-eval-portfolio)
