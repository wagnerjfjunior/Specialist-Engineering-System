# SES Project Adapter — Corretor Melhores Imóveis

**Status:** FOUNDATION_V0_1 / DOCUMENTATION_AUDIT_ONLY

```text
PROJECT_ID: corretormelhoresimoveis
PROJECT_NAME: Corretor Melhores Imóveis
CANONICAL_SOURCE: GitHub repository wagnerjfjunior/corretormelhoresimoveis
DEFAULT_REF_OR_RESOLUTION_RULE: resolve live main for main-target work; resolve and preserve exact PR head for explicitly scoped candidate audits; never substitute candidate for main
BOOTSTRAP_ENTRYPOINT: bootstrap/BOOTSTRAP_CANONICO.md
CONTINUITY_ENTRYPOINT: handoffs/CURRENT.md
SPECIALIST_ENTRYPOINT_OR_RESOLUTION_RULE: exact SPECIALIST_ROLE_MAP below and config/specialists.yaml on the resolved consumer ref
GOVERNANCE_ENTRYPOINT: docs/governance/sfjm-continuity-policy.md
AUTHORITY_ENTRYPOINT: docs/NEXT_SAFE_ACTION.md and docs/BLOCKED_ACTIONS.md
ENVIRONMENT_ENTRYPOINT: config/project.yaml and docs/PROJECT_STATUS.md
MANUAL_HANDOFF_CONTRACT: core/protocols/MANUAL_SPECIALIST_HANDOFF_CONTRACT.md
```

## Specialist role map

```text
SPECIALIST_ROLE_MAP:
- ROLE: documentation_audit
  ARCHETYPE_ID: documentation-auditor
  ADOPTION_STATUS: ADOPTED
  PROJECT_LOCAL_RULES: config/specialists.yaml and applicable bootstrap/governance on exact target ref
```

Explicit product-authority adoption on 2026-11-28 covers this role only. No other present or future role is adopted. Resolve current archetype and certification ledger live. Resolve project-local bootstrap and mandatory reading order, exact target and task readiness before auditing. A candidate consumer ref is not canonical main. Missing/conflicting role mapping or bootstrap fails closed. Audit is READ_ONLY; lifecycle governance remains consumer-owned.

Use canonical name from archetypes/REGISTRY.md and supported consultation transport. Adoption is not execution or runtime proof. No authority to mark Ready, merge, deploy, alter DNS, tracking, contracts, Builder or accept risk. Consumer retains its own product, state and authorization. Do not copy volatile state into this adapter.
