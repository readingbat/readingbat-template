# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.14.0] - 2026-12-31

### Changed

- Bumped `readingbat-core` / `readingbat-kotest` 3.8.0 → 3.10.0. This also moves common-utils 6.1.0 → 6.2.0, which now comes in through readingbat-core.
- Corrected the `contentCachingEnabled` comment in `application.conf`: content is kept in the DBMS, not Redis.
- Bumped the project version 1.13.0 → 1.14.0 in `gradle.properties`.

### Removed

- The common-utils BOM platform and the direct `core-utils` dependency in `build.gradle.kts`, along with the `utils`, `common-utils-bom`, and `core-utils` entries in `gradle/libs.versions.toml`. readingbat-core exposes `core-utils` to its consumers, so `Content.kt`, `ContentTests.kt`, and `HasEvens.java` compile unchanged, and the `readingbat` version now sets the common-utils version. `grpc-utils`, which only prometheus-proxy asks for, resolves to 6.1.0 while the other modules resolve to 6.2.0.

### Fixed

- Log lines no longer show the wrong year around New Year. `logback.xml` and `logback-test.xml` used `YYYY`, the week-based year, so 2026-12-31 was logged as 2027-12-31. They now use `yyyy`.

### Security

- readingbat-core 3.10.0 fixes a script injection in the class summary page: a crafted link could run script in the account of the teacher who opened it. Every readingbat-core version from 1.3.0 to 3.9.0 is affected.

## [1.13.0] - 2026-12-20

### Changed

- Bumped `readingbat-core` / `readingbat-kotest` 3.7.0 → 3.8.0, whose prometheus-proxy 4.11.0 is a security release, and `core-utils` 5.5.0 → 6.1.0, the common-utils version readingbat-core 3.8.0 is built on: 6.x isn't binary compatible with 5.x, so the two move together. Kotest 6.2.7 → 6.3.0 and Ktor 3.6.2 → 3.6.3 match what readingbat-core 3.8.0 brings.
- Bumped the lint plugins: Kotlinter 5.7.0 → 6.0.0 (now running ktlint 1.8.0) and detekt 2.0.0-alpha.7 → 2.0.0-alpha.8. Both pass on the existing sources with no changes.
- Upgraded the Gradle wrapper 9.9.3 → 9.9.4 (`gradle-wrapper.properties` and the `gradle-wrapper` key in `gradle/libs.versions.toml`). `gradle-wrapper.jar`, `gradlew`, and `gradlew.bat` are unchanged by this Gradle version.
- Reworded the comment on the common-utils BOM line in `build.gradle.kts`. prometheus-proxy 4.11.0 asks for common-utils 6.1.0 itself, so the BOM no longer overrides anything; it stays to keep every module on the catalog's `utils` version.
- Bumped the project version 1.12.0 → 1.13.0 in `gradle.properties`.

### Fixed

- Test stderr now shows in the console. `testLogging` listed `STANDARD_ERROR` and then set `showStandardStreams = false`, which removes both stream events, so anything a test wrote to stderr reached only the JUnit XML report.

## [1.12.0] - 2026-12-02

### Added

- `build.gradle.kts` imports `com.pambrose.common-utils:common-utils-bom` as a platform (new catalog entry `common-utils-bom`, at the `utils` version). This keeps every common-utils module on 5.5.0, including `grpc-utils`, which prometheus-proxy 4.8.0 would otherwise hold at 5.4.0.

### Changed

- Bumped dependencies: `readingbat-core` / `readingbat-kotest` 3.5.0 → 3.7.0, `core-utils` 5.1.1 → 5.5.0, Kotlin 2.4.21 → 2.5.0, Ktor 3.6.0 → 3.6.2, Kotest 6.2.5 → 6.2.7, `kotlin-logging` 8.0.4 → 8.0.7, detekt 2.0.0-alpha.6 → 2.0.0-alpha.7, and the ben-manes versions plugin 0.66.0 → 0.67.0.
- Upgraded the Gradle wrapper 9.8.1 → 9.9.3 (`gradle-wrapper.properties`, `gradle-wrapper.jar`, and the `gradle-wrapper` key in `gradle/libs.versions.toml`).
- Bumped the project version 1.11.0 → 1.12.0 in `gradle.properties`.

### Fixed

- Builds no longer print "Deprecated Gradle features were used in this build". detekt 2.0.0-alpha.7 stopped calling the deprecated `Configuration.setVisible()`.

## [1.11.0] - 2026-10-13

### Added

- `make versions-all` target: the ben-manes plugin's full plain report (`--output-formatter=plain`), up-to-date dependencies included.

### Changed

- Bumped dependencies: `readingbat-core` / `readingbat-kotest` 3.4.0 → 3.5.0, `core-utils` 3.2.2 → 5.1.1, Kotlin 2.4.10 → 2.4.21, and the ben-manes versions plugin 0.64.0 → 0.66.0.
- Upgraded the Gradle wrapper 9.7.1 → 9.8.1 (`gradle-wrapper.properties`, `gradle-wrapper.jar`, `gradlew.bat`, and the `gradle-wrapper` key in `gradle/libs.versions.toml`).
- `make versions` now lists only the dependencies that are behind, any that could not be checked, and a newer Gradle release, via a custom `outputFormatter` on `DependencyUpdatesTask` in `build.gradle.kts`. It no longer writes `build/dependencyUpdates/report.txt`; `make versions-all` still does.
- Bumped the project version 1.10.0 → 1.11.0 in `gradle.properties`.
- Set `org.gradle.jvmargs` in `gradle.properties`: a 4 GB heap for the Gradle and Kotlin daemons, a heap dump on `OutOfMemoryError`, and UTF-8 file encoding.

## [1.10.0] - 2026-09-21

### Added

- `.gitattributes` for cross-platform line-ending normalization: `gradlew` is pinned to `lf`, `*.bat` to `crlf`, and `*.jar` / `*.png` are marked `binary` so Git stops attempting text diffs or EOL conversion on them.

### Changed

- Bumped dependencies: `readingbat-core` / `readingbat-kotest` 3.3.1 → 3.4.0, Ktor 3.5.1 → 3.6.0, Kotest 6.2.3 → 6.2.5, detekt 2.0.0-alpha.5 → 2.0.0-alpha.6, Kotlinter 5.6.0 → 5.7.0, and the ben-manes versions plugin 0.57.0 → 0.64.0.
- Upgraded the Gradle wrapper 9.6.1 → 9.7.1 (`gradle-wrapper.properties`, `gradle-wrapper.jar`, and the `gradle-wrapper` key in `gradle/libs.versions.toml`).
- Bumped the project version 1.9.1 → 1.10.0 in `gradle.properties`.

## [1.9.1] - 2026-08-01

### Changed

- Bumped dependencies: `readingbat-core` / `readingbat-kotest` 3.3.0 → 3.3.1, `core-utils` 3.2.1 → 3.2.2, and the ben-manes versions plugin 0.54.0 → 0.57.0.
- Moved the ben-manes versions plugin to its current published coordinate: `com.github.ben-manes.versions` → `io.github.ben-manes.versions`. The catalog alias stays `ben-manes-versions`, so the `alias(libs.plugins.ben.manes.versions)` call site in `build.gradle.kts` and the `./gradlew dependencyUpdates` / `make versions` commands are unchanged.
- Trimmed `CLAUDE.md` from 89 lines to 31, removing guidance a session can reconstruct from the repo itself: the build-command list (mirrored by the self-documenting `make help`), the architecture tour, the dependency inventory, and the step-by-step CI description. The runtime gotchas (`initTestProperties()`, suspend `correctAnswers()`), build-configuration constraints (`gradle.properties` metadata, `FAIL_ON_PROJECT_REPOS`, configuration cache), pre-push lint etiquette, and DSL conventions remain.

## [1.9.0] - 2026-07-26

### Added

- GitHub Actions CI workflow (`.github/workflows/ci.yml`). Runs on pushes and pull requests targeting `master`: checks out the repo, sets up Temurin JDK 25 and Gradle, runs `./gradlew --rerun-tasks check`, then `./gradlew lintKotlin detekt`.

### Changed

- Bumped dependencies: `readingbat-core` / `readingbat-kotest` 3.2.1 → 3.3.0, Kotlin 2.4.0 → 2.4.10, Kotest 6.2.1 → 6.2.3, `core-utils` 2.9.3 → 3.2.1, and Kotlinter 5.5.0 → 5.6.0.
- Renamed the `[versions]` catalog key `ben-manes-versions` → `versions`. The plugin alias stays `ben-manes-versions`, so the `alias(libs.plugins.ben.manes.versions)` call site in `build.gradle.kts` is unchanged.

## [1.8.0] - 2026-07-03

### Added

- Detekt (`dev.detekt` 2.0.0-alpha.5) and Kotlinter (`org.jmailen.kotlinter` 5.5.0) Gradle plugins for static analysis and ktlint formatting.
- `.editorconfig` with project-wide formatting rules (UTF-8, LF, 2-space indent, 120-char max) and a curated set of disabled ktlint rules tuned to this codebase.
- Makefile targets `lint`, `format`, `detekt`, `detekt-baseline`, and a self-documenting `help` target driven by `##` annotations on each target.
- `_require-gradle-version` guard target that fails fast if `gradle/libs.versions.toml` parsing yields an empty version.

### Changed

- **Upgraded the JVM toolchain 17 → 25.** `gradle/libs.versions.toml` sets `jvm = "25"` (read by `build.gradle.kts`). A JDK 25 is now required to build.
- Bumped dependencies: `readingbat-core` 3.1.5 → 3.2.1, Kotlin 2.3.21 → 2.4.0, Ktor 3.4.3 → 3.5.1, Kotest 6.1.11 → 6.2.1, `core-utils` 2.8.2 → 2.9.3, `kotlin-logging` 8.0.02 → 8.0.4, and the Gradle wrapper 9.5.0 → 9.6.1.
- Updated `ContentTests` for readingbat-core's now-suspend `correctAnswers()`, so the answer assertion runs inside a `runBlocking { … }` block.
- Renamed the Kotlin challenge package `kgroup1` → `kgroup` for consistency with the documented layout.
- Enabled Gradle configuration cache (`org.gradle.configuration-cache=true`).
- Switched `tasks.shadowJar` to `DuplicatesStrategy.WARN` and dropped the `LICENSE*` exclude so duplicate-resource collisions are visible during the fat-jar build.
- Hardened `Makefile` `GRADLE_VERSION` parsing with `grep -E` + `sed -E` instead of a single positional `sed -n` regex; `upgrade-wrapper` now runs the Gradle wrapper twice so the wrapper script itself is regenerated.
- Narrowed the `io.ktor.server.testing.*` wildcard import in `ContentTests` to the specific `testApplication` symbol, per ktlint.
- `make uberjar` (and the documented `./gradlew uberjar` command) was broken — no such task exists. Pointed `make uberjar` at `./gradlew buildFatJar` and updated `CLAUDE.md` / `llms.txt` accordingly.
- Switched fat-jar configuration to Ktor's idiomatic `ktor { fatJar { archiveFileName = "server.jar" } }` block. `tasks.shadowJar` now only carries signature excludes (`META-INF/*.SF`, `*.DSA`, `*.RSA`). This reverses the 1.7.0 consolidation toward `tasks.shadowJar` and removes parallel configuration paths.
- Promoted `jvm` and `gradle-wrapper` versions into `gradle/libs.versions.toml`. `build.gradle.kts` reads the JVM toolchain via `libs.versions.jvm.get().toInt()`; the `Makefile`'s `upgrade-wrapper` target reads the Gradle version from the catalog.
- Renamed the version-catalog plugin alias `versions` → `ben-manes-versions` (the prior name collided with the `[versions]` table). Call site is now `alias(libs.plugins.ben.manes.versions)`.
- Tidied `build.gradle.kts`: dropped the redundant `application` plugin (the Ktor plugin already applies it) and gave the `stage` task a `group` and `description`.

### Removed

- Dropped Heroku deployment support: removed `Procfile`, `system.properties`, and the `heroku` / `logs` Makefile targets. Deploy the `./gradlew buildFatJar` output (`build/libs/server.jar`) instead.

### Fixed

- Source files (`Content.kt`, `kgroup/IntLambda1.kt`, `kgroup/StringLambda1.kt`) now end with a trailing newline, per `.editorconfig`.

## [1.7.0] - 2026-05-03

### Changed

- Moved `group` and `version` from `build.gradle.kts` to `gradle.properties`.
- Consolidated fat-jar configuration into a single `tasks.shadowJar` block; removed the redundant `ktor.fatJar` block.
- Standardized dependency coordinate style in `libs.versions.toml` to use `module = "group:name"` consistently.
- Grouped test dependencies into a `[bundles] testing` entry; `build.gradle.kts` now references `libs.bundles.testing`.
- Bumped `kotlin-logging` to 8.0.02, `readingbat` to 3.1.5, and `core-utils` to 2.8.2.
- Updated `README.md` and `CLAUDE.md` to document the new gradle layout (properties, settings, and the testing bundle).

### Added

- `CHANGELOG.md` and `RELEASE_NOTES.md`.

### Removed

- Dropped the unused `idea` Gradle plugin and its module configuration.

## [1.6.0] - 2026-04-30

### Changed

- Migrated repository configuration to `settings.gradle.kts` with `FAIL_ON_PROJECT_REPOS` enforcement.
- Bumped Gradle to 9.5.0; updated Kotlin, Ktor, and dependency versions.
- Migrated packages from JitPack to Maven Central.
- Adjusted `readingbat` group ID and cleaned up build configuration.

## [1.5.x]

### Changed

- Updated `readingbat` to 3.0.5; added `shadowJar` configuration and test logging.
- Modernized README and simplified build configuration.
- Fixed tests by adding `initTestProperties` and `ktor-server-config-yaml`.
- Upgraded Java toolchain to 17; removed `redisEnabled` config.
- Upgraded Gradle to 9.4.0; added `CLAUDE.md` and `llms.txt`.

## [1.4.x]

### Changed

- Upgraded Gradle to 9.0.0 and updated dependencies in `libs.versions.toml`.
- Converted to using `libs.versions.toml` for dependency management.

## Earlier

- Upgrades to Kotlin 2.1.0 / Ktor 3.0.1, `readingbat-core` 2.0.0, and various jar refreshes.

[1.14.0]: https://github.com/readingbat/readingbat-template/compare/1.13.0...1.14.0
[1.13.0]: https://github.com/readingbat/readingbat-template/compare/1.12.0...1.13.0
[1.12.0]: https://github.com/readingbat/readingbat-template/compare/1.11.0...1.12.0
[1.11.0]: https://github.com/readingbat/readingbat-template/compare/1.10.0...1.11.0
[1.10.0]: https://github.com/readingbat/readingbat-template/compare/1.9.1...1.10.0
[1.9.1]: https://github.com/readingbat/readingbat-template/compare/1.9.0...1.9.1
[1.9.0]: https://github.com/readingbat/readingbat-template/compare/1.8.0...1.9.0
[1.8.0]: https://github.com/readingbat/readingbat-template/compare/1.7.0...1.8.0
[1.7.0]: https://github.com/readingbat/readingbat-template/compare/1.6.0...1.7.0
[1.6.0]: https://github.com/readingbat/readingbat-template/releases/tag/1.6.0
