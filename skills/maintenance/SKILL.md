---
name: maintenance
description: "Routine maintenance: merge dependency PRs, upgrade to new Elasticsearch releases, backport new patch releases to the previous two minor lines, make small fixes the updates need, and cut releases."
---

Run the maintenance procedure below. It is designed to run unattended, so assume nobody is available to answer questions. When this procedure says to stop, open an issue instead of asking.

CI takes about 25 minutes, so waiting on CI and releases takes a long time; that is expected.

## Plan mode

If the arguments are `plan` (e.g. `/maintenance plan`), or you are asked for a plan or a dry run, don't change anything. Analyze the current state and report what a real run would do, then stop.

In plan mode, only read: `git fetch`, `git tag`, `git show`, `git log`, reading files, and read-only `gh` commands (`gh pr list`, `gh pr view`, `gh pr diff`, `gh run list`, `gh run view`, `gh release list`, `gh release view`, `gh issue list`, `gh api` GET requests). Don't create branches, commit, push, comment, rerun, merge, close, trigger workflows, or open issues. Don't compile or run tests either; read the CI logs instead.

Go through steps 1 to 4 below, and for each one report what you would do and why:

1. **Dependency PRs:** each open Scala Steward or Dependabot PR and whether you would merge it, close it (superseded), rerun it (looks like a flake, with the failing test), fix it (what broke, from `gh run view <run-id> --log-failed`, and the fix you expect), or leave it (conflicts, or needs more than a small fix).
2. **Elasticsearch upgrades on main:** the versions you would upgrade to, in order. Note any open upgrade PR you would continue first, and any version that looks risky (a new minor or major version), which may need more than small fixes.
3. **Backports:** for each of the two minor lines, the plugin's latest release and the versions you would backport, in order. Note lines you would skip (no plugin release yet, or the release workflow lacks the backport option) and open backport PRs you would continue.
4. **Releases:** every release you would cut, with its version and branch, including a 4th-digit release if step 1 would merge PRs that change the plugin or the Python client.

Also list open `Maintenance:` issues, anything you would stop on and open an issue for, and the leftover local branches and worktrees you would clean up (see "Rules"). End with a short ordered list of the actions a real run would take.

## Rules

- Never force push, delete branches other than merged PR branches, delete releases, or change workflow files.
- Merge PRs with `gh pr merge <number> --squash --delete-branch`, and only when every check is green.
- Clean up local branches you created once you're done with them, so they don't pile up between runs. `--delete-branch` doesn't always remove the local copy (e.g. when the branch is checked out in a worktree). Once a PR is merged, remove its worktree, if you used one, with `git worktree remove <path>`. Then delete its local branch with `git branch -D <branch>`; `-d` refuses because squash merges don't look merged to git. Once its release is verified, delete the local `backport/<es-version>` branch too, but never the remote one: it's the base for that release line. This also covers branches left over from earlier runs. Only delete the procedure's own branches (`upgrade-es-*`, `backport/*`, `release/*`, and local checkouts of merged bot PR branches), and only when their work is merged or released. Leave other local branches alone, and never delete the branch that's currently checked out.
- A failing CI run gets one rerun (see "Watching CI"). `PanamaFloatVectorOpsSpec` is a known source of flakes. If the rerun also fails, the failure is real.
- You may make small fixes that a dependency update needs (see "Small fixes"), and merge the PR once CI is green. Leave any PR that needs more than that open for a human to review.
- If anything goes wrong that this procedure doesn't cover, stop and open an issue (see "Report").

## Small fixes

A small fix is a change that is directly caused by the dependency update and needed to make it compile or pass tests. For example:

- Updating calls to an API that was renamed, moved, or changed signature in the new version.
- Replacing a deprecated API that the new version removed or that now fails the strict compiler.
- Updating a test expectation that changed because of the new version (e.g. an error message or a serialized format), when the plugin's behavior for users is unchanged.

These are not small fixes, so leave the PR open for review instead:

- Changes to how the plugin behaves for users: query results, scoring, the mapping or query API, settings.
- Deleting, disabling, or loosening tests to make them pass.
- Refactors, cleanups, or anything not needed for the update.
- Changes to workflow files.
- A fix you can't explain in a couple of sentences in the PR body.

Describe each fix in the PR body: what broke, and why the change is safe. If CI still fails after three rounds of fixes, stop and leave the PR open.

## Watching CI

To wait for CI on a branch, find the latest run with `gh run list --branch <branch> --workflow CI --limit 1`, then `gh run watch <run-id> --exit-status`. If it fails, look at `gh run view <run-id> --log-failed`. If the failure looks unrelated to the change (e.g. a known flake or a network error), rerun once with `gh run rerun <run-id> --failed` and watch it again. After pushing a fix, wait for the new run that the push starts.

## 1. Merge dependency PRs

List open PRs from Scala Steward and Dependabot:

```bash
gh pr list --state open --json number,title,author,mergeable,statusCheckRollup \
  -q '.[] | select(.author.login == "app/alexklibisz-scala-steward" or .author.login == "app/dependabot")'
```

- Skip PRs that bump Elasticsearch itself; step 2 handles those. Close them with a comment if step 2 supersedes them.
- If a newer PR supersedes an older one for the same dependency, close the older one with a comment.
- Merge PRs whose checks are all green.
- For a PR with failing checks, read the failure. If it is a flake, rerun it once (see "Watching CI"). If the update broke something and a small fix resolves it, check out the PR branch, push the fix, and wait for CI. Merge the PR if CI passes. Otherwise leave it open and note it in the report.
- For a PR with merge conflicts, leave it for the next run. Scala Steward rebases its PRs on its next run; for Dependabot, comment `@dependabot rebase`.

Pull main after merging: `git checkout main && git pull`. Then delete local copies of the merged PR branches (see "Rules").

## 2. Upgrade Elasticsearch

Elastic releases several lines at once (e.g. 9.6.0, 9.5.7, 9.4.10, and 8.19.26 in the same week), so the release list is not in version order. This lists the releases newer than `ElasticsearchVersion` in `build.sbt`, sorted by version:

```bash
rel() { gh release list --repo elastic/elasticsearch --limit 100 --json tagName,isPrerelease \
    -q '.[] | select(.isPrerelease | not) | .tagName | ltrimstr("v")'; }
cur=$(sed -nE 's/^lazy val ElasticsearchVersion = "([^"]+)"/\1/p' build.sbt)
{ echo "$cur"; rel; } | sort -Vu | sed "1,/^${cur}\$/d"
```

For example, with main on 9.5.6 and releases 9.6.0, 9.4.10, 8.19.26, 9.5.7 (newest first), this prints 9.5.7 then 9.6.0.

Releases on older lines (e.g. 9.4.x or 8.19.x when main is on 9.5.x) are not upgrades for main; step 3 handles backports. Work through the listed versions one at a time in that order, including new minor and major versions.

Never skip a version. Each upgrade must be merged and released before starting the next one. If a version can't be merged or released, stop the upgrades there; don't try later versions.

Before starting, check for an open upgrade PR from a previous run: `gh pr list --state open --base main --search "Dependencies: upgrade Elasticsearch in:title"`. If there is one, continue with that PR (fix it, or leave it if it needs review) instead of starting a newer version.

For each version `V`:

1. From an up-to-date main, create branch `upgrade-es-V`.
2. Run the `upgrade-elasticsearch` skill (`skills/upgrade-elasticsearch/SKILL.md`) to upgrade to `V` and open the PR. Its "fix failures" steps are limited by "Small fixes" above. In the PR body, state the Lucene version and whether Elastic4s or the Python client changed.
3. Wait for CI (see "Watching CI").
4. If CI passes, merge the PR, then release `V.0` (see "Releasing").

Stop the Elasticsearch upgrades (but continue to step 3) when a version needs more than small fixes, CI is still failing after three rounds of fixes, or its release fails. Leave its PR open for review and note it in the report, including which later versions are waiting behind it.

## 3. Backport Elasticsearch

Release the plugin for new Elasticsearch patch versions on the two minor lines below main's (e.g. 9.4.x and 9.3.x when main is on 9.5.x). This follows "Backport Releases" in `AGENTS.md`. Each line is independent of main and of the other line.

List the two lines, and for each one the plugin's latest release on that line and the versions it still needs, in order:

```bash
rel() { gh release list --repo elastic/elasticsearch --limit 100 --json tagName,isPrerelease \
    -q '.[] | select(.isPrerelease | not) | .tagName | ltrimstr("v")'; }
cur=$(sed -nE 's/^lazy val ElasticsearchVersion = "([^"]+)"/\1/p' build.sbt)
line=$(echo "$cur" | cut -d. -f1,2)
{ echo "$line"; rel | cut -d. -f1,2; } | sort -Vu | sed "/^${line}\$/,\$d" | tail -2 | while read L; do
  tag=$(git tag -l "$L.*" | sort -V | tail -1); base=$(echo "$tag" | cut -d. -f1-3)
  echo "line $L: latest release $tag, needs: $({ echo "$base"; rel; } | sort -Vu | sed "1,/^${base}\$/d" | grep "^$L\." | tr '\n' ' ')"
done
```

For example, with main on 9.5.6, the latest 9.4.x release `9.4.8.0`, and Elasticsearch releases up to 9.4.10, it prints `line 9.4: latest release 9.4.8.0, needs: 9.4.9 9.4.10`. If a line has no plugin release yet, skip it and note it in the report; starting a new line needs a human.

The same ordering rules as step 2 apply within each line: never skip a version, and each backport must be merged and released before starting the next one on that line. Before starting a line, check for an open PR into one of its backport branches from a previous run, and continue with it instead of starting a newer version:

```bash
gh pr list --state open --json number,title,baseRefName -q '.[] | select(.baseRefName | startswith("backport/<L>."))'
```

For each version `V` on a line, where `<tag>` is the plugin's latest release on that line (e.g. `9.4.8.0` for `V` = 9.4.9, then `9.4.9.0` for `V` = 9.4.10):

1. Check that `git show <tag>:.github/workflows/release.yml` has the `backport` input. If not, stop this line and report it: the workflow needs cherry-picking onto the branch, which needs a human.
2. Create branch `backport/V` from `<tag>` and push it: `git checkout -b backport/V <tag> && git push origin backport/V`.
3. From `backport/V`, create branch `upgrade-es-V`, run the `upgrade-elasticsearch` skill to upgrade to `V`, and open the PR into `backport/V` (`gh pr create --base backport/V`), with the same title and body as in step 2. CI runs on PRs into `backport/**`.
4. Wait for CI (see "Watching CI"). "Small fixes" applies here too.
5. If CI passes, merge the PR, then release `V.0` from `backport/V` (see "Releasing").

Stop a line when a version needs more than small fixes, CI is still failing after three rounds of fixes, or its release fails. Leave its PR open and note it in the report, including the versions waiting behind it. Continue with the other line.

## 4. Release dependency updates

If step 1 merged at least one PR that changes the plugin or the Python client, and step 2 did not release anything, cut a release that bumps the 4th digit of the version (e.g. `9.5.5.1` to `9.5.5.2`):

1. From an up-to-date main, create branch `release/<new-version>`.
2. Update `version` and the release URLs in `docs/pages/installation.md`.
3. Commit as `Release <new-version>`, push, and open a PR with the same title.
4. CI doesn't run automatically for version-only changes, so trigger it with `gh workflow run ci.yaml --ref release/<new-version>`, then wait for it (see "Watching CI").
5. Merge the PR, then release `<new-version>` (see "Releasing").

Merges that only touch `docs/` or `.github/` (e.g. most Dependabot PRs) don't change what users install, so they don't warrant a release on their own.

## Releasing

To release version `<v>` from branch `<b>` (`main`, or `backport/<es-version>`):

1. `git fetch origin` and check that `git show origin/<b>:version` is `<v>`. If not, stop and report it.
2. From main: `gh workflow run release.yml --ref main -f full-release=true`. From a backport branch: `gh workflow run release.yml --ref <b> -f full-release=true -f backport=true`.
3. Find the new run with `gh run list --workflow release.yml --branch <b> --limit 1` and `gh run watch <run-id> --exit-status`. Do not rerun a failed release; report it.
4. Verify it:
   - `gh release view <v> --json url,isPrerelease,assets` shows the release with the plugin zip attached.
   - `gh api repos/alexklibisz/elastiknn/releases/latest -q .tag_name` is `<v>` for a release from main. For a backport, it must still be main's latest release, not `<v>`.
   - `https://pypi.org/project/elastiknn-client/<v>/` returns 200 (`curl -s -o /dev/null -w '%{http_code}' <url>`). PyPI can take a few minutes to show it.

## Report

Write a short summary to `$GITHUB_STEP_SUMMARY` (or print it, when running locally) with:

- PRs merged, closed, and left open, with reasons.
- Fixes made, with the PRs they went into.
- Elasticsearch upgrades and backports done, and any left open for review.
- Releases cut, with links.

If anything needs a human (a real CI failure, a PR that needs more than small fixes, a failed release), open one issue titled `Maintenance: <short description>` that links to the relevant PRs (and the workflow run, `$GITHUB_SERVER_URL/$GITHUB_REPOSITORY/actions/runs/$GITHUB_RUN_ID`, when running in GitHub Actions). Before opening it, check `gh issue list --state open --search "Maintenance in:title"` and comment on an existing issue instead of opening a duplicate.
