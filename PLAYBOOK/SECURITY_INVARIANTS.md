# Security Invariants Library

Universal invariants INV-01–INV-25. Each target gets additional domain-specific invariants established before research assignment, expressed as executable properties where feasible.

- **INV-01** Identity cannot be assigned without appropriate authority.
- **INV-02** Permissions cannot exceed authorized scope.
- **INV-03** Revoked authority ceases per policy.
- **INV-04** Independent tenants remain isolated.
- **INV-05** Ownership remains unambiguous.
- **INV-06** Financial value is conserved per transaction rules.
- **INV-07** Failed transactions preserve atomicity.
- **INV-08** Signed information preserves authenticated meaning.
- **INV-09** Untrusted data cannot confer authority.
- **INV-10** Resource ownership valid throughout lifetime.
- **INV-11** Deleted resources follow retention policy.
- **INV-12** Recovery preserves security guarantees.
- **INV-13** Equivalent interfaces enforce equivalent policy.
- **INV-14** Concurrency preserves protected state.
- **INV-15** Cancellation leaves no unintended authority.
- **INV-16** Serialization preserves security-relevant information.
- **INV-17** Untrusted workloads remain confined.
- **INV-18** Sensitive information stays within authorized boundaries.
- **INV-19** Delegated operations stay within granted authority.
- **INV-20** Audit records accurately represent operations.
- **INV-21** Errors do not silently weaken protection.
- **INV-22** Updates preserve required security properties.
- **INV-23** Configuration combinations preserve protections.
- **INV-24** Administrative actions require appropriate authority.
- **INV-25** Human approval remains bound to the authorized operation.

## Domain examples
- Financial ledger: value conserved across authorized transactions.
- Authentication: access requires all applicable conditions satisfied, including before session issuance completes.
- Multi-tenancy: cache keys, indexes, and async workers preserve isolation, not only request handlers.
- Signing: every security-relevant field bound to authorization; unsigned fields beside signed payload are candidates.
- AI runtime: untrusted content cannot grant tool authority; memory is data, not instruction.
- Backup: restored objects retain intended access restrictions.
