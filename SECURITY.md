# Security Policy — SafeStack Root of Trust

## Scope

This repository defines the SafeStack Root Canon.

It is a cryptographic anchor, not an application.
It does not execute code and does not process user data.

---

## What Can Be Reported

Security reports are accepted only for:

- Compromise of the root signing key
- Signature verification flaws
- Hash mismatch inconsistencies
- Cryptographic weaknesses affecting the current signature scheme

Architectural disagreements are not security issues.

---

## What Is Not a Vulnerability

The following are not considered security issues:

- Design philosophy disagreements
- Governance model critiques
- Requests for feature additions
- Demands for architectural changes

Root Canon is intentionally minimal and restrictive.

---

## Reporting Process

Security concerns must be reported privately.

Contact:
safestack.tech@pm.me

Include:

- Clear description of the issue
- Reproduction steps (if applicable)
- Cryptographic evidence (if relevant)

---

## Disclosure Policy

If a cryptographic compromise is confirmed:

1. A public declaration will be issued.
2. A new Root Genesis version will be created.
3. Previous versions will be marked as historical.
4. Migration guidance will be published.

No silent modifications will ever be performed.

---

## Final Statement

If the Root Canon signature is valid, the canon stands.

If the signature is compromised, SafeStack transitions through a new Genesis.

Security is enforced through verification, not authority.
