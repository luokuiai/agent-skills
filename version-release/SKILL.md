---
name: version-release
description: Prepare, version, publish, resume or inspect a standard software release, including tags, build results and published artifacts. Use hotfix for an urgent patch based on deployed production code.
---

# Version Release

## Choose the operation

| Request | Scope |
| --- | --- |
| Prepare | Prepare the candidate and validate it. Stop before any action that triggers publication. |
| Update versions only | Update the requested metadata and validate it in place. Commit or push only when authorized. |
| Release or publish | Prepare, validate locally, publish and complete required follow-up in one workflow. |
| Continue | Inspect existing progress and resume only the unfinished steps within the original scope. |
| Check status or artifacts | Use the read-only inspection below. |

## Identify the release line

Read the repository's release instructions, tooling and publication triggers. Resolve only the details needed for the requested operation.

1. For a new release, start with `git branch --show-current` and `git status --short --branch`. Identify the current development line from repository rules and branch history. On a feature branch, trace its PR base or creation reflog to the integration branch. Release from the verified integration tip unless the workflow designates another source. Keep unmerged feature commits out of the candidate.
2. When resuming, recover the original line and candidate from the existing release branch, PR, tag or workflow run. Use the same evidence for detached HEAD. A checkout change during publication must not redirect the release.
3. Match the line to its production and merge-back targets. Check release configuration and trace recent successful releases on that line. Inspect `git log --first-parent --merges --oneline <production-ref>` and `git show -s --format=%P <release-commit>`. Trace the incoming release parent's fork point back to development and look for the same candidate or release commit in the return merge. For squash or fast-forward workflows, use merged PR bases, source commits and run metadata. For tag-only releases, verify the source commit and omit unused branch steps.
4. Record the source ref and commit, optional release branch, publication target and any return target before changing refs. Branch names and shared ancestry alone cannot establish a pairing. If the evidence conflicts, report the candidate routes and pause dependent operations.

## Select the version and tag

1. Scope release history to the selected line, package and channel. Match published tags to release commits using `git rev-parse <tag>^{commit}` and the production branch's first-parent history or publication records. A tag reachable through a merge from another line can belong to that other line.
2. Derive the version scheme, release branch format and tag format from configuration and matching releases. Preserve prefixes, separators and prerelease conventions. Honor explicitly shared version policies. Otherwise calculate the next version from the selected line's releases using its version ordering and bump rules. Use a requested version when supplied or the release tool's preview when it owns versioning.
3. Check the exact proposed tag across the entire local and remote repository, even for independent lines. Resume a matching release only after verifying its line and commit. Stop on a collision or unresolved version policy. Never move a published tag or invent a prefix to avoid a collision.
4. Identify which merge, push, tag or workflow dispatch triggers publication and which steps automation owns. Check for existing runs before triggering anything.

## Prepare the candidate

Keep validation local. Do not push a branch or tag, open a PR or dispatch a workflow just to run CI. If branch protection requires a remote check, report the unmet requirement before the affected step.

1. For a new release, verify the current source commit against the intended remote. Preserve unrelated work and use an isolated worktree when needed. Create a local release branch only if the workflow uses one.
2. Use the repository's release tooling when available. Check its side effects before running it. For tag-derived versions, avoid inventing a version file. For file-based versions, update the authoritative fields and synchronize affected lockfiles, generated metadata and release notes as required.
3. When bumping a release version, set each affected package's existing per-version build counter to `1` and verify the resolved value. For Android, reset `versionBuild` if present and let the build script calculate `versionCode`. Preserve global counters and keep the current build sequence when resuming or rebuilding the same version. Leave unrelated package, dependency, fixture and data versions unchanged.
4. Verify the effective versions for each affected output, inspect the diff and run `git diff --check` for unstaged edits or `git diff --cached --check` for staged edits. Run applicable tests and build checks locally using the repository's scripts or equivalent commands from CI. Report any checks that could not run locally.
5. When authorized, commit only the intended release changes using repository conventions. Record the candidate commit and the next publication trigger.

## Publish and resume

1. Confirm the candidate passed required checks. Before each publication or return merge, compare the actual source and destination refs with the recorded route. Inspect `git log --oneline <target>..<incoming>` and `git diff --stat <target>...<incoming>` for unexpected changes from other lines. Stop on a route mismatch or unexplained changes. If refs have advanced, reassess the diff and validation.
2. Push only the explicit refs for this release. For automation, verify the selected ref and channel, invoke the authorized publication trigger once and track its run. For a manual release, follow the required merge, tagging, signing and publishing sequence. Verify the release commit before tagging and confirm the remote tag resolves to that commit.
3. Verify each remote result before continuing. After a timeout or partial failure, inspect remote state before retrying. Do not duplicate an active job, recreate a release or overwrite an existing artifact.
4. When required, merge the designated candidate or release commit back into the recorded development target for this line. Preserve ongoing development and its version policy. Verify the remote result against the recorded route.

## Inspect and report

For inspection alone, read refs, workflow runs, release records and artifact metadata without edits, pushes, reruns or uploads.

Match the tag's resolved commit, build inputs and published outputs to the requested version and channel. Derive expected artifacts from the release configuration. Verify their destination and available identifiers, checksums or signatures. Distinguish missing, pending, failed and inaccessible results.

Report the selected line and branch route, version, source and release commits, tag, publication status, required merge-back, check results and next unfinished step. Report deployment separately when supported by deployment evidence.
