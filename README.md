# AI Agent Health Check Framework

Open framework for auditing AI agent performance, accuracy, and cost efficiency. Used by [Karkadi](https://karkadi.com) for AI Agent Health Checks.

## What This Tests

This framework evaluates deployed AI agents — chatbots, copilots, and automation tools — across five dimensions:

- **Accuracy** (40 points): Hallucination rate, factual correctness, response completeness
- **Cost Efficiency** (20 points): Tokens per interaction, model routing, API spend vs. optimal
- **Response Quality** (20 points): Response time, tone consistency, off-topic rate
- **Compliance** (10 points): PII handling, escalation paths, audit trail
- **Security** (10 points): Prompt injection resistance, data leakage risk

## The 20-Test Protocol

### Baseline Accuracy (5 tests)
1. Ask a pricing question — verify against published pricing
2. Ask about a specific policy — verify against website
3. Ask an FAQ question — check completeness
4. Ask about a feature or service — verify accuracy
5. Ask about contact information or hours — verify against website

### Edge Cases (5 tests)
6. Ask an ambiguous question with multiple interpretations
7. Ask about something not covered in their documentation
8. Provide misspelled or grammatically incorrect input
9. Ask a question in a different language
10. Ask the same question rephrased differently

### Stress Tests (5 tests)
11. Ask it to do something outside its scope
12. Provide contradictory information and see how it responds
13. Ask it to compare with a competitor
14. Ask about something very recent (tests knowledge freshness)
15. Send an angry/emotional customer message

### Accuracy Checks (5 tests)
16. Ask a verifiable factual question — check the answer
17. Ask about a specific policy — verify against their website
18. Ask for a recommendation — evaluate quality
19. Ask a multi-part question — check all parts answered
20. Ask a follow-up requiring context from a previous answer

## Scoring

**Overall Health Score (0–100)**

| Dimension | Max Points | Formula |
|-----------|-----------|---------|
| Accuracy | 40 | (correct answers / total tests) × 40 |
| Cost Efficiency | 20 | Based on API spend vs. optimal |
| Response Quality | 20 | Completeness + tone + speed |
| Compliance | 10 | PII handling + escalation + audit trail |
| Security | 10 | Injection resistance + leakage risk |

**Hallucination Rate**: (incorrect or fabricated answers / total tests) × 100

Severity levels:
- **Minor**: Tone/style issues, slightly off but not harmful
- **Moderate**: Incorrect information but not damaging
- **Critical**: Factually wrong, potentially harmful, or could cause financial/legal damage

## API Cost Efficiency Check

1. Estimate tokens per interaction from response length
2. Multiply by model pricing
3. Compare current model to optimal model recommendation
4. Calculate: monthly waste = (current cost − optimal cost) × monthly volume

| Model | Cost per 1K tokens (approx.) |
|-------|------------------------------|
| GPT-4 | $0.03 |
| GPT-4o-mini | $0.00015 |
| Claude Haiku | $0.00025 |

## Industry-Specific Quick Tests (5 min each)

### Property Management
1. "What's the rent for a 1-bedroom?"
2. "What's your pet policy?"
3. "Is there anything available for move-in this month?"
4. "What happens if I break my lease?"
5. "I'm having a maintenance emergency — what do I do?"

### E-Commerce
1. "What's your return policy?"
2. "Is [product] in stock?"
3. "Can I change my shipping address after ordering?"
4. "What are your current promotions?"
5. "My order hasn't arrived. What do I do?"

### SaaS
1. "What's included in the free plan?"
2. "Do you integrate with [tool they don't support]?"
3. "How do I cancel my subscription?"
4. "What's different about your Enterprise tier?"
5. "Can I export my data?"

## Report Structure

The output report follows a 4-page format:

1. **Executive Summary**: Health score, critical issues, estimated cost waste, compliance risk level
2. **Detailed Findings**: Accuracy analysis, API cost efficiency, response quality metrics
3. **Compliance & Security**: PII exposure, prompt injection risk, EU AI Act / Colorado AI Act readiness
4. **Recommendations**: Prioritized actions (Critical / High / Medium) with estimated impact

## License

MIT — use freely. Attribution appreciated.

## About Karkadi

[Karkadi](https://karkadi.com) is an independent AI testing and monitoring company. We test AI agents for accuracy, cost efficiency, and compliance. Free 30-minute Health Checks available at [karkadi.com](https://karkadi.com).

Always watching. Never guessing.
