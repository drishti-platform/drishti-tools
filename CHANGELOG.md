<!-- Copyright (c) 2026 Ashutosh Sinha <ajsinha@gmail.com>. All rights reserved. Drishti Tools. Proprietary: see LICENSE. -->
# Changelog

Entries are written per release; unreleased work is listed first.

## Unreleased

- **Build plugins (i12).** maven-compiler-plugin 3.16.0.
- **JUnit 6.1.3 (i12).** Jupiter and Platform share one number (6.1.3); no test source needed a change.
- **Apache POI 5.4.1 to 6.0.1 (i12)**: the xlsx test oracle (`tools-xlsx` tests only); every workbook the writer makes still reads back cell-equal.
- **Java 25 (i12).** The build level, the enforcer rule and the compiler plugin move to Java 25 (`[25,26)`, plugin 3.14.1); Java 21 is retired.
- `tools-codec` `Zips`: deterministic zip writing (`write`, `toBytes`: entries sorted, every timestamp fixed, same content gives the same bytes), a streaming `Writer` (duplicate and unsafe names refused), and reading (`read`, `extract`) that refuses zip-slip names (`safeName`) and stops at a byte cap. JDK only.
- `tools-net` `HttpClients`: the one `HttpClient` builder, with the proxy (`ProxySettings`) and TLS material (`TlsHttp`) applied and a connect timeout (default 10 s); `forTarget(settings, url, urlSetting)` decides both from settings; no global state.
- `tools-files` `JvmTemp`: the `-Djava.io.tmpdir` check (`passed`), its warning, `ensureExists`, `sweep` of stale native-library copies in a folder the owner names (name pattern a parameter), and `copyNative` (atomic, removed at exit and with the `TempFolder`).
- `tools-guards` kit: `HeaderAndLineCap.withoutHeader` takes the header mark (and the line window) as parameters; the one-argument form keeps the old mark.
- API-surface baselines of the three modules grow (additive).
- **IDE launchers follow the platform standard**: one `run-configs/` at the repository root, every launcher named `Tools: <verb> <what>` (IntelliJ folder `Tools`), the same names as the VS Code tasks and launches; missing launchers added; the check `LaunchersTest` (a test) keeps names, files and workspace in step.

## 1.2.0 (2026-12-11)

- `RetryPolicy.of(prefix, lookup, area)`: the host names the settings prefix (the framework and Drishti AI pass `drishti.retry`); no Tools source names a product (the guard `NoProductNameTest` is green again), the four moved files carry Tools' header, and the API-surface and dependency baselines of `tools-concurrent` and `tools-files` are rewritten for the retry classes and `FileReplace`.
- The i10 group id rename: every module is `com.ash.drishtiplatform.tools:*`, packages `com.ash.drishtiplatform.tools.<module>`; one version, 1.2.0, for every module and `tools-bom`.

- tools-files: `FileReplace.atomically(tmp, file)` (atomic replace, retried for five seconds on Windows when the old file is held open), moved from the Drishti framework so the engines and the framework share one copy; tools-concurrent: the retry classes (W1). (This release is that bump.)

**Part of Drishti i10a, the structure release (2026-12-11).** The extension API, Drishti AI, the platform engines and Rūpaka are products of their own, the server is carved into capability jars, and every Maven coordinate is `com.ash.drishtiplatform.<product>`. The versions that go together (the index repository's `COMPATIBILITY.md`, row `i10a`):

| Product | Version | Tag |
|---|---|---|
| Drishti (framework) | i10a | `v2.9.11.i_10a` |
| Drishti API | 0.9.0 | `v0.9.0` |
| Drishti AI | 0.9.0 | `v0.9.0` |
| Drishti Platform Engines | 0.2.0 | `v0.2.0` |
| Rachana | 1.7.0 | `v1.7.0` |
| Drishti Elements | 3.8.1 | `v3.8.1` |
| Drishti Lake | 0.9.5 | `v0.9.5` |
| Drishti Tools | 1.2.0 | `v1.2.0` |
| GenUI sample | 1.2.2 | `v1.2.2` |
| Drishti Rūpaka | 0.9.0 | `v0.9.0` |
| Drishti Banking | 1.1.0 | `v1.1.0` |
| Drishti Risk | 0.2.5 | `v0.2.5` |
| Drishti Genomics | 0.1.2 | `v0.1.2` |

Known items of i10a (all products): some Python tools tests that start a JVM are load-sensitive (they pass alone); the Rūpaka standalone host is not in i10a (Rūpaka 0.9.0 is the `rupaka` module);
twelve framework mechanisms are covered only through Banking's tests; the Analytics engine is off by default until measured; the cluster Net tests are parked for Drill B (the final i10).

Upgrade: take the i10a tags with `python clone_all.py --release i10a` and `build_all.py` of the index repository (the install order is Tools, Rachana, Lake, Drishti API, Drishti AI, Drishti Platform Engines, then the framework); the steps are in the framework's [Deployment and QA guide](https://github.com/drishti-platform/drishti/blob/v2.9.11.i_10a/docs/DEPLOYMENT_AND_QA_GUIDE.md) (section 4.1) and, on Windows, [WINDOWS_DEPLOYMENT_i10a.md](https://github.com/drishti-platform/drishti/blob/v2.9.11.i_10a/docs/WINDOWS_DEPLOYMENT_i10a.md).

## 1.1.0 (2026-11-21)

- Automatic-Module-Name on every module (com.ash.drishtiplatform.tools.<module>)

## 1.0.0 (2026-11-21)

- The repository: Maven reactor `com.ash.drishtiplatform.tools` (JDK 21, `mvnw`), `tools-bom`, the guards (`tools-guards`), LICENSE, IDE launchers.
- `tools-settings`, `tools-net`, `tools-concurrent`, `tools-time`, `tools-testkit`: from Drishti `main` `9ce7c3170` with history,
  compared with Lake's copies; every place a product's name was written is a parameter (docs/ORIGINS.md).
- `tools-settings`: `PathAnchors` (new), `SettingException` (new; `Secrets` throws it, TLS rewraps it as before).
- `tools-xlsx`: one streaming writer replacing Drishti's four (the exports' `XlsxWriter` with charts and formulas, the pivot
  export's `Xlsx`, the playgrounds' `WorkbookStream`/`SheetStream`, the capacity workbook), proven with Apache POI as the oracle.
  Fixed on the way: a chart's sheet reference is XML-escaped (a sheet named with `&` broke the chart part); every sheet name is made
  valid and unique; the pivot export's formulas are checked against the common function set; a formula's NaN result is cached as
  `#NUM!` everywhere; the same input gives the same bytes.
- `tools-codec` (`Hashes`, `CanonicalJson`), `tools-csv` (`CsvReader`, `CsvWriter`), `tools-files` (`TempFolder`): the extras that
  remove copies that exist today (i7b duplicate audit T3 to T6). `CanonicalJson` writes Jackson's `ORDER_MAP_ENTRIES_BY_KEYS` text
  (Jackson is the test oracle); the CSV pair is RFC 4180 with Commons CSV as the oracle; `TempFolder` is Drishti's and Lake's
  `TempFiles` without their settings (the owner names the base and the folder). Lake adopts `Hashes` and `TempFolder` now, Drishti in G4.
- `tools-guards` is published as a test jar (`tools-guards:test-jar`, in the BOM): its `kit` package (`GuardFiles`, `HeaderAndLineCap`, `ApiSurface`) is the one copy of the header, line cap and API-surface checks Lake and Drishti call (i7b duplicate audit T10); the repository's own lists stay out of the jar.
