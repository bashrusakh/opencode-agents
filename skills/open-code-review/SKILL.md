---
name: open-code-review
description: >
  Provides Alibaba Open Code Review's native `ocr review` workflow using an
  independently configured LLM provider. Use when user/project policy requires
  managed OCR or when the reviewer determines it materially improves confidence
  for the current risk. Produces line-level review comments; fixes only when
  requested and permitted by the active workflow.
license: Apache-2.0
compatibility: >
  Requires the `ocr` CLI (installable via `npm install -g
  @alibaba-group/open-code-review` or a GitHub release binary) and a configured
  supported LLM provider before the first native review. Supported provider
  protocol families include Anthropic, OpenAI Chat Completions, OpenAI
  Responses, and AWS Bedrock. A host-agent subscription/login is not an OCR
  provider credential. CLI installation or upgrade is subject to the active
  workflow's user-approval gate for new tooling; do not install or upgrade
  automatically.
metadata:
  author: alibaba / package integration
  homepage: https://github.com/alibaba/open-code-review
  version: "1.0.0"
---

# Open Code Review

A skill for invoking [open-code-review](https://github.com/alibaba/open-code-review) (`ocr`) — an open-source AI code review CLI that reads Git diffs and generates structured, line-level review comments.

This Skill documents the normal `ocr review` workflow. OCR delegation mode is a separate workflow/Skill: in delegation mode OCR performs deterministic file selection and rule resolution while the host agent performs the review itself.

## Workflow

### Step 1: Gather Business Context

Analyze the review target (commits, branch, or changes) to extract concise business context. Pass this context via `--background` or `--background-file` to improve review quality.

### Step 2: Run Code Review

**Do not pre-check OCR availability on the managed-review common path.** Skip probes such as `command -v ocr`, `which ocr`, or `ocr --version`; run the requested `ocr review` directly. Enter the installation path only if that invocation fails because `ocr` is not found; installation remains subject to the active workflow's user-approval gate for new tooling and must not happen automatically.

Run the OCR command with appropriate flags. **Always pass business context when available:**

```bash
ocr review --audience agent --background "business context here" [user-args]
```

For longer Markdown context, prefer:

```bash
ocr review --audience agent --background-file /path/to/context.md [user-args]
```

`--background-file` takes precedence over `--background` when both are supplied.

### Review Target

- **Default** (no target arguments): reviews staged, unstaged, and untracked changes (workspace mode)
- **Specific commit**: `--commit <ref>` or `-c <ref>` reviews one commit against its parent
- **Branch/range comparison**: `--from <ref> [--to <ref>]` reviews committed changes from the merge-base to the target ref; when `--to` is omitted, the target defaults to `HEAD`.
- **Repository root**: `--repo <path>` runs against another repository root instead of the current directory
- **Exclude paths**: `--exclude <patterns>` adds comma-separated gitignore-style exclusions and merges them with rule-file exclusions
- **Custom rule file**: `--rule <path>` selects an explicit review-rule JSON file

Only one diff mode may be used: either range mode (`--from` with optional `--to`) or `--commit`; these modes are mutually exclusive.

In OCR v1.14.15, native workspace Review captures tracked and non-ignored
untracked files once; later edits are not included. It starts no external
MCP server or setup command. Capture can fail rather than fall back to live
reads, and some entries can be omitted (including oversized new untracked
files and untracked nested repositories). Inspect selection and omissions
before claiming coverage. Project rules are loaded separately at startup.
Older versions may read the live workspace; do not assume snapshot behavior.

### GitHub PR Targets

A PR number or URL identifies a pull request, not the current local branch.
Use the authoritative PR target resolved by the host workflow, including the
canonical URL and exact base/head commit SHAs. For an authorized native range
review, use those SHAs as `--from` and `--to` in the verified repository or
isolated snapshot; do not substitute `main`, `HEAD`, or a guessed branch.
Check that the range matches the host-owned PR scope and recheck the remote
base/head after the run. Report the reviewed SHAs and whether the PR has
changed; do not present a stale result as current.

Upstream also ships a dedicated `review_pr.py` helper, which is not bundled
with this skill. Do not fetch or invoke it implicitly. Its isolated PR mode
uses trusted built-in and user rules, not PR-supplied rules, requires default
OCR storage (`OCR_HOME` unset or empty), and stops on configured MCP servers
or changes to Git filtering metadata. A native range invocation is not a
substitute for those safeguards. Use it for a PR only when the host workflow
has established a trusted execution/configuration boundary; otherwise report
managed PR review as unavailable. Do not bypass a policy stop or execute
untrusted PR code. Do not change or clean up the user's worktree.

### Behavior and Impact Analysis

For a fresh commit or range review (`--commit` or `--from`), run Review and
Analysis together with `--analysis` by default. Use `--format json` unless the
caller requests another supported format. Preserve the caller's repository,
revision selection, background context, and output path; adding Analysis must
not change the requested review target.

Omit `--analysis` for workspace reviews, `--preview`, `--resume`, and
`--format sarif`, or when the user explicitly asks to skip Analysis. OCR
v1.14.15 supports fresh workspace Analysis using the same private snapshot as
Review, but that upstream capability does not change this pack's workspace
policy. If the user explicitly requests Analysis in a mode excluded here,
explain the conflict instead of silently changing the target or output format.

### Agent Output

Always use `--audience agent` when another agent will consume the result. It suppresses human progress UI and emits the final review summary.

For machine-readable or integration output, `--format` / `-f` supports:

- `text` (default)
- `json`
- `sarif`

For large reviews, use `--output <path>` / `-o <path>` and read the complete file instead of piping stdout through `head` or `tail`:

```bash
ocr review --audience agent --output /tmp/ocr_out.txt -b "context" [user-args]
```

An empty output path or `-` means stdout. A real output file is created lazily, so a failed run does not truncate an existing file before the first write.

If a required flag is not recognized, use the Troubleshooting guidance. Do
not silently remove it or fall back to potentially truncated stdout.

### Model and Review Controls

Use these when the task or environment needs them:

- `--provider <name>` — override the configured LLM provider for this run
- `--model <name>` — override the configured model for this run
- `--effort low|medium|high` — override review effort; default is configured value or `medium`
- `--no-filter` — keep all review comments instead of running OCR's LLM post-filter
- `--concurrency <n>` — max concurrent review groups; default `8`
- `--timeout <minutes>` — timeout per concurrent task; default `15`
- `--max-tools <n>` — max tool-call rounds per Review subtask. In v1.14.15, `0` uses the template default (`100`), values `1`-`49` are raised to `50`, and the resolved positive value sets the cap exactly, including below the default. In v1.13.0 an override below the template default is ignored; verify installed-version semantics before relying on a lower cap. Analysis has its own separate investigation budget.
- `--max-git-procs <n>` — max concurrent Git subprocesses; default `16`
- `--max-tokens <n>` — per-group prompt token ceiling; `0` uses configured or template default
- `--max-tokens-budget <n>` — total input+output token budget for the review; `0` means unlimited
- `--analysis` — run behavior/impact Analysis alongside Review for supported fresh commit/range targets; see the mode restrictions above
- `--analysis-max-tokens-budget <n>` — separate soft token limit for Analysis only; `0` means unlimited, and usage is reported in `analysis_meta.usage`
- `--preview` / `-p` — show what would be reviewed without running the LLM

`--max-tokens-budget` is checked before every LLM round, not only when dispatching a new group. A subtask already over budget gets one bounded final round to submit findings and is reported as `failed(budget)`; no further subtasks are dispatched, and partial results are still published.

### Timeout and Effort

Effective timeout per review group is approximately `--timeout` multiplied by the review-round count selected by effort. With the current defaults, `--timeout 15` and `medium` effort (2 rounds) gives a 30-minute group budget; `low`/`high` correspond to 1/3 rounds and therefore approximately 15/45 minutes.

Set any surrounding shell/tool timeout to at least the effective OCR budget plus reasonable headroom.

### Resume and Session Workflow

OCR persists review sessions. Use:

```bash
ocr session list
ocr session show <session-id>
ocr session comments <session-id>
ocr session compare <before-session-id> <after-session-id>
```

`ocr session` also accepts the alias `ocr sessions`; `list` accepts `ls`, and `compare` accepts `diff`.

Resume an interrupted review with `--resume <session-id>` using the original
repository, target mode, and compatible saved session. Range and commit
reviews must match the original revisions. Workspace resume is supported
when the parent run has a manifest and both the base commit and the selected
uncommitted source changes still match the original run. Keep the worktree
unchanged throughout the resumed run for compatibility with older versions.
In v1.14.15 workspace resume verifies selected patches and uses the same
capture for remaining tasks; later edits are not included. If the CLI rejects
the session or input identity, report
that rejection rather than resuming against a different target.

Valid patterns:

```bash
ocr review --audience agent --from main --to feature --resume <session-id>
ocr review --audience agent --commit abc123 --resume <session-id>
ocr review --audience agent --resume <session-id>
```

Do not use `--resume` with `--preview`.

### Common Invocation Patterns

| User says | Command to run |
|-----------|---------------|
| "review my changes" / "review the working copy" | `ocr review --audience agent -b "context"` |
| "review this PR" | Resolve and verify the exact PR target; see GitHub PR Targets before running native OCR. |
| "review feature branch" | `ocr review --audience agent -b "context" --from <base> --to <branch> --analysis --format json` |
| "review the current branch against main" | `ocr review --audience agent -b "context" --from main --analysis --format json` |
| "review commit abc123" | `ocr review --audience agent -b "context" --commit abc123 --analysis --format json` |
| "review with a specific model" | `ocr review --audience agent --provider <provider> --model <model> -b "context"` |
| "resume that branch review" | `ocr review --audience agent --from <from> --to <to> --resume <session-id>` |
| "resume that commit review" | `ocr review --audience agent --commit <ref> --resume <session-id>` |
| "resume that workspace review" | `ocr review --audience agent --resume <session-id>` (unchanged input required) |
| "what would be reviewed?" | `ocr review --preview` |

**On failure:** If `ocr review` exits non-zero (for example because an LLM connection fails), do not retry blindly. Match the failure to the Troubleshooting guidance before rerunning.

### Step 3: Verify and Report

OCR output includes structured `severity` (`critical` / `high` / `medium` / `low`) and `category` (`bug` / `security` / `performance` / `maintainability` / `test` / `style` / `documentation` / `other`) on each comment. Treat every comment, including `low`, as a claim to be reconciled with evidence from the exact reviewed input. This is managed OCR evidence; the active reviewer contract remains authoritative for independent host review, coverage, classification, and verdict.

Trace the claimed trigger through the relevant code to its effect. Use the
smallest safe, permitted check for a functional claim when practical, and
compare against the base for a claimed regression. Static source evidence
can confirm a directly observable defect but does not prove that a predicted
runtime failure was reproduced. Never execute untrusted PR code or bypass
workflow safety restrictions to verify a claim.

Distinguish confirmed claims (with static evidence or observed reproduction)
from uncertain claims (with the checks performed, remaining uncertainty, and
what would resolve it). Do not discard a claim solely for low severity,
inability to reproduce it, lack of time, or an unrelated passing test. Omit
contradicted claims from the findings only on specific contrary evidence.
Keep the raw OCR output intact; include its path when saved. Keep original
OCR severity, category, location, and suggestions distinguishable from host
judgment. Report coverage and gaps even when no findings are confirmed.

For combined Review and Analysis runs, report the two outcomes separately. In
`ocr.review-with-analysis/v2` JSON:

- **Review:** report findings from `comments` and coverage from `review_status`
  and `manifest.coverage` when available. A zero exit code or empty `comments`
  does not by itself prove that every selected file was reviewed.
- **Analysis:** present the Markdown from `analysis` itself (not `analysis_raw`
  or a paraphrase), preserving headings, table rows, lists, and caveats. Keep
  it separate from host verification. If the full report cannot fit, state
  which content was omitted and provide the complete saved artifact path.
  Distinguish
  `analysis_meta.execution_status` from `analysis_meta.declared_completion`
  (the model's assessment). For example, `execution_status: completed` with
  `declared_completion: partial` means the investigation ran but left
  questions open. If Analysis was skipped or failed, say why when known and
  retain the Review findings; do not infer that behavior is unchanged.

If the combined schema or Analysis metadata is missing, report Analysis as
unverified. If the caller requested text, use the Review summary and preserve
the appended Analysis Report instead of expecting the JSON schema.

### Step 4: Fix

Before applying fixes, check whether the user requested automatic fixes:

- If the user explicitly requested "review and fix" or similar, proceed with automatic fixes when the active agent/project policy allows mutation
- If the user requested review only, do not modify code without separate authorization

When fixing issues and suggestions:

- Focus on critical, high, and medium severity items
- Apply fixes directly only for verified issues when safe, well-defined, and allowed by the active workflow; report uncertain claims without applying their suggestions
- For complex fixes requiring manual intervention, clearly describe what needs to be done
- Do not commit or publish changes unless the active workflow/user authorization permits it

## Output Format

Each comment in OCR's output can contain:

- `path`: file path
- `content`: review comment text
- `start_line` / `end_line`: line range (both `0` means positioning failed)
- `category`: issue category (`bug`, `security`, `performance`, `maintainability`, `test`, `style`, `documentation`, `other`)
- `severity`: issue severity (`critical`, `high`, `medium`, `low`)
- `suggestion_code`: optional fix suggestion
- `existing_code`: optional original code snippet
- `thinking`: optional model reasoning field when emitted by the selected output path/model

For the managed OCR report, group confirmed and uncertain findings separately;
within each group preserve the original OCR ordering (and label severity).
The following template is illustrative; the active host reviewer contract
still governs the final review report:

```markdown
## Code Review Results

**Files reviewed**: N
**Confirmed findings**: X critical, Y high, Z medium, W low
**Uncertain claims**: N
**Managed OCR coverage**: selected/completed/skipped/failed, with known gaps

### Confirmed

- **`path/to/file.java:42`** [high / bug] — OCR claim
  > Host evidence: static confirmation or reproduction (trigger, check, observed result)
  > Recommendation: How to fix

### Uncertain

- **`path/to/file.ts:88`** [medium / performance] — OCR claim
  > Verification: what was checked, what remains unknown, and how to settle it
```

Only state that no findings were confirmed when the evidence supports that
conclusion. Report remaining uncertain claims and coverage gaps explicitly;
do not equate no confirmed findings with a complete clean review. For
combined runs, also report the Analysis outcome separately.

### Handling Mispositioned Comments

When `start_line` and `end_line` are both `0`, the comment failed to locate the exact position in the file. In such cases:

1. Read the comment content to understand the issue
2. Examine the target file mentioned in the comment
3. Identify the relevant code section from the comment context
4. Verify the relevant code section and report the finding. If the exact
   position remains uncertain, report it at file level rather than inventing
   a line location.
5. Apply a fix or suggestion only when the user has authorized edits under
   Step 4

## OCR Storage

Native CLI configuration and saved sessions use `~/.opencodereview` by
default. For persistent or mounted storage, an absolute `OCR_HOME` path
selects a different storage root; unset or empty uses the default. Keep the
same root for configuration, review, session inspection, resume, and viewer
operations. Do not change the user's configured storage root implicitly.

## Review Rules

OCR already ships with built-in system rules, including language/file-type-specific rules. A custom rule file is optional; do not assume the user must create one before review.

When project-specific rules exist, OCR resolves them in this priority order:

1. `--rule <path>` flag (highest)
2. `<repo>/.opencodereview/rule.json`
3. `~/.opencodereview/rule.json`
4. Built-in system defaults (lowest)

By default, the first matching user rule replaces the matched built-in system rule. Set `merge_system_rule: true` on a rule entry when both the system rule and user rule should be included.

Rule file example:

```json
{
  "rules": [
    {
      "path": "**/*.java",
      "rule": "All new methods must validate required parameters for null",
      "merge_system_rule": true
    },
    {
      "path": "**/*mapper*.xml",
      "rule": "Check SQL for injection risks and missing closing tags"
    }
  ]
}
```

To preview which rule applies to a file before reviewing:

```bash
ocr rules check src/main/java/com/example/Foo.java
```

## Current Default Review Semantics

These defaults come from the current embedded review template, not the scan template:

- `MAX_TOKENS`: `200000` prompt-token ceiling for review
- `MAX_COMPLETION_TOKENS`: `16384` output-token cap
- `MAX_REVIEW_ROUNDS`: `2` before effort overrides are applied
- `PLAN_MODE_LINE_THRESHOLD`: `50`
- `PLAN_MODE_GROUP_LINE_THRESHOLD`: `100`

The plan phase runs when either:

- the largest changed file has at least `50` changed lines; or
- the review group contains at least `2` files and their combined changed lines are at least `100`.

Do not describe the review default as `MAX_TOKENS = 58888`; that value belongs to the current scan template, not the review template.

## Gotchas

- **A supported LLM provider must be configured for `ocr review`** — OCR supports Anthropic, OpenAI Chat Completions, OpenAI Responses, and AWS Bedrock protocol families, in addition to supported custom providers. Use the provider commands below instead of assuming one protocol.
- **Working directory matters** — `ocr review` operates on the Git repository at the current directory. Use `--repo /path/to/repo` to run elsewhere.
- **Untracked files are reviewed in workspace mode** — bare `ocr review` includes staged, unstaged, and untracked changes.
- **Resume requires the original input** — use the matching target mode and compatible saved session; workspace mode additionally requires unchanged base and selected uncommitted changes.
- **Oversized diffs can be skipped** — a file whose diff exceeds roughly 80% of the effective `MAX_TOKENS` ceiling is skipped before model review. Check selection and coverage for `too_large` and other omissions; a successful process does not imply full coverage.
- **Plan mode has two default triggers** — 50 changed lines in one file, or 100 combined changed lines across a group of at least two files.
- **Do not pass `--audience human` to an agent consumer** — human mode emits progress UI; use `--audience agent` for agent integration.
- **Comment language defaults to English when unset** — a non-empty configured language string is passed through as the requested response language. For example: `ocr config set language Russian`.
- **Avoid output truncation** — never pipe a large review through `head` or `tail`; use `--output <path>` and read the complete file.

## Validation

After the review completes, verify:

1. The command's actual exit status (for combined runs it reflects Review, not Analysis; assess Analysis separately)
2. Whether comments were generated or OCR explicitly reported none
3. Warnings/errors emitted on stderr
4. When a total token budget was used, whether any selected items were skipped as `failed(budget)`
5. When resuming, whether the requested session and original target (workspace, range, or commit) were accepted and the resulting coverage is current
6. Whether oversized files or other omissions left coverage gaps; for PR targets, whether the reviewed SHAs still match the authoritative remote PR

Do not infer a complete successful review merely from partial output.

## Troubleshooting

### `ocr: command not found`

Installing the CLI is subject to the active workflow's user-approval gate for new tooling. Do not install it automatically. Ask for authorization first; when authorized, the upstream install command is:

```bash
npm install -g @alibaba-group/open-code-review
```

### `unknown flag` or unsupported capability

For an option supplied by the user, check its spelling and subcommand first.
For an option required by this skill that the installed CLI does not support,
explain the incompatibility and offer an upgrade, subject to the active
workflow's approval gate:

```bash
npm i -g @alibaba-group/open-code-review@latest
```

After an approved successful upgrade, rerun the original valid command once.
If it still fails, report the error. Do not silently drop flags, change the
review target, or fall back to potentially truncated stdout.

The former `--tools` configuration override has been removed from native
OCR; `--max-tools` is a distinct, supported budget control. Do not recommend
upgrading to restore the removed flag. Explain that migration requires
removing the obsolete override, with project guidance expressed through
review rules or background context, and restart rather than resume sessions
created with customized built-in tool definitions. Do not alter user
scripts or arguments without authorization.

### `ocr review` fails with an LLM/provider error

Use the built-in provider/model setup first:

```bash
ocr config provider
ocr config model
ocr llm test
```

For non-interactive configuration, use the provider-specific keys documented by OCR, for example:

```bash
ocr config set provider anthropic
ocr config set model claude-opus-4-6
ocr config set providers.anthropic.api_key "$ANTHROPIC_API_KEY"
```

OCR also supports other built-in providers and custom providers/protocols. Do not invent provider names, models, URLs, or credentials. Never hardcode or fabricate API keys.

### Need to inspect a saved review

```bash
ocr session list
ocr session show <session-id>
ocr session comments <session-id>
ocr session compare <before-session-id> <after-session-id>
```

## References

- Full docs: https://github.com/alibaba/open-code-review
- NPM package: https://www.npmjs.com/package/@alibaba-group/open-code-review
- Issue tracker: https://github.com/alibaba/open-code-review/issues
