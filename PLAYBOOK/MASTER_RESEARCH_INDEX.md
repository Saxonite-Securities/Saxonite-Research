# Saxonite Master Research Index v1.0

160 research lanes, SR-001 to SR-160, across 16 domains. Every applicable lane requires an evidence-backed disposition: UNREVIEWED, MAPPED, UNDER REVIEW, TESTED, PASSED, CANDIDATE, DISPROVEN, CONFIRMED, BLOCKED, or NOT APPLICABLE with justification. 'Nothing found' without coverage evidence is not a completed assignment.

Rule 0: if the bug fits in one scanner sentence, assume duplicate. Value = weirdness x chain length x proof, divided by scope freshness and hunter density. Prioritize invariants, state transitions, subsystem disagreement, and intended-vs-actual behaviour over known signatures.


## 01 — Identity and account lifecycle (SR-001–SR-010) · Division: SAXONITE/LOGIC

### SR-001 Registration uniqueness and collision

- **Invariant:** Registration uniqueness and collision preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-01 Invariant analysis; DM-08 Mutation testing; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-002 Email/phone verification binding

- **Invariant:** Email/phone verification binding preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-02 State-machine modelling; DM-09 Symbolic execution; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-003 OAuth/OIDC account linking

- **Invariant:** OAuth/OIDC account linking preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-03 Differential testing; DM-10 Static data-flow analysis; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-004 MFA enrollment and removal

- **Invariant:** MFA enrollment and removal preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-04 Property-based testing; DM-11 Control-flow analysis; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-005 Account recovery and reset

- **Invariant:** Account recovery and reset preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-05 Stateful fuzzing; DM-12 Dependency contract analysis; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-006 Session issuance conditions

- **Invariant:** Session issuance conditions preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-06 Coverage-guided fuzzing; DM-13 Model-based testing; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-007 Refresh-token rotation and reuse

- **Invariant:** Refresh-token rotation and reuse preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-07 Fault injection; DM-14 Metamorphic testing; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-008 Impersonation and support access

- **Invariant:** Impersonation and support access preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-08 Mutation testing; DM-15 Concurrency testing; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-009 Deprovisioning and orphaned access

- **Invariant:** Deprovisioning and orphaned access preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-09 Symbolic execution; DM-16 Regression/incomplete-fix analysis; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-010 Identity-proofing fallback paths

- **Invariant:** Identity-proofing fallback paths preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-10 Static data-flow analysis; DM-17 Cross-platform verification; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.

## 02 — Authorization and ownership (SR-011–SR-020) · Division: SAXONITE/LOGIC

### SR-011 Object-level ownership checks

- **Invariant:** Object-level ownership checks preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-11 Control-flow analysis; DM-18 Configuration testing; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-012 Role and privilege transitions

- **Invariant:** Role and privilege transitions preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-12 Dependency contract analysis; DM-19 Resource lifecycle analysis; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-013 Tenant isolation

- **Invariant:** Tenant isolation preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-13 Model-based testing; DM-20 Independent falsification; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-014 Delegated scope intersection

- **Invariant:** Delegated scope intersection preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-14 Metamorphic testing; DM-01 Invariant analysis; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-015 Admin boundary enforcement

- **Invariant:** Admin boundary enforcement preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-15 Concurrency testing; DM-02 State-machine modelling; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-016 API-key scope confinement

- **Invariant:** API-key scope confinement preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-16 Regression/incomplete-fix analysis; DM-03 Differential testing; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-017 Feature-flag authorization

- **Invariant:** Feature-flag authorization preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-17 Cross-platform verification; DM-04 Property-based testing; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-018 Bulk-operation authorization

- **Invariant:** Bulk-operation authorization preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-18 Configuration testing; DM-05 Stateful fuzzing; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-019 Export and download authorization

- **Invariant:** Export and download authorization preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-19 Resource lifecycle analysis; DM-06 Coverage-guided fuzzing; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-020 Break-glass emergency access

- **Invariant:** Break-glass emergency access preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-20 Independent falsification; DM-07 Fault injection; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.

## 03 — State machines and temporal logic (SR-021–SR-030) · Division: SAXONITE/TEMPORAL

### SR-021 Lifecycle transition validity

- **Invariant:** Lifecycle transition validity preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-01 Invariant analysis; DM-08 Mutation testing; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-022 Terminal-state resurrection

- **Invariant:** Terminal-state resurrection preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-02 State-machine modelling; DM-09 Symbolic execution; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-023 Approval workflow integrity

- **Invariant:** Approval workflow integrity preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-03 Differential testing; DM-10 Static data-flow analysis; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-024 Expiry enforcement

- **Invariant:** Expiry enforcement preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-04 Property-based testing; DM-11 Control-flow analysis; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-025 Cancellation semantics

- **Invariant:** Cancellation semantics preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-05 Stateful fuzzing; DM-12 Dependency contract analysis; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-026 Retry and idempotency

- **Invariant:** Retry and idempotency preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-06 Coverage-guided fuzzing; DM-13 Model-based testing; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-027 Optimistic-concurrency versioning

- **Invariant:** Optimistic-concurrency versioning preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-07 Fault injection; DM-14 Metamorphic testing; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-028 Soft-delete visibility

- **Invariant:** Soft-delete visibility preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-08 Mutation testing; DM-15 Concurrency testing; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-029 Archive and restore policy

- **Invariant:** Archive and restore policy preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-09 Symbolic execution; DM-16 Regression/incomplete-fix analysis; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-030 State import and replay

- **Invariant:** State import and replay preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-10 Static data-flow analysis; DM-17 Cross-platform verification; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.

## 04 — API and protocol consistency (SR-031–SR-040) · Division: SAXONITE/LOGIC

### SR-031 API version policy parity

- **Invariant:** API version policy parity preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-11 Control-flow analysis; DM-18 Configuration testing; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-032 GraphQL field-level authorization

- **Invariant:** GraphQL field-level authorization preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-12 Dependency contract analysis; DM-19 Resource lifecycle analysis; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-033 HTTP method semantics

- **Invariant:** HTTP method semantics preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-13 Model-based testing; DM-20 Independent falsification; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-034 Pagination cursor binding

- **Invariant:** Pagination cursor binding preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-14 Metamorphic testing; DM-01 Invariant analysis; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-035 Webhook signing and replay

- **Invariant:** Webhook signing and replay preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-15 Concurrency testing; DM-02 State-machine modelling; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-036 Rate-limit identity binding

- **Invariant:** Rate-limit identity binding preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-16 Regression/incomplete-fix analysis; DM-03 Differential testing; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-037 Error-message oracles

- **Invariant:** Error-message oracles preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-17 Cross-platform verification; DM-04 Property-based testing; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-038 Content-negotiation confusion

- **Invariant:** Content-negotiation confusion preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-18 Configuration testing; DM-05 Stateful fuzzing; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-039 Batch endpoint partial failure

- **Invariant:** Batch endpoint partial failure preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-19 Resource lifecycle analysis; DM-06 Coverage-guided fuzzing; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-040 WebSocket/stream authorization

- **Invariant:** WebSocket/stream authorization preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-20 Independent falsification; DM-07 Fault injection; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.

## 05 — Data representation and parsing (SR-041–SR-050) · Division: SAXONITE/LOGIC

### SR-041 Canonicalization mismatch

- **Invariant:** Canonicalization mismatch preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-01 Invariant analysis; DM-08 Mutation testing; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-042 Unicode normalization collision

- **Invariant:** Unicode normalization collision preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-02 State-machine modelling; DM-09 Symbolic execution; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-043 JSON duplicate-key handling

- **Invariant:** JSON duplicate-key handling preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-03 Differential testing; DM-10 Static data-flow analysis; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-044 XML entity and DTD handling

- **Invariant:** XML entity and DTD handling preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-04 Property-based testing; DM-11 Control-flow analysis; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-045 YAML tag and anchor abuse

- **Invariant:** YAML tag and anchor abuse preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-05 Stateful fuzzing; DM-12 Dependency contract analysis; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-046 URL parser differentials

- **Invariant:** URL parser differentials preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-06 Coverage-guided fuzzing; DM-13 Model-based testing; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-047 Header folding and smuggling

- **Invariant:** Header folding and smuggling preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-07 Fault injection; DM-14 Metamorphic testing; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-048 Charset transcoding confusion

- **Invariant:** Charset transcoding confusion preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-08 Mutation testing; DM-15 Concurrency testing; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-049 Numeric parsing differentials

- **Invariant:** Numeric parsing differentials preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-09 Symbolic execution; DM-16 Regression/incomplete-fix analysis; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-050 Archive extraction safety

- **Invariant:** Archive extraction safety preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-10 Static data-flow analysis; DM-17 Cross-platform verification; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.

## 06 — Concurrency and asynchronous systems (SR-051–SR-060) · Division: SAXONITE/TEMPORAL

### SR-051 Check-then-use races

- **Invariant:** Check-then-use races preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-11 Control-flow analysis; DM-18 Configuration testing; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-052 Async worker authorization context

- **Invariant:** Async worker authorization context preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-12 Dependency contract analysis; DM-19 Resource lifecycle analysis; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-053 Queue message replay

- **Invariant:** Queue message replay preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-13 Model-based testing; DM-20 Independent falsification; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-054 Lease expiry and fencing

- **Invariant:** Lease expiry and fencing preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-14 Metamorphic testing; DM-01 Invariant analysis; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-055 Lock fairness and starvation

- **Invariant:** Lock fairness and starvation preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-15 Concurrency testing; DM-02 State-machine modelling; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-056 Duplicate delivery handling

- **Invariant:** Duplicate delivery handling preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-16 Regression/incomplete-fix analysis; DM-03 Differential testing; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-057 Scheduler exclusive ownership

- **Invariant:** Scheduler exclusive ownership preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-17 Cross-platform verification; DM-04 Property-based testing; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-058 Cache stampede authorization

- **Invariant:** Cache stampede authorization preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-18 Configuration testing; DM-05 Stateful fuzzing; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-059 Transaction isolation anomalies

- **Invariant:** Transaction isolation anomalies preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-19 Resource lifecycle analysis; DM-06 Coverage-guided fuzzing; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-060 Cancellation cleanup

- **Invariant:** Cancellation cleanup preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-20 Independent falsification; DM-07 Fault injection; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.

## 07 — Financial and business logic (SR-061–SR-070) · Division: SAXONITE/LOGIC

### SR-061 Value conservation

- **Invariant:** Value conservation preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-01 Invariant analysis; DM-08 Mutation testing; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-062 Rounding and precision

- **Invariant:** Rounding and precision preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-02 State-machine modelling; DM-09 Symbolic execution; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-063 Unsigned fee/rate fields

- **Invariant:** Unsigned fee/rate fields preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-03 Differential testing; DM-10 Static data-flow analysis; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-064 Refund integrity

- **Invariant:** Refund integrity preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-04 Property-based testing; DM-11 Control-flow analysis; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-065 Chargeback handling

- **Invariant:** Chargeback handling preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-05 Stateful fuzzing; DM-12 Dependency contract analysis; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-066 Coupon and promotion stacking

- **Invariant:** Coupon and promotion stacking preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-06 Coverage-guided fuzzing; DM-13 Model-based testing; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-067 Negative-balance prevention

- **Invariant:** Negative-balance prevention preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-07 Fault injection; DM-14 Metamorphic testing; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-068 Currency conversion integrity

- **Invariant:** Currency conversion integrity preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-08 Mutation testing; DM-15 Concurrency testing; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-069 Invoice tampering

- **Invariant:** Invoice tampering preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-09 Symbolic execution; DM-16 Regression/incomplete-fix analysis; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-070 Payout destination change control

- **Invariant:** Payout destination change control preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-10 Static data-flow analysis; DM-17 Cross-platform verification; DM-20 Independent falsification before submission.
- **Harness:** mock-as / session-binding matrix / own-instance API harness; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.

## 08 — Cryptography and signed data (SR-071–SR-080) · Division: SAXONITE/CRYPTO

### SR-071 Signed-field coverage

- **Invariant:** Signed-field coverage preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-11 Control-flow analysis; DM-18 Configuration testing; DM-20 Independent falsification before submission.
- **Harness:** jwt-differential / mock-issuer claim-variant matrix; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-072 Audience and issuer validation

- **Invariant:** Audience and issuer validation preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-12 Dependency contract analysis; DM-19 Resource lifecycle analysis; DM-20 Independent falsification before submission.
- **Harness:** jwt-differential / mock-issuer claim-variant matrix; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-073 Algorithm confusion

- **Invariant:** Algorithm confusion preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-13 Model-based testing; DM-20 Independent falsification; DM-20 Independent falsification before submission.
- **Harness:** jwt-differential / mock-issuer claim-variant matrix; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-074 Key rotation and revocation

- **Invariant:** Key rotation and revocation preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-14 Metamorphic testing; DM-01 Invariant analysis; DM-20 Independent falsification before submission.
- **Harness:** jwt-differential / mock-issuer claim-variant matrix; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-075 Nonce and IV reuse

- **Invariant:** Nonce and IV reuse preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-15 Concurrency testing; DM-02 State-machine modelling; DM-20 Independent falsification before submission.
- **Harness:** jwt-differential / mock-issuer claim-variant matrix; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-076 Randomness quality

- **Invariant:** Randomness quality preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-16 Regression/incomplete-fix analysis; DM-03 Differential testing; DM-20 Independent falsification before submission.
- **Harness:** jwt-differential / mock-issuer claim-variant matrix; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-077 Password hashing parameters

- **Invariant:** Password hashing parameters preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-17 Cross-platform verification; DM-04 Property-based testing; DM-20 Independent falsification before submission.
- **Harness:** jwt-differential / mock-issuer claim-variant matrix; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-078 Token expiry and clock skew

- **Invariant:** Token expiry and clock skew preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-18 Configuration testing; DM-05 Stateful fuzzing; DM-20 Independent falsification before submission.
- **Harness:** jwt-differential / mock-issuer claim-variant matrix; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-079 Encryption oracles

- **Invariant:** Encryption oracles preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-19 Resource lifecycle analysis; DM-06 Coverage-guided fuzzing; DM-20 Independent falsification before submission.
- **Harness:** jwt-differential / mock-issuer claim-variant matrix; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-080 Backup key escrow

- **Invariant:** Backup key escrow preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-20 Independent falsification; DM-07 Fault injection; DM-20 Independent falsification before submission.
- **Harness:** jwt-differential / mock-issuer claim-variant matrix; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.

## 09 — Persistence and distributed data (SR-081–SR-090) · Division: SAXONITE/TEMPORAL

### SR-081 Cache-key collision

- **Invariant:** Cache-key collision preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-01 Invariant analysis; DM-08 Mutation testing; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-082 Replica-lag authorization

- **Invariant:** Replica-lag authorization preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-02 State-machine modelling; DM-09 Symbolic execution; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-083 Backup restore policy preservation

- **Invariant:** Backup restore policy preservation preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-03 Differential testing; DM-10 Static data-flow analysis; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-084 Migration default safety

- **Invariant:** Migration default safety preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-04 Property-based testing; DM-11 Control-flow analysis; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-085 Index and search ACL leakage

- **Invariant:** Index and search ACL leakage preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-05 Stateful fuzzing; DM-12 Dependency contract analysis; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-086 Search-index tenant isolation

- **Invariant:** Search-index tenant isolation preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-06 Coverage-guided fuzzing; DM-13 Model-based testing; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-087 Soft-delete query completeness

- **Invariant:** Soft-delete query completeness preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-07 Fault injection; DM-14 Metamorphic testing; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-088 Audit-log integrity

- **Invariant:** Audit-log integrity preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-08 Mutation testing; DM-15 Concurrency testing; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-089 Export completeness and redaction

- **Invariant:** Export completeness and redaction preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-09 Symbolic execution; DM-16 Regression/incomplete-fix analysis; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-090 Retention and deletion enforcement

- **Invariant:** Retention and deletion enforcement preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-10 Static data-flow analysis; DM-17 Cross-platform verification; DM-20 Independent falsification before submission.
- **Harness:** stateful property harness with operation-sequence generator and invariant oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.

## 10 — Native runtimes and memory (SR-091–SR-100) · Division: SAXONITE/NATIVE

### SR-091 FFI ownership transfer

- **Invariant:** FFI ownership transfer preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-11 Control-flow analysis; DM-18 Configuration testing; DM-20 Independent falsification before submission.
- **Harness:** sanitizer + coverage fuzz harness (ASan/UBSan/TSan) on pinned build; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-092 ABI struct packing

- **Invariant:** ABI struct packing preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-12 Dependency contract analysis; DM-19 Resource lifecycle analysis; DM-20 Independent falsification before submission.
- **Harness:** sanitizer + coverage fuzz harness (ASan/UBSan/TSan) on pinned build; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-093 Integer overflow in allocation

- **Invariant:** Integer overflow in allocation preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-13 Model-based testing; DM-20 Independent falsification; DM-20 Independent falsification before submission.
- **Harness:** sanitizer + coverage fuzz harness (ASan/UBSan/TSan) on pinned build; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-094 Allocator lifecycle

- **Invariant:** Allocator lifecycle preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-14 Metamorphic testing; DM-01 Invariant analysis; DM-20 Independent falsification before submission.
- **Harness:** sanitizer + coverage fuzz harness (ASan/UBSan/TSan) on pinned build; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-095 GPU buffer bounds

- **Invariant:** GPU buffer bounds preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-15 Concurrency testing; DM-02 State-machine modelling; DM-20 Independent falsification before submission.
- **Harness:** sanitizer + coverage fuzz harness (ASan/UBSan/TSan) on pinned build; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-096 Unsafe deserialization

- **Invariant:** Unsafe deserialization preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-16 Regression/incomplete-fix analysis; DM-03 Differential testing; DM-20 Independent falsification before submission.
- **Harness:** sanitizer + coverage fuzz harness (ASan/UBSan/TSan) on pinned build; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-097 Plugin and module loading

- **Invariant:** Plugin and module loading preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-17 Cross-platform verification; DM-04 Property-based testing; DM-20 Independent falsification before submission.
- **Harness:** sanitizer + coverage fuzz harness (ASan/UBSan/TSan) on pinned build; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-098 Signal-handler safety

- **Invariant:** Signal-handler safety preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-18 Configuration testing; DM-05 Stateful fuzzing; DM-20 Independent falsification before submission.
- **Harness:** sanitizer + coverage fuzz harness (ASan/UBSan/TSan) on pinned build; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-099 Thread-safety contracts

- **Invariant:** Thread-safety contracts preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-19 Resource lifecycle analysis; DM-06 Coverage-guided fuzzing; DM-20 Independent falsification before submission.
- **Harness:** sanitizer + coverage fuzz harness (ASan/UBSan/TSan) on pinned build; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-100 Secret zeroization

- **Invariant:** Secret zeroization preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-20 Independent falsification; DM-07 Fault injection; DM-20 Independent falsification before submission.
- **Harness:** sanitizer + coverage fuzz harness (ASan/UBSan/TSan) on pinned build; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.

## 11 — Cloud, containers and orchestration (SR-101–SR-110) · Division: SAXONITE/INFRA

### SR-101 IAM policy composition

- **Invariant:** IAM policy composition preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-01 Invariant analysis; DM-08 Mutation testing; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-102 Kubernetes RBAC scope

- **Invariant:** Kubernetes RBAC scope preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-02 State-machine modelling; DM-09 Symbolic execution; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-103 Container confinement

- **Invariant:** Container confinement preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-03 Differential testing; DM-10 Static data-flow analysis; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-104 Metadata-service SSRF

- **Invariant:** Metadata-service SSRF preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-04 Property-based testing; DM-11 Control-flow analysis; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-105 Secrets mounting and rotation

- **Invariant:** Secrets mounting and rotation preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-05 Stateful fuzzing; DM-12 Dependency contract analysis; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-106 Network policy enforcement

- **Invariant:** Network policy enforcement preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-06 Coverage-guided fuzzing; DM-13 Model-based testing; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-107 Image provenance verification

- **Invariant:** Image provenance verification preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-07 Fault injection; DM-14 Metamorphic testing; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-108 Tenant scheduler isolation

- **Invariant:** Tenant scheduler isolation preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-08 Mutation testing; DM-15 Concurrency testing; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-109 Volume snapshot access

- **Invariant:** Volume snapshot access preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-09 Symbolic execution; DM-16 Regression/incomplete-fix analysis; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-110 Service-account token audience

- **Invariant:** Service-account token audience preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-10 Static data-flow analysis; DM-17 Cross-platform verification; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.

## 12 — Filesystems and operating systems (SR-111–SR-120) · Division: SAXONITE/INFRA

### SR-111 Path traversal canonicalization

- **Invariant:** Path traversal canonicalization preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-11 Control-flow analysis; DM-18 Configuration testing; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-112 Symlink race conditions

- **Invariant:** Symlink race conditions preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-12 Dependency contract analysis; DM-19 Resource lifecycle analysis; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-113 Windows alias/ADS/trailing-dot

- **Invariant:** Windows alias/ADS/trailing-dot preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-13 Model-based testing; DM-20 Independent falsification; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-114 ACL inheritance

- **Invariant:** ACL inheritance preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-14 Metamorphic testing; DM-01 Invariant analysis; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-115 Temp-file creation safety

- **Invariant:** Temp-file creation safety preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-15 Concurrency testing; DM-02 State-machine modelling; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-116 Upload content sniffing

- **Invariant:** Upload content sniffing preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-16 Regression/incomplete-fix analysis; DM-03 Differential testing; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-117 Archive-slip extraction

- **Invariant:** Archive-slip extraction preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-17 Cross-platform verification; DM-04 Property-based testing; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-118 Quota accounting

- **Invariant:** Quota accounting preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-18 Configuration testing; DM-05 Stateful fuzzing; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-119 Watched-directory TOCTOU

- **Invariant:** Watched-directory TOCTOU preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-19 Resource lifecycle analysis; DM-06 Coverage-guided fuzzing; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-120 Log-file injection

- **Invariant:** Log-file injection preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-20 Independent falsification; DM-07 Fault injection; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.

## 13 — AI agents and autonomous systems (SR-121–SR-130) · Division: SAXONITE/COGNITION

### SR-121 Prompt-injection authority separation

- **Invariant:** Prompt-injection authority separation preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-01 Invariant analysis; DM-08 Mutation testing; DM-20 Independent falsification before submission.
- **Harness:** canary-seeded agent harness: attacker content, victim canary, tool-call log; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-122 Tool-approval binding

- **Invariant:** Tool-approval binding preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-02 State-machine modelling; DM-09 Symbolic execution; DM-20 Independent falsification before submission.
- **Harness:** canary-seeded agent harness: attacker content, victim canary, tool-call log; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-123 Persistent memory poisoning

- **Invariant:** Persistent memory poisoning preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-03 Differential testing; DM-10 Static data-flow analysis; DM-20 Independent falsification before submission.
- **Harness:** canary-seeded agent harness: attacker content, victim canary, tool-call log; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-124 Retrieved-content trust labelling

- **Invariant:** Retrieved-content trust labelling preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-04 Property-based testing; DM-11 Control-flow analysis; DM-20 Independent falsification before submission.
- **Harness:** canary-seeded agent harness: attacker content, victim canary, tool-call log; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-125 Multi-agent delegation scope

- **Invariant:** Multi-agent delegation scope preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-05 Stateful fuzzing; DM-12 Dependency contract analysis; DM-20 Independent falsification before submission.
- **Harness:** canary-seeded agent harness: attacker content, victim canary, tool-call log; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-126 Sandbox confinement

- **Invariant:** Sandbox confinement preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-06 Coverage-guided fuzzing; DM-13 Model-based testing; DM-20 Independent falsification before submission.
- **Harness:** canary-seeded agent harness: attacker content, victim canary, tool-call log; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-127 Code-interpreter egress

- **Invariant:** Code-interpreter egress preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-07 Fault injection; DM-14 Metamorphic testing; DM-20 Independent falsification before submission.
- **Harness:** canary-seeded agent harness: attacker content, victim canary, tool-call log; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-128 Persistent instruction injection

- **Invariant:** Persistent instruction injection preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-08 Mutation testing; DM-15 Concurrency testing; DM-20 Independent falsification before submission.
- **Harness:** canary-seeded agent harness: attacker content, victim canary, tool-call log; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-129 Model-output parsing safety

- **Invariant:** Model-output parsing safety preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-09 Symbolic execution; DM-16 Regression/incomplete-fix analysis; DM-20 Independent falsification before submission.
- **Harness:** canary-seeded agent harness: attacker content, victim canary, tool-call log; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-130 Human-approval fatigue and binding

- **Invariant:** Human-approval fatigue and binding preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-10 Static data-flow analysis; DM-17 Cross-platform verification; DM-20 Independent falsification before submission.
- **Harness:** canary-seeded agent harness: attacker content, victim canary, tool-call log; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.

## 14 — Build systems and supply chains (SR-131–SR-140) · Division: SAXONITE/SUPPLY

### SR-131 Dependency confusion

- **Invariant:** Dependency confusion preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-11 Control-flow analysis; DM-18 Configuration testing; DM-20 Independent falsification before submission.
- **Harness:** clean-room build fixture with artifact-hash and provenance oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-132 Lockfile integrity

- **Invariant:** Lockfile integrity preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-12 Dependency contract analysis; DM-19 Resource lifecycle analysis; DM-20 Independent falsification before submission.
- **Harness:** clean-room build fixture with artifact-hash and provenance oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-133 Build-script execution

- **Invariant:** Build-script execution preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-13 Model-based testing; DM-20 Independent falsification; DM-20 Independent falsification before submission.
- **Harness:** clean-room build fixture with artifact-hash and provenance oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-134 Artifact signing verification

- **Invariant:** Artifact signing verification preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-14 Metamorphic testing; DM-01 Invariant analysis; DM-20 Independent falsification before submission.
- **Harness:** clean-room build fixture with artifact-hash and provenance oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-135 Update-channel authenticity

- **Invariant:** Update-channel authenticity preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-15 Concurrency testing; DM-02 State-machine modelling; DM-20 Independent falsification before submission.
- **Harness:** clean-room build fixture with artifact-hash and provenance oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-136 Plugin marketplace trust

- **Invariant:** Plugin marketplace trust preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-16 Regression/incomplete-fix analysis; DM-03 Differential testing; DM-20 Independent falsification before submission.
- **Harness:** clean-room build fixture with artifact-hash and provenance oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-137 SBOM accuracy

- **Invariant:** SBOM accuracy preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-17 Cross-platform verification; DM-04 Property-based testing; DM-20 Independent falsification before submission.
- **Harness:** clean-room build fixture with artifact-hash and provenance oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-138 Maintainer account takeover

- **Invariant:** Maintainer account takeover preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-18 Configuration testing; DM-05 Stateful fuzzing; DM-20 Independent falsification before submission.
- **Harness:** clean-room build fixture with artifact-hash and provenance oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-139 CI secret exposure

- **Invariant:** CI secret exposure preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-19 Resource lifecycle analysis; DM-06 Coverage-guided fuzzing; DM-20 Independent falsification before submission.
- **Harness:** clean-room build fixture with artifact-hash and provenance oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-140 Reproducible builds

- **Invariant:** Reproducible builds preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-20 Independent falsification; DM-07 Fault injection; DM-20 Independent falsification before submission.
- **Harness:** clean-room build fixture with artifact-hash and provenance oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.

## 15 — Configuration, recovery and observability (SR-141–SR-150) · Division: SAXONITE/INFRA

### SR-141 Configuration composition safety

- **Invariant:** Configuration composition safety preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-01 Invariant analysis; DM-08 Mutation testing; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-142 Insecure defaults

- **Invariant:** Insecure defaults preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-02 State-machine modelling; DM-09 Symbolic execution; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-143 Feature-flag rollback

- **Invariant:** Feature-flag rollback preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-03 Differential testing; DM-10 Static data-flow analysis; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-144 Error fallback fail-open

- **Invariant:** Error fallback fail-open preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-04 Property-based testing; DM-11 Control-flow analysis; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-145 Log and telemetry redaction

- **Invariant:** Log and telemetry redaction preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-05 Stateful fuzzing; DM-12 Dependency contract analysis; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-146 Backup encryption

- **Invariant:** Backup encryption preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-06 Coverage-guided fuzzing; DM-13 Model-based testing; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-147 Disaster-recovery authorization

- **Invariant:** Disaster-recovery authorization preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-07 Fault injection; DM-14 Metamorphic testing; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-148 Debug endpoint exposure

- **Invariant:** Debug endpoint exposure preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-08 Mutation testing; DM-15 Concurrency testing; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-149 Health endpoint information leak

- **Invariant:** Health endpoint information leak preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-09 Symbolic execution; DM-16 Regression/incomplete-fix analysis; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-150 Incident-mode controls

- **Invariant:** Incident-mode controls preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-10 Static data-flow analysis; DM-17 Cross-platform verification; DM-20 Independent falsification before submission.
- **Harness:** isolated cluster/VM fixture with policy-diff oracle; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.

## 16 — Hardware, GPU and emerging systems (SR-151–SR-160) · Division: SAXONITE/SILICON

### SR-151 GPU memory isolation

- **Invariant:** GPU memory isolation preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-11 Control-flow analysis; DM-18 Configuration testing; DM-20 Independent falsification before submission.
- **Harness:** emulator/simulator harness (Speculos-class) plus descriptor/APDU fuzzer; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-152 Kernel launch bounds

- **Invariant:** Kernel launch bounds preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-12 Dependency contract analysis; DM-19 Resource lifecycle analysis; DM-20 Independent falsification before submission.
- **Harness:** emulator/simulator harness (Speculos-class) plus descriptor/APDU fuzzer; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-153 DMA and IOMMU confinement

- **Invariant:** DMA and IOMMU confinement preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-13 Model-based testing; DM-20 Independent falsification; DM-20 Independent falsification before submission.
- **Harness:** emulator/simulator harness (Speculos-class) plus descriptor/APDU fuzzer; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-154 Firmware update signing

- **Invariant:** Firmware update signing preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-14 Metamorphic testing; DM-01 Invariant analysis; DM-20 Independent falsification before submission.
- **Harness:** emulator/simulator harness (Speculos-class) plus descriptor/APDU fuzzer; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-155 Secure-boot chain

- **Invariant:** Secure-boot chain preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-15 Concurrency testing; DM-02 State-machine modelling; DM-20 Independent falsification before submission.
- **Harness:** emulator/simulator harness (Speculos-class) plus descriptor/APDU fuzzer; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-156 Timing side channels

- **Invariant:** Timing side channels preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-16 Regression/incomplete-fix analysis; DM-03 Differential testing; DM-20 Independent falsification before submission.
- **Harness:** emulator/simulator harness (Speculos-class) plus descriptor/APDU fuzzer; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-157 Device attestation

- **Invariant:** Device attestation preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-17 Cross-platform verification; DM-04 Property-based testing; DM-20 Independent falsification before submission.
- **Harness:** emulator/simulator harness (Speculos-class) plus descriptor/APDU fuzzer; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-158 Accelerator scheduler fairness

- **Invariant:** Accelerator scheduler fairness preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-18 Configuration testing; DM-05 Stateful fuzzing; DM-20 Independent falsification before submission.
- **Harness:** emulator/simulator harness (Speculos-class) plus descriptor/APDU fuzzer; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-159 Driver ioctl validation

- **Invariant:** Driver ioctl validation preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-19 Resource lifecycle analysis; DM-06 Coverage-guided fuzzing; DM-20 Independent falsification before submission.
- **Harness:** emulator/simulator harness (Speculos-class) plus descriptor/APDU fuzzer; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
### SR-160 Clear-signing display integrity

- **Invariant:** Clear-signing display integrity preserves its security guarantee across every interface, lifecycle transition, configuration, and failure mode; no actor gains authority, data, or value beyond policy through this surface.
- **Methodology:** DM-20 Independent falsification; DM-07 Fault injection; DM-20 Independent falsification before submission.
- **Harness:** emulator/simulator harness (Speculos-class) plus descriptor/APDU fuzzer; controlled test data, pinned revisions, executable invariant oracle, minimized failing case.
- **Kill criteria:** documented intended behaviour with no security consequence; requires already-privileged actor with equivalent authority; non-default unsafe configuration the vendor explicitly warns against; duplicate root cause already disclosed; impact depends on a second unproven vendor-controlled precondition.
- **Evidence:** architecture/trust-boundary note, source locations, reproduction on clean baseline, affected versions, negative results and disproven variants recorded.
