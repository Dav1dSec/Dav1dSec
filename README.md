# David Shtoiunda

**IAM Security · Authorization Testing · Boundary Matrices** 🛡️

I'm an independent security practitioner focused on how identities, policies, and data meet at authorization boundaries. I turn access rules into executable scenarios and retain evidence for every test result.

## How I work

**Source code → Trust boundary → Security rule → Positive and negative scenarios → Local test → CI evidence**

- Map where a request crosses an identity or permission boundary.
- State what should be allowed and what should be refused.
- Run deterministic checks against a pinned source revision.
- Use mutation probes to test whether the checks can catch deliberately introduced faults.

Mutation results describe test sensitivity. Product findings require separate, reproducible evidence.

## Projects

- 🧩 **[Cerbos IAM Boundary CI](https://github.com/u2847016792-byte/cerbos-iam-boundary-ci)** — 18 matrices and 48 local scenarios for policy decisions, roles, scopes, JWT data, and Admin API access. At the pinned revision: **48 PASS**, with **60/60** simulated faults detected by mutation checks.
- 🔐 **[OpenFGA IAM Boundary CI](https://github.com/u2847016792-byte/openfga-iam-boundary-ci)** — 16 matrices and 51 local scenarios for API permissions, store isolation, and authorization decisions. At the pinned revision: **50 PASS, 1 FAIL**. The documented ListStores failure keeps CI red; mutation checks detected **60/60** simulated faults.

## Technologies

OpenFGA · Cerbos · IAM · OIDC/JWT · Go · Python · HTTP/gRPC · GitHub Actions

**Open to IAM Security and Authorization Engineering roles and technical collaborations.**
