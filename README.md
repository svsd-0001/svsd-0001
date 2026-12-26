![SV#SD](https://github.com/svsd-0001/svsd-0001/raw/d48694fe5547e6a86479353ef40acf7dcb627d22/svsd.svg)

## OpenAI Agents SDK · MCP retries

**svsd-0001** [reported the early retry](https://github.com/openai/openai-agents-python/issues/6840), [checked four MCP versions](https://github.com/openai/openai-agents-python/issues/6840#issuecomment-7893642724) and [retested the patch](https://github.com/openai/openai-agents-python/pull/6842#issuecomment-7894726446). With 250 ms configured, the median gaps changed from **1.9 to 253.9 ms** and **2.3 to 255.4 ms**.

[markstuart-oai’s fix](https://github.com/openai/openai-agents-python/pull/6842) shipped in [0.29.0](https://github.com/openai/openai-agents-python/releases/tag/v0.29.0). [GitHub Actions reproduced the change](https://github.com/svsd-0001/onesend-retry-after/actions/runs/52017584637) across three releases.

[![Median gap in ms for errors -32000, -32001 and control -32603. On version 0.28.0 the gaps were 2.40, 1.74 and 251.55. All three exceeded 250 ms on 0.29.0 and 0.30.0.](https://github.com/svsd-0001/svsd-0001/raw/d48694fe5547e6a86479353ef40acf7dcb627d22/retry-gap.svg)](https://github.com/svsd-0001/onesend-retry-after)

[Maintainer response](https://github.com/openai/openai-agents-python/issues/6840#issuecomment-7899872880) · [45 release measurements](https://github.com/svsd-0001/onesend-retry-after/blob/a48ab063712c3b7db95e3d27ecd7e449e780641f/samples.txt) · [Reproduce](https://github.com/svsd-0001/onesend-retry-after#reproduce-the-comparison)

## [Request keys](https://github.com/svsd-0001/agent-eval-portfolio) · One file, no dependencies

Did two retries use different keys? Did two purchases share one? A local checker reports the first conflicting pair in each category.

[Node CLI](https://github.com/svsd-0001/agent-eval-portfolio/blob/main/trace-keys.cjs) · [Six attempts](https://github.com/svsd-0001/agent-eval-portfolio/blob/main/late-retry.json) · [44,168 checks against direct enumeration](https://github.com/svsd-0001/agent-eval-portfolio/blob/main/trace-keys.test.cjs) · [CI results](https://github.com/svsd-0001/agent-eval-portfolio/actions/runs/52017521446)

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
