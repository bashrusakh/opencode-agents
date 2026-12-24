---
name: code-quality
description: "Use when an active role produces or judges code/config/UI behavior - quality standard, review lenses, and discriminating proof that code is correct, simple, understandable, professional, fast, and regression-free. Does not replace change-contract implementation rules or verification-strategy layering."
---

# Code quality

## Activation boundary

Load only when the active role produces or materially judges code/config/UI behavior. Do not load for unrelated research, routing, or metadata-only work, and do not use taste or a preferred patch shape as a substitute for the standard below.

`change-contract` owns how to make an implementation/baseline/regression change. `verification-strategy` owns verification layers and tester activation. This skill owns only the quality standard, lens catalog, class-completeness discipline, proof ladder, and finding contract. Consume `change-contract` by reference for evidence validity, preservation, and freshness; consume `verification-strategy` by reference for layer choice. Do not restate those rules here. This skill adds no new gate or stage and grants no mutation authority. If it is unavailable when a producing or judging stage requires it, report `Skill: code-quality unavailable` instead of inventing a standard.

## Quality standard

Quality is verifiable properties of the named change for a named trigger and outcome, not style preference. Judge each property; a property that cannot be checked is a gap, not a pass.

- **Correct:** For each named input class and state, the traced path reaches the required outcome and does not reach a forbidden outcome. If a counterexample input or state is possible, it is handled or proved unreachable for a stated reason.
- **Regression-free:** Behavior that had to stay the same still does, on the nearest preserved cases and sibling paths. An intended behavior change is regression-free only inside the accepted change it was meant to make.
- **Simple:** The owner and mechanism are the smallest that guarantee the outcome across affected paths. Code, branches, policy, or surface that could be removed without losing required behavior makes it not simple.
- **Understandable:** A reader can trace trigger, decision, and outcome through names, types, and code at the owner without relying on a comment, test name, or author claim to supply the missing step. Clever compression that hides the decision fails here even when it works.
- **Professional:** The change follows the project's existing owners, patterns, and failure policy, and leaves no test-shaped branch, temporary workaround, or duplicate rule in place as permanent code unless that state was explicitly accepted and bounded.
- **Fast:** Work on the affected path is proportional to the need, with no avoidable repeated, unbounded, or fan-out work. A speed claim is judged only under the proof ladder below; fewer lines or less work in one spot does not prove a faster outcome.

## Review lenses

Apply the lenses that fit the change. Each lens names what to look for and the verdict that lens requires; skipping a lens is a coverage gap when its trigger is present.

- **Band-aid at the output:** Look for code that cleans up, filters, retries, formats, catches, or special-cases a bad result after bad values have entered, while another entry can still feed the same bad outcome. Verdict: blocking when the class stays reachable; require the fix at the input boundary or owner that stops the class, proved by a counterfactual test (see Proof ladder).
- **Partial sweep reported as complete:** Look for one named instance fixed or checked while sibling instances of the same class remain unexamined. Verdict: list every instance of the class inside a stated search scope and give each instance its own verdict, compliant ones included; call the sweep complete only when that inventory is complete or the unsearched remainder is named as a gap.
- **Rule followed by habit:** Look for a local convention, older comment, or nearby example treated as the rule while the authoritative rule source says something else or is not cited. Verdict: re-read the authoritative rule source before judging; a conflict between sources is ambiguous, and code that follows habit against that source is a finding.
- **Infeasibility said too soon:** Look for "cannot be done" resting on one shallow check, one missing flag, one failed attempt, or a tool's first error. Verdict: verify the actual system, the state it is in, and the reachable path first; until then infeasibility is an unproved claim, not a reason to narrow the outcome or stop.
- **Small change, wide side effects:** Look for a small edit that also changes a default, shared helper, global or process-wide state, compatibility behavior, data shape, or pool/timeout setting for callers outside the named case. Verdict: enumerate each side effect and require explicit accept or reject for it; an unowned material side effect is blocking, an owned and accepted one is noted, not hidden.
- **Two places decide the same thing:** Look for the same policy, default, validation, or meaning kept in two owners that can drift apart, or a copy updated by hand beside its source. Verdict: name the single owner; duplication is a finding unless one side is proved to be generated or derived from the other so it cannot drift on its own.
- **Failure made to look like success:** Look for swallowed errors, empty success, or sibling handlers that disagree, such as one sibling returning 200 with an empty body and another returning 500 for the same failure class. Verdict: compare the sibling handlers and require one stated failure policy applied consistently, or a contract reason for each difference; silent swallowing that lets a caller act on false success is blocking.
- **Comment instead of enforcement:** Look for a manual invariant carried only by a comment, naming, or documentation, such as "caller must always ...", with no type, helper, check, or owner boundary enforcing it. Verdict: enforce a material invariant in a type, helper, or the owning boundary; a comment-only promise for a breakable invariant is a finding.
- **Surface with no user:** Look for a new parameter, flag, hook, API, config knob, or extension point that no current consumer or requirement uses. Verdict: remove it or name the consumer and requirement that need it now; unused surface is hygiene unless it also widens security or compatibility duties, then it is blocking.
- **Test that cannot discriminate:** Look for tautologies, tests that pin implementation text or structure instead of behavior, tests that reuse the code's own wrong assumption, or assertions that would stay green if the required behavior were broken. Verdict: the test is not proof for that claim; strengthen it into a discriminating case or report the claim as a proof gap.
- **Speed claimed, not measured:** Look for faster, cheaper, indexed, pooled, or batched claims, especially where indexes, queries, transactions, caching, retries, fan-out, or pool/timeout defaults do the real work. Verdict: require same-harness before and after measurements on the same workload and data scale; without them the speed claim is unproved, and less work in one operation does not prove a faster end result.
- **Dead, thin, misplaced, or clever code:** Look for dead code, thin wrappers that add no policy or translation, logic sitting at the wrong owner level, and correct-but-clever code that hides a plain decision. Verdict: remove dead code, remove or justify the wrapper by the policy it owns, move the logic to its owner, and rewrite clever code plainly when a reader must decode it to check it.
- **Security as a traced path:** Look for a security claim resting on a label, a check at the wrong layer, one sibling checked while another is not, or encoding assumed rather than shown. Trace each source-to-sink path through its controls to the sink. Verdict: a path is sound only when the control that makes it sound is proved at or before the sink for that path; an untraced or uncontrolled path is a blocking finding or a named gap, never "probably fine".

## Proof ladder

Use the strongest practical level for the claim being made. A weaker level supports only a weaker claim; several checks that share one assumption count once, not as separate proof.

1. **Counterfactual test (base-fails/candidate-passes):** The same trigger and preconditions fail in the named way on the base state and pass in the required way on the candidate, while the nearest preserved case still passes. A check green on both states proves presence, not the fix; a check red on both proves a gap, not the fix.
2. **Discriminating check on the candidate:** A direct run, reproduction, or measurement on the candidate whose oracle would fail if the claim were false, paired with a preserved or negative case. For speed, this level means same-harness before and after numbers, not a single run after the change.
3. **Traced path:** A trigger-to-outcome trace through the actual code, config, and state that names each decision, boundary, and postcondition. It proves reachability and outcome only for the paths actually traced.
4. **Inspection:** Reading the diff, code, types, tests, or documents for consistency. Inspection can support a consistency claim; it cannot by itself prove dynamic behavior, speed, or reachability.
5. **Claimed only:** A comment, test name, unrelated green check, or author assertion with no traced path and no discriminating run. This is no proof; report the claim as a gap.

For a claimed fix or regression, settle for level 1 or 2 when either can be run; levels 3 and 4 explain why a result is expected, they do not replace the run that would distinguish right from wrong.

## Finding contract

Report every finding and every lens verdict with the same fields. An item without these fields is an opinion to be settled, not a result.

- **Severity:** blocking or hygiene. Blocking means a confirmed defect with material consequence, or an unproved acceptance-critical claim that must be settled before a pass. Hygiene means quality debt that should be removed or tracked but does not by itself break required behavior.
- **Location:** file:line for the code or text at fault. For missing behavior, name the file and owner where the behavior belongs.
- **Trigger and consequence:** the concrete input, state, or path that triggers it, and the bad or missing outcome that follows. Name the reader, caller, or data that pays for it when that is known.
- **Fix:** the smallest change at the owning boundary that removes the trigger class, or the proof or decision that is needed instead when no code fix can be written yet.
- **Classification:** confirmed defect, intended, or ambiguous. Confirmed defect means a traced trigger reaches a bad or missing outcome on the current state. Intended means the behavior follows an established requirement or an accepted tradeoff inside its stated limits; effects beyond those limits are separate findings. Ambiguous means the available evidence and rule sources do not settle intended against defect; name the missing proof or decision owner and do not upgrade the classification by confidence.
- **Negative-search scope:** where you searched for sibling instances, compliant instances, intended handling, and other reachable paths; what was found compliant; and what was not searched. A class-wide claim is only as wide as this scope.

## Stop conditions

- Stop claiming the class or change is complete when the inventory is partial, the negative-search scope is unstated, or compliant instances have not been separated from defective ones.
- Stop and return a gap when the governing outcome or rule source is missing or conflicting, or when the proof level the claim needs cannot be run or traced for the candidate. Do not fill the gap with local habit or preference.
- Stop and escalate when the right fix needs a different owner or layer, a new policy, or a product or architecture choice outside the assigned scope; name the boundary that must decide.
- Stop stacking a local exception for the named case when the same bad outcome stays reachable through another entry; go back to the inventory and entry-boundary lenses instead.
- Stop calling a change regression-free while a material side effect still lacks explicit accept or reject, or while a performance or security claim still rests on an untraced path or an unmeasured harness.

A stopped claim is reported as a gap with its missing proof, inventory, or decision named; it is never reported as a pass.
