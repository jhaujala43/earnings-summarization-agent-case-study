# Earnings Summarization Agent

> Case study. Source code is client-internal and not public.

## Problem
Finance and business teams spent hours or days manually reading earnings reports and statements. The process was slow, inconsistent and error-prone.

## Solution
A multi-agent system that processes financial inputs and generates structured per-competitor briefs:
- Financial performance and key deltas
- Earnings call highlights
- Guidance
- Questions and answers



https://github.com/user-attachments/assets/ae13cb88-fa88-42b6-81b8-5c019860a222



## Architecture (high level)
`Earnings reports and calls → Extraction of KPIs, risks, guidance → RAG-grounded summarization → Structured executive brief`

Built with Copilot Studio and Power Automate, with Python orchestration on AWS using Amazon Bedrock. Retries, error handling and run-level logging for production resilience.

## Design choices
- **Grounding:** RAG and structured prompting keep outputs tied to source data, reducing hallucination in financial content.
- **Consistency:** the same brief structure across entities, regions and business functions.

## Outcomes
- Consistent, executive-ready summaries with key deltas
- 99.9% reliability for the agents
- Business case: summary time reduced from hours or days to minutes

## Tech
Copilot Studio · Power Automate · Amazon Bedrock · AWS · Python · RAG

<!-- Add: redacted sample brief screenshot, once approved for sharing -->
