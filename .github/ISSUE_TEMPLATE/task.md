---
name: Task
about: Work for an agent or a person. Say what done looks like, not which steps to take.
---

<!--
Shape tested in an internal experiment: task + guardrails + exit criteria beat a numbered
step list on every hidden check (redaction 13.7 vs 7 of 15 shapes caught;
report hardening 3.7 vs 0 of 5 bad inputs refused). Step lists get exactly the
listed steps and stop. Write the outcome; leave the method to whoever does it.
-->

## Task

<!-- What should be true afterwards, and why it matters. One paragraph. -->

## Prior art

<!-- Technical work only (a protocol client, adapter, parser, crypto/auth flow,
format converter): what existing libraries, projects or forks already do this,
and whether we use, borrow from, or reject each, and why. Search before
building. Skip for opinionated product behaviour (policies, voice, gating),
which is ours by design. -->

-

## Guardrails

<!-- What must not change or break: interfaces to keep, things not to run
(paid APIs, deploys), where not to push, what not to touch. -->

-

## Done when

<!-- Observable exit criteria. Name the KIND of result required, and what to do
when it cannot be achieved (e.g. "fails loudly instead of printing a wrong
number"). Each line should be checkable by someone other than the author. -->

-

## Verification

<!-- Who or what checks it independently: the repo's test suite, a CI gate, a
cross-provider review (internal finding: self-written checks did not catch the defects
that mattered; independent review did). -->

-
