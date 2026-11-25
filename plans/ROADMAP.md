# Repository split and working roadmap

Date: 2026-11-25. Status: agreed organizational direction; engineering choices remain proposals.

- `research`: market/technology/economic research, funding leads and anonymized evidence.
- `specifications`: normative standard and implementation; `main` remains the published line; proposed `development/0.8` branch is the integration base for new-generation experiments, with short-lived `experiment/*` branches. The repository is public; branches are not private. Do not put confidential work there.
- `playground`: partner-facing scenarios, demos, integrations and pilot evidence. No duplicate protocol implementation.
- `odp-sponsor-kit`: sponsor-operated infrastructure. Verify current capabilities before relying on it.

## Engineering goals

0.8 is a new generation: ABI and structures can change freely. v1 targets immutable core logic and permissionless participation; preserve verification of earlier generations. No mandatory central service or protocol fee; independent gas sponsorship and self-payment fallback. Global identity versus chain-scoped identity is an open design question.

## Initial queue

1. Map actual 0.7 capabilities and gaps against five initial markets.
2. Compare gasless designs (typed user intent/forwarder vs account abstraction); prototype zero-POL registration, independent sponsor programs and scoped budgets in `specifications`.
3. Define universal statements, object relations, unit lifecycle and industry schemas without sector-specific core logic.
4. Validate with partner scenarios, local tests and Amoy first; only then run explicitly authorized, capped Mainnet pilots with separate deployments.
5. Measure security, gas, UX and interoperability; document rejected alternatives; independently audit before final immutable release.

Historical context: [Master Plan](ODP_0.8_v1_Master_Plan.md). Its earlier repository arrangement and unverified funding/technical claims are not authoritative.
