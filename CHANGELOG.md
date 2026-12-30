<!-- Copyright (c) 2026 Ashutosh Sinha <ajsinha@gmail.com>. All rights reserved. Drishti Tools. Proprietary: see LICENSE. -->
# Changelog

Entries are written per release; unreleased work is listed first.

## 1.3.1 (2026-12-30)

- Documentation checked against the code: the retry classes, `FileReplace`, `JvmTemp` and `HttpClients` are in the guides.

## 1.3.0 (2026-12-19)

- **Needs Java 25.** Every module is built for Java 25 and no longer runs on Java 21. Build with a Java 25 JDK (`[25,26)`).
- New in `tools-codec`, `Zips`: deterministic zip files (`write`, `toBytes`: entries sorted, every timestamp fixed, the same content gives the same bytes); a streaming `Writer` that refuses duplicate and
  unsafe names; reading (`read`, `extract`) that refuses names leading out of the folder (`safeName`) and stops at a byte limit. JDK only.
- New in `tools-net`, `HttpClients`: the one builder for `java.net.http.HttpClient`, with the proxy (`ProxySettings`) and TLS material (`TlsHttp`) applied and a connect timeout (default 10 seconds);
  `forTarget(settings, url, urlSetting)` takes both from your settings. No global state.
- New in `tools-files`, `JvmTemp`: checks that `java.io.tmpdir` was set and makes the folder; `sweep` removes stale copies of native libraries from a folder you name; `copyNative` copies one atomically and
  removes it at exit.
- `tools-guards` kit: `HeaderAndLineCap.withoutHeader` takes the header mark and the number of lines to search as parameters; the form with one argument works as before.
- The public API only grew: nothing was removed or changed.
- Run configurations have one home, `run-configs/` at the repository root, and the same names in IntelliJ and VS Code (`Tools: <verb> <what>`).
- For contributors: JUnit 6.1.3, maven-compiler-plugin 3.16.0, and Apache POI 6.0.1 (it checks the xlsx writer in tests only).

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
