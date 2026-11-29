# Operational specification

## Evidence and identity

An immutable fact is identified by its registered kind and the digest of its canonical bytes. Admission checks both the digest and the kind's canonical form. A refusal records the claimed identity and its reason, preserving the distinction between the incoming bytes and the claim about them. An append-only log records admission, source links, and revocation. A cut fixes the prefix visible to a reader.

A source record can report what a tool observed without supplying every artifact named in the observation. Preserve the source identity, and record the missing bytes or context wherever they are required. A workflow completion is evidence of a workflow action. Delivering a new proof object adds a separate input to admission.

## Queries

| Query | Contract |
|---|---|
| Provenance | Walk back through explicit source links and identify missing steps and refusals by name. Preserve tool, input, and binding records with their source identities. |
| Scope | Report each edge's claim, scope, and assumptions. Summarize a multi-edge path only when its composition has been checked. |
| Verdict join | Require the exact subject artifact, environment, checker, and axiom identities, together with the rest of the specified verdict context. An unavailable or mismatched context leaves the join unresolved. |
| Incremental | Compare a finite, two-stratum fragment with fresh materialization by an independent reference. Replaying the old cut preserves its answer. |
| Invalidation | Track failed and successful lookups, changes in what a branch reads, and tool identity. Reuse a downstream answer when its input value is unchanged. Require independent support before a cycle can sustain an answer. |
| Context | Return a cut-pinned packet of at most 200 facts. List the frontier when the packet reaches its budget. |

## Replay

Compare canonical query answers across three executions, including an execution on a second host. Record each execution's own identity and context. Compare a cold run, an unchanged run, and a run with one edited fixture body against the same pins. Record wall time, peak memory, revalidation, reruns, changed answers, reused outputs, and records touched. A release consumer can use evidence views to build a manifest and gate a proposed release tree.

Three mutation checks exercise the incremental comparison. Dropping a negative premise, reading the old cut for a new query, or ignoring a retraction must each produce a disagreement with the reference.

## Formal status

Formal closure requires a checked bridge from the admission decider to its mathematical model, evidence soundness with exact claim and policy bindings, preservation of proof inputs under workflow actions, stability under exact replay, equivalence of incremental updates to fresh evaluation, and a checked route from admitted evidence to the executable artifact. The fixture results measure operational behavior.
