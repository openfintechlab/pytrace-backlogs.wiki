# Version Management Policy  
**Project:** paytrace  
**Strategy:** Multi-Repository Microservices  
**Standard:** Semantic Versioning (SemVer 2.0.0)

---

## 1. Purpose

This document defines the versioning standards and release governance for all `paytrace-*` repositories.  

It ensures:

- Predictable releases  
- Clear upgrade paths  
- API compatibility transparency  
- Production stability  
- Portfolio-grade engineering discipline  

---

## 2. Versioning Standard

All services follow **Semantic Versioning (SemVer)**:

`MAJOR.MINOR.PATCH`

Example:

`1.4.2`

| Component | Meaning |
|------------|----------|
| MAJOR | Breaking change (API contract change, schema change, incompatible behavior) |
| MINOR | Backward-compatible feature addition |
| PATCH | Backward-compatible bug fix or minor improvement |

---

## 3. Repository Naming Convention

Each microservice repository must follow:

paytrace-<service-name>

Examples:

- paytrace-api
- paytrace-file-processor
- paytrace-auth
- paytrace-notification
- paytrace-core-ledger

Each repository maintains its **own independent version lifecycle**.

---

## 4. When to Increment Versions

### MAJOR Version Increment (X.0.0)

Increase when:

- REST API contract changes
- Request/Response structure changes
- Breaking database schema change
- Authentication or token mechanism changes
- Removal of public method
- Incompatible configuration change

Example:

1.3.4 → 2.0.0

---

### MINOR Version Increment (1.X.0)

Increase when:

- New endpoint added
- New feature introduced
- Optional fields added
- Backward-compatible enhancement

Example:

1.3.4 → 1.4.0

---

### PATCH Version Increment (1.3.X)

Increase when:

- Bug fix
- Security patch
- Performance optimization
- Refactoring without behavior change
- Logging improvement

Example:

1.3.4 → 1.3.5

---

## 5. Pre-Release Versions (Optional)

Used for staging or RC builds.

Format:

1.4.0-alpha.1  
1.4.0-beta.1  
1.4.0-rc.1  

Definitions:

- alpha → internal testing  
- beta → feature complete, under validation  
- rc → release candidate  

---

## 6. Git Tagging Convention

All production releases must be tagged.

Tag format:

v<MAJOR>.<MINOR>.<PATCH>

Example:

v1.4.2

Command:

git tag -a v1.4.2 -m "Release v1.4.2 - Payment retry fix"  
git push origin v1.4.2  

---

## 7. Branching Strategy

### Default Branch

main → always production-ready

### Temporary Branches

feature/<feature-name>  
hotfix/<issue-name>  
release/<version> (optional)

Rules:

- No direct commits to main  
- All changes via Pull Request  
- CI must pass before merge  
- Squash merge preferred  

---

## 8. Docker Image Versioning

Docker images must match Git tag version.

Example:

paytrace-api:1.4.2  
paytrace-auth:2.1.0  

If pre-release:

paytrace-api:1.4.0-rc.1  

Never use `latest` in production deployments.

---

## 9. Changelog Management

Each repository must maintain:

CHANGELOG.md

Format:

## [1.4.2] - 2026-02-14

### Fixed
- Token expiry validation bug

### Improved
- Logging format standardized

Changelog must be updated before tagging.

---

## 10. Backward Compatibility Policy

- Public REST APIs must remain backward compatible within same MAJOR version.  
- Breaking changes require:
  - MAJOR version increment  
  - Migration note in README  
  - Upgrade instructions  

---

## 11. Dependency Versioning Between Services

Inter-service calls should:

- Avoid strict version locking  
- Use backward-compatible APIs  
- Prefer contract-based testing  
- Document minimum supported version  

Example:

paytrace-api >= 1.2.0 required

---

## 12. Security Patch Policy

Critical vulnerability fix:

- Release as PATCH version immediately  
- Update CHANGELOG  
- Tag and publish Docker image  
- Notify users (if public repository)  

---

## 13. Version Ownership & Governance

- Version bump responsibility: Feature author  
- Final approval: Repository maintainer  
- Tag creation: After PR merge to main  
- CI pipeline validates version consistency  

---

## 14. Release Workflow Summary

1. Feature branch merged into main  
2. Update version in:
   - pyproject.toml or package.json  
   - CHANGELOG.md  
3. Create annotated tag  
4. Push tag  
5. CI builds Docker image  
6. Publish release notes  

---

## 15. Long-Term Stability Strategy (Portfolio Quality)

- Avoid frequent MAJOR bumps  
- Prefer backward-compatible evolution  
- Maintain stable API contracts  
- Deprecate before removal  

---

## 16. Policy Review

This policy shall be reviewed:

- At every MAJOR release  
- Or annually  

---

# Final Principle

Stability first. Features second.  
Clear versioning builds trust.
