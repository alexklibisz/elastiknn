---
name: maintenance
description: "Routine maintenance: merge green dependency PRs, upgrade to new Elasticsearch patch releases, and cut releases."
---

Run the maintenance procedure below. It is designed to run unattended, so assume nobody is available to answer questions. When this procedure says to stop, open an issue instead of asking.

CI takes about 25 minutes, so waiting on CI and releases takes a long time; that is expected.

## Watching CI

To wait for CI on a branch, find the latest run with `gh run list --branch <branch> --workflow CI --limit 1`, then `gh run watch <run-id> --exit-status`. If it fails, look at `gh run view <run-id> --log-failed`, rerun once with `gh run rerun <run-id> --failed`, and watch it again.

## Rules

- Never force push, delete branches other than merged PR branches, delete releases, or change workflow files.
- Merge PRs with `gh pr merge <number> --squash --delete-branch`, and only when every check is green.
- A failing CI run gets one rerun (see "Watching CI"). `PanamaFloatVectorOpsSpec` is a known source of flakes. If the rerun also fails, the failure is real.
- Never merge a PR that changes code beyond version numbers. Leave it open for a human to review.
- If anything goes wrong that this procedure doesn't cover, stop and open an issue (see "Report").

## 1. Merge dependency PRs

List open PRs from Scala Steward and Dependabot:

```bash
gh pr list --state open --json number,title,author,mergeable,statusCheckRollup \
  -q '.[] | select(.author.login == "app/alexklibisz-scala-steward" or .author.login == "app/dependabot")'
```

- Skip PRs that bump Elasticsearch itself; step 2 handles those. Close them with a comment if step 2 supersedes them.
- If a newer PR supersedes an older one for the same dependency, close the older one with a comment.
- Merge PRs whose checks are all green.
- For a PR with failing checks, rerun it once and watch it (see "Watching CI"). Merge it if it passes. If it still fails, leave it open and note it in the report.
- For a PR with merge conflicts, leave it for the next run. Scala Steward rebases its PRs on its next run; for Dependabot, comment `@dependabot rebase`.

Pull main after merging: `git checkout main && git pull`.

## 2. Upgrade Elasticsearch

Find the Elasticsearch patch releases newer than `ElasticsearchVersion` in `build.sbt` on the same minor line:

```bash
gh release list --repo elastic/elasticsearch --limit 60 --json tagName,isPrerelease -q '.[] | select(.isPrerelease | not) | .tagName'
```

Work through them in ascending order. For each version `V`:

1. From an up-to-date main, create branch `upgrade-es-V`.
2. Follow `skills/upgrade-elasticsearch/SKILL.md` to upgrade to `V` and open the PR. In the PR body, state the Lucene version and whether Elastic4s or the Python client changed. That skill says to keep fixing until CI is green; here, the stop conditions below take precedence.
3. Wait for CI (see "Watching CI").
4. If CI passes and the PR only changes version numbers, merge it, then release `V.0` (see "Releasing").

Stop the Elasticsearch upgrades (but continue to step 3) when:

- The next release is a new minor or major version (e.g. 9.6.0). Do not open a PR for it; note it in the report. Minor upgrades have needed code changes before (e.g. 9.5.0), which need human review.
- Compile, unit tests, or CI fail. You may push fixes to the PR, but leave it open for review and don't merge it.

## 3. Release dependency updates

If step 1 merged at least one PR that changes the plugin or the Python client, and step 2 did not release anything, cut a release that bumps the 4th digit of the version (e.g. `9.5.5.1` to `9.5.5.2`):

1. From an up-to-date main, create branch `release/<new-version>`.
2. Update `version` and the release URLs in `docs/pages/installation.md`.
3. Commit as `Release <new-version>`, push, and open a PR with the same title.
4. CI doesn't run automatically for version-only changes, so trigger it: `gh workflow run ci.yaml --ref release/<new-version>`, then wait for it (see "Watching CI").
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
- Elasticsearch upgrades done, and any skipped (e.g. a new minor version available).
- Releases cut, with links.

If anything needs a human (a real CI failure, a new minor version, a PR with code changes, a failed release), open one issue titled `Maintenance: <short description>` that links to the relevant PRs (and the workflow run, `$GITHUB_SERVER_URL/$GITHUB_REPOSITORY/actions/runs/$GITHUB_RUN_ID`, when running in GitHub Actions). Before opening it, check `gh issue list --state open --search "Maintenance in:title"` and comment on an existing issue instead of opening a duplicate.
