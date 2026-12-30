---
name: pr
description: Manage pull requests (PRs) and merge requests (MRs). Use for committing, amending or pushing changes, opening or updating a PR, editing its title or description, checking reviews and CI, merging, or cleaning up after a merge.
---

# Pull Requests

Select the requested operation. For combined requests, perform the authorized stages in order. Opening or updating a PR does not authorize merging it. Resolve an ambiguous “update the PR” from the conversation, local changes and remote PR before asking for clarification.

## Identify the target

- Work in the user's target repository. Read applicable contributor instructions, branch protections and templates there. Use recent accepted changes for naming, language and commit style when guidance is silent.
- Identify the hosting service from the Git remotes and use its available CLI, API or integration. In a fork, distinguish the repository receiving the push from the repository receiving the PR.

Look up an existing PR by source repository and branch before inferring a target. For an existing PR, use its recorded head and base. For a new PR, resolve the base before rebasing, merging or pushing. Use the following evidence in order.

1. Apply repository routing rules for the change type and development line. Include a stacked PR's parent or an active release or hotfix integration branch when applicable.
2. Trace the working branch's creation with `git reflog show --date=iso <branch>`. If it was created from `HEAD`, correlate the creation commit and time with the checkout in `git reflog show --date=iso HEAD`. Later checkouts and the branch's push upstream do not establish its origin. Reflogs may be missing after a fresh clone.
3. Compare plausible target refs in the destination repository, including parallel development lines. For each fetched candidate, inspect `git merge-base <candidate> HEAD`, `git log --oneline <candidate>..HEAD` and `git diff --stat <candidate>...HEAD`. Prefer the originating branch when the proposed PR contains only the intended work. If origin evidence is missing, favor the base that isolates the task and excludes other lines' changes. A shared merge base or the smallest commit count alone cannot identify the target.
4. Resolve remaining uncertainty using comparable merged PRs on the same line and CI branch filters. Repository-wide PR frequency and the default branch must not override branch-specific evidence. If multiple targets still fit, report the candidates and evidence before taking any action that depends on the base.

For example, if a feature branched from `client-dev` and targeting `dev` would include earlier client changes, open the PR against `client-dev` even if most PRs go to `dev`.

## Deliver code

Stop at the requested stage. A local commit alone needs no remote operation.

1. Inspect the current branch, upstream, worktree, staged changes and relevant commits. Keep unrelated changes intact, including staged and untracked files. Use an isolated worktree if needed. Follow the repository's rules for working branches and protected targets.
2. Stage only task paths or hunks and inspect the staged diff. Keep each commit focused.
3. Before opening a PR or pushing updates, fetch the relevant base and head refs. Check for remote commits missing locally. If the branch needs updating, follow the repository's merge or rebase policy. Preserve both sides' intended changes and flag unresolved decisions. Review the commit series using the rules below.
4. Review the final commits and changes against the fetched base. Use the actual base ref in place of `<base-ref>`.

   ```bash
   git log --oneline <base-ref>..HEAD
   git diff --stat <base-ref>...HEAD
   git diff --check <base-ref>...HEAD
   ```

5. Run required checks and tests covering affected behavior, consumers and conflict resolutions. Reuse results only when the relevant source and inputs are unchanged. Report gaps.
6. Push when requested or needed for the PR. For an authorized rewrite of published history, record the remote head **before** rewriting and use `--force-with-lease=refs/heads/<branch>:<expected-oid>`. If the lease fails, inspect the new commits before proceeding.
7. Check for an existing PR from the same source repository and branch before opening one. Specify the resolved target explicitly when creating the PR and verify the returned base. Follow the PR description format below.

## Organize commits

- Review `git log --reverse --oneline <base-ref>..HEAD` and inspect the changes in each commit. Aim for one commit per logical change. Keep changes separate when they can be reviewed or reverted independently.
- Rewrite only authorized task commits. Preserve collaborators' work and follow the explicit lease rule above for published history. When rewriting is outside scope, keep the existing history.
- Fold incremental fixes, review follow-ups, and test adjustments into the commit they complete. Use amend for the latest commit or a targeted fixup and autosquash for an earlier one. Update the resulting commit message to describe the finished change.
- Once all intended edits are committed, record `git rev-parse HEAD` before squashing. Keep base updates separate. Afterward, run `git diff --exit-code <pre-squash-tip> HEAD` to verify that the combined changes are intact. Investigate unexpected differences before pushing.

## PR description

When creating or rewriting a PR description, use exactly these two Markdown headings in order. Base the content on the final diff and fit relevant repository template guidance into these sections.

- `## Summary` — Write one short paragraph explaining what changed and why. When the change has a confirmed functional impact, identify the affected users or workflows and describe how the behavior changes. Omit the impact statement when there is no functional impact or the evidence is inconclusive.
- `## Changes` — List the concrete changes as concise bullets, one per logical change.

Keep test results, CI status, and verification notes in the completion report only. Omit credentials and sensitive logs.

## Edit metadata

Read the current PR and remote diff as needed. Edit only the requested fields. For a title-only edit, leave the body untouched. For a description rewrite, use the PR description format and preserve relevant context. Skip code delivery and CI reruns.

## Inspect

Read the PR's base, head commit, draft state, reviews, required checks and mergeability. Match results to the current head or its corresponding test merge. Identify failing jobs and relevant errors. Keep inspection read-only.

## Merge and follow up

Inspect the PR and its commit series first. If the entire PR represents one logical change with several incremental commits, prefer a squash merge when the repository and requested merge method allow it. Respect required reviews, checks, merge methods and queues. Pin the merge to the reviewed head when supported. Recheck if the head changes. Report blockers without bypassing protections or starting unrequested repairs.

Confirm the remote outcome. Distinguish a queued merge from a completed merge. Switch back, fast-forward a local branch or delete branches only when requested and safe for local changes.

Report the PR link, base, head commit, operation completed, verification and remaining blockers as applicable.
