# TradePrep  /  Git and GitHub

Subject 27  •  8 lessons  •  26 December 2026

Related syllabus entries share a lesson. Each interview question is followed by a model answer and a follow-up. Subject 29 uses 29.01 to 29.37 in the order of the original unnumbered list. The three practical lists have their own chapters. All examples use fictional data. Run training code in isolation. Commands and decision thresholds are illustrative and require local validation.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [27.01–09  Git’s three views and commit graph](#ch-27-01)

- [27.10–16  A local change from initialization to evidence](#ch-27-10)

- [27.17–21  Branches, switching and integrating histories](#ch-27-17)

- [27.22–25  Remote synchronization and interrupted work](#ch-27-22)

- [27.26–30  Undoing the right thing](#ch-27-26)

- [27.31–34  Release tags, conflicts and pull-request review](#ch-27-31)

- [27.35–40  Branch strategy, hotfixes and protection](#ch-27-35)

- [27.41–42  Recovering source history and a running release](#ch-27-41)

---

<a id="ch-27-01"></a>

## 27.01–09  Git’s three views and commit graph

Version control records how a service changed and provides a shared vocabulary for identifying releases. Begin by predicting what the next commit would contain.

### What is distributed version control?

**Syllabus**  27.01  Version control · 27.02  Distributed version control · 27.03  Repository

A Git repository stores objects and references. A normal full clone has local history and lets you commit, compare revisions and branch without contacting the hosting service. A remote is another repository reached through a configured name. Shallow or partial clones deliberately omit history or objects. GitHub adds hosting, access, reviews and automation.

A clone is not a complete backup of untracked files, issues, secrets or build artifacts. Keep release provenance and operational evidence in designated systems.

**Interview follow-up**  If GitHub is unavailable can you still review yesterday’s change?

Yes if the necessary commits are present locally. You cannot assume local remote-tracking references include the latest remote changes.

### What exactly gets committed?

**Syllabus**  27.04  Working directory · 27.05  Staging area · 27.06  Commits

The working directory contains checked-out files and local edits. The index or staging area holds the proposed snapshot. A commit records a snapshot reference, parent or parents, author and committer information and a message. Staging copies current content into the index. Later edits remain outside that proposed snapshot until staged.

| View | Content in the example | Comparison |
|---|---|---|
| HEAD | deadline 250 | Committed version |
| Index | deadline 25 | git diff --cached shows 250 to 25 |
| Working tree | deadline 2500 | git diff shows 25 to 2500 |

**Interview follow-up**  Which value does an ordinary git commit record?

25. The working directory still contains 2500 and appears modified afterward.

### What are HEAD, branches and objects?

**Syllabus**  27.07  Branches · 27.08  HEAD · 27.09  Git objects overview

A branch is a movable reference to a commit. HEAD normally names the checked-out branch and can instead point directly at a commit. A blob represents file content, a tree binds names and modes to objects, a commit references its tree and parents, and an annotated tag is an object carrying release metadata.

**Interview follow-up**  Why can two commits have the same file tree and different IDs?

Parents, message or metadata can differ even if the resulting snapshot is identical.

### Quick revision

Predict HEAD, index and working content separately before changing anything.

### Solved practice

**You commit from detached HEAD and want to keep the work. What next?**

Hint — Create a durable reference before switching away.

**Solution**  Use git switch -c review-fix at the current commit, verify git log and inspect status. If already away, identify the commit through the local reflog and create a branch there.

**A file is edited after git add but before a normal commit. Which two comparisons establish what went into the commit?**

Hint — Use the index and the new commit independently.

**Solution**  Before commit, git diff --cached shows staged content and git diff shows later edits. After commit inspect git show HEAD and compare the working tree. Preserve any remaining unstaged work.

### Five-stage interview · A release includes the wrong version of a file

Try each question aloud before checking the reasoning. Related practice is in Project 21.

#### 1. A file was staged, edited again and committed. Which version was captured?

A normal git commit uses the index. The later unstaged edit remains in the working tree. Compare git diff for working tree versus index and git diff --cached for index versus HEAD before committing. Record untracked files separately.

#### 2. How do the Git objects explain this?

A blob records file content. A tree associates names and modes with objects. A commit points to a root tree and parent history. A branch normally names a movable commit and HEAD identifies the current checkout. A path exists in the tree structure, outside the blob.

#### 3. How would you verify the shipped configuration without changing the checkout?

Use git show with the release commit and path to read the committed file. Compare that commit with the build manifest and the running configuration revision. A clean checkout today cannot prove which artifact or runtime overlay was deployed yesterday.

#### 4. A fix was committed on a detached HEAD. What do you preserve?

Record the commit ID and establish a named branch at that commit in the working repository before moving away. If already switched, inspect the local reflog within retention. Verify the diff, tests and base branch before integrating through review.

#### 5. Is reverting the commit enough to roll back a release?

A revert creates a compensating source change. It does not roll back a deployed artifact, restore a data migration or withdraw sent orders. Confirm compatible binaries, configuration and data separately and retain the incident-to-release evidence chain.

### Further reading

- [Git — Pro Git, second edition](https://git-scm.com/book/en/v2)
- [Git — Command reference](https://git-scm.com/docs)

---

<a id="ch-27-10"></a>

## 27.10–16  A local change from initialization to evidence

Run the example in an ordinary training directory. It creates an isolated repository and leaves it available for inspection.

### When do you use init versus clone?

**Syllabus**  27.10  git init · 27.11  git clone

Git init creates repository metadata around a new or existing directory. It does not automatically commit existing files. Git clone obtains a repository from a source, configures a remote and normally checks out its default branch. Verify the intended remote and repository root before preparing any change.

~~~bash
git init -b main demo
git clone ./demo demo-copy
~~~

Cloning an empty repository yields no history. For a useful comparison clone the completed practice repository after the exercise.

**Interview follow-up**  Why might CI lack yesterday’s release tag?

The checkout may be shallow or restricted to selected refs. Explicitly fetch the history and tags required for versioning.

### How do you stage a reviewable change?

**Syllabus**  27.12  git status · 27.13  git add · 27.14  git commit

Run git status --short. Its first column describes the index relative to HEAD and its second the working tree relative to the index. Inspect a path, stage it or selected hunks with git add -p, inspect the staged diff and commit one coherent change with its rationale. Never include real credentials or captured trading payloads.

**Practice file**  git-lab.sh

~~~bash
#!/bin/sh
# Local, disposable history. Never edits an existing repository or remote.
set -eu
for name in $(env | sed -n 's/^\(GIT_[A-Za-z0-9_]*\)=.*/\1/p'); do
  unset "$name"
done
lab=$(mktemp -d "$PWD/tradeprep-git.XXXXXXXX")
cd "$lab"
export GIT_CONFIG_NOSYSTEM=1 GIT_CONFIG_GLOBAL=/dev/null
git init -q -b main
git config user.name 'Training Desk'
git config user.email 'desk@example.invalid'
printf 'deadline_ms=250\n' > route.cfg
git add route.cfg
git commit -qm 'Record the approved deadline'
git switch -qc tune
printf 'deadline_ms=25\n' > route.cfg
git add route.cfg
printf 'deadline_ms=2500\n' > route.cfg
echo 'HEAD to index'
git diff --cached
echo 'Index to working tree'
git diff
git restore --worktree -- route.cfg
git commit -qm 'Shorten the deadline'
git switch -q main
git merge --ff-only tune
git revert --no-edit HEAD
git log --oneline -3
test "$(cat route.cfg)" = 'deadline_ms=250'
test -z "$(git status --porcelain)"
printf 'Restored by a new commit in %s\n' "$lab"
~~~

The lab intentionally stages 25, edits the file to 2500 and discards only that known disposable edit. It then merges and reverses the 25 ms change with a new commit. Read the two diffs before interpreting the log.

**Interview follow-up**  Why avoid indiscriminate staging?

Generated files, unrelated debugging and sensitive local settings can enter the review. Check the exact index and ignore appropriate local files.

### How do you compare production and the candidate?

**Syllabus**  27.15  git diff · 27.16  git log

Git diff compares snapshots or working states. Git log walks commit history. Compare the two release commits for net content and inspect commits reachable only from the candidate for intent. Confirm which commit actually built the deployed artifact.

~~~bash
git status --short
git diff --cached
git log --oneline --decorate --graph --all
git diff HEAD~2 HEAD -- route.cfg
~~~

**Interview follow-up**  Why is the last diff empty in this lab?

The change and its reversal cancel in the final file. The log still records both decisions.

### Quick revision

Review the staged snapshot before committing and compare deployed artifacts with explicit commit IDs.

### Solved practice

**The status code is MM for route.cfg. What does that mean?**

Hint — Read both columns independently.

**Solution**  The index differs from HEAD and the working file differs from the index. Inspect both diffs. Choose which hunks belong in the commit and verify again.

### Further reading

- [Git — Command reference](https://git-scm.com/docs)
- [Git — Pro Git, second edition](https://git-scm.com/book/en/v2)

---

<a id="ch-27-17"></a>

## 27.17–21  Branches, switching and integrating histories

An integration choice changes which ancestry a later investigator can see. State who else depends on the branch.

### How do branch, switch and checkout differ?

**Syllabus**  27.17  git branch · 27.18  git switch · 27.19  git checkout

Git branch lists or creates a reference without switching by default. Git switch changes the current branch and -c creates one. Git checkout is the older multipurpose operation that can switch commits or replace paths. Use explicit commands and inspect status to avoid overwriting work.

~~~bash
git branch -vv
git switch -c investigate-lag
git switch main
git checkout --detach HEAD~1
git switch main
~~~

An uncommitted edit may follow a switch when safe or cause Git to refuse a conflicting change. Save important work and confirm the checked-out branch before committing.

**Trace the graph**  Main advances from A to B while a feature advances from A to C. A merge can preserve B and C as parents of a new commit. Rebasing the private feature onto B creates a new C with a different identity. Previously recorded test evidence for C does not automatically establish the rebased result.

**Interview follow-up**  Why check out a release in detached mode?

It allows inspection of an exact historical snapshot. Create a branch before making changes you intend to keep.

### When do you merge or rebase?

**Syllabus**  27.20  git merge · 27.21  git rebase

A fast-forward advances a branch when its current tip is an ancestor of the target. Divergent histories can be combined using a merge commit with both parents. Rebase replays commits on a new base, normally producing new IDs. It can simplify a private topic history but disrupt others who based work on published commits.

~~~text
Before     A--B--C   main
               \--D   topic
Merge      A--B--C--M   M also has D as parent
Rebase     A--B--C--D'  topic now contains a replay of D
~~~

**Interview follow-up**  Why can a rebase produce multiple conflict stops?

It applies work commit by commit. The same area can conflict at several steps. Review each resolution and rerun tests.

### Quick revision

Use fast-forward for a direct descendant, merge to preserve branches and rebase only with clear ownership of rewritten history.

### Solved practice

**The integration branch is shared and two engineers built on its tip. Should you rebase it without coordination?**

Hint — Identify whose history changes.

**Solution**  No. Merge through the team’s approved process or agree an explicit coordinated migration. Protect published commit references used by builds and reviewers.

### Further reading

- [Git — Command reference](https://git-scm.com/docs)
- [Git — Pro Git, second edition](https://git-scm.com/book/en/v2)

---

<a id="ch-27-22"></a>

## 27.22–25  Remote synchronization and interrupted work

Treat the remote-tracking branch as your local record of a remote observation. It can be stale until the next fetch.

### What do fetch, pull and push change?

**Syllabus**  27.22  git fetch · 27.23  git pull · 27.24  git push

Fetch obtains selected objects and updates configured remote-tracking refs. It normally leaves local work alone. Pull fetches and then integrates using the selected merge, rebase or fast-forward policy. Push requests a remote ref update. Server permissions, protections and non-fast-forward checks can reject it.

~~~bash
git fetch origin
git log --left-right --oneline HEAD...origin/main
git diff HEAD origin/main
git pull --ff-only origin main
~~~

Run the final command only on the intended local branch. Fast-forward-only refuses divergent histories. Review the graph and integrate intentionally. A publication such as git push -u origin fix-deadline sets tracking on success. Use the correct authorized repository.

**A safe synchronization check**  Fetch updates to remote-tracking references, inspect local and upstream history, then choose the agreed integration path. Before switching tasks, identify staged, unstaged and untracked work separately. A stash may omit untracked files by default. Verify that any saved work is recoverable before leaving the branch.

**Interview follow-up**  Why might push fail after tests pass?

The remote advanced, the ref is protected, credentials lack rights or required reviews are missing. Check the exact rejection before changing history.

### How do you pause a local change for an incident?

**Syllabus**  27.25  git stash

A stash saves tracked work and normally restores a clean tracked tree. The -u option also includes untracked files. Ignored files are separate. Name the stash, inspect its contents and apply it on the intended base. Use apply first so the record remains while you verify conflicts and tests.

~~~bash
git stash push -u -m 'pause report formatting'
git stash list
git stash show -p 'stash@{0}'
git stash apply 'stash@{0}'
~~~

**Interview follow-up**  Why avoid using stash as a team handover?

Stashes are local and may contain sensitive unfinished files. Use a reviewed branch or documented patch through approved channels.

### Quick revision

Fetch to inspect, integrate deliberately and verify local work before resuming it.

### Solved practice

**Your branch and origin/main each have two unique commits. What will fast-forward-only do?**

Hint — Neither tip is an ancestor of the other.

**Solution**  It refuses integration. Inspect both sides and use the agreed merge or private rebase workflow. Retest against the resulting base.

### Further reading

- [Git — Command reference](https://git-scm.com/docs)
- [Git — Pro Git, second edition](https://git-scm.com/book/en/v2)

---

<a id="ch-27-26"></a>

## 27.26–30  Undoing the right thing

First inspect status, staged changes, untracked work and the commit graph. Preserve valued changes before any operation that may overwrite a path or move a reference.

### When do you choose restore, reset or revert?

**Syllabus**  27.26  git restore · 27.27  git reset · 27.28  git revert

| Intent | Operation | Effect |
|---|---|---|
| Unstage route.cfg | git restore --staged -- route.cfg | Restores the index from HEAD and keeps the working edit |
| Discard a verified disposable edit | git restore --worktree -- route.cfg | Copies the index into the working path |
| Move a private branch back one commit | git reset --soft HEAD~1 | Moves the tip and keeps index and working files |
| Undo a published commit | git revert COMMIT | Creates a new inverse commit after any conflicts are resolved |

Mixed reset normally updates the index as well as the branch, leaving working edits. A hard reset can discard tracked work and overwrite obstructing untracked paths. Reflog does not preserve every uncommitted edit. For a merge revert, understand which parent represents the mainline and how it affects later merges.

**Interview follow-up**  Why might revert itself conflict?

Later edits have changed the surrounding lines or semantics. Resolve against the current desired behaviour and test the result.

### How do cherry-pick and reflog help recovery?

**Syllabus**  27.29  git cherry-pick · 27.30  git reflog

Cherry-pick applies a selected commit’s change to another base, usually creating a new commit. Check dependent schema changes and configuration. Use a traceable backport through review. Reflog records local reference movements and can locate a reachable or recently abandoned commit while the record and object survive.

~~~bash
git reflog --date=iso
git show 'HEAD@{2}'
git branch rescue-reviewed 'HEAD@{2}'
~~~

Select the verified entry for your repository. The example assumes that entry exists. Create a rescue branch before editing history again. Reflogs expire and are not shared backups.

**Interview follow-up**  Why review the full change after a clean cherry-pick?

Textual success does not establish compatibility. A helper, migration or feature flag may exist only on the original branch.

### Quick revision

Choose the scope of recovery first. Protect shared history and preserve uncommitted work separately.

### Solved practice

**You staged the wrong file and pushed a bad change yesterday. Which actions are independent?**

Hint — One affects the index and one affects shared history.

**Solution**  Unstage the file while retaining edits. Prepare a separate reviewed revert of the published change on a clean branch. Verify the deployment process separately.

### Further reading

- [Git — Revert](https://git-scm.com/docs/git-revert.html)
- [Git — Reset and restore](https://git-scm.com/docs/git-reset)
- [Git — Reflog](https://git-scm.com/docs/git-reflog)

---

<a id="ch-27-31"></a>

## 27.31–34  Release tags, conflicts and pull-request review

A release must be traceable to a reviewed source snapshot, a tested artifact and the configuration that was deployed.

### How would you resolve a release conflict?

**Syllabus**  27.31  Tags · 27.32  Merge conflicts

A lightweight tag names an object. An annotated tag includes metadata and a message and can carry a signature. Protect published release tags from replacement and verify the artifact digest independently. A tag alone cannot identify runtime configuration.

During a conflict inspect git status and the base and both changes. Reconstruct the intended business behaviour. If one branch lowers a timeout and another adds retries, accepting both can exceed the total deadline. Resolve the logic, remove markers, stage paths and continue the relevant merge, rebase or cherry-pick. Abort the specific operation if the correct outcome is unknown.

**A semantic conflict**  Two branches modify different files. One changes the unit from cents to dollars while another adds a risk comparison assuming cents. Git can merge both cleanly. Review the combined diff and test an amount whose expected behavior differs by a factor of 100. Textual merge success is only the first check.

**Interview follow-up**  Why are “ours” and “theirs” risky shortcuts?

Their roles depend on the operation, particularly rebase. Compare actual versions and the shared base before selecting content.

### What does a useful pull request contain?

**Syllabus**  27.33  Pull requests · 27.34  Code reviews

State the defect, reproduction, proposed mechanism, affected versions, test evidence, rollback limits and monitoring plan. Link the change record. Review the diff for boundary cases, compatibility, sensitive logging, idempotency, migration safety and ownership. Require a second review after materially different commits.

**Interview follow-up**  How would you question a proposed retry fix?

Ask which key survives retries, what happens after an unknown outcome, how many attempts are possible and how monitoring distinguishes attempts from new orders.

### Quick revision

Tie a stable release reference to a reviewed change, passing checks and measurable operational behaviour.

### Solved practice

**A new 200 ms per-attempt timeout permits three attempts plus 50 and 100 ms waits. Can it meet a 500 ms deadline?**

Hint — Calculate the worst-case serial time.

**Solution**  Three attempts take 600 ms and waits add 150, for 750 ms before overhead. Propagate a total budget, reduce attempts or stop early.

### Further reading

- [GitHub — GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow)
- [Git — Pro Git, second edition](https://git-scm.com/book/en/v2)
- [Git — Command reference](https://git-scm.com/docs)

---

<a id="ch-27-35"></a>

## 27.35–40  Branch strategy, hotfixes and protection

Choose a model based on supported versions and release cadence. The cost of a branch is the future effort to integrate and test it.

### How should a hotfix reach both production and main?

**Syllabus**  27.35  Branching strategies · 27.36  Feature branches · 27.37  Release branches · 27.38  Hotfixes

Short-lived feature branches isolate work for review and merge frequently. A trunk-oriented team integrates small changes behind tested flags. A release branch supports a stabilized version while main advances. Long-lived branches increase drift and repeated conflict resolution.

If production runs 2.4 and main contains a 3.0 migration, branch from the verified 2.4 source. Reproduce the defect, add a regression, review a minimal change and promote the resulting patch artifact. Merge or backport the equivalent fix into main and every supported affected version. Track each result.

**Branching strategies and hotfixes**  For a live release behind main, base the correction on the deployed version when the release policy requires that isolation. Reproduce the failure, review the smallest compatible change, build and test it, then integrate the fix into ongoing development. Track the release artifact and the forward integration separately.

**Interview follow-up**  When does a release branch add value?

When multiple supported versions need independent patching or certification. A single continuously delivered service may benefit from simpler short-lived branches.

### What should GitHub enforce?

**Syllabus**  27.39  GitHub workflows · 27.40  Protected branches

A common flow creates a branch, opens a pull request, runs checks, requests review, integrates and verifies deployment. Configure branch rules for required checks, reviews and restrictions on force pushes or deletion as appropriate. Separate permission to merge code from permission to deploy to production.

Check which commits were tested, who can bypass and whether proposed automation edits can access secrets. Use narrowly scoped credentials and review workflow files as executable code.

**Interview follow-up**  Can green CI prove an approved release?

No. Check artifact identity, review status, change authority, deployment gates and the actual rollout result.

### Quick revision

Release from a known base, carry fixes to all affected lines and enforce the review process on shared refs.

### Solved practice

**Support fixes release/2.4 but main still fails the same test. What remains?**

Hint — Preserve the regression across versions.

**Solution**  Open a linked forward-port, adapt it to the current design, run the same behavioural test and track all supported branches before closing the underlying defect.

### Further reading

- [GitHub — GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow)
- [GitHub — Protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [GitHub — Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)

---

<a id="ch-27-41"></a>

## 27.41–42  Recovering source history and a running release

A Git correction and a service rollback act on different state. Both may be necessary during an incident.

### What does rolling back production actually require?

**Syllabus**  27.41  Release rollback concepts

Identify the active image digest, configuration version, migration level, flags and dependent contracts. Select the last validated compatible artifact. Preserve writes and unresolved external obligations, drain or fence the bad owner and follow approved progressive recovery. Observe technical and trading outcomes before expanding.

A revert creates source history for a future build. It leaves running containers unchanged until a deployment occurs. A Git tag cannot undo a database migration, a message already published or a trade already executed.

**Recovery evidence**  Source history can recover code. A release may also require a compiler version, dependency set, configuration, migration state and external message history. Demonstrate a clean rebuild and compare the delivered artifact identity. If they differ, investigate provenance before assuming an older commit is a safe rollback.

**Interview follow-up**  When is roll-forward safer?

When old readers cannot interpret new durable state and a narrowly tested compatibility correction is available. Compare time, reversibility and business risk.

### How would you triage common mistakes?

**Syllabus**  27.42  Safe recovery from common Git mistakes

For a lost local commit inspect reflog and create a rescue branch. For a commit on the wrong private branch preserve its ID and cherry-pick onto the intended base, then review cleanup separately. For a rejected push fetch and inspect divergence. For a published credential revoke or rotate it immediately, restrict exposure and follow the security response process. A later deletion does not remove old copies.

**Interview follow-up**  What if the missing work was never committed or stashed?

Reflog may be of no help. Preserve the current workspace and check editor history or approved backups before destructive recovery.

### Quick revision

Restore the running system with compatible artifacts and fix the source line through reviewed history.

### Solved practice

**GitHub shows the revert merged, yet error rate is unchanged. What do you verify?**

Hint — Follow the commit into the running process.

**Solution**  Check the pipeline run, built digest, deployment target, traffic split, loaded configuration and schema. Compare errors for actual old and new replicas before concluding the revert failed.

### Further reading

- [Git — Revert](https://git-scm.com/docs/git-revert.html)
- [Git — Reflog](https://git-scm.com/docs/git-reflog)
- [Amazon Builders’ Library — Rollback safety](https://aws.amazon.com/builders-library/ensuring-rollback-safety-during-deployments/)

### Mock interview • The opening release

The release tag points to a commit that introduced the split transaction. The previous artifact remains in the registry. A developer offers to move the published tag and force-update the shared branch.

#### Scenario • How would you preserve provenance while preparing recovery?

Keep the original tag and shared history. Verify the deployed digest, source revision, configuration and schema. Prepare a reviewed revert or minimal backport on the supported release line with the failing replay test. Independently determine whether the previous artifact can read the current state. Use the approved deployment process for recovery and track the equivalent fix in the main line.

**Follow-up**  Why can a clean Git revert leave incorrect positions?

It changes future source. Existing ledger entries and external orders remain. Resolve discrepancies through an authorized, auditable reconciliation or correction workflow.
