### OpenAI Agents SDK · MCP

[Retry backoff report](https://github.com/openai/openai-agents-python/issues/6840) · [Four MCP versions](https://github.com/openai/openai-agents-python/issues/6840#issuecomment-7893642724) · [Merged fix](https://github.com/openai/openai-agents-python/pull/6842) · [Verification](https://github.com/openai/openai-agents-python/pull/6842#issuecomment-7894726446)

[![Median gap between tool requests over five runs on MCP 2.4.0 for error -32000. With 250 ms configured, the gap changed from 1.9 ms to 253.9 ms.](retry-gap.svg)](https://github.com/openai/openai-agents-python/pull/6842#issuecomment-7894726446)

### OneSend

For one checkout call, the mock store received one request by default and two with one SDK retry enabled.

[Checkout test](https://github.com/rikkoradcliff/onesend-retry-after) · [Lost reply](https://github.com/openai/openai-agents-python/issues/6735#issuecomment-7872433715) · [ACP #344](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/issues/344#issuecomment-7891762574) · [ACP #345](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/pull/345#issuecomment-7891800758)

### OpenAI Cookbook

[Ten regression tests](https://github.com/openai/openai-cookbook/issues/3332#issuecomment-7874517085) passed on a local patch for keyword extraction and trace timestamps.

[Test notes](https://github.com/rikkoradcliff/agent-eval-portfolio)
