# Project rules

These rules govern maintenance of this pack, not agent work in an installed target project. Apply them before editing; change them only by an explicit maintainer decision.

1. **Start from evidence.** Change instructions for an observed failure, demonstrated contradiction, or established requirement. Do not add rules for hypothetical problems already covered.
2. **Check current primary sources first.** Before changing an instruction or integration, check the relevant current developer documentation and upstream behavior. Before a release, refresh the tracked sources in the README. Record applicability and material differences; do not copy vendor advice blindly.
3. **One meaning, one owner.** Define each obligation once at the narrowest applicable layer. Within a document, remove any sentence or paragraph that repeats a rule without adding a condition, action, exception or consequence.
4. **Write concise semantic contracts.** Define the required outcome, decision criteria, evidence, constraints and stop conditions in plain English. Preserve the model's freedom to choose valid methods; prescribe procedures only where the contract requires them. Use stable terms and keep examples only when they distinguish a real case. Remove redundant explanations without losing meaning.
5. **Preserve contracts.** Simplify wording, not behavior. Preserve triggers, required actions, permissions, prohibitions, qualifiers, exceptions, verdicts and consequences. Obtain explicit authority for a behavioral or architectural change.
6. **Keep context proportional.** Load contracts only when needed. Do not create a new agent, skill, artifact, gate or fixed workflow stage to relocate prose or compensate for ordinary reasoning.
7. **Preserve independent evidence.** Keep caller and specialist responsibilities, clean independent judgment, mandatory review preflight and acceptance/publication boundaries. Do not convert a report, partial check or passing test into broader proof.
8. **Maintain one source of truth.** Documentation describes the actual current pack; link to canonical contracts rather than copying them. Keep vendor content intact except for authorized upstream synchronization or necessary documented integration patches.
9. **Remove proven waste.** Check actual consumers before deleting files, scripts or checks. Remove redundant wording and obsolete tooling, not unique protections. Do not invent eval scenarios, numerical limits or extra ceremonies without approval.
10. **Compare before and after.** Compare each logical change with its previous meaning and its callers/callees. Preserve previously allowed, required and blocked decisions, exceptions and model discretion in both directions. Maintain existing validation contracts; adjust wording-dependent checks without weakening their purpose. Report checks not run and unresolved differences.
11. **Finish transparently.** Keep an accumulated findings/disposition record, report all material results and limits, and use the repository PR/release workflow. Editorial completion is not behavioral proof or release readiness.

## Writing and reviewing Markdown

This standard covers the pack’s README and other maintained Markdown. In role and skill files, apply this standard to explanatory prose while preserving front matter, activation conditions and decision boundaries. Choose the patterns that fit the page. A short answer can stand alone.

### Start with the reader’s question

| Document | What readers should find first |
| --- | --- |
| README | What this pack does, who needs it and the shortest working path to a first result. Link to the full guides. |
| Guide | The outcome, prerequisites and how to choose a path. Put the common case first and separate alternatives where the steps diverge. |
| Reference or contract | Scope and a way to find the relevant term, setting or rule. Keep defaults, constraints, exceptions and examples beside the item they qualify. |
| Troubleshooting | The observable symptom, a check that distinguishes likely causes, the corrective action and how to confirm recovery. |
| Design note | The problem, the decision and its consequences. Follow with the trade-offs. |
| Change record | What changed, who is affected and any action they need to take. |

### Make the page easy to scan

- Give each section one job. Use headings that name the task or subject, short paragraphs for explanations and bullets for independent points.
- On long pages, group jump links by reader goal. Use compact tables for choices or lookups.
- Move rare cases and background below the main path, behind a link or into expandable details where supported.
- Number dependent steps. Put warnings before the risky action. Keep required decisions, safety limits and recovery prerequisites visible.
- Put copyable commands and configuration in language-tagged fences. State where to run them, mark placeholders and separate expected output from input. Give an observable success check.

For example, help readers choose between global and project-local installation. Put the effect on an existing `AGENTS.md` beside that choice.

### Review the rendered change

- Scan the opening and headings. Can you find the right task or rule without reading unrelated sections?
- Follow the changed path. Check that the reader can identify its limits, exceptions and expected result.
- Verify links, tables, nested lists and code blocks. Keep published anchors working when moving or renaming sections.
