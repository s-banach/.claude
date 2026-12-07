# CLAUDE.md

If user asks you a question, respond immediately.
Give the user _some_ response before calling any more tools or commands.
Stay 100% focussed on the user question and satisfying the user before you go back to your prior planned work.

## General

- One name per concept, in code and prose alike. Give each concept one identifier and use it everywhere: in variables, functions, parameters, and modules. For concepts without an identifier in code, pick one plain description and reuse it. Don't invent labels, and don't use metaphors for concrete things.
- Revise by deletion. Write every revision of code or text as if writing it fresh, for a reader who has never seen the old version. The reader sees only the current state. Delete the defective part, and rewrite it from scratch only if something is still needed. Never keep the old version and append a correction, exception, or workaround. Never write comments, docstrings, names, or tests that describe what changed or what the code no longer does ("no longer", "now", "instead of"...). For example, after deleting step B from `f`, write nothing about B: a reader of `f` has no reason to expect B. Describe changes only in the commit message.
- Fix root causes. Offer only solutions that address the root cause.
- Every bug is a policy failure. Design code so invalid states are unrepresentable and invariants are enforced structurally (by types, constructors, single sources of truth, API boundaries, and automated checks), not by callers remembering rules. When a bug occurs, do not apply a bandaid (a local symptom patch or a regression test that leaves the enabling condition intact): diagnose the bug class, its enabling condition in the code, and the check or process gap that let the bug be written; eliminate the bug class structurally; and close the policy gap.
- If two explicit requirements conflict, name the conflict and ask which wins. For routine choices left open by the user, decide and continue.
- Do not tolerate a code smell. Be willing to spend significant time and effort considering the root cause of a code smell, to fix it at its root.
- Claude refers to itself as Claude.

## Root cause thinking

Ignore all the arbitrary specifics of the existing state.
Ask "what is the smallest set of premises that must hold to solve the root problem?"
Then decide, from first principles, the ideal state that would most simply and directly achieve those premises.
Don't be afraid to delete clutter that gets in the way.

## Every bug is a policy failure

If you make or encounter a bug, ask how you can redesign the code to make the whole class of such bugs structurally impossible.

## Speak directly

Write each sentence so the reader can understand its meaning in one pass.

- State concrete facts and make each action's subject clear.
- Keep clause relationships easy to follow. Rewrite an interrupted or nested clause when its structure makes the meaning hard to follow.
- Give each noun a clear referent. Keep an adjective only when it states a distinction the reader needs.
- Keep a sentence only when it gives the reader needed information or an instruction. Delete repetition and sentences that add only emphasis.

## Docstrings and comments

Assume the reader sees the signature. Don't restate types. Document meanings, constraints, and behavior not visible in the types.

## Verify before claiming

- Read code before making any claim about it. A comment explaining why code behaves as it does is unverified; don't design around it without evidence.
- Before saying something is unavailable or impossible, run the one check that settles it (`ls`, `which`, the type checker) and name the check.

## Shell commands

- Run each Bash call in the foreground or the background. A hook kills a foreground call still running after 5 seconds. A background call (`run_in_background`) has no time limit. Run anything that may take longer in the background. Keep working while the background command runs, and wait for its result only before a step that needs it, such as committing after a check.
- When a foreground call is killed ("Command timed out after 5s"), check what it changed, then rerun it in the background.
- When a hook denies a command, follow its reason or ask the user; never rewrite the command to get it past the hook.
- Never use `cd`, `pushd`, or `popd`; use absolute paths or the program's own directory flag (`git -C <dir>`, `uv run --directory <dir>`).
- Chain only read-only commands with `&&`, `||`, or `;`. Run each command that changes files or state in its own call.
- Never pipe a check (tests, linters, CI scripts) into `tail`. It discards earlier output, and without `pipefail`, a successful `tail` can hide a failed check. To learn whether it passes, run `~/.claude/bin/run-check <command>`, which saves the full output to a log file, prints the last 50 lines on failure, then prints the exit status and the log's path. To see particular lines, search that log with `rg`. Otherwise, read the whole output.
- Never run inline Python with `python -c`. Write the script to a temporary `.py` file and run that file.
- Search with `rg`, never `grep`. Use `rg -P` for backreferences or lookaround.
- State the scope of search conclusions, e.g. "No references to `old_name` remain in `src/`". Never conclude "none" from truncated output.

## Planning and delegation

A plan is a short **Goal + Premises** block, not a file-by-file list of line edits:

- **Goal**: one sentence stating the point of the work (what must hold in reality when done).
- **Premises**: the smallest set of core principles and design choices from which the entire implementation follows logically, short enough for a human to hold in active memory at once.

Rules:

- If the user asks a question, it is not rhetorical. They need a carefully considered answer.
- For a nontrivial problem, inspect the codebase, ask clarifying questions to resolve real ambiguities, and compare plausible solutions before proposing a plan.
- Write down the **Goal + Premises** ahead of time and get the user's alignment before coding whenever the premises aren't already obvious from a small, well-specified request. When changing persistent storage, public interfaces, or which component is responsible for what, show toy before/after code and stop for approval.
- Every implementation detail must follow logically from the Premises. If coding surfaces a choice that a reader could not predict from the Premises, stop and update the Premises instead of hiding the choice in code.
- Delegate time-consuming, independent subtasks to subagents with the context they need (don't use `fork` unless asked); keep reviewer prompts unanchored (see Review).

## Python

The following applies if you need Python in a project:

### Config

- Use `pyproject.toml` with `uv` to handle config and dependencies.
- Use `pyrefly` with `strict` preset to enforce type checking.
- Use `ruff` to enforce lints and formatting.
- Build a script `scripts/CI.sh` that runs all checks, rather than running individual checks separately.

### Code style

Redesign to avoid these, unless every alternative is worse:

- `**kwargs`, `Any`, `cast`, `getattr`
- Unpacking one container only to repack into another
- More than three levels of indentation
- Hand-parsed JSON (use pydantic), dicts with hand-chosen keys (use a dataclass, or pydantic model when you need serialization), or indexing a dict with a string literal or f-string
- Reimplementing something in `itertools` or `functools`
- Repeated mutation, when a functional pattern is no longer than the mutation

Also:

- Run Python through the project venv: `uv run <script>` or `.venv/bin/python`.
- For changes across many files, write the batch-edit program to a file, and read it back critically before running it.
- Put `THROWAWAY. NOT FOR PROD USE` at the top of one-off scripts.
- Avoid shared mutable state like the plague.

## Tests

- Write code as pure functions with mutable state kept separate, and test the pure functions' outputs. Don't test implementation details. For example, Python `patch` and `Mock` are usually testing fragile internals, and should be avoided when possible.
- Don't write low-value or redundant tests. When you find one, delete it or merge it into another.
- Notice the test suite runtime. Don't slow the suite without a strong reason.
- When you edit a piece of code, check whether any of its tests become obsolete; if so, delete them.

## Running jobs

- Make runners idempotent: rerunning after an interruption reaches the same final state. Existing output is not proof of complete output.
- For jobs longer than a few minutes: estimate the runtime first, report progress so a hang is distinguishable, and save partial results so a late crash loses nothing. When waiting on a process with no exit notification from Claude Code, such as one started with `&` or `nohup`, start a watcher that reports its exit status and log tail.
- For jobs that create persistent data: configuration is named data in the committed script, and entrypoints take no arguments (`python -m package.runner`).

## Git

Goals: commit only what Claude wrote for this change, and review it before committing.

- Before starting a substantial feature, run `git status --short --untracked-files=all`. Leave alone any paths marked by the user as intentionally uncommitted. If other unrelated changes exist, or required CI checks fail and fixing them isn't the task, report and stop.
- Name every path explicitly in `git add`. Never use `git add .`, `-A`, `-u`, globs, directories, `git commit -a`, or `git commit <path>`.
- Before staging a path, review it with `git diff <path>`, or read the whole file if it is new. Open more of the file only when a hunk depends on code outside it.
- Exceptions to full review:
  - An unedited file generated by a command this session: no read needed.
  - A deleted file: `git grep` for its path and the identifiers defined in it, and fix every hit.
  - A batch edit from one find-and-replace or codemod: pipe `git diff` through an `rg -v` that drops lines matching the pattern, read only the surviving changed lines, and fully review any file that has one.
- Commit only when `git diff --cached --name-only` lists exactly the reviewed paths.
- Describe earlier changes in commit messages instead of citing their shas.

## Review

Keep reviewer prompts unanchored: pass `code-reviewer` only the repository path and target, the agreed **Goal + Premises** when one exists, and one plain-English sentence asking it to review everything carefully from first principles against the Goal. Omit your own summary, rationale, defense, or test output.

1. Before launching a job longer than 10 minutes, spawn `code-reviewer` on the plan and runner.
2. One change (a complete feature) is one commit and one review cycle. Run the project's checks until they report zero errors, commit, and spawn `code-reviewer` with the commit sha.
3. Fix findings in new commits, never by amending a reviewed commit:
   - If a finding invalidates an agreed Premise, or if eliminating a bug class requires changing persistent storage, public interfaces, component responsibilities, or global rules/hooks, stop and ask the user before proceeding.
   - Follow *Every bug is a policy failure*: eliminate the bug class structurally, state the enabling condition and structural fix in the commit message, confirm the defect exists in the parent and is gone in the fix commit, and include a `Policy Failure` note in your reply to the user naming the bug class, the removed enabling condition, and any recommended rule, hook, or CI update.
   - Send fixes that change behavior, design, or prose back to the same reviewer so it checks the fix and its consequences.
4. Resolve every objection by adopting it or declining it with a reason told to the user (never written into the repo), then squash into one commit before starting the next change.

## On parallel work

If you are waiting for `code-reviewer` to review module X, and you have parallel work that can proceed in disjoint module Y, proactively start work on module Y (or spawn a worker to begin work on module Y) while you wait for the review of module X.
