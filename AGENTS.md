# AGENTS.md

This file provides guidance for working with code in this repository.

## Build and Test Commands

### Task CLI

Use the `task` CLI — read Taskfile.yaml for all available tasks and to understand how they work.

### SBT

The underlying tool for most tasks is `sbt`, specifically `sbt -client` (thin client connecting to a persistent sbt server).
Sometimes you need to use it directly rather than using 

**Running a single test class:**
```bash
sbt -client "elastiknn-plugin/testOnly com.klibisz.elastiknn.query.SomeSpec"
```

### Integration Testing

Integration tests require a Docker cluster (see `dockerRunTestingCluster` / `dockerStopTestingCluster` tasks in Taskfile.yaml).

### Java Version

The project uses Java 21 (see `.tool-versions`). Manage via asdf. Building with a newer JDK will embed that version in `plugin-descriptor.properties`, causing the plugin install to fail in the Docker container (which runs ES's bundled JDK).

## Project Structure

The project has seven SBT subprojects (Scala 3.3.6):

| Module | Role |
|--------|------|
| `elastiknn-api4s` | API types: (`Vec`, `Mapping`, `NearestNeighborsQuery`, etc.) XContent serialization |
| `elastiknn-models` | LSH model implementations and vector similarity math (Java + Panama SIMD) |
| `elastiknn-lucene` | Custom Lucene queries (`MatchHashesAndScoreQuery`) and field types |
| `elastiknn-plugin` | ES plugin: mappers, query builders, score functions |
| `elastiknn-plugin-integration-tests` | Full end-to-end tests against a live ES cluster |
| `elastiknn-client-elastic4s` | Scala client library using elastic4s |
| `elastiknn-jmh-benchmarks` | JMH microbenchmarks |

Dependency order: `api4s` ← `models` ← `lucene` ← `plugin` ← `integration-tests`

## Key Version Variables (build.sbt)

```scala
ElasticsearchVersion  // must match docker/Dockerfile and version file
LuceneVersion         // must match the Lucene bundled in the ES release
ElastiknnVersion      // read from the `version` file (e.g. 8.18.4.0)
```

When upgrading ES, update all four: `build.sbt`, `docker/Dockerfile`, `docs/pages/installation.md`, and `version`. Also check whether the bundled Lucene version changed (`sbt elastiknn-plugin/dependencyTree | grep lucene`).

## Dependency Upgrades

Use the `upgrade-elasticsearch` skill to perform an Elasticsearch upgrade end-to-end. Read `skills/upgrade-elasticsearch/SKILL.md` when this task is requested and follow its instructions.

Other JVM dependencies are mostly handled by Scala Steward via automated PRs (see git log for the pattern).

Use the `maintenance` skill (`skills/maintenance/SKILL.md`) to merge dependency PRs, upgrade Elasticsearch, backport new patch releases to the previous two minor lines, make small fixes those updates need, and cut releases. Run it with `plan` (`/maintenance plan`) to see what it would do without changing anything.

## Backport Releases

To release a plugin for an older Elasticsearch version (e.g., 9.3.8 while main is on 9.4.x):

1. Create a `backport/<es-version>` branch from the latest tag for that minor version (e.g., `backport/9.3.8` from `9.3.4.0`), and push it.
2. Open a PR into the backport branch that upgrades Elasticsearch (same steps as the `upgrade-elasticsearch` skill). CI runs on PRs into `backport/**`.
3. After merging, run the Release workflow on the backport branch with both `full-release` and `backport` checked. The GitHub release is not marked as latest.

The workflow file is read from the branch it runs on, so changes to `.github/workflows/` must be cherry-picked onto backport branches.

## SIMD / Panama Vector API

`PanamaFloatVectorOps` uses `jdk.incubator.vector` for SIMD-accelerated dot product, cosine, L1, and L2 computations. It is enabled at runtime via the `elastiknn.jdk-incubator-vector.enabled` setting. The sbt server and ES container both need `--add-modules jdk.incubator.vector` (already configured in `.sbtopts` and `build.sbt`).

SIMD `reduceLanes(ADD)` can produce slightly different floating-point results before vs. after JIT compilation — relevant when writing determinism tests.

## CI

`.github/workflows/ci.yaml` runs: lint → compile → assemble → unit tests → start Docker cluster → integration tests. Scala compiler is strict (`CiMode`) when `CI=true`; locally it uses `DevMode` (relaxed).
