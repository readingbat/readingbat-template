# Release Notes

## v1.14.0 — 2026-12-31

A security release on top of 1.13.0. It moves readingbat-core to 3.10.0, which fixes a script injection that affects teachers, and stops declaring common-utils separately. **Upgrade if teachers sign in to your site.** It also fixes the year in log dates. There are no DSL, content, or Kotlin source changes. Existing `Content.kt` definitions compile and run unchanged, and the build still targets **JDK 25**. The minor-version bump reflects the readingbat-core minor bumps (3.8.0 → 3.10.0).

### Highlights

- **A link to a class summary can no longer run script.** In readingbat-core 1.3.0 through 3.9.0, a crafted link could run script in the account of the teacher who opened it. 3.10.0 fixes it.
- **readingbat-core / readingbat-kotest 3.8.0 → 3.10.0.** No call-site changes were required. This takes in two releases, [3.9.0](https://github.com/readingbat/readingbat-core/releases/tag/3.9.0) and [3.10.0](https://github.com/readingbat/readingbat-core/releases/tag/3.10.0). Beyond the security fix:
  - A server with `dbmsEnabled` and `contentCachingEnabled` on keeps its evaluated content in PostgreSQL. A restart serves it at once, and a push to a content repo reaches the site without a restart. Both settings are off in this template's `application.conf`.
  - A production server evaluates its challenges in the background after it starts, not the first time someone opens one.
  - One challenge that can't be evaluated no longer breaks other pages.
- **common-utils comes from readingbat-core.** `build.gradle.kts` no longer imports the common-utils BOM or declares `core-utils`, and the catalog no longer has a `utils` version. readingbat-core exposes `core-utils` to its consumers, so `FileSystemSource`, `GitHubRepo`, `OwnerType`, and `toDoubleQuoted` still resolve, and there is one version to bump instead of two that had to match.
- **Log dates show the right year.** `logback.xml` and `logback-test.xml` used `YYYY`, the week-based year, which is wrong for a few days around New Year: 2026-12-31 was logged as 2027-12-31. They now use `yyyy`.

### Dependencies

| Library          | Version       |
|------------------|---------------|
| Kotlin           | 2.5.0         |
| Ktor             | 3.6.3         |
| Kotest           | 6.3.0         |
| readingbat-core  | 3.10.0        |
| core-utils       | 6.2.0 (via readingbat-core) |
| kotlin-logging   | 8.0.7         |
| detekt           | 2.0.0-alpha.8 |
| kotlinter        | 6.0.0         |
| Gradle           | 9.9.4         |
| JDK toolchain    | 25            |

Only readingbat-core and core-utils changed from 1.13.0.

### Upgrade Notes

- **Forks that run with a database must migrate it before deploying.** readingbat-core 3.9.0 added a `content_snapshots` table. Without it the server still starts, but builds its content each time. Follow the upgrade steps in the [3.9.0 notes](https://github.com/readingbat/readingbat-core/releases/tag/3.9.0). 3.10.0 adds no further migration.
- **A production server needs memory at startup** to evaluate every challenge: on each start by default, or on the first start of each new readingbat-core version when content is stored. The 3.9.0 notes have measurements.
- **Descriptions that contain HTML with Tailwind classes may look different.** The 3.10.0 stylesheet has only the classes that ReadingBat's own pages use. Markdown descriptions, like the ones in this template, don't use any.
- **Forks with their own `logback.xml`** should check its date pattern for `YYYY` and change it to `yyyy`.
- **Forks that added other common-utils modules** through `utils` or the BOM need to keep those catalog entries and the platform line when they merge, with `utils` at 6.2.0.
- `grpc-utils` resolves to 6.1.0, the version prometheus-proxy 4.11.0 asks for, while the other common-utils modules resolve to 6.2.0. common-utils 6.2.0 is binary compatible with 6.1.0, and Netty still resolves to the patched 4.2.22.Final.
- JDK 25 is still required, unchanged since 1.8.0.

### Verification

- `./gradlew dependencies` shows readingbat-core and readingbat-kotest at 3.10.0. Every common-utils module except `grpc-utils` resolves to 6.2.0 on `runtimeClasspath` and `testRuntimeClasspath`, and `core-utils` is on `compileClasspath` without being declared.
- `make tests` (`./gradlew --rerun-tasks check`): BUILD SUCCESSFUL. All three `ContentTests` specs pass (`Test all challenges`, `Test with correct answers`, `Test individual challenges`).
- `./gradlew --rerun-tasks lintKotlin detekt --warning-mode all`: BUILD SUCCESSFUL, with no deprecation warnings.
- `./gradlew --rerun-tasks buildFatJar`: BUILD SUCCESSFUL. `java -jar build/libs/server.jar` starts in under a second. `/`, the three language pages, a group page, and one challenge page in each language all return 200, with no exceptions in the log.
- `make versions` prints `All dependencies are up to date`.
- `build/libs/readingbat-template-1.14.0.jar` shows the `gradle.properties` version bump took effect.

**Full Changelog:** https://github.com/readingbat/readingbat-template/compare/1.13.0...1.14.0

---

## v1.13.0 — 2026-12-20

A dependency-refresh release on top of 1.12.0, plus a fix so test stderr reaches the console. There are no DSL, content, or runtime source changes. Existing `Content.kt` definitions compile and run unchanged, and the build still targets **JDK 25**. The minor-version bump reflects the readingbat-core minor bump (3.7.0 → 3.8.0) and the core-utils major-version jump (5.5.0 → 6.1.0).

### Highlights

- **readingbat-core / readingbat-kotest 3.7.0 → 3.8.0.** No call-site changes were required. readingbat-core 3.8.0 brings prometheus-proxy 4.11.0, a security release. `correctAnswers()` is still a suspend function, so `ContentTests.kt` keeps its `runBlocking { … }` wrapper.
- **core-utils 5.5.0 → 6.1.0.** readingbat-core 3.8.0 is built on common-utils 6.1.0, and 6.x isn't binary compatible with 5.x, so `utils` has to move with it. `Content.kt` (`FileSystemSource`, `GitHubRepo`, `OwnerType`) and `ContentTests.kt` (`toDoubleQuoted`) compile unchanged.
- **The whole classpath agrees on common-utils 6.1.0 without help.** prometheus-proxy 4.11.0 asks for 6.1.0 itself, so `grpc-utils` no longer needs the BOM to lift it. The BOM line stays in `build.gradle.kts` so the catalog's `utils` version keeps setting every module, and its comment now says why.
- **Test stderr shows in the console.** `testLogging` listed `STANDARD_ERROR` and then set `showStandardStreams = false`, which removes both stream events. Anything a test wrote to stderr reached only the JUnit XML report. Stderr now prints; stdout stays hidden.
- **Kotlinter 5.7.0 → 6.0.0.** A major bump to the plugin, which now runs ktlint 1.8.0. `make lint` passes on the existing sources and `.editorconfig` with no changes.
- **detekt 2.0.0-alpha.7 → 2.0.0-alpha.8.** `--warning-mode all` still reports no deprecations.
- **Gradle 9.9.3 → 9.9.4.** `gradle-wrapper.properties` and the `gradle-wrapper` catalog key moved via `make upgrade-wrapper`. `gradle-wrapper.jar`, `gradlew`, and `gradlew.bat` are unchanged by this Gradle version.
- **Ktor 3.6.2 → 3.6.3 and Kotest 6.2.7 → 6.3.0**, matching what readingbat-core 3.8.0 brings.

### Dependencies

| Library          | Version       |
|------------------|---------------|
| Kotlin           | 2.5.0         |
| Ktor             | 3.6.3         |
| Kotest           | 6.3.0         |
| readingbat-core  | 3.8.0         |
| core-utils       | 6.1.0         |
| kotlin-logging   | 8.0.7         |
| detekt           | 2.0.0-alpha.8 |
| kotlinter        | 6.0.0         |
| Gradle           | 9.9.4         |
| JDK toolchain    | 25            |

Unchanged from 1.12.0: Kotlin, kotlin-logging, and the JDK toolchain.

### Upgrade Notes

- No source changes are required for forks that track this template. This release touches only `build.gradle.kts` (a comment and the test-logging fix), `gradle/libs.versions.toml`, `gradle/wrapper/gradle-wrapper.properties`, `gradle.properties`, and the docs.
- **Keep `utils` and `readingbat` in step.** readingbat-core 3.8.0 is built on common-utils 6.1.0, and 6.x isn't binary compatible with 5.x. A fork that keeps `utils` at 5.x while taking readingbat 3.8.0 won't actually get 5.x: the BOM is an ordinary platform, not an enforced one, so Gradle lifts every common-utils module to the 6.1.0 that readingbat-core requests, and the catalog then misstates what runs. Bump both together.
- **Forks with their own ktlint rules** should run `make lint` after pulling: Kotlinter 6.0.0 brings ktlint 1.8.0, which may flag code that 5.7.0 accepted.
- **Re-run `./gradlew --version` after pulling** so the new wrapper (9.9.4) downloads on first use.
- JDK 25 is still required, unchanged since 1.8.0.

### Verification

- `./gradlew dependencies` shows readingbat-core and readingbat-kotest at 3.8.0, prometheus-proxy at 4.11.0, Ktor (`ktor-server-core`) at 3.6.3, and Kotest at 6.3.0. Every `common-utils` module on `runtimeClasspath` and `testRuntimeClasspath` resolves to 6.1.0 with no conflict resolution. `dependencyInsight` shows prometheus-proxy 4.11.0 requesting `grpc-utils` 6.1.0 directly.
- `make tests` (`./gradlew --rerun-tasks check`): BUILD SUCCESSFUL. All three `ContentTests` specs pass (`Test all challenges`, `Test with correct answers`, `Test individual challenges`).
- `make lint` (`./gradlew lintKotlin detekt`): BUILD SUCCESSFUL. A forced rerun with `--warning-mode all` prints no deprecation warnings.
- `./gradlew --rerun-tasks buildFatJar`: BUILD SUCCESSFUL and produces `build/libs/server.jar`. `java -jar build/libs/server.jar` starts in under a second, and `/`, `/content/python`, `/content/java`, and `/content/kotlin` all return 200 with no exceptions in the log.
- `make versions` prints `All dependencies are up to date`.
- `./gradlew --version` reports Gradle 9.9.4. Running `make upgrade-wrapper` again leaves `gradle-wrapper.jar`, `gradlew`, and `gradlew.bat` byte-for-byte unchanged, so the wrapper upgrade is complete.
- `build/libs/readingbat-template-1.13.0.jar` shows the `gradle.properties` version bump took effect.

**Full Changelog:** https://github.com/readingbat/readingbat-template/compare/1.12.0...1.13.0

---

## v1.12.0 — 2026-12-02

A dependency-refresh release on top of 1.11.0. There are no DSL, content, or runtime source changes. The only build change imports the common-utils BOM so that every common-utils module resolves to 5.5.0. Existing `Content.kt` definitions compile and run unchanged, and the build still targets **JDK 25**. The minor-version bump reflects the readingbat-core minor bump (3.5.0 → 3.7.0) and the Kotlin 2.5 line.

### Highlights

- **readingbat-core / readingbat-kotest 3.5.0 → 3.7.0.** No call-site changes were required. `correctAnswers()` is still a suspend function, so `ContentTests.kt` keeps its `runBlocking { … }` wrapper.
- **core-utils 5.1.1 → 5.5.0.** A minor bump within the 5.x line. `Content.kt` (`FileSystemSource`, `GitHubRepo`, `OwnerType`) and `ContentTests.kt` (`toDoubleQuoted`) compile unchanged. readingbat-core 3.7.0 also requires 5.5.0 for every common-utils module it declares.
- **The common-utils BOM keeps every module on 5.5.0.** prometheus-proxy 4.8.0, which readingbat-core pulls in and which is the latest release, still asks for common-utils 5.4.0. Without the BOM, `grpc-utils` would stay at 5.4.0, because only prometheus-proxy requests it. `build.gradle.kts` now imports `com.pambrose.common-utils:common-utils-bom` as a platform at the catalog's `utils` version (new catalog entry `common-utils-bom`), so every common-utils module resolves to 5.5.0 on both the runtime and test classpaths.
- **Kotlin 2.4.21 → 2.5.0.** A minor bump. The `-Xreturn-value-checker=check` compiler flag on `compileKotlin` still reports nothing, and main and test sources compile with no warnings.
- **Gradle 9.8.1 → 9.9.3.** The wrapper jar, `gradle-wrapper.properties`, and the `gradle-wrapper` catalog key moved together via `make upgrade-wrapper`. `gradlew` and `gradlew.bat` are unchanged by this Gradle version. The configuration cache still stores and reuses entries.
- **The Gradle deprecation warning is gone.** detekt 2.0.0-alpha.7 no longer calls `Configuration.setVisible()`, so builds stop printing "Deprecated Gradle features were used in this build, making it incompatible with Gradle 10". `--warning-mode all` reports nothing.
- **Patch bumps.** Ktor 3.6.0 → 3.6.2, Kotest 6.2.5 → 6.2.7, kotlin-logging 8.0.4 → 8.0.7, and the ben-manes versions plugin 0.66.0 → 0.67.0.

### Dependencies

| Library          | Version       |
|------------------|---------------|
| Kotlin           | 2.5.0         |
| Ktor             | 3.6.2         |
| Kotest           | 6.2.7         |
| readingbat-core  | 3.7.0         |
| core-utils       | 5.5.0         |
| kotlin-logging   | 8.0.7         |
| detekt           | 2.0.0-alpha.7 |
| kotlinter        | 5.7.0         |
| Gradle           | 9.9.3         |
| JDK toolchain    | 25            |

Unchanged from 1.11.0: kotlinter and the JDK toolchain.

### Upgrade Notes

- No source changes are required for forks that track this template. This release touches only `build.gradle.kts` (the BOM platform), `gradle/libs.versions.toml`, `gradle/wrapper/*`, `gradle.properties`, and the docs.
- **The `utils` catalog version now sets every common-utils module.** That includes modules that are only reached transitively, such as `grpc-utils`. Forks that pin `utils` to their own version get that version across the board.
- **Re-run `./gradlew --version` after pulling** so the new wrapper (9.9.3) downloads on first use.
- JDK 25 is still required, unchanged since 1.8.0.

### Verification

- `./gradlew dependencyInsight` shows readingbat-core resolving to 3.7.0 and Ktor (`ktor-server-core`) to 3.6.2. Every `common-utils` module on `runtimeClasspath` and `testRuntimeClasspath` resolves to 5.5.0, and `grpc-utils` goes 5.4.0 → 5.5.0 through the BOM constraint.
- `make tests` (`./gradlew --rerun-tasks check`): BUILD SUCCESSFUL. All three `ContentTests` specs pass (`Test all challenges`, `Test with correct answers`, `Test individual challenges`).
- `make lint` (`./gradlew lintKotlin detekt`): BUILD SUCCESSFUL. A rerun with `--warning-mode all` prints no deprecation warnings.
- `make uberjar` (`./gradlew buildFatJar`): BUILD SUCCESSFUL and produces `build/libs/server.jar`. `java -jar build/libs/server.jar` starts in about 2s, and `/`, `/content/python`, `/content/java`, and `/content/kotlin` all return 200 with no exceptions in the log.
- `make versions` prints `All dependencies are up to date`.
- `./gradlew --version` reports Gradle 9.9.3. Running `make upgrade-wrapper` again leaves `gradle-wrapper.jar`, `gradlew`, and `gradlew.bat` byte-for-byte unchanged, so the wrapper upgrade is complete.
- `build/libs/readingbat-template-1.12.0.jar` shows the `gradle.properties` version bump took effect.

**Full Changelog:** https://github.com/readingbat/readingbat-template/compare/1.11.0...1.12.0

---

## v1.11.0 — 2026-10-13

A dependency-refresh release on top of 1.10.0 that also reworks how `make versions` reports dependency updates. There are no DSL, content, or runtime source changes. Existing `Content.kt` definitions compile and run unchanged, and the build still targets **JDK 25**. The minor-version bump reflects the readingbat-core minor bump, the core-utils major-version jump, and the new `make versions-all` target.

### Highlights

- **`make versions` lists only what is behind.** A custom `outputFormatter` on `DependencyUpdatesTask` (in `configureVersions()` in `build.gradle.kts`) replaces the plugin's report. It prints one line per outdated dependency (`group:name current -> latest`), a `?` line for each dependency that could not be checked, a line for a newer Gradle release, and `All dependencies are up to date` when nothing is behind. The existing pre-release filter is unchanged.
- **New `make versions-all` target.** It runs the same task with `--output-formatter=plain` to get the plugin's full report, which also lists every up-to-date dependency. Only this target writes `build/dependencyUpdates/report.txt` now.
- **readingbat-core / readingbat-kotest 3.4.0 → 3.5.0.** A minor bump; no call-site changes were required. `correctAnswers()` is still a suspend function, so `ContentTests.kt` keeps its `runBlocking { … }` wrapper.
- **core-utils 3.2.2 → 5.1.1.** This is two major versions. `Content.kt` (`FileSystemSource`, `GitHubRepo`, `OwnerType`) and `ContentTests.kt` (`toDoubleQuoted`) compile unchanged. readingbat-core 3.5.0 itself moved to the `common-utils` 5.1.1 line, so the whole runtime classpath agrees on 5.1.1 and no conflict resolution is involved.
- **Kotlin 2.4.10 → 2.4.21.** A patch bump. The `-Xreturn-value-checker=check` compiler flag on `compileKotlin` still reports nothing.
- **Gradle 9.7.1 → 9.8.1.** The wrapper jar, `gradle-wrapper.properties`, `gradlew.bat`, and the `gradle-wrapper` catalog key all moved together via `make upgrade-wrapper`. The configuration cache still stores and reuses entries.
- **ben-manes versions plugin 0.64.0 → 0.66.0.**
- **Gradle daemon JVM args.** `gradle.properties` now sets `org.gradle.jvmargs` to give the Gradle and Kotlin daemons a 4 GB heap, write a heap dump on `OutOfMemoryError`, and use UTF-8 file encoding.

### Dependencies

| Library          | Version       |
|------------------|---------------|
| Kotlin           | 2.4.21        |
| Ktor             | 3.6.0         |
| Kotest           | 6.2.5         |
| readingbat-core  | 3.5.0         |
| core-utils       | 5.1.1         |
| kotlin-logging   | 8.0.4         |
| detekt           | 2.0.0-alpha.6 |
| kotlinter        | 5.7.0         |
| Gradle           | 9.8.1         |
| JDK toolchain    | 25            |

Unchanged from 1.10.0: Ktor, Kotest, kotlin-logging, detekt, kotlinter, and the JDK toolchain.

### Upgrade Notes

- No source changes are required for forks that track this template. This release touches only `build.gradle.kts` (the `dependencyUpdates` formatter), the `Makefile`, `gradle/libs.versions.toml`, `gradle/wrapper/*`, `gradlew.bat`, `gradle.properties`, and the docs.
- **core-utils 5.1.1 removes or changes some public API**, including `ScopeFunctionsKt`, `SingleAssignVar.ThreadSafeSingleAssignVar`, `MiscFuncs.waitForPortAvailable` (which now returns `Boolean`), `toCreated(LocalDateTime)`, and the `SecureObjectInputStream`, `NonNullableAtomicReferenceDelegate`, and `SingleSetAtomicReferenceDelegate` constructors. This template uses none of them. Forks that call core-utils directly beyond what `Content.kt` uses should check their call sites against that list.
- **The new `org.gradle.jvmargs` asks for a 4 GB daemon heap.** On a machine with little memory, lower `-Xmx` in `gradle.properties`.
- **Re-run `./gradlew --version` after pulling** so the new wrapper (9.8.1) downloads on first use.
- Under Gradle 9.8.1 every build prints "Deprecated Gradle features were used in this build, making it incompatible with Gradle 10". The cause is detekt 2.0.0-alpha.6 calling `Configuration.setVisible()`, which Gradle 9.8 deprecated and plans to remove in Gradle 11. It's harmless for now and should go away with a later detekt release.
- `make versions` no longer writes `build/dependencyUpdates/report.txt`. Use `make versions-all` if you rely on that file.
- JDK 25 is still required, unchanged since 1.8.0.

### Verification

- `./gradlew dependencyInsight` shows readingbat-core 3.5.0 and every `common-utils` module resolving to 5.1.1 with no conflict resolution, and Ktor resolving to 3.6.0.
- `make tests` (`./gradlew --rerun-tasks check`): BUILD SUCCESSFUL. All three `ContentTests` specs pass (`Test all challenges`, `Test with correct answers`, `Test individual challenges`).
- `make lint` (`./gradlew lintKotlin detekt`): BUILD SUCCESSFUL.
- `make uberjar` (`./gradlew buildFatJar`): BUILD SUCCESSFUL and produces `build/libs/server.jar`. `java -jar build/libs/server.jar` starts in about 2s, and `/`, `/content/python`, `/content/java`, and `/content/kotlin` all return 200 with no exceptions in the log.
- `make versions` prints `All dependencies are up to date`. `make versions-all` writes `build/dependencyUpdates/report.txt`.
- `./gradlew --version` reports Gradle 9.8.1, so the wrapper upgrade took effect.
- `build/libs/readingbat-template-1.11.0.jar` shows the `gradle.properties` version bump took effect.

**Full Changelog:** https://github.com/readingbat/readingbat-template/compare/1.10.0...1.11.0

---

## v1.10.0 — 2026-09-21

A dependency-refresh release on top of 1.9.1, plus cross-platform line-ending normalization. There are no DSL, content, or runtime source changes — existing `Content.kt` definitions compile and run unchanged, and the build still targets **JDK 25**. The minor-version bump reflects the minor bumps in Ktor and readingbat-core rather than any change in this repo's own API.

### Highlights

- **readingbat-core / readingbat-kotest 3.3.1 → 3.4.0.** A minor bump; no call-site changes were required. `correctAnswers()` remains a suspend function, as it has since 3.2.0, so `ContentTests.kt` keeps its `runBlocking { … }` wrapper.
- **Ktor 3.5.1 → 3.6.0.** The catalog and readingbat-core 3.4.0 agree on this version — `runtimeClasspath` resolves `io.ktor:ktor-server-core` to 3.6.0 with no conflict resolution in play.
- **Kotest 6.2.3 → 6.2.5.** A patch bump; the `libs.bundles.testing` bundle and the StringSpec/JUnit5 setup are unchanged.
- **Gradle 9.6.1 → 9.7.1.** The wrapper jar, `gradle-wrapper.properties`, and the `gradle-wrapper` catalog key (consumed by the Makefile's version guard) all move together. The configuration cache continues to store and reuse entries.
- **Static-analysis and tooling bumps.** detekt 2.0.0-alpha.5 → 2.0.0-alpha.6, Kotlinter 5.6.0 → 5.7.0, and the ben-manes versions plugin 0.57.0 → 0.64.0. Both linters re-run clean under the new versions, so no `.editorconfig` changes were needed and the repo still requires no detekt baseline.
- **`.gitattributes` added.** Git now normalizes line endings per file type instead of relying on each contributor's `core.autocrlf` setting: `gradlew` is pinned to `lf` so the launcher stays executable on Linux and macOS after a Windows checkout, `*.bat` to `crlf`, and `*.jar` / `*.png` are marked `binary` so Git stops attempting text diffs or EOL conversion on them — which also keeps `gradle/wrapper/gradle-wrapper.jar` intact across wrapper upgrades.

### Dependencies

| Library          | Version       |
|------------------|---------------|
| Kotlin           | 2.4.10        |
| Ktor             | 3.6.0         |
| Kotest           | 6.2.5         |
| readingbat-core  | 3.4.0         |
| core-utils       | 3.2.2         |
| kotlin-logging   | 8.0.4         |
| detekt           | 2.0.0-alpha.6 |
| kotlinter        | 5.7.0         |
| Gradle           | 9.7.1         |
| JDK toolchain    | 25            |

Unchanged from 1.9.1: Kotlin, core-utils, kotlin-logging, and the JDK toolchain.

### Upgrade Notes

- No source changes are required for forks that track this template — this release touches only `gradle/libs.versions.toml`, `gradle/wrapper/*`, `gradle.properties`, `.gitattributes`, and the docs.
- **Re-run `./gradlew --version` after pulling** to let the new wrapper (9.7.1) download on first use. Forks that track their own Gradle version should bump the `gradle-wrapper` key in `gradle/libs.versions.toml` and run `make upgrade-wrapper`, which drives `./gradlew wrapper` from that key.
- **Windows contributors may see a one-time line-ending renormalization** the first time they check out with `.gitattributes` in place. `git add --renormalize .` resolves any spurious whole-file diffs.
- JDK 25 remains required, unchanged from 1.8.0.
- Deliberately not adopted in this release: Kotlin 2.4.20 and core-utils 3.2.3 / 4.1.0, all of which `./gradlew dependencyUpdates` reports as available.

### Verification

- `./gradlew --rerun-tasks check` — BUILD SUCCESSFUL; all three `ContentTests` specs pass (`Test all challenges`, `Test with correct answers`, `Test individual challenges`), 3 tests, 0 failures, 0 errors.
- `./gradlew lintKotlin detekt` — BUILD SUCCESSFUL; both checks run cleanly.
- `./gradlew buildFatJar` — BUILD SUCCESSFUL; produces `build/libs/server.jar`.
- `./gradlew dependencyUpdates` — BUILD SUCCESSFUL under the bumped plugin version.
- `./gradlew --version` reports Gradle 9.7.1, confirming the wrapper upgrade took effect.
- `build/libs/readingbat-template-1.10.0.jar` confirms the `gradle.properties` version bump took effect.

**Full Changelog:** https://github.com/readingbat/readingbat-template/compare/1.9.1...1.10.0

---

## v1.9.1 — 2026-08-01

A patch release on top of 1.9.0: a dependency refresh, a build-plugin coordinate fix, and a `CLAUDE.md` trim. There are no DSL, content, or runtime source changes — existing `Content.kt` definitions compile and run unchanged, and the build still targets **JDK 25**.

### Highlights

- **readingbat-core / readingbat-kotest 3.3.0 → 3.3.1.** A patch bump; no call-site changes were required. `correctAnswers()` remains a suspend function, as it has since 3.2.0.
- **core-utils 3.2.1 → 3.2.2.** A patch bump on the 3.x line adopted in 1.9.0. The template's four call sites — `FileSystemSource`, `GitHubRepo`, and `OwnerType.Organization` in `Content.kt`, plus `toDoubleQuoted` in `ContentTests.kt` — compile unchanged.
- **ben-manes versions plugin 0.54.0 → 0.57.0, with a coordinate move.** The plugin's published ID changed from `com.github.ben-manes.versions` to `io.github.ben-manes.versions`; `gradle/libs.versions.toml` now points at the new ID. The catalog alias stays `ben-manes-versions`, so `alias(libs.plugins.ben.manes.versions)` in `build.gradle.kts` is untouched and `./gradlew dependencyUpdates` / `make versions` behave exactly as before.
- **`CLAUDE.md` trimmed 89 → 31 lines.** Removed the guidance a session can reconstruct from the repo itself — the build-command list (already surfaced by the self-documenting `make help`), the architecture tour, the dependency inventory, and the step-by-step CI description. What stays is the material the code can't teach: the `initTestProperties()` and suspend-`correctAnswers()` runtime gotchas, the `gradle.properties` / `FAIL_ON_PROJECT_REPOS` / configuration-cache build constraints, the pre-push lint etiquette, and the DSL conventions.

### Dependencies

| Library          | Version       |
|------------------|---------------|
| Kotlin           | 2.4.10        |
| Ktor             | 3.5.1         |
| Kotest           | 6.2.3         |
| readingbat-core  | 3.3.1         |
| core-utils       | 3.2.2         |
| kotlin-logging   | 8.0.4         |
| detekt           | 2.0.0-alpha.5 |
| kotlinter        | 5.6.0         |
| Gradle           | 9.6.1         |
| JDK toolchain    | 25            |

### Upgrade Notes

- No source changes are required for forks that track this template — this release touches only `gradle/libs.versions.toml`, `gradle.properties`, `CLAUDE.md`, and the release docs.
- **Forks that declare the ben-manes versions plugin themselves must update the coordinate** from `com.github.ben-manes.versions` to `io.github.ben-manes.versions`. Forks that consume it through this repo's catalog alias need no change.
- JDK 25 remains required, unchanged from 1.8.0.

### Verification

- `./gradlew --rerun-tasks check` — BUILD SUCCESSFUL; all three `ContentTests` specs pass (`Test all challenges`, `Test with correct answers`, `Test individual challenges`), 3 tests, 0 failures, 0 errors.
- `./gradlew buildFatJar` — BUILD SUCCESSFUL; produces `build/libs/server.jar`.
- `./gradlew lintKotlin detekt` — both checks run cleanly.
- `./gradlew dependencyUpdates` — BUILD SUCCESSFUL under the new plugin coordinate, confirming the ID move resolves.
- `build/libs/readingbat-template-1.9.1.jar` confirms the `gradle.properties` version bump took effect.

**Full Changelog:** https://github.com/readingbat/readingbat-template/compare/1.9.0...1.9.1

---

## v1.9.0 — 2026-07-26

A dependency-refresh and CI release on top of 1.8.0. There are no DSL, content, or runtime source changes — existing `Content.kt` definitions compile and run unchanged, and the build still targets **JDK 25**.

### Highlights

- **GitHub Actions CI.** `.github/workflows/ci.yml` runs on pushes and pull requests targeting `master`. It checks out the repo, installs Temurin JDK 25, sets up Gradle via `gradle/actions/setup-gradle@v4`, runs `./gradlew --rerun-tasks check`, then runs `./gradlew lintKotlin detekt`. Lint and static analysis are now enforced on every PR rather than by convention.
- **readingbat-core / readingbat-kotest 3.2.1 → 3.3.0.** No call-site changes were required; `correctAnswers()` remains a suspend function as of 3.2.0.
- **core-utils 2.9.3 → 3.2.1.** A major-version bump of a library the template uses directly — `FileSystemSource`, `GitHubRepo`, and `OwnerType.Organization` in `Content.kt`, and `toDoubleQuoted` in `ContentTests.kt`. All four call sites compile unchanged against 3.x.
- **Kotlin 2.4.0 → 2.4.10, Kotest 6.2.1 → 6.2.3, Kotlinter 5.5.0 → 5.6.0.**
- **Catalog version key renamed.** `[versions] ben-manes-versions` → `versions`. The plugin alias remains `ben-manes-versions`, so `alias(libs.plugins.ben.manes.versions)` in `build.gradle.kts` is unchanged. This affects only the `version.ref` inside `libs.versions.toml`.

### Dependencies

| Library          | Version       |
|------------------|---------------|
| Kotlin           | 2.4.10        |
| Ktor             | 3.5.1         |
| Kotest           | 6.2.3         |
| readingbat-core  | 3.3.0         |
| core-utils       | 3.2.1         |
| kotlin-logging   | 8.0.4         |
| detekt           | 2.0.0-alpha.5 |
| kotlinter        | 5.6.0         |
| Gradle           | 9.6.1         |
| JDK toolchain    | 25            |

### Upgrade Notes

- No source changes are required for forks that track this template — this release touches only `.github/workflows/ci.yml`, `gradle/libs.versions.toml`, and `gradle.properties`.
- Forks that add their own `[versions] ben-manes-versions` entry should rename the key to `versions` (or leave theirs alone and keep their own `version.ref`).
- Forks with custom code against `core-utils` 2.x should re-verify against 3.x; the template's own usage needed no changes, but 3.0.0 is a major release.
- JDK 25 remains required, unchanged from 1.8.0.

### Verification

- `./gradlew --rerun-tasks check` — BUILD SUCCESSFUL; all three `ContentTests` specs pass (`Test all challenges`, `Test with correct answers`, `Test individual challenges`).
- `./gradlew buildFatJar` — BUILD SUCCESSFUL; produces `build/libs/server.jar`.
- `./gradlew lintKotlin detekt` — both checks run cleanly on `master`.
- `build/libs/readingbat-template-1.9.0.jar` confirms the `gradle.properties` version bump took effect.

**Full Changelog:** https://github.com/readingbat/readingbat-template/compare/1.8.0...1.9.0

---

## v1.8.0 — 2026-07-03

A linting and toolchain-modernization release on top of 1.7.0. The content DSL is unchanged, but the project now targets **JDK 25** and picks up **readingbat-core 3.2.1**, which adjusts one test call site.

### Highlights

- **JVM toolchain 17 → 25.** `gradle/libs.versions.toml` sets `jvm = "25"` (read by `build.gradle.kts` for the toolchain). **A JDK 25 is now required to build.**
- **readingbat-core 3.1.5 → 3.2.1.** `correctAnswers` is now a suspend function; `ContentTests` calls `correctAnswers()` inside a `runBlocking { … }` block. Existing `Content.kt` definitions compile and run unchanged.
- **Linting wired in.** Detekt (`dev.detekt` 2.0.0-alpha.5) and Kotlinter (`org.jmailen.kotlinter` 5.5.0) Gradle plugins are now applied, with matching `make lint` / `make format` / `make detekt` / `make detekt-baseline` shortcuts.
- **`.editorconfig` landed.** Project-wide formatting rules (UTF-8, LF, 2-space indent, 120-char max, final newline) plus a curated set of disabled ktlint rules tuned to this codebase.
- **Gradle configuration cache enabled.** `org.gradle.configuration-cache=true` in `gradle.properties`. New build logic should be configuration-cache-compatible.
- **Self-documenting Makefile.** `##` annotations on each target are surfaced via `make help`; a `_require-gradle-version` guard prevents silent wrapper-upgrade failures, and `upgrade-wrapper` runs the wrapper twice so the wrapper script regenerates.
- **ShadowJar duplicates surface.** `tasks.shadowJar` now uses `DuplicatesStrategy.WARN` (dropping the `LICENSE*` exclude) so duplicate-resource collisions in the fat jar are visible.
- **Fixed broken fat-jar make target.** `make uberjar` (and the previously documented `./gradlew uberjar`) referenced a task that does not exist. The Makefile now invokes `./gradlew buildFatJar`; `CLAUDE.md` and `llms.txt` updated to match.
- **Single fat-jar configuration path.** Switched to Ktor's idiomatic `ktor { fatJar { archiveFileName = "server.jar" } }` block; `tasks.shadowJar` now only carries the META-INF signature excludes. Reverses the 1.7.0 direction (consolidation onto `tasks.shadowJar`) in favor of the Ktor-recommended API.
- **JVM and Gradle versions now in the catalog.** `gradle-wrapper = "9.6.1"` and `jvm = "25"` are tracked under `[versions]` in `gradle/libs.versions.toml`. `build.gradle.kts` reads `libs.versions.jvm.get().toInt()` for the toolchain; `Makefile` reads `gradle-wrapper` from the catalog when running `upgrade-wrapper`.
- **Catalog plugin alias renamed.** `versions` → `ben-manes-versions` to avoid the name collision with the `[versions]` table. Call site is `alias(libs.plugins.ben.manes.versions)`.
- **Kotlin challenge package renamed.** `kgroup1` → `kgroup` to match the documented layout.
- **Dropped Heroku deployment support.** Removed `Procfile`, `system.properties`, and the `heroku` / `logs` Makefile targets; deploy the `./gradlew buildFatJar` output (`build/libs/server.jar`) instead.

### Dependencies

| Library          | Version       |
|------------------|---------------|
| Kotlin           | 2.4.0         |
| Ktor             | 3.5.1         |
| Kotest           | 6.2.1         |
| readingbat-core  | 3.2.1         |
| core-utils       | 2.9.3         |
| kotlin-logging   | 8.0.4         |
| detekt           | 2.0.0-alpha.5 |
| kotlinter        | 5.5.0         |
| Gradle           | 9.6.1         |
| JDK toolchain    | 25            |

### Upgrade Notes

- **Install a JDK 25** — the toolchain target moved from 17 to 25.
- Forks invoking `./gradlew uberjar` should switch to `./gradlew buildFatJar` (or use `make uberjar`).
- Forks referencing `libs.plugins.versions` should rename to `libs.plugins.ben.manes.versions`.
- Forks referencing the `kgroup1` package should rename it to `kgroup`.
- Run `make lint` (or `./gradlew lintKotlin detekt`) before submitting changes — CI/local builds will surface style and static-analysis violations.

### Verification

- `./gradlew --rerun-tasks check` — all challenge tests pass.
- `./gradlew buildFatJar` — produces `build/libs/server.jar`.
- `./gradlew lintKotlin detekt` — both checks run cleanly on `master`.
- `make -n upgrade-wrapper` expands to `./gradlew wrapper --gradle-version=9.6.1 --distribution-type=bin` (run twice).
- `make help` lists every documented Makefile target.

**Full Changelog:** https://github.com/readingbat/readingbat-template/compare/1.7.0...1.8.0

---

## v1.7.0 — 2026-05-03

A build-housekeeping release. No DSL or runtime behavior changes — existing `Content.kt` definitions compile and run unchanged.

### Highlights

- **Project metadata moved to `gradle.properties`:** `group` and `version` are no longer hard-coded in `build.gradle.kts`.
- **Single source of truth for fat-jar config:** consolidated into `tasks.shadowJar`; removed the duplicate `ktor.fatJar` block.
- **Cleaner version catalog:** all entries in `libs.versions.toml` now use the `module = "group:name"` style, and test dependencies are grouped into a `[bundles] testing` entry consumed via `libs.bundles.testing`.
- **Dropped the unused `idea` Gradle plugin.**

### Dependencies

| Library          | Version  |
|------------------|----------|
| Kotlin           | 2.3.21   |
| Ktor             | 3.4.3    |
| Kotest           | 6.1.11   |
| readingbat-core  | 3.1.5    |
| core-utils       | 2.8.2    |
| kotlin-logging   | 8.0.02   |

### Documentation

- Added `CHANGELOG.md` (Keep a Changelog format).
- Updated `README.md` and `CLAUDE.md` to reflect the new gradle layout.

### Upgrade Notes

- If you have a fork that overrides `version` in `build.gradle.kts`, move it to `gradle.properties` instead.
- If you previously referenced JitPack in a fork, remove any `maven { url "https://jitpack.io" }` declarations — they are rejected by `FAIL_ON_PROJECT_REPOS` in `settings.gradle.kts`.
- JDK 17 toolchain is required.

### Verification

- `./gradlew --rerun-tasks check` — all challenge tests pass.
- `./gradlew buildFatJar` — produces a runnable `build/libs/server.jar`.
- `./gradlew properties` — confirms `group=com.readingbat` and `version=1.7.0`.

---

**Full Changelog:** https://github.com/readingbat/readingbat-template/compare/1.6.0...1.7.0
