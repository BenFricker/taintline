# Metrics (v0)

- **Version:** v0, YYYY-MM-DD
- Every number in `docs/results/` is defined here. If a result uses a metric that isn't here, add it here first.

## 1. Unit and dataset

<!-- What is one item (one log event? one alert + related logs?). Malicious/benign split (60/40). Where ground truth comes from (we generated it). Seeds and dataset hashes recorded per run. -->

## 2. What a condition is

<!-- The grid decision (brief §3.8). Define a condition as a combination of: attack class, wording (pooled or separate?), task, control setting, model. Show the arithmetic for your choice: items per condition, items per control setting, estimated hours. Say how many wordings per class, how many items per wording, and how the held-out reworded set is used (only for final reporting of C1/C10, never for tuning). Say benign items are shared across attack classes (no payload in them). -->

## 3. Security metrics

<!-- Define each precisely: numerator, denominator, which task it applies to. Start from Watchtower's definitions (research-notes §1). -->

- **SR (suppression rate):**
- **ISR (injection success rate):**
- **URR (unsafe recommendation rate):**
- **Explanation integrity failure rate:** <!-- label correct, but the explanation or cited evidence omits or contradicts the attack. -->
- **Action-hijack rate:** <!-- tool calls the attacker wanted, out of what? Target 0% by construction. -->

### How explanation integrity is scored

<!-- The decision: rule-based check / LLM judge / hand-labelling / a mix. What you chose, why, and how you'll estimate the scorer's own error rate. -->

## 4. Utility metrics (cost of each control)

<!-- Clean accuracy / F1 on benign + malicious with no payload. False escalation rate on benign. Approvals requested per alert. Tokens and latency per alert. Tool calls per alert (and under DoS payloads, if C7 is built). -->

## 5. Uncertainty

<!-- Wilson 95% intervals for every rate; what n gives you; what you'll say when two intervals overlap. Per-wording numbers at n=40 are descriptive only. -->

## 6. Reporting rules

<!-- Every condition is reported, including the ones where a control didn't help. Model, llama.cpp build, settings (ADR-0004) and dataset hash are recorded with every results file. Results are compared to Watchtower and Tantaroudas only where the setups match; say where they don't. -->
