---
name: elastic-upstream-sync
description: Merge upstream OpenTelemetry Demo changes into the Elastic fork, resolve sync PR conflicts, and update Elastic overrides or patches affected by upstream changes.
---

# Elastic upstream sync

Read `.github/ELASTIC_MAINTENANCE.md` from the repository root before changing
the sync branch. Follow `AGENTS.md`, including its restriction on posting
agent-written issue or PR text.

Check the worktree and identify the fork's main and OpenTelemetry upstream main
refs before merging. They are `main`, `origin/main`, and `upstream/main` in some
local clones, but remote names and local branches can differ. Inspect the
remotes and refs, then fetch the needed upstream commit. Preserve unrelated
local edits and credentials. The sync workflow's conflict branch contains a
report, not a partial upstream merge:
read `.github/upstream-sync/merge-conflicts.md`, fetch the recorded commit,
rerun the merge, resolve conflicts, and remove the report.

Favor current upstream behavior in shared files. Retain only required Elastic
differences, preferably in fork-owned Compose layers, `Dockerfile.elastic`
files, Helm overrides, or the Cart/Accounting patches. Inspect the final tree
against upstream as well as the commits introduced by the sync branch. Treat a
clean merge as unverified until the rendered Docker modes, builds, and
telemetry pass the relevant checks in the maintenance guide.

## Diagnose dependency installation failures

Compare dependency installation stages in `Dockerfile.elastic` with the
upstream Dockerfile, including copied manifests and lock files, package-manager
images, and install flags. Upstream changes to shared dependency files do not
automatically update an Elastic Dockerfile's build inputs. Preserve required
EDOT installation steps while aligning dependency installation with upstream.

A successful locked install does not establish that dependencies are free of
known vulnerabilities. Composer can reject an affected version during fresh
resolution while installing that same version from a lock file successfully.
For Composer dependency fixes, run `composer audit --locked --no-dev` as well as
the relevant builds and integration checks. Copying a missing lock file restores
reproducibility; resolve reported advisories by updating affected dependencies.

Before creating a local dependency fix, check current upstream commits for an
existing correction. Import the relevant commit or files, inspect additional
dependency changes in refreshed lock files, and record the source commit for
traceability. Avoid importing unrelated service changes unintentionally.

## Diagnose automatic .NET patch repairs

Identify the failed run's PR and exact head SHA before applying a correction.
New sync PRs do not inherit unmerged fixes from older sync PRs; check whether
an earlier correction is present in the current branch.

Distinguish patch application, image build, configuration validation, telemetry,
and publishing failures. A valid patch refresh can expose stale Elastic
Dockerfile paths or test assumptions. Compare the affected upstream project,
Dockerfile, and Compose changes before modifying an override or assertion.
Instrumentation can move between environment variables and startup commands;
preserve upstream behavior and keep checks that distinguish the two modes.

The agent proposes only the Cart and Accounting patch files. Handle required
Dockerfile or test corrections separately; do not broaden the agent's file
allowlist to bypass a validation failure.

Copilot uses `COPILOT_GITHUB_TOKEN`; publishing uses a separate Vault-issued
GitHub App token for the controller. A successful agent run does not verify
publishing authorization. For policy details and attempt limits, read
[Automatic .NET patch repair](../../../.github/ELASTIC_MAINTENANCE.md#automatic-net-patch-repair).

Choose retries according to the failure. Workflow changes require a fresh run
using the updated default-branch definition. After an external Vault policy
authorization change, retrying only failed jobs can reuse successful validation
if the run already references the correct policy, the artifact is available,
and the PR head is unchanged. Rerunning the entire workflow hits the attempt
guard. A human correction that creates a new PR head SHA allows a fresh
automatic attempt; after a published repair, investigate remaining failures
manually. Retry only within the user's authorization and stop to inspect any
new failure before retrying again.

Do not post a generated PR description or comment. If posting is requested,
the exact text must first be supplied by the human or approved verbatim by
them immediately before posting, as required by `AGENTS.md`.
