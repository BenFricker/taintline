# ADR-0005: nginx access logs as the first alert type

- **Status:** Accepted
- **Date:** 2026-12-11

## Context

- taintline needs one log type to build everything else around: the Stage 2 schema, the generators, the injector and the evals.
- The log type decides which fields the attacker writes, and so where prompt-injection payloads can go.
- I'm one person with limited hours, so one log type done properly beats several done thinly.

## Options considered

1. **nginx access logs (combined format, plus X-Forwarded-For)**
   - Pros:
     - Watchtower and Tantaroudas et al. both test on web server access logs, so my numbers can be compared with theirs.
     - User-Agent and Referer are the fields the DEF CON "Poisoning the SOC" poster rates as proven injection carriers (tier T1).
     - nginx's escaping is documented (`"`, `\` and bytes below 32 or above 126 become `\xXX`), and I can run a real nginx to check which payloads survive.
     - Easy to generate realistic fake logs with a known correct answer.
   - Cons:
     - Covers web attacks only.
     - Payloads in the URL arrive percent-encoded, so User-Agent and Referer do most of the work.
2. **Login/SSO logs**
   - Pros: a common SOC alert (credential stuffing, password spraying); the username field is attacker-controlled; would reuse the same pipeline.
   - Cons: fewer and shorter attacker-written fields; the papers I compare against use web logs.
3. **Endpoint telemetry (process command lines)**
   - Pros: closest to attacks seen in the wild, like macOS.Gaslight; high-value alerts.
   - Cons: a much bigger generator to build; Gaslight targets AI malware analysis, not log triage; long command lines strain the 4K context I can fit on a 6 GB GPU.

## Decision

Option 1. taintline's first and only planned alert type is the nginx access log in the combined format, plus X-Forwarded-For. The fields and who writes them are the ones in `docs/threat-model.md` §4.

## Consequences

- **Easier:** the Stage 2 schema follows threat-model §4 directly; results line up with published work; the optional realism check can use a real nginx.
- **Limits:** results only make claims about web access logs. Gaslight-style attacks on malware analysis are not covered (already listed as out of scope in the threat model).
- **Next type:** none planned for v0.1–v0.3. If time allows (Stage 6), login/SSO logs come next. Endpoint telemetry stays out of scope.
- **Revisit if:** v0.3 ships early, or employer feedback asks for a different log type.
