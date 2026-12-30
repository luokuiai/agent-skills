---
name: hotfix
description: Prepare, test, version, publish, resume or inspect a production hotfix. Use when a fix needs a verified deployed baseline, a scoped patch release or propagation to other maintained branches.
---

# Production Hotfix

## Choose the operation

- **Prepare** the requested fix or candidate. Stop before the first production publication trigger, including an automatic trigger on push or merge.
- **Update versions only** on the existing candidate after checking the applicable testing and scope requirements. Commit or push only when authorized.
- **Publish** the validated patch through the repository's release process and complete required follow-up.
- **Resume** by checking remote refs, PRs, tags, artifacts and jobs. Continue only unfinished steps within the original authorization.
- **Inspect** using the read-only checks below.

## Establish the production baseline

1. Identify the affected service, environment, release line and approved fix scope. Read the target repository's maintenance policy, release tooling and CI triggers.
2. Trace the deployed version to a source commit using deployment records, artifact provenance or a verified production tag. The highest tag and the default branch tip alone do not establish what is running.
3. If the baseline is ambiguous, report the conflicting evidence and resolve it before creating a candidate. For multiple live versions, scope the patch to the affected line.
4. Derive integration, publication and propagation targets from the maintenance policy, CI triggers and recent merged hotfix PRs for that release line. If targets remain ambiguous, report the conflicting evidence before acting on those branches.
5. Determine the target version from the request or the release policy for that line. Check for existing patch work and version collisions. Reuse matching progress and preserve published tags.

## Isolate and verify the fix

1. Preserve unrelated local work. Use an isolated worktree when needed. Start from the verified production commit or the designated maintenance branch after checking its differences from production.
2. Follow the repository's review model. If it uses a hotfix integration branch, branch individual fixes from it and target their PRs back to it. For a backport, inspect the selected commits and their dependencies before applying them.
3. Keep changes limited to the approved fixes. Compare the complete candidate with the deployed baseline, including commits already present on a maintenance branch. Resolve unexpected changes before publication.
4. Exercise the failure scenario and run the required regression, build and acceptance checks on the integrated candidate. Record the tested commit. Recheck affected behavior after any further changes.
5. Follow the repository's ordering for scope freeze, testing and version updates. If the version bump requires prior acceptance, verify that evidence even for a version-only request. Use the project's version tooling and synchronize affected lockfiles.
6. When bumping the patch version, set each affected package's existing per-version build counter to `1`. For Android, reset `versionBuild` if present and let the build script calculate `versionCode`. Preserve global counters and keep the current build sequence when resuming or rebuilding the same version. Verify the effective versions and build numbers, review the final diff and run required release checks.

## Publish and propagate

1. Recheck the production baseline, candidate commit, approvals and required tests. If another patch has shipped, reassess the candidate against the new deployment before proceeding.
2. Use the established manual or automated release path. Respect branch protections and signing requirements. Let automation own the steps it performs. Verify the remote release commit, tag target when applicable and artifact identity.
3. After a partial failure, inspect completed steps and active runs before retrying. Avoid duplicate publication or moving a published tag.
4. Identify development and maintenance lines that require the fix. Check whether an equivalent change is already present, including cherry-picks. Use the designated PR, merge or backport process for each remaining target.
5. Resolve version conflicts according to each target's policy. Preserve newer development versions and regenerate affected lockfiles as needed. Verify the fix and resolved versions on each target, and report pending PRs separately.

## Inspect and report

For inspection alone, read the deployed baseline, candidate diff, PRs, checks, release refs, artifacts and deployment records. Do not edit, rerun jobs, upload or merge.

Report the affected line, baseline, included fixes, tested commit, patch version, release commit and tag, publication results and propagation status where relevant. Separate verified deployment from build success. Identify blockers and the next unfinished step.
