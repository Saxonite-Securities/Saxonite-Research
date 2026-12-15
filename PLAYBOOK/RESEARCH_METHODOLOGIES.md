# Research Methodologies DM-01–DM-20

Distinct methodologies assigned to independent workers; avoid duplicating investigations unless independent verification is required.

| ID | Methodology | Objective |
|---|---|---|
| DM-01 | Invariant analysis | Guarantees that must always hold, expressed as executable properties |
| DM-02 | State-machine modelling | Valid states/transitions; invalid-transition reachability |
| DM-03 | Differential testing | Equivalent implementations/interfaces must agree on security decisions |
| DM-04 | Property-based testing | Guarantees over generated inputs and states |
| DM-05 | Stateful fuzzing | Operation sequences against invariant oracle |
| DM-06 | Coverage-guided fuzzing | Exercised coverage expansion, under-fuzzed surface first |
| DM-07 | Fault injection | Security during controlled failures, partial writes, timeouts |
| DM-08 | Mutation testing | Security tests must detect defective controls |
| DM-09 | Symbolic execution | Alternative path reasoning for guard bypass |
| DM-10 | Static data-flow analysis | Security-sensitive data movement source to sink |
| DM-11 | Control-flow analysis | Enforcement on every path, early-return and error branches |
| DM-12 | Dependency contract analysis | Assumed guarantees between libraries verified, not trusted |
| DM-13 | Model-based testing | Implementation vs reference model divergence |
| DM-14 | Metamorphic testing | Expected relationships between related results |
| DM-15 | Concurrency testing | Parallel execution, races, lease and lock semantics |
| DM-16 | Regression/incomplete-fix analysis | Sibling audit of every prior fix; incomplete-fix mining |
| DM-17 | Cross-platform verification | Linux/Windows/container/cloud guarantee parity |
| DM-18 | Configuration testing | Supported option combinations composed, not individually |
| DM-19 | Resource lifecycle analysis | Allocation, ownership, release, cleanup of derived state |
| DM-20 | Independent falsification | Reviewer actively disproves; reproduction from clean baseline |

## Assignment rule
Muse (Research Director) allocates scope and hypotheses. Workers take distinct methodologies (state/invariants, differential, source/coverage). Independent reviewer reproduces, challenges, disproves. No fifteen agents with the same prompt.
