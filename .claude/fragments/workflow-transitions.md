<!-- Canonical source: ~/Sites/app-factory/factory/.claude/fragments/. bootstrap.sh
     COPIES this file into each app repo's .claude/fragments/, where the app's
     CLAUDE.md imports it. Edit the factory copy, never an app's copy: an app's copy
     is overwritten on the next bootstrap, and `bootstrap.sh --check` reports drift. -->

## Workflow transitions

Work in App Factory runs in four stages, **one stage per session**:

> `/af-plan <issue>` → `/af-execute <issue>` → `/af-settle <pr>` → `/af-qa <issue>`

**Calling the launcher.** Run `af_launch.sh` as the whole command: nothing chained
before or after it, no pipe, no `; echo $?`. On a third-party profile it runs outside the
sandbox only when it is called bare. On a Claude model, run it with the sandbox disabled,
because inside it `claude --bg` cannot write `~/.claude/jobs`. The same goes for `gh` and
`git push`.

An *issue* is a GitHub issue number in the **current app's repo** (`comike011/<app>`).
Numbers repeat across apps, so an issue number means nothing without the repo it
belongs to. Every command resolves the repo from its cwd, and every session name
carries the app (`<app>-<n>-PLAN`).

Issue state is kept by GitHub, not by hand. Look an issue up with
`gh issue view <n> --json title,body,labels,comments`: that is one call, with no subagent and
no MCP. The PR body says `Refs #<n>`, **never `Closes`**, because the QA stage closes the
issue once the change is checked. There is no status board to move.

**On work started: the blocker gate, then the ceremony tier, before anything else.**

**The blocker gate runs first, before the tier questions.** An issue built on work that
is not on `main` yet cannot be planned honestly, because its plan describes code that
does not exist. Two checks, and either one failing stops the stage:

1. **Open blockers.** Read GitHub's own dependency list and any `Blocked by: #<n>` line
   in the issue body:
   `gh api repos/comike011/<app>/issues/<n>/dependencies/blocked_by --jq '.[] | "\(.html_url) \(.state)"'`.
   Every blocker must be **closed**. A merged blocker stays open until its QA closes it.
   That is intended (plan on work that is live), so say so in the stop line.
2. **Consumed things missing from `main`.** This is the backstop for links nobody
   created. List the models, columns, endpoints, types, content formats and settings the
   issue says it extends or uses, not the ones it creates. After `git fetch origin`,
   check each with `git grep -n <name> origin/main` in the repo that owns it.

On a failure: no tier, no worktree, no brief, no launch. Then:

- Find the open issue that creates each missing thing. If none does, say so: the start
  is a new issue.
- Record a missing link: `gh api -X POST repos/comike011/<app>/issues/<n>/dependencies/blocked_by
  -F issue_id=<the blocker's id>`, where the id is `gh api repos/…/issues/<m> --jq .id`,
  not the issue number. Read the list back. If the call is refused, do not retry it. Put
  the link in the report.
- Follow the blockers up to one that has none of its own and passes check 2.
- Report the chain with states, and end with `Start: <issue url> — ~/Sites/app-factory/factory/scripts/af_launch.sh plan <app> <m>`.
  Launch nothing until the user confirms.

Proceed past a failed gate only when the user names the blocker and says to. Record the
override in the plan's *Risks* line, the brief and the PR body.

**Then the tier.** It decides
whether the spec and plan triggers below fire at all. Ask four questions and state the
answer in one line ("Tier 0: the issue specifies the change verbatim, no persisted-data
change"). Any **yes** means full ceremony (Tier 2).

1. Is there a design decision with **more than one defensible answer**?
2. Does it change a **contract**: a backend API the app calls, an App Store
   entitlement, capability, privacy manifest or permission prompt, or a
   deep-link / URL scheme?
3. Does it change **persisted data**: an on-device schema (SwiftData, Core Data,
   SQLite, AsyncStorage), a Keychain item's shape, or anything an installed build
   must migrate?
4. Will someone need the **reasoning** in three months, not just the diff?

If all four are no, write no spec and no plan doc. One more question picks the lane:

- **Are the steps coupled enough that doing them out of order breaks something?**
  - No → **Tier 0, just go**: worktree, change, tests, PR.
  - Yes → **Tier 1**: an inline task list, made durable in the execute brief.

Rules that keep this honest:

- **Q1 is bound to something observable.** If you had to ask a clarifying question
  about *approach*, Q1 is **yes**, because needing to ask means there was more than
  one defensible answer.
- **Size is not a criterion.** Line and file counts are unknowable when you must
  decide.
- **Promote upward mid-flight, never demote.** If you discover a real decision while
  implementing, stop and write the spec.
- **The tier line goes in the PR body.** For Tier 0 and Tier 1 work, the PR is the
  design record.
- **Tiering never skips the worktree, the local review, or the security review.** It
  decides only whether a spec and plan are written.

**On plan requested (Tier 1 or 2).** Before drafting a Tier 2 spec, read
`~/Sites/app-factory/factory/specs/<app>/` for prior designs on the same surface. A
Tier 1 task list stays in the session until the brief makes it durable.

- **A Tier 2 spec opens with a `## Review summary`, and that is the part the user
  reads.** About 25 lines at most: **Goal** (one line), **Approach** (at most three
  bullets), **Decisions** (one line each, the choice and why, which become the brief's
  *Deliberate decisions*), **Risks / open questions** ("none" is valid), **Out of
  scope** and **Touches**. Everything below it is for the execute session and stays as
  detailed as `superpowers:writing-plans` asks, because that stage often runs on a
  weaker model that needs exact steps.
- **Present the Review summary (Tier 2) or the task list (Tier 1) plus the launch
  line**, with a link to the doc. Never paste the doc.
- **A plan with nothing to decide is auto-approved: present it and keep going.** Waiting
  for "approved" with no choice on the table only costs time. Every one of these must
  hold:
  1. The tier is 0 or 1, or it is Tier 2 with an empty **Decisions** list.
  2. **Risks / open questions** is "none", and no clarifying question about approach was
     asked.
  3. The blocker gate passed on its own, with no override.
  4. The derived *Model profile* is not `default`. Spending Opus on execute is the
     user's call. If the issue carries a `Recommended model:` line, the profile matches
     it.

  Still print what you would have presented, prefixed `Auto-approved (no decisions):`,
  then go straight to the worktree, the brief and the launch. Auto-approval never
  replaces the local spec review.

**On spec written (`factory/specs/<app>/YYYY-MM-DD-<slug>.md`).** The spec is reviewed
**locally, before it is committed**, and that review is its only feedback point.

1. **Review the doc and auto-apply the findings, with no question.** Apply `~/Sites/app-factory/factory/rubrics/spec-review-rubric.md`. Fix what
   it finds directly in the doc, and report what changed as one short list. There is one
   review path, so do not ask which. (An earlier version of this rule asked between a
   walkthrough and auto-apply. Disregard it.) The only exception is an in-prompt skip
   ("just draft it", "skip the review"), and then the commit message says the review was
   skipped.
2. **Finish the review before committing.** Whatever the review surfaces is applied
   first. There is no second pass later.
3. **Commit the spec straight to `factory` `main` and push.** Do not open a PR. The
   commit is the audit record. If the review was skipped, the commit message says so
   in one line. `factory/CLAUDE.md` explains why `specs/` is exempt from the worktree
   rule.
4. **Then resume where the spec was requested.** In a plan session, continue
   `/af-plan` at approval and handoff. In an execute session (a mid-flight
   promotion), continue implementing in the same session.

**On plan approved.** Choose inline or subagent-driven execution yourself and do not
ask. State which you chose in one line. Use **inline** (`superpowers:executing-plans`) when
the steps are coupled or fit in one context, and **subagent-driven**
(`superpowers:subagent-driven-development`) when the plan splits into independently
verifiable tasks. When it is borderline, go inline. Either way the work lands on one
branch in one worktree.

**On plan session handed off.** The plan session **ends** when the worktree exists, has
been **released**, and `execute.md` is written. Implementation belongs to a new
background session, which this session starts itself.

1. **Release the worktree with `ExitWorktree({action: "keep"})`** as soon as it is
   provisioned, *before* writing the brief. `EnterWorktree` writes a `locked` file
   naming this session's pid, and a locked worktree makes this session impossible to
   delete cleanly. Deleting the session anyway is how worktrees go missing from under
   later stages. `keep` drops the lock and leaves the worktree on disk. Never use
   `remove`, which deletes the branch and does not protect git-excluded files.
2. **Write `execute.md` under `<repo>/.claude/briefs/<worktree-name>/`**, in the
   **main checkout**, never inside the worktree. `<worktree-name>` is the worktree's
   directory basename (`af-<n>+<slug>`). This is the template:

   ```markdown
   # Execute brief — <app>#<n>

   ## Where you are
   Repo root: /Users/<you>/Sites/app-factory/<app>
   Worktree:  /Users/<you>/Sites/app-factory/<app>/.claude/worktrees/af-<n>+<slug>
   Branch:    af-<n>/<slug>
   Base:      main @ <sha>

   ## Launch — the line that starts this stage
   ~/Sites/app-factory/factory/scripts/af_launch.sh execute <n>

   ## Model profile — which model this stage runs on, and why
   <deepseek | zai | moonshot | sonnet | default> — <the rubric rule that fired>

   ## Prerequisites — what must be true on this machine before a build
   - <Xcode version, simulator runtime, Node/Ruby version, running services, secrets>

   ## What to build
   Tier: <0|1|2>
   Spec: ~/Sites/app-factory/factory/specs/<app>/<file>.md
   Task list (Tier 1): <the inline task list>

   ## Scope fence — implementation may not touch anything outside this list
   - <explicit file list>

   ## Deliberate decisions — choices that look wrong and are not
   - <decision> — chosen because <reason>. Do NOT re-litigate.

   ## Review path
   - <auto | skip-everything — unset means auto>
   ## Security review
   - <run | skip | unset — unset means execute runs the gate>

   ## Done means
   <exit condition, including the app's build and test commands from its CLAUDE.md>
   ```

   **Deliberate decisions** is the field everything depends on. It holds the choices a
   cold execute session would otherwise re-litigate and "fix". It matters more when
   the next stage runs on a cheaper model, which lacks both the conversation and the
   judgement to tell a deliberate constraint from a mistake. Never leave it empty.
   **Prerequisites** exists because iOS builds fail on machine state (a missing
   simulator runtime, the wrong Xcode selected, an unset signing team) that a cheap
   execute session would misdiagnose as a code bug. For Tier 0 and Tier 1 work, omit
   the Spec line rather than point at a doc that does not exist.
3. **Exclude the briefs directory through the common git dir,** once per repo:

   ```sh
   CD=$(git rev-parse --git-common-dir)
   git check-ignore -q .claude/briefs/ || echo '/.claude/briefs/' >> "$CD/info/exclude"
   git check-ignore -v .claude/briefs/
   ```

   A non-zero exit on the verify step means the exclude did not take, so stop. Never
   use the worktree's own `.git/worktrees/<name>/info/exclude`, which git never reads,
   and never the app's tracked `.gitignore`.
4. **Do not implement here.**
5. **Start the execute stage, then stop:**

   ```sh
   ~/Sites/app-factory/factory/scripts/af_launch.sh execute <n>
   ```

   Report the worktree, the brief, and the `<id> <name>` line it prints. If it exits
   non-zero, nothing started. Relay its output verbatim and stop. Never implement
   inline as a fallback, and do not use `/clear` instead: this session stands in the
   main checkout, and only a new process starts in the worktree.

**On implementation complete (all tasks done and the tests pass).**

- Summarize in one short paragraph: the branch, the commit count, the files touched,
  and the result of the app's build and test commands.
- If a test is failing or the build was not run, do **not** proceed
  (`superpowers:verification-before-completion`).
- **Review the code and auto-apply, with no question.** Run `/code-review medium` on the
  branch diff, apply the clear blocking and important findings, and list them in the PR
  body. Only `skip-everything` in the brief or the prompt skips it, and that skips the
  security review too.
- **Security review before push. This gate is blocking.** Run `/security-review` on the
  branch diff. A clean result advances with no report. A High or Medium finding is a
  hard stop: fix it or triage it as a false positive in one line, then re-run. A Low
  finding goes in the PR body. `Security review: skip` in the brief skips the gate,
  and the PR body notes the skip.
- Then proceed with no confirmation: push the branch, then open a **regular, non-draft**
  PR with `gh pr create --assignee @me`. The body carries the tier line,
  `Refs #<n>`, and any review or security notes.

**On PR opened.** The open PR **ends the implementing session**.

1. **Write `settle.md`** beside `execute.md`, resolving the directory from inside the
   worktree as `dirname "$(git rev-parse --git-common-dir)"` plus
   `basename "$(git rev-parse --show-toplevel)"`. The template:

   ```markdown
   # Settle brief — <app>#<n>

   ## Where you are
   Repo root: /Users/<you>/Sites/app-factory/<app>
   Worktree:  /Users/<you>/Sites/app-factory/<app>/.claude/worktrees/af-<n>+<slug>
   Branch:    af-<n>/<slug>
   PR:        #<p>  https://github.com/comike011/<app>/pull/<p>

   ## Launch
   ~/Sites/app-factory/factory/scripts/af_launch.sh settle <n> --pr <p>

   ## Model profile
   <same as execute> — <why>

   ## Escalations — blocking findings this stage declined to judge
   <appended by /af-settle; empty at write time. Never overwrite an entry.>

   ## Scope fence — a fix may not touch anything outside this list
   - <explicit file list>

   ## Deliberate divergences — constraints that look wrong and are not
   - <constraint> — chosen because <reason>. Do NOT "fix" this; rebut it.

   ## Settled means
   CI green (or no checks exist), every bot that reviews this repo has reported for
   the current round, and every blocking finding is answered. Nits do not earn a round.
   ```

2. **Verify the exclude** with `git check-ignore -v .claude/briefs/`. Do not append it
   here. A non-zero exit means the plan stage's exclude never took, so stop.
3. **Do not settle here.**
4. **Start the settle stage, then stop:**
   `~/Sites/app-factory/factory/scripts/af_launch.sh settle <n> --pr <p>`. Report the
   PR URL and the `<id> <name>` line. On a non-zero exit, relay the output verbatim and
   stop. For untracked (`no-issue/…`) work there is no issue number to launch with, so
   print `cd <worktree> && claude --model opus --add-dir <repo root> --permission-mode auto -- "/af-settle <p>"`
   for the user and stop.

**On settle session started (`/af-settle <pr>`).** This session inherits none of the
implementing conversation, so read the settle brief before judging anything. The
brief's key is the worktree directory's own name:

```sh
[ -e "$(git rev-parse --git-dir)/commondir" ] || { echo 'main checkout — stop'; exit 1; }
REPO=$(dirname "$(git rev-parse --git-common-dir)")
KEY=$(basename "$(git rev-parse --show-toplevel)")
```

A worktree sits three levels below the repo root, so never count `..` to reach the root.
Once the brief is read, clear the earlier stages, their escalated names included:
`~/Sites/app-factory/factory/scripts/af_launch.sh reap <n> PLAN EXEC SETTLE`. A failure
there is one line of output, not a stop.

- **The reviewer roster is derived, never assumed.** Codex reviews a repo only if
  its GitHub app is installed on it. The Claude action reviews only if
  `.github/workflows/` holds a Claude review workflow. `pr_findings.sh` reports each
  bot as `reported`, `absent` or `errored`. A repo with no reviewer installed has an
  empty roster, and `absent` there is the correct permanent answer.
- **No App Factory repo has a reviewer installed at this time.** The roster is therefore
  empty everywhere: `absent` is terminal, the session posts no `@codex review` and waits
  no ~6 minutes. Install a reviewer on a repo, then delete this bullet.
- **Watch CI to completion:** `gh pr checks <pr> --watch`. Fix a failing check at most
  **3 times**, then write `needs input:`. A repo with no checks returns instantly, and
  that counts as green, not reviewed.
- **Read review state only through**
  `~/Sites/app-factory/factory/scripts/pr_findings.sh <pr>`. Never hand-roll `gh`
  queries: the API has three traps (comments re-anchor to head, an empty bot review
  looks like a clean pass, and `gh --jq` ignores `--arg`). If the script fails, write
  `needs input:`. Allow up to **~6 minutes** for a first report *when a reviewer is in the
  roster*; with an empty roster, read once and proceed. A rostered Codex that has not
  appeared gets one `@codex review` and one more wait, then is noted as absent.
- **Tier every finding where `answered_by_me` is false.** A finding is a **nit** if and
  only if acting on it would change **none** of: runtime behavior, a contract, persisted
  data, or a test outcome. Everything else is **blocking**. For an iOS app, blocking
  also includes main-thread violations, retain cycles, unhandled permission-denied
  paths, and anything that would fail App Review.
- **Nits never earn a round.** Answer them in one batched reply with a disposition
  each. Never push for nits alone.
- **Escalate before you reply.** A blocking finding the divergences list does not
  cover is not a cheaper stage's call. Append it to the brief's `## Escalations`, stop,
  and relaunch one rung up: `~/Sites/app-factory/factory/scripts/af_launch.sh settle <n> --pr <p> --moonshot` or `--opus`.

  | This stage is on | Escalate with |
  |---|---|
  | `deepseek` or `zai` | `--moonshot` |
  | `moonshot` | `--opus` |
  | `sonnet` | `--opus`, never `--moonshot`: the stage may carry production data |
  | `default` (Opus) | nothing: judge it, which is what this stage is for |

  Your rung is the one named by the last `## Escalations` entry, otherwise the brief's
  *Model profile*. Each entry names the rung it went to (`→ moonshot`, `→ opus`), because
  that line is how the next stage knows where it stands.

- **A blocking round** means one commit fixing every blocking finding (or a reasoned
  rebuttal), then `pr_reply.sh <pr> --from replies.json`, then a re-trigger that
  captures the round boundary in the same command:
  `ROUND=$(date -u +%Y-%m-%dT%H:%M:%SZ) && gh pr comment <pr> --body '@codex review' && echo "boundary: $ROUND"`.
  Every later `pr_findings.sh` call in that round passes `--since "$ROUND"`. Judge Codex
  on `codex.status` and the Claude action on `claude.status_at_head`. With an empty roster
  no finding ever exists, so this never fires.
- **At two blocking rounds, report and ask whether to continue.** The cap is a
  reporting point, not a stop.
- **A clean pass is terminal. Never reply to one.** An errored review is not a clean
  pass.
- **Never touch human reviewer comments.** Summarize them for the user.
- **Exit** when CI is green, every rostered bot has reported or been noted absent, and
  no blocking finding is open. Confirm the CI status, the blocking findings fixed
  versus rebutted, the nits declined, and any absent bot.

**Every message this session ends a turn on has the PR's full URL on its first line**
(`gh pr view <pr> --json url -q .url`): the settled report, the two-round report, every
`needs input:` and every escalation. A bare `#<n>` does not say which repo it belongs to.

**A settled PR merges itself only on a clean pass from a reviewer in the roster.** No
repo has a reviewer today, so today **the merge is always the user's**: report the PR as
settled and ask. When they say to merge it, or once a rostered reviewer has reported
clean in the final round with CI green, no blocking finding open and no human comment
waiting, run `gh pr merge <pr> --squash`. Pass neither `--admin` nor `--delete-branch`,
which errors from a linked worktree after the merge has already succeeded. Verify that
`gh pr view <pr> --json state,mergeCommit` reads `MERGED`, then run *On merge confirmed*.
If GitHub refuses the merge, nothing merged. Name the cause from
`gh pr view <pr> --json mergeStateStatus,reviewDecision,statusCheckRollup`. If a check is
still running, wait and retry. Otherwise stop. Never offer an `--admin` line.

**On merge confirmed.**

A merge is not a release, so the merge does not close the issue. It hands the issue to the
**QA stage**, a new session that waits until the change is live, checks it against the
issue's acceptance criteria with the user, and closes it on their word.

1. **Write `qa.md` in `<repo>/.claude/briefs/<key>/`**, from the issue and the merged PR
   (`gh pr view <pr> --json number,url,mergeCommit`), never from memory. Skip this, and
   the `--qa` flag below, when any `qa.md` already exists under
   `<repo>/.claude/briefs/af-<n>+*/` (this was a QA fix, and the live QA session is
   watching for it), for `no-issue` work, and where there is no QA stage (`factory` has no QA stage).

   ```markdown
   # QA brief — af-<n>

   ## What shipped
   Issue:     <full issue URL>
   Repo:      <app>
   Repo root: /Users/<you>/Sites/app-factory/<app>
   PR:        <full PR URL>
   Merge SHA: <the full 40-character SHA, from mergeCommit.oid>

   ## Acceptance criteria — verbatim from the issue, or the brief's *Done means*
   1. <criterion>

   ## QA model
   sonnet — <or opus, only when the user asked for Opus on this QA>

   ## QA log
   <appended by the QA session, one entry per round. Never overwrite.>
   ```

2. **Run the whole cleanup as one command** from the worktree:

   ```sh
   ~/Sites/app-factory/factory/scripts/af_launch.sh teardown <n> --pr <pr> --qa
   ```

   Use `no-issue` for `<n>` on untracked work. It refuses, removing nothing, unless GitHub
   says the PR merged from this exact head and the tracked files are clean. Then it
   fast-forwards the main checkout, launches QA, and removes the worktree and its local
   branch. **Never run those steps yourself or hand them to the user**: a sandboxed
   `git worktree remove` deletes the files and then fails, leaving a half-removed
   worktree. If it exits non-zero, relay its output.
3. Where there is no QA stage, close the issue here:
   `gh issue close <n> --comment "<pr url>"`.
4. Confirm in one short message: the PR URL, the worktree removed, `main` updated, and
   the QA session's `<id> <name>` line.

This trigger removes the **worktree**. The **briefs** stay until QA closes the issue, and
teardown removes them itself when there is no QA. Nothing else removes either one.

**On QA session started (`/af-qa <issue>`).**

This session runs in the repo's **main checkout**, on Sonnet, or on Opus when `qa.md` says
so. It works only from `qa.md`, the issue and the merged diff (`gh pr diff <pr>`).

- **It never runs on a third-party model**, because it may read production data. Never
  hand what it reads to a session on a third-party profile.
- **The agent never writes to production.** Setup and teardown steps that write are the
  user's. Write them out, explain them, and check the result read-only.
- **Read the brief and its log first.** The brief is the one file matching
  `.claude/briefs/af-<n>+*/qa.md`. A non-empty `## QA log` means this is a re-run:
  resume at the last unfinished round. Then clear any dead QA session:
  `~/Sites/app-factory/factory/scripts/af_launch.sh reap <n> QA`.
- **Wait until it is live.** Poll in the background (Bash `run_in_background`, sandbox
  disabled):

  ```sh
  start=$(date +%s); errs=0
  while :; do
    out="$(~/Sites/app-factory/factory/scripts/deploy_check.sh <app> <merge-sha>)"; rc=$?; echo "$out"
    case "$rc" in 0|2) exit "$rc" ;; 3) errs=$((errs + 1)); [ "$errs" -ge 5 ] && exit 3 ;; *) errs=0 ;; esac
    case "$out" in *" failed: "*) exit 4 ;; esac
    [ $(( $(date +%s) - start )) -ge 10800 ] && exit 5
    sleep 60
  done
  ```

  - **0**: live. Go on.
  - **2**: there is no deploy evidence for this change. Ask the user to confirm which
    build or site has it. For an iOS app that is the build on their device or the simulator. Offer to build the merged `main` into the simulator with the app's Build command.
  - **3**: a tooling error, five polls running. Tell the user. It is **never a pass**.
  - **4**: the deploy failed. Tell the user at once, with the evidence line.
  - **5**: not live after three hours. Tell the user, then start the loop again.

  Once it is live, log the evidence, clear the earlier stages
  (`~/Sites/app-factory/factory/scripts/af_launch.sh reap <n> PLAN EXEC SETTLE`), and tell the user QA is ready, with
  PushNotification where it is available.
- **Propose the mode in one line; the user may override it.** *Hands-on* is for anything
  a person sees or does in the app or on the site. *Agent-verified* is for changes with no
  visible surface, checked with read-only evidence and presented criterion by criterion.
  Neither changes the model. Only when the user asks for Opus, log where QA stands, run
  `~/Sites/app-factory/factory/scripts/af_launch.sh qa <n> --opus`, and stop.
- **Hands-on steps come in three numbered blocks.** *Setup* says who runs each step.
  *Checks* has one per criterion: the action, then the expected result. *Teardown*
  reverses every setup step. Where a precondition cannot be determined from the diff and
  the issue, write that it cannot. Never invent one.
- **Classify each problem and propose; the user decides.** Log every round.
  - *The steps were wrong*: revise them and continue.
  - *A small defect* (one PR, no change to a criterion or the design): fix it under the
    same issue, below.
  - *Materially broken*: draft a new linked issue for the user to approve. The user alone
    may still close this one, with that criterion recorded as **FAILED**.
- **The fix loop.** From the main checkout, create
  `.claude/worktrees/af-<n>+qa-fix-<k>` on a new branch `af-<n>/qa-fix-<k>` from
  `origin/main`, with `<k>` one past the highest used in the briefs, the worktrees or on
  `origin`. Write its `execute.md` with *Model profile* `sonnet`, Tier 0, and the failed
  check with expected against observed. Delete the spent `execute.md` and `settle.md` in
  the issue's other brief directories, or the launcher will find two and refuse. Run
  `~/Sites/app-factory/factory/scripts/af_launch.sh execute <n>`. Watch for the fix's merge, pull `main`, run the live wait again on
  the fix's SHA, and resume at the failed check.
- **Close only when teardown is confirmed, every check passes and the user says so.**
  `gh issue close <n>` with a comment holding the QA record: the PR and merge SHA, then
  one line per criterion with its result and who or what checked it. An older PR may have
  closed the issue at merge with a `Closes #<n>` line. Then post the record as a comment
  instead, and reopen the issue if QA fails.
- **Then clean up:** `rm -rf <repo>/.claude/briefs/af-<n>+*/`, reap
  `PLAN EXEC SETTLE` once more, and confirm in one short message.

**Context hygiene.** The handoffs between stages are new
background sessions, so there is nothing to clear at those boundaries. At the end of
a QA session, or of a settle session with no QA stage, recommend `/clear` before the next
issue. `/clear` and `/compact` are CLI built-ins that no tool can invoke, so recommend
them and never claim to have run one. Send high-volume reads (wide searches, build
logs, crash logs) to a subagent rather than the main thread.

**Right-repo guard.** Before implementing, confirm that the issue belongs to the repo
you are standing in. If it does not, stop and name the right repo.
