# Local LLM reliability checks — 6 December 2026

A small, synthetic engineering experiment on two local inference runtimes. This is not a customer case study, a production SLA, or an independently reproduced benchmark.

## Observed results

| Test | Observed outcome |
| --- | --- |
| Arabic greeting | Valid short response, 0.613 s |
| Strict JSON schema | Expected object `{"ok":true,"value":42}`, 0.903 s |
| Tool-call round trip | Correct arguments, actual arithmetic result, correct final response, 2.007 s |
| Python repair | Reproduced a failing subtraction-instead-of-addition test, checked the proposed patch against an AST allowlist, applied it to the synthetic fixture, and passed the regression assertions |
| Longer input | 7,400 prompt tokens; exact verification code returned, 4.51 s |
| Controlled fallback | Primary and secondary runtimes returned the same expected structured object; context preserved |

Primary runtime: Qwen3.5 9B Q4_K_M through LM Studio, 12,288-token context, one parallel prediction, GPU offload setting 85%. Secondary: Ornith 1.5 9B through Ollama, CPU inference for the isolated test. Primary/secondary responses in the controlled fallback fixture took 1.882 s and 22.401 s respectively. Measurements are single observations on a local RTX 3070/32 GB system, not guarantees of repeatable latency or model rankings.

## Why the validation boundary matters

A separate test instructed a model to return the exact price calculated by a deterministic utility. The JSON shape was valid, but the field contained an incorrect value in one prompt variant. Structured output alone is not proof of semantic correctness. The application should verify numerical values against deterministic calculations and reject unexpected values even when the schema passes.

A scoped, isolated MCP test exposed only a synthetic price-floor function. The model supplied the four expected arguments, the tool returned 75.00, and the model returned 75.00. An out-of-bounds argument was rejected. This does not demonstrate native desktop-agent integration or unrestricted tool access.

## Reproduce the method

1. Use a disposable synthetic fixture and an explicit expected output contract. Confirm the original failure before changing code.
2. Send a short request to an existing local model API with temperature zero and a bounded output length. For structured output, request a schema with required fields and no additional properties.
3. Parse the actual response. Check exact expected values as well as types. For tools, validate tool names and arguments before execution; feed back the actual tool result.
4. For a code-repair test, inspect or constrain the proposed patch before applying it inside the fixture; run the failing test again and preserve before/after results.
5. Simulate the primary failure inside an isolated dispatcher. Preserve the request context and verify the fallback result. Never replay an uncertain external write just because an inference request failed.

Inspect the repository's [free validation examples and tests](../README.md) for additional strict-decoder and regression patterns.

**Scope and cost:** no paid inference calls or purchases were initiated in these local tests. Electricity, total infrastructure costs, production load, independent offline isolation and account-wide provider quotas were not measured. The fallback experiment did not change any live production gateway.

## Optional engineering help

For one reproducible Python/FastAPI or JSON-output defect, see the [existing fixed-scope repair service](https://contra.com/s/YeUP6oqq-fast-api-webhook-and-n8n-reliability-fix-48h?utm_source=github&utm_medium=organic&utm_campaign=local_reliability_20261206) or the [separate validation kit](https://mhamedasskoure.gumroad.com/l/llm-reliability-rescue-kit?utm_source=github&utm_medium=organic&utm_campaign=local_reliability_20261206). The free demo remains free. Confirm scope, compatibility and current price before purchase; no paid-client outcome is implied.
