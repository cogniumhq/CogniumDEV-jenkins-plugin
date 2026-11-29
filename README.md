# cognium Jenkins plugin

Jenkins Pipeline plugin for [cognium](https://www.npmjs.com/package/cognium), the open-source checking engine behind [Cognium Autonomous Loop](https://cognium.net). It runs deterministic static analysis (SAST) with taint tracking against the workspace.

This plugin installs `cognium` into a temporary directory on the Jenkins **agent** (not globally) and runs `cognium scan`.

> **2.0 moves from `cognium-dev` to `cognium` 5.** The `cognium` step and its options are unchanged; `packageVersion` now names a `cognium` version and defaults to `5.0.0`. Stay on plugin 1.x to keep installing `cognium-dev`.

This plugin is **not** published to the Jenkins update center yet.

## Example Pipeline

```groovy
pipeline {
    agent any

    stages {
        stage('cognium scan') {
            steps {
                cognium(
                    path: '.',
                    packageVersion: '5.0.0',
                    format: 'text',
                    failOnFindings: false
                )
            }
        }
    }
}
```

### Blocking security gate

By default, security findings are logged and the build continues. To fail the step when Cognium reports security findings:

```groovy
cognium(
    path: '.',
    packageVersion: '5.0.0',
    failOnFindings: true
)
```

### Pin a scanner version

By default the plugin installs `cognium@5.0.0` from npm. Pass `latest` to follow new releases, or pin another 5.x version when a pipeline must stay on one scanner:

```groovy
cognium(
    path: '.',
    packageVersion: '5.0.0',
    failOnFindings: true
)
```

> **Package version:** Pin `packageVersion` to a specific `cognium` release for reproducible builds. `latest` installs the current npm release on every build and may change between builds. Versions below 5 are a different, deprecated scanner.

## Parameters

| Parameter        | Default  | Description                                                                                                                                                  |
| ---------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `path`           | `.`      | Path passed to `cognium scan` (relative to the workspace). |
| `packageVersion` | `5.0.0` | npm version or dist-tag of `cognium`. `latest` always installs the current npm release. Pin a 5.x version for a reproducible scanner. |
| `format`         | `text`   | `--format` (`text`, `json`, or `sarif`).                                                                                                                     |
| `output`         | unset    | Optional `--output` report path.                                                                                                                             |
| `severity`       | unset    | Optional `--severity` filter (for example `high` or `critical,high`).                                                                                        |
| `category`       | unset    | Optional `--category` filter (for example `security`).                                                                                                       |
| `failOnFindings` | `false`  | When `true`, security findings fail the step.                                                                                                                |

All parameters are optional. The Pipeline function name is `cognium`.

## Build result behavior

| Situation                                 | `failOnFindings: false` (default) | `failOnFindings: true` |
| ----------------------------------------- | --------------------------------- | ---------------------- |
| Scan exit code `0` (no security findings) | Success                           | Success                |
| Scan exit code `1` (security findings)    | Success (findings logged)         | Failure                |
| Any other non-zero scan exit code         | Failure                           | Failure                |
| Node.js / npm missing                     | Failure                           | Failure                |
| `cognium` install failure                 | Failure                           | Failure                |

This matches the Cognium Buildkite plugin: findings do not fail the job unless you opt in, while installation and operational errors always fail.

`cognium` 5 documents exit code `0` as nothing at or above `--severity`, `1` as findings at or above `--severity`, `2` as a usage or config error and `3` as an incomplete analysis (only with `--fail-on-partial`). That mapping is isolated in the plugin so it can be updated if the CLI contract changes.

## Requirements

* Jenkins 2.528.3 or newer (plugin baseline 2.528). Official Jenkins runtimes for this line are Java 17 or 21. The plugin does **not** require Java 25.
* A Jenkins agent with Node.js and npm on `PATH`.
* Node.js **>= 20.19.0**, which is what `cognium` 5 needs.
* Network access from the agent to the npm registry at scan time (the plugin installs `cognium` into a temporary directory).

The plugin does not use Jenkins credentials. Source is scanned on the agent; this plugin does not send code to Cognium.

## How it works

1. The `cognium` step runs on the agent that owns the workspace.
2. It checks that Node.js is on `PATH`.
3. It installs `cognium@<packageVersion>` into a temporary directory with `npm install --prefix` and `--ignore-scripts` (not a global install). The default is `5.0.0`.
4. It runs `cognium scan <path> --format ...` from that install (Windows uses `npm.cmd` / `cognium.cmd`).
5. It deletes the temporary directory even when the scan fails.

## Development

Build with Java 17 or 21 and Maven 3.9+ (Maven 3.10 is fine). Do not treat Java 25 as a plugin requirement; Jenkins 2.528 is not fully supported on Java 25.

```bash
mvn spotless:apply
mvn verify
```

`mvn verify` compiles the plugin, runs Spotless, SpotBugs, and the Jenkins test harness.

Optional local UI:

```bash
mvn hpi:run
```

`hpi:run` is **not** the supported way to validate this plugin. Pipeline test plugins are test-scoped, so the local Jenkins UI may not expose Pipeline jobs or `/pipeline-syntax/`. Use `mvn verify` instead.

### Tests

Tests do **not** download `cognium` from npm. They put fake `node` / `npm` executables on `PATH` and a fake `cognium` that honors `COGNIUM_TEST_EXIT_CODE`.

Covered behavior includes descriptor registration, defaults, Pipeline invocation, install failure, successful scan, findings with and without `failOnFindings`, operational errors, temporary directory cleanup, and Windows vs Unix command selection.

## Jenkins hosting

This plugin is not in the Jenkins update center yet. Hosting follows the Jenkins documentation:

* [Request hosting](https://www.jenkins.io/doc/developer/publishing/requesting-hosting/)
* Plugin ID / `artifactId`: `cognium`
* After adoption the GitHub repository is typically `jenkinsci/cognium-plugin`

Until then, keep `<gitHubRepo>` in `pom.xml` pointed at the current repository. Do not set it to `jenkinsci/...` until the Jenkins project actually hosts it.

## License

MIT. See [LICENSE.md](LICENSE.md).
