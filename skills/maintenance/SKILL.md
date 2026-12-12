---
name: maintenance
description: "Routine maintenance: merge dependency PRs, upgrade to new Elasticsearch releases, make small fixes the updates need, and cut releases."
---

Run the maintenance procedure below. It is designed to run unattended, so assume nobody is available to answer questions. When this procedure says to stop, open an issue instead of asking.

CI takes about 25 minutes, so waiting on CI and releases takes a long time; that is expected.

## Rules

- Never force push, delete branches other than merged PR branches, delete releases, or change workflow files.
- Merge PRs with `gh pr merge <number> --squash --delete-branch`, and only when every check is green.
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

Pull main after merging: `git checkout main && git pull`.

## 2. Upgrade Elasticsearch

Elastic releases several lines at once (e.g. 9.6.0, 9.5.7, 9.4.10, and 8.19.26 in the same week), so the release list is not in version order. This lists the releases newer than `ElasticsearchVersion` in `build.sbt`, sorted by version:

```bash
cur=$(sed -nE 's/^lazy val ElasticsearchVersion = "([^"]+)"/\1/p' build.sbt)
{ echo "$cur"; gh release list --repo elastic/elasticsearch --limit 60 --json tagName,isPrerelease \
    -q '.[] | select(.isPrerelease | not) | .tagName | ltrimstr("v")'; } | sort -Vu | sed "1,/^${cur}\$/d"
```

For example, with main on 9.5.6 and releases 9.6.0, 9.4.10, 8.19.26, 9.5.7 (newest first), this prints 9.5.7 then 9.6.0.

Releases on older lines (e.g. 9.4.x or 8.19.x when main is on 9.5.x) are not upgrades for main; they are backports. Work through the listed versions one at a time in that order, including new minor and major versions.

Never skip a version. Each upgrade must be merged and released before starting the next one. If a version can't be merged or released, stop the upgrades there; don't try later versions.

Before starting, check for an open upgrade PR from a previous run: `gh pr list --state open --search "Dependencies: upgrade Elasticsearch in:title"`. If there is one, continue with that PR (fix it, or leave it if it needs review) instead of starting a newer version.

For each version `V`:

1. From an up-to-date main, create branch `upgrade-es-V`.
2. Run the `upgrade-elasticsearch` skill (`skills/upgrade-elasticsearch/SKILL.md`) to upgrade to `V` and open the PR. Its "fix failures" steps are limited by "Small fixes" above. In the PR body, state the Lucene version and whether Elastic4s or the Python client changed.
3. Wait for CI (see "Watching CI").
4. If CI passes, merge the PR, then release `V.0` (see "Releasing").

Stop the Elasticsearch upgrades (but continue to step 3) when a version needs more than small fixes, CI is still failing after three rounds of fixes, or its release fails. Leave its PR open for review and note it in the report, including which later versions are waiting behind it.

## 3. Release dependency updates

If step 1 merged at least one PR that changes the plugin or the Python client, and step 2 did not release anything, cut a release that bumps the 4th digit of the version (e.g. `9.5.5.1` to `9.5.5.2`):

1. From an up-to-date main, create branch `release/<new-version>`.
2. Update `version` and the release URLs in `docs/pages/installation.md`.
3. Commit as `Release <new-version>`, push, and open a PR with the same title.
4. CI doesn't run automatically for version-only changes, so trigger it with `gh workflow run ci.yaml --ref release/<new-version>`, then wait for it (see "Watching CI").
5. Merge the PR, then release `<new-version>` (see "Releasing").

Merges that only touch `docs/` or `.github/` (e.g. most Dependabot PRs) don't change what users install, so they don't warrant a release on their own.

## Releasing

To release version `<v>` from main:

1. `git fetch origin` and check that `git show origin/main:version` is `<v>`. If not, stop and report it.
2. `gh workflow run release.yml --ref main -f full-release=true`.
3. Find the new run with `gh run list --workflow release.yml --limit 1` and `gh run watch <run-id> --exit-status`. Do not rerun a failed release; report it.
4. Verify it:
   - `gh release view <v> --json url,isPrerelease,assets` shows the release with the plugin zip attached.
   - `gh api repos/alexklibisz/elastiknn/releases/latest -q .tag_name` is `<v>`.
   - `https://pypi.org/project/elastiknn-client/<v>/` returns 200 (`curl -s -o /dev/null -w '%{http_code}' <url>`). PyPI can take a few minutes to show it.

## Report

Write a short summary to `$GITHUB_STEP_SUMMARY` (or print it, when running locally) with:

- PRs merged, closed, and left open, with reasons.
- Fixes made, with the PRs they went into.
- Elasticsearch upgrades done, and any left open for review.
- Releases cut, with links.

If anything needs a human (a real CI failure, a PR that needs more than small fixes, a failed release), open one issue titled `Maintenance: <short description>` that links to the relevant PRs (and the workflow run, `$GITHUB_SERVER_URL/$GITHUB_REPOSITORY/actions/runs/$GITHUB_RUN_ID`, when running in GitHub Actions). Before opening it, check `gh issue list --state open --search "Maintenance in:title"` and comment on an existing issue instead of opening a duplicate.
