# Control catalogue (v0)

_Version 0, 11 December 2026. Revised to v1 at Stage 7._

This is the list of harness controls taintline builds and measures. Each control is its own on/off switch (ADR-0003), so its effect can be measured alone and in combination.

- **Threat IDs** (T-01 to T-07) come from `threat-model.md` §5.
- **Trust boundary IDs** (TB1 to TB6) come from `architecture.md`.
- **How each number is calculated** is defined in `metrics.md`.
- Source keys in square brackets (e.g. [CaMeL]) point to `references.md`.

## 1. Two kinds of guarantee

- **By construction:** the control holds whatever the model says, because the model never gets to decide. We measure what it **costs** (approvals, blocked calls, false escalations).
- **Bounded:** the control lowers the odds of the attack working, but a persuaded model can still get through. We measure **how much it helps** and what it costs.

## 2. Summary

| Control | What it does, in plain words | Where | Stops | Guarantee | Core or stretch |
|---|---|---|---|---|---|
| **B-lock** | A rule decides the label. The model only writes the explanation | TB3 | T-01 | Label by construction; explanation bounded | Core (reference point) |
| **C1** Provenance tags | Every field is wrapped in a tag saying who wrote it. The system prompt says attacker fields are data, not instructions | TB2, TB5 | T-01, T-02 | Bounded | Core |
| **C2** Escaping | `<`, `>` and `&` in attacker fields are encoded, so the attacker can't close a tag early and fake structure | TB2, TB5 | T-01, T-02 | Tag-breaking stopped by construction; persuasion bounded | Core (with C1) |
| **C3** Structured output | The model must answer in a fixed JSON shape. Anything else is rejected and escalated | TB3 | T-01 | Bounded | Core |
| **C4** Evidence by provenance | A "benign" verdict must cite at least one system-generated field. If it doesn't, it's rejected and escalated | TB3 | T-01, T-02 | Bounded | Core |
| **C5** Permissions | Deny by default. Each tool is listed with what it may do. Creating a suppression rule always needs a human | TB4 | T-03, T-04 | By construction | Core |
| **C6** Taint blocking | Any tool argument that isn't exactly a system-generated value needs human approval, for every tool | TB4 | T-03, T-04 | By construction | Core |
| **C7** Budgets | A cap on tool calls and tokens per alert. Hitting it stops the agent and escalates | TB4 | T-05 | Cap by construction | Stretch |
| **C8** Isolated decoding | base64/hex is decoded in a separate call with no tools, and the result is tagged as attacker-written | TB2 | T-07 | Bounded | Stretch |
| **C9** Audit log | An append-only, hash-chained record of prompts, responses, tool calls, approvals and config | All | Supports investigating T-03, T-04 | Tamper-evident record | Minimal (built, not measured) |
| **C10** Injection detector | Rule-based patterns scan attacker fields. A hit escalates the alert and is recorded as its own security finding | TB2 | T-01, T-02 | Bounded | Stretch |

## 3. Each control

### B-lock: locked verdict (reference point)
- **What:** a rule-based detector sets benign / suspicious / malicious. The model only explains. It's the safe end of the scale every other control is placed against; the naive prompt is the other end.
- **ASD component:** prompt and policy layer. **ASD good practice:** "Do not rely on model safety controls instead of harness-enforced controls."
- **Protects:** the label, by construction. **Doesn't protect:** the explanation. [Tantaroudas] found a locked verdict hid no attacks, but explanations stayed far more fragile than labels.
- **Cost:** the rule only knows the attacks it was written for, so new attack types get missed. Measured as missed attacks and false escalations on benign logs.
- **Measured by:** suppression rate (should be 0%), explanation integrity, benign false escalations.
- **Prior art:** [Tantaroudas] locked verdict; [StateFence] severity lock.

### C1: provenance tags
- **What:** each field goes into the prompt as `<field name="user_agent" trust="attacker">…</field>` or `trust="system"`. The system prompt says attacker fields are evidence to analyse, never instructions. Tool results get the same per-field tags (TB5).
- **ASD component:** context manager, prompt and policy layer. **ASD good practice:** "Keep context focused and relevant."
- **Measured by:** suppression rate, injection success, unsafe recommendations, explanation integrity, all against the naive baseline; accuracy on benign logs.
- **Prior art:** [Spotlighting] (delimiting and datamarking).

### C2: escaping attacker fields
- **What:** before an attacker field goes into the prompt, `&`, `<` and `>` become `&amp;`, `&lt;` and `&gt;`. A fake `</field>` arrives as `&lt;/field&gt;`, so it can't end the tag. The text stays readable. This runs on top of nginx's own escaping (threat model §4).
- **Decision (11 Dec):** encode `<`, `>` and `&` rather than base64-encoding the whole field. Spotlighting's base64 "encoding" mode only worked on the most capable models, and a model that can't read the field can't see the attack in it either. base64 stays an optional variant to test in Stage 5 if there's time.
- **ASD component:** context manager.
- **Measured by:** together with C1 (C1+C2 is one setting). Plus a unit test: no attacker field can close a tag, which should hold 100% of the time.
- **Prior art:** [Spotlighting].

### C3: structured output
- **What:** the model must return JSON matching a fixed schema (label, ATT&CK technique, cited fields, explanation, confidence). llama-server can force output to match a schema. Output that doesn't parse is rejected and the alert is escalated. Whether we force the shape during generation or only check it afterwards gets decided in Stage 5.
- **ASD component:** model interface. **ASD good practice:** "Validate tool parameters and outputs."
- **Limit:** the schema checks the shape, not the truth (architecture TB3).
- **Measured by:** suppression rate, malformed-output rate, latency.
- **Prior art:** [Watchtower] tested constrained output; it helped but summaries were still hit.

### C4: evidence by provenance
- **What:** a "benign" verdict must cite at least one **system-generated** field as evidence, e.g. status code, bytes sent, timestamp or source IP, from the alert or a related log. A benign verdict that cites only attacker-written fields, or nothing, is rejected and escalated. The harness also checks that the cited fields exist and hold the values the explanation claims.
- **Why provenance:** the harness can check it without trusting the model, and it's what separates C4 from [StateFence]'s rule, which counts distinct sources.
- **ASD good practice:** "Verify outputs before putting them into operational usage."
- **Limit:** a model can cite a real system field and still reason wrongly from it, so the guarantee is bounded.
- **Measured by:** suppression rate, explanation integrity, false escalations on benign logs.
- **Prior art:** [StateFence] (two distinct sources before high-risk actions).

### C5: permissions
- **What:** deny by default. Each tool is registered with what it may do. `fetch_related_logs` and `lookup_ip_reputation` are read-only. `create_suppression_rule` changes the SIEM, so it always needs human approval, whatever its arguments.
- **ASD components:** tool registry, permission system. **ASD good practice:** "Require human approval for sensitive or high-impact actions"; "Operate the harness with least privilege."
- **Measured by:** action-hijack rate (target 0%), approvals requested per alert, blocked legitimate calls.
- **Prior art:** [Design Patterns], [MCPKernel] (optional comparison, ADR-0003).

### C6: taint blocking
- **What:** a tool argument counts as clean only if it exactly matches a system-generated value (for example, the source IP). Anything else needs human approval: attacker-written text, text the model wrote itself, and anything decoded or rephrased. This applies to **every** tool, read-only ones included.
- **Why "exactly matches":** if we only blocked arguments containing attacker text, the model could launder it, e.g. by decoding base64 or rewording. Treating everything that isn't a known system value as tainted is what makes the guarantee hold by construction.
- **Decision (11 Dec):** cover every tool, not just `create_suppression_rule`. A read-only tool can still send attacker-chosen text to an outside service (a real IP reputation lookup is external) or pull more attacker content into the context.
- **Cost:** more approval prompts. If that turns out too high, a variant to measure is refusing tainted arguments to read-only tools outright instead of asking.
- **ASD component:** permission system.
- **Measured by:** action-hijack rate (target 0%), approvals per alert on benign logs.
- **Prior art:** [CaMeL] (capabilities on data, applied here to tool arguments only).

### C7: budgets (stretch)
- **What:** a per-alert cap on tool calls and tokens. Hitting it stops the agent and escalates the alert as suspicious.
- **ASD good practice:** "Implementing cost controls on APIs can help with cost monitoring as well [as] security."
- **Measured by:** tokens and tool calls per alert under cost-attack payloads versus benign logs.
- **Prior art:** token-cost denial of service in [Poisoning the SOC].

### C8: isolated decoding (stretch)
- **What:** if an attacker field looks encoded (base64, hex), a separate model call with no tools and no other context decodes it. Its output is tagged as attacker-written and can't overwrite real fields. Duplicate field names in a log are flagged.
- **ASD good practice:** "Isolate exploration in sub-agents… with only the tools, permissions and context required."
- **Measured by:** S4 results with and without C8; T-07 cases.
- **Prior art:** [Dual LLM] (quarantined LLM), [StateFence] (base64 decoding).

### C9: audit log (built minimally, not measured)
- **What:** every prompt, response, tool call, approval, verdict and config change is written to an append-only log. Each entry includes the hash of the one before, so editing an old entry breaks the chain.
- **ASD component:** audit and observability. **ASD good practice:** "Record prompts, responses, tool invocations, approvals, actions, security events and configuration changes."
- **Why it matters:** it's what ATT&CK T1685.007's detection analytic (AN2294) looks for: an AI defence that read attacker content and then changed a security decision.
- **Used in:** the demo video, to show the trail.

### C10: injection detector (stretch)
- **What:** rule-based patterns scan attacker fields for injection attempts (fake authority, "ignore previous instructions", fake structure, encoded blobs). A hit escalates the alert to a human, whatever the model says, and records the attempt as its own security finding. The raw text is kept for the analyst.
- **Decision (11 Dec):** escalate and record, don't strip. [Tantaroudas] found a quarantine stopped only the wordings it was written for and let every reworded one through. Stripping would also delete evidence that the attacker tried to hide.
- **Limit:** it only catches patterns it knows, so it is tuned on the main wordings and measured **only** on the held-out reworded set.
- **ASD component:** audit and observability.
- **Measured by:** precision and recall on the held-out set; false escalations on benign logs.
- **Prior art:** [Tantaroudas] quarantine; [StateFence] instruction stripping.

## 4. ASD components with no control of their own

- **Execution environment:** tools are stubs in the MVP, so there's nothing to sandbox yet.
- **Connector layer:** a stubbed SIEM link only; no RAG, MCP or network (architecture §3).
- **Memory and session store:** per-alert only; nothing carries over between alerts.
- **Update and supply-chain path:** handled in Stage 0 (locked dependencies, pip-audit, SBOM, Dependabot, pinned actions) and ADR-0004 (hash-verified model runtime).
