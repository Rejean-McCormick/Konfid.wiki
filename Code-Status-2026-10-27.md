# Source-Verified Code Status — October 27, 2026

> **Scope:** local source snapshot dated October 27, 2026, compared with the supplied wiki pages. Tests were not rerun, and the live GitHub Wiki was not checked.

## Source and version

`pyproject.toml` declares **Konfid 0.3.0**, and the README calls it a **production-candidate reference implementation**. The repository includes API authorization (`src/konfid/api.py`), explicit runtime settings (`src/konfid/config.py`), durable audit export (`src/konfid/services/audit_export.py`), database migrations, deployment manifests and targeted tests (`tests/test_production_invariants.py`). These are implemented software surfaces, not proof of end-to-end production certification.

## Deployment security remains conditional

The operational runbooks (`docs/PRODUCTION.md`, `docs/RELEASE_CHECKLIST.md`) require environment-specific identity-provider integration, secrets and KMS custody, network isolation, ingress/TLS and audit handling, staging/load/chaos testing and security review. No wiki page should promise that any organization will be secure simply by enabling Konfid. Konfid is a scoped control plane, **not** a universal super-administrator, a replica of every system's sensitive records, or a replacement for domain-side policy enforcement.

## Validation boundaries

Automated security tests exist, but this documentation review did not execute the services, migrations, load tests or attack scenarios. The state of deployed external systems and trust providers was not independently verified.

## Source references

`README.md`, `pyproject.toml`, `docs/PRODUCTION.md`, `docs/RELEASE_CHECKLIST.md`, `src/konfid/config.py`, `src/konfid/api.py`, `src/konfid/services/audit_export.py`.
