# Specification: fast pytest-compatible runner — plugin-less edition ("fast-pytest / standalone")

**Status:** Draft v0.1 — 2026-12-18
**Sibling spec:** [`pytest-dropin-spec.md`](pytest-dropin-spec.md) — the full drop-in version with plugin/hook compatibility. This variant **removes the plugin and hook contract entirely** and compensates with native capabilities (own parallelism, own conftest extension points). See §0 for the exact delta.
**Reference behavior:** pytest **9.2.0** (latest stable, 2026-10-27); 8.4.x deltas per [Appendix A](#appendix-a--pytest-84--92-delta). Claims marked **[src]** verified against installed pytest 8.4.2/9.2.0 source on 2026-12-18 (probes in Appendix B); **[docs]** = pytest docs; **[tbc]** = resolve via conformance test, don't implement from memory.

---

## 0. Delta from the plugin-ful spec

| Removed | Replacement / consequence |
|---|---|
| Third-party plugin loading (entry points, `-p`, `PYTEST_PLUGINS`) | `-p` → `UsageError` (exit 4); env vars warn-and-ignore. Suites using plugins are out of scope (§2) |
| Hook API as public contract (all 52 hook specs, `pytest.hookimpl/hookspec`, historic/firstresult semantics) | No public hooks. Internals free to use any architecture (pluggy allowed, not required) |
| `pytest_addoption` (custom CLI/ini from conftest) | Config surface is fixed; `config.getoption/getini` remain for *reading* |
| xdist/pytest-cov/pytest-mock/… matrix (§24 of sibling) | Native parallel run (§22); mocker-style needs → `monkeypatch`; no coverage integration |
| pytester tooling (`Pytester`, `Testdir`, `HookRecorder`, …) | Dropped — only needed to test plugins |
| `pytest_markeval_namespace`, `pytest_assertrepr_compare` as extension points | Dropped; string-evaluated skipif/xfail conditions unsupported (§11) |

**Kept from pytest, unchanged:** conftest.py (reduced contract, §6), fixtures, parametrization, marks, assertion rewriting, capture, tmp/cache/monkeypatch/caplog/recwarn fixtures, junitxml, warnings management, exit codes, terminal grammar. Everything user-facing about *writing tests* is identical; everything about *extending pytest* is gone.

## 1. Definition of "drop-in" (plugin-less)

Drop-in for any suite that uses **core pytest + conftest.py only**. Running this runner in the same directory with the same arguments yields:

1. **D1 — Same tests, same outcomes.** Identical collected `nodeid` set and per-nodeid outcome (passed/failed/error/skipped/xfailed/xpassed).
2. **D2 — Same exit code** (0–5, §4.2).
3. **D3 — Same config resolution.** Same rootdir, config file, ini values, `sys.path` mutations per import mode, conftest set and load order.
4. **D4 — Same artifacts.** junitxml structurally identical (modulo timestamps/durations); `.pytest_cache` layout + `lastfailed` identical; tmp layout semantics identical.
5. **D5 — Same authoring API.** `import pytest` exposes the surface of §23 with identical semantics for test authoring (fixtures, marks, raises/approx/fail/skip/xfail, parametrize, Stash).
6. **D6 — Parseable output.** Terminal output need not be byte-identical, but the CI-scraped grammar is preserved: progress letters (`F E s x X P .`), failure summary lines (`FAILED <nodeid> - <Type>: <msg>` + `ERROR`/`SKIPPED`/`XFAIL`/`XPASS` variants), final counts line `= N passed, M failed, ... in T.NNs =`, header lines (`rootdir`, `configfile`, `collected N items`). **[tbc — pinned by golden files, §25]**

**Out of contract:** `_pytest.*` internals; byte-identical traceback/color layout; nose-style discovery; exact traceback formatting beyond D6 grammar.

## 2. Goals and non-goals

**Goals**

- G1: Outcome-identical runs on the target corpus (incl. a Spark-based suite with heavy session/module fixtures and parametrization) without any third-party plugin.
- G2: Startup and per-test overhead a fraction of reference pytest; flat memory profile (streaming, no unbounded retention).
- G3: **Native parallel execution** as a core feature (§22) — the xdist role, owned in-tree.
- G4: Conftest-based project customization sufficient for real suites (§6) — and nothing more.

**Non-goals**

- Any third-party plugin support: no entry-point discovery, no hook surface, no `pytest_addoption`. Suites requiring xdist/cov/mock/asyncio plugins are explicitly unsupported (remediation map below).
- pytest's own internal test suite (asserts on `_pytest` internals).
- Doctests and `unittest.TestCase` discovery in the first release (phased, §24).
- Windows before post-M5.
- Coverage integration (out of scope entirely; users keep coverage off, or a future optional phase decides).

**Ecosystem remediation map** (what a plugin-dependent user does instead):

| Plugin they had | Replacement story |
|---|---|
| pytest-xdist | Native `-n/--dist` (§22) |
| pytest-mock | `monkeypatch` fixture (+ small `mocker`-like shim in a conftest if the suite is large) |
| pytest-timeout | `faulthandler_timeout` ini (builtin, §16) |
| pytest-randomly | Proposed builtin flag `--random-order` (§27 open question; default off) |
| pytest-asyncio/anyio | Proposed native minimal async support (M5; §27) |
| pytest-cov | Not provided (hard non-goal) |
| pytest-rerunfailures | Proposed builtin `--reruns=N` (§27) |

## 3. Platform, dependencies, allowed building blocks

**[src]** Reference pytest 9.2.0: `Requires-Python >=3.10`; deps: `pluggy<2,>=1.6`, `iniconfig>=2`, `packaging>=24`, `pygments>=2.15`, `colorama` (win), `exceptiongroup`/`tomli` (py<3.11).

- **Python:** target 3.10–3.13 at launch.
- **Reuse:** `iniconfig` (ini parsing quirks), `packaging` (version specs), `pygments` (lazily, only when colored diffs render). A `py.path.local` shim for the legacy `tmpdir` family only. `pluggy` optional — since hooks are not a public contract, the runner may use pluggy internally or a plain function pipeline; the choice is an implementation detail.
- **Forbidden:** no entry-point scanning at all; installing modules named `pytest`/`_pytest` that shadow the real ones; `_pytest.*` in the public surface.

## 4. CLI contract

**[src]** Usage: `fasttest [options] [file_or_dir] [...]` (binary name TBD — must alias `pytest` for drop-in use, §27). Option set from reference `pytest --help` (9.2.0) **minus plugin-loading options**.

### 4.1 Options

| Group | Options |
|---|---|
| general | `-k EXPRESSION`, `-m MARKEXPR`, `--markers`, `-x, --exitfirst`, `--maxfail=num`, `--strict-config`, `--strict-markers`, `--strict`, `--fixtures, --funcargs`, `--fixtures-per-test`, `--pdb`*, `--pdbcls=modulename:classname`*, `--trace`*, `--capture=method (fd\|sys\|no\|tee-sys)`, `-s`, `--runxfail` |
| selection/cache | `--lf, --last-failed`, `--ff, --failed-first`, `--nf, --new-first`, `--cache-show=[CACHESHOW]`, `--cache-clear`, `--lfnf, --last-failed-no-failures={all,none}`, `--sw, --stepwise`, `--sw-skip`, `--sw-reset` |
| reporting | `--durations=N`, `--durations-min=N` (default 0.005; 0.0 with `-vv`), `-v/--verbose`, `--no-header`, `--no-summary`, `--no-fold-skipped`, `--force-short-summary`, `-q/--quiet`, `--verbosity=VERBOSE`, `-r, --report-chars chars` (default `fE`), `--disable-warnings`, `-l, --showlocals`/`--no-showlocals`, `--tb=style (auto/long/short/line/native/no)`, `--xfail-tb`, `--show-capture={no,stdout,stderr,log,all}`, `--full-trace`, `--color=color (yes/no/auto)`, `--code-highlight={yes,no}`, `--junitxml, --junit-xml=path`, `--junitprefix, --junit-prefix=str` |
| warnings | `-W, --pythonwarnings PYTHONWARNINGS`, `--max-warnings=num` |
| collection | `--collect-only, --co`, `--pyargs`, `--ignore=path` (multi), `--ignore-glob=path` (multi), `--deselect=nodeid_prefix` (multi), `--confcutdir=dir`, `--noconftest`, `--keep-duplicates`, `--collect-in-virtualenv`, `--continue-on-collection-errors`, `--import-mode={prepend,append,importlib}` (default prepend) |
| debugging/config | `-c, --config-file FILE`, `--rootdir=ROOTDIR`, `--basetemp=dir`, `-V, --version` (twice → runtime info), `-h, --help`, `-o, --override-ini OVERRIDE_INI` (multi), `--assert=MODE (plain/rewrite)`, `--setup-only`, `--setup-show`, `--setup-plan`, `--debug=[FILE]` (runner tracing) |
| logging | the `--log-*` set: `--log-level`, `--log-format`, `--log-date-format`, `--log-cli-level`, `--log-cli-format`, `--log-cli-date-format`, `--log-file`, `--log-file-mode={w,a}`, `--log-file-level`, `--log-file-format`, `--log-file-date-format`, `--log-auto-indent`, `--log-disable=NAME` (multi) |
| **parallel** *(new, native)* | `-n, --numprocesses=N` (incl. `auto`), `--dist={load,loadfile,loadgroup,each}`, `--maxworkerrestart=N` — semantics per §22 |

\* `--pdb`/`--pdbcls`/`--trace` accepted in CLI but deferred (§24) — parse-and-reject with a clear "not yet supported" `UsageError` until implemented.

**Removed vs reference:** `-p name` and `--disable-plugin-autoload` → **`UsageError` (exit 4)** with message "this runner does not load plugins". `--trace-config` removed. Doctest flags move with the doctest phase (§24).

Semantics notes (as reference): `-x` = `--maxfail=1`; `-r` chars `f E s x X p P a A w N` (default `fE`); verbosity counter (`-q -q` → summary-only, `-vv` → full diffs); `--strict` enables all strictness ini options; `--durations=0` all.

### 4.2 Exit codes **[src]**

| Code | Name | Meaning |
|---|---|---|
| 0 | `OK` | All collected tests passed |
| 1 | `TESTS_FAILED` | ≥1 failure/error (incl. strict xpass) |
| 2 | `INTERRUPTED` | KeyboardInterrupt |
| 3 | `INTERNAL_ERROR` | Runner crash |
| 4 | `USAGE_ERROR` | Bad usage/config — **also raised for `-p`** |
| 5 | `NO_TESTS_COLLECTED` | Zero tests collected |

(Exit 6 of reference 9.x is dropped with `--max-warnings`... **retained**: `--max-warnings` is a core warnings feature, not plugin — keep it and exit 6. Final list: 0–6 as reference.)

### 4.3 Argument/option precedence

ini `addopts` → env `PYTEST_ADDOPTS` → actual CLI args (later wins). `-o opt=val` overrides ini; `-c` pins config. **[tbc — C-CONFIG-01..04]**

## 5. Configuration contract

### 5.1 Config file discovery **[src]**

Same as reference 9.2.0: walking up from the common ancestor of args, first match wins among `pytest.toml`, `pytest.ini`, `tox.ini`, `setup.cfg`, `pyproject.toml` (matching rules: pytest.toml/pytest.ini unconditional; pyproject needs `[tool.pytest.ini_options]`; tox.ini/setup.cfg need `[pytest]`). No config → walk up for `setup.py` → else rootdir = common ancestor. `--rootdir`/`-c` overrides as reference. Single file wins; no merging.

### 5.2 Ini options **[src]** (reference 9.2.0 set, minus `required_plugins`)

| Option | Type | Default | Notes |
|---|---|---|---|
| `addopts` | args | `[]` | |
| `testpaths` | args | `[]` | |
| `norecursedirs` | args | `['*.egg', '.*', '_darcs', 'build', 'CVS', 'dist', 'node_modules', 'venv', '{arch}']` | **[src]** |
| `python_files` | args | `['test_*.py', '*_test.py']` | **[src]** |
| `python_classes` | args | `['Test']` | **[src]** |
| `python_functions` | args | `['test']` | **[src]** |
| `collect_imported_tests` | bool | `True` | |
| `consider_namespace_packages` | bool | `False` | |
| `usefixtures` | args | `[]` | |
| `markers` | linelist | `[]` | |
| `empty_parameter_set_mark` | `'skip'\|'xfail'\|'fail_at_collect'` | `'skip'` | |
| `filterwarnings` | linelist | `[]` | Applied after `-W` |
| `max_warnings` | int | unset | Exit 6 |
| `strict_config` / `strict_markers` / `strict_xfail` (alias `xfail_strict`) / `strict_parametrization_ids` / `strict` | bool | `False` | |
| `parametrize_long_str_id_strategy` | `'short'\|'sha256'\|'legacy'\|'disallow'` | `'short'` | **[src]** |
| `console_output_style` | `'classic'\|'progress'\|'count'\|'times'\|'progress-even-when-capture-no'` | `'progress'` | |
| `verbosity_test_cases` / `verbosity_assertions` / `verbosity_subtests` | int\|`'auto'` | `'auto'` | |
| `assertion_text_diff_style` | `'ndiff'\|'block'` | `'ndiff'` | |
| `truncation_limit_chars` / `truncation_limit_lines` | int | see §13 | |
| `enable_assertion_pass_hook` | bool | `False` | Rename to `enable_assertion_pass` allowed — no hook politics (§27) |
| `junit_suite_name` | string | `'pytest'` **[tbc]** | |
| `junit_logging` | `'no'\|'log'\|'system-out'\|'system-err'\|'out-err'\|'all'` | `'no'` | |
| `junit_log_passing_tests` | bool | `True` **[tbc]** | |
| `junit_duration_report` | `'total'\|'call'` | `'total'` | |
| `junit_family` | `'legacy'\|'xunit1'\|'xunit2'` | `'xunit2'` | |
| `cache_dir` | string | `'.pytest_cache'` | |
| `doctest_optionflags` / `doctest_encoding` | — | **[tbc]** | With doctest phase |
| `pythonpath` | paths | `[]` | |
| `minversion` | string | — | Kept (version gate, not plugin) |
| `tmp_path_retention_count` | int | `3` **[tbc]** | |
| `tmp_path_retention_policy` | `'all'\|'failed'\|'none'` | `'all'` | |
| `faulthandler_timeout` | float | unset | |
| `faulthandler_exit_on_timeout` | bool | `False` | |
| `log_*` (11 options) | various | — | Mirror `--log-*` |
| `disable_test_id_escaping_and_forfeit_all_rights_to_community_support` | bool | `False` | |

Defaults marked **[tbc]** pinned from reference source at M0. Removed vs reference: `required_plugins` (plugins don't exist here).

### 5.3 Environment variables

| Var | Effect |
|---|---|
| `PYTEST_ADDOPTS` | Extra CLI args |
| `PYTEST_CURRENT_TEST` | `<nodeid>` during run (tests/plugins read this — keep exactly) |
| `PYTEST_DEBUG_TEMPROOT` | Temp root override |
| `PYTEST_THEME` / `PYTEST_THEME_MODE` | Pygments output style |
| `CI` / `BUILD_NUMBER` | Non-empty → disable summary truncation |

Removed vs reference: `PYTEST_PLUGINS`, `PYTEST_DISABLE_PLUGIN_AUTOLOAD` (warn-and-ignore if set), `PYTEST_DEBUG` (superseded by `--debug`).

### 5.4 Inline overrides

`-o option=value` (repeatable; bool coercion for bool-typed; whitespace-split for args-typed). `strict_config=True` turns ini-parsing warnings into usage errors.

## 6. Conftest contract (replaces the plugin system)

conftest.py remains the single customization point, with a **closed list** of recognized definitions. Anything else conftest defines is inert (fixtures aside). No `pytest_addoption`, no hookimpl markers, no `pytest_configure`.

Recognized conftest members:

| Member | Contract |
|---|---|
| fixtures (`@pytest.fixture`) | Full §9 semantics, nearest-first override |
| `pytest_generate_tests(metafunc)` | Parametrize at collection (§10) |
| `pytest_collection_modifyitems(session, config, items)` | In-place filter/reorder before run; deselected items counted as reference does |
| `pytest_ignore_collect(collection_path, config)` | Return `True` to skip a subtree (bool; other returns ignored) |
| `pytest_sessionstart(session)` / `pytest_sessionfinish(session, exitstatus)` | Lifecycle callbacks; `exitstatus` is the runner's `ExitCode` int |
| `pytest_python_funcname...` — none | Naming conventions come only from ini (`python_files/classes/functions`) |

Rules:

- Loading order and confcutdir semantics identical to reference (rootdir downward; `--confcutdir`, `--noconftest` honored).
- Multiple conftests may define the same callback: executed nearest-test-first (deterministic; no firstresult, no wrappers). **[tbc — reference allows only one via firstresult here; we define all-run semantics as a documented deviation]**
- conftests are assertion-rewritten **[docs]**, loaded before collection, and shadowing between conftest fixtures follows §9.2.
- A conftest defining an *unknown* `pytest_*` name → warning listing supported members (aids migration from plugin-style conftests); never an error.

## 7. Test discovery and collection

### 7.1 Discovery defaults **[src]**

Unchanged from reference: recursion from args/`testpaths` skipping `norecursedirs` + ignore patterns + virtualenv dirs (unless `--collect-in-virtualenv`); `python_files` globbing; `python_classes`/`python_functions` prefixes; `__init__.py` package semantics (dotted import names, package `__init__` side effects); dedupe by nodeid unless `--keep-duplicates`; empty collection → exit 5.

### 7.2 Import modes

| Mode | Mechanism | Consequence |
|---|---|---|
| `prepend` (default) | basedir (first non-package ancestor) → `sys.path[0]`; import by stem/dotted name | Same-basename non-package files share one module object |
| `append` | basedir → **end** of `sys.path` | Collisions resolve by existing path order |
| `importlib` | No `sys.path` mutation; name = rootdir-relative dotted path | Same-basename files coexist; `consider_namespace_packages` affects resolution |

Assertion rewriting hooks imports before user imports, once per module (§13). `pythonpath` ini entries prepend to `sys.path` at startup.

### 7.3 Node tree and node IDs

`Session → Dir/Package → Module → Class → Function/Item` with nodeids `{path}::{Class::}{name}[[{param-id}]]`, rootdir-relative, OS-native separators **[tbc]**, escaped param ids unless the escaping ini is set. Public node API: `nodeid, keywords, own_markers, iter_markers(), get_closest_marker(), add_marker(), addfinalizer(), parent, listchain(), stash, warn(), repr_failure()`.

### 7.4 Collection pipeline (internal — no public hooks)

Internals own the pipeline; externally observable contract: ignore/collect decisions per §7.1–7.2, parametrize expansion per §10, `pytest_collection_modifyitems` runs after selection filtering (`-k`/`-m`/`--deselect`) and before `collection_finish`, deselected accounting per reference, collection errors fail the session (exit 1, shown as ERRORs) unless `--continue-on-collection-errors`.

## 8. Item model: phases, outcomes, report stream

Each item: **setup → call → teardown**, with start/end notifications. Outcome matrix (MUST match reference exactly):

| Phase | Event | Reported outcome | Counted as |
|---|---|---|---|
| setup | exception | `failed`, `when=setup` | **ERROR** |
| setup | `pytest.skip()` | `skipped` | skipped |
| call | assert/exception | `failed`, `when=call` | **FAILED** |
| call | `pytest.skip()` | `skipped` | skipped |
| call | `pytest.fail()` | `failed` | FAILED |
| call | `pytest.xfail()` / failing xfail-marked | `failed` + `wasxfail` | **XFAILED** |
| call | passing xfail (non-strict) | `passed` + `wasxfail` | **XPASSED** |
| call | passing xfail (strict) | `failed` | FAILED |
| teardown | exception | `failed`, `when=teardown` | ERROR (call outcome preserved) |
| call | returns non-`None` | **fails** (8.4+ behavior) **[src]** | FAILED |

- Report objects (`TestReport`, `CollectReport`, `SubtestReport`) keep reference fields: `nodeid, location, keywords, outcome, longrepr, when, duration, user_properties, sections` (+`wasxfail`). **Internal requirement:** reports are JSON-serializable — this is the wire format for native parallelism (§22), not a public API.
- `PYTEST_CURRENT_TEST` set per phase.
- KeyboardInterrupt: stop, run session finish, exit 2, partial summary **[tbc wording]**.

## 9. Fixtures

### 9.1 Declaration

`@pytest.fixture(*, scope='function'|'package'|'module'|'class'|'session', params=None, autouse=False, ids=None, name=None)` (plus `register_fixture` for programmatic registration **[src 9.x]**). Generators = yield fixtures; `yield_fixture` legacy alias kept. Autouse in a class binds to class scope.

### 9.2 Resolution and override (nearest wins)

Test module → class → package conftests (closest first) → directory conftests (closest first) → conftests above (confcutdir-bounded) → builtins. No plugin tier. Dependencies resolved by argument name; `request.getfixturevalue()` for dynamic lookup.

### 9.3 Lifecycle

- Scope caching per (fixture, params-combination); session fixtures once per **worker process** under `-n` (§22).
- Instantiation order: higher scope first; dependencies before dependents; autouse before requested; definition/argument order tie-breaks **[docs + tbc C-FIX-10..19]**.
- Finalization: LIFO at scope boundary, instantiated fixtures only; yield-teardown + `addfinalizer` interleaved LIFO.
- `params` fan out consumer tests per value; ids per §10.
- `ScopeMismatch` (narrower-scoped dependency) → setup ERROR.
- `usefixtures` ini = implicit mark on every item.
- Error taxonomy golden-matched: `FixtureLookupError` message with available-fixtures listing, `ScopeMismatch`, multi-yield errors **[tbc golden messages]**.

### 9.4 `FixtureRequest` API **[src]**

`fixturenames, scope, session, config, node, function, cls, module, instance, keywords, path, addfinalizer, applymarker, getfixturevalue, raiseerror`, plus `param` when parametrized. No pluginmanager attribute.

## 10. Parametrization and generated IDs

Unchanged from reference (and the sibling spec §9): `pytest.mark.parametrize` (stacking → cartesian product; multi-arg rows), `pytest.param(id=..., marks=[...])`, `indirect`, `pytest_generate_tests` + `Metafunc.parametrize(...)` with `fixturenames/module/cls/function/config` introspection **[tbc exact list]**, auto-id rules (ASCII verbatim; unicode-escaped strings; float `repr`; enum `.name`; index fallback), 9.x long-string strategy ini, `HIDDEN_PARAM`, `empty_parameter_set_mark`, duplicate-id warning / `strict_parametrization_ids` error, `-k` matching ids.

**Deviation:** string-evaluated skipif/xfail conditions (and `pytest_markeval_namespace`) are unsupported — conditions must be values or callables.

## 11. Marks and markers

Built-ins: `parametrize`, `skip`, `skipif`, `xfail`, `usefixtures`, `filterwarnings`. `MarkGenerator`/`MarkDecorator` semantics, class/module inheritance, `get_closest_marker`/`iter_markers`, `markers` ini registration, `--strict-markers`/`--strict` unknown-mark errors, `-m` grammar (`and`/`or`/`not`/parens; marker names only), xfail `raises=`/`strict=`, `--runxfail`, `--markers` output format — all as reference **[src + tbc]**.

## 12. Built-in fixtures (exact set) **[src]**

`cache`, `capfd`, `capfdbinary`, `caplog`, `capsys`, `capsysbinary`, `capteesys`, `doctest_namespace` [session], `monkeypatch`, `pytestconfig` [session], `record_property`, `record_testsuite_property` [session], `record_xml_attribute`, `recwarn`, `subtests`, `tmpdir`, `tmpdir_factory` [session], `tmp_path`, `tmp_path_factory` [session].

Contracts per sibling spec §11 (monkeypatch undo order, readouterr reset semantics, tmp naming/retention, cache API) — identical; all fixtures are unconditionally built-in (no `-p no:` disablement; cache is avoided, not disabled, or via proposed `--no-cache` §27).

## 13. Outcome and assertion APIs

`pytest.fail/skip/xfail/exit`, `raises` (+`RaisesExc`/`RaisesGroup` for exception groups, `match=` re.search), `warns`, `deprecated_call`, `importorskip`, `approx` (rel 1e-6/abs 1e-12 defaults, sequences/dicts/nested, `nan_ok`, 9.x `Approx` type), `Stash`/`StashKey`, `ExceptionInfo`/`CallInfo`, `UsageError`, `main(args, plugins=None→rejected, env)` in-process entry, `cmdline`, `console_main`, `register_assert_rewrite`, `register_fixture`, `freeze_includes`, `set_trace`* (deferred), `__version__`, `version_tuple`.

Removed vs reference `__all__`: `hookimpl`, `hookspec`, `PytestPluginManager`, `Parser`, `OptionGroup`, pytester tooling (`Pytester`, `Testdir`, `RunResult`, `LineMatcher`, `HookRecorder`, `RecordedHookCall`), `TestShortLogReport`.

## 14. Assertion rewriting

Contract identical to sibling spec §13: rewrite scope (test modules, conftests, `register_assert_rewrite` targets; never site-packages); behavioral bar (operand introspection per operator family, chain decomposition `where 27 = <Thing>.b.c`, container/string diffs per `assertion_text_diff_style`, truncation limits, `--assert=plain`); no semantic change (operands evaluated once, order/short-circuit preserved — differential-tested); pyc cache with second-run no-reparse requirement (§20).

## 15. Output capture

Modes `fd` (default)/`sys`/`no` (`-s`)/`tee-sys`; per-phase capture attached to failure reports per `--show-capture`; capture fixtures per §12; `faulthandler_timeout` bypasses capture (real stderr); `-s` disables all incl. fixture degradation.

## 16. Logging and faulthandler

`--log-*`/`log_*` options, `caplog` (`records`, `record_tuples`, `messages`, `set_level`, `at_level`), live logging (`log_cli`), file logging (w/a modes), `--log-disable`. `faulthandler_timeout` dumps all thread tracebacks for stalled tests (+ `faulthandler_exit_on_timeout`, 9.x).

## 17. Warnings

Filter order **[src help]**: `-W`/`PYTHONWARNINGS` → ini `filterwarnings` → per-test `filterwarnings` marks (later wins). Warning summary section; `--disable-warnings`; `-r` chars include `w`. Exported classes: `PytestWarning` + `PytestAssertRewriteWarning, PytestCacheWarning, PytestCollectionWarning, PytestConfigWarning, PytestDeprecationWarning, PytestExperimentalApiWarning, PytestFDWarning, PytestReturnNotNoneWarning, PytestUnhandledThreadExceptionWarning, PytestUnknownMarkWarning, PytestUnraisableExceptionWarning, PytestApproxDecimalToleranceWarning` (all names preserved — user suites reference them). `--max-warnings` → exit 6. (`PytestRemovedIn10Warning` meaningless here — drop; we ship our own deprecation policy, §27.)

## 18. Cache provider

`.pytest_cache` under rootdir (override `cache_dir`); `CACHEDIR.TAG`, `README.md`, `v/cache/{lastfailed,nodeids,...}` **[docs + tbc golden layout]**; `--lf/--ff/--nf/--lfnf/--cache-clear/--cache-show`; `Cache` fixture (`get/set/mkdir/for`); read-only fs → `PytestCacheWarning`, never an error.

## 19. Temporary directories

`$PYTEST_DEBUG_TEMPROOT|system temp → pytest-of-<user>/pytest-<N>`, retention per ini (count/policy); `--basetemp` (wipes!); `tmp_path` naming `<basetemp>/test_<sanitized-name><n>`; `tmpdir` legacy `py.path.local` view.

## 20. junitxml

As reference: families (default `xunit2`), suite/case structure, `junitprefix`, `junit_duration_report`, `junit_logging`, `junit_log_passing_tests`, `record_property`/`record_xml_attribute`/`record_testsuite_property`. Written incrementally at session finish (no full buffering). Verification: schema-valid per family + structural equality vs reference modulo times.

## 21. Terminal output

Header (`rootdir`, `configfile`, `collected N items` — `plugins:` line dropped), progress per `console_output_style`, letters `.`/`F`/`E`/`s`/`x`/`X`/`P`, per-test lines at `-v`, summary counts line, short summary per `-r`, `--tb` styles (`auto/long/short/line/native/no`), `--showlocals`, `--durations` table, CI-env truncation rules. D6 grammar is the contract; everything prettier is ours to improve.

## 22. Native parallel execution (replaces xdist)

Since third-party distribution is out, parallelism is core:

- **CLI:** `-n, --numprocesses={N,auto}` (auto = CPU count), `--dist={load,loadfile,loadgroup,each}` with xdist-compatible meanings: `load` (work-stealing), `loadfile` (whole file per worker), `loadgroup` (xdist_group marks respected), `each` (every worker runs everything). Default dist: `load`.
- **Model:** controller process owns collection/config; workers (`multiprocessing` spawn or subprocess — implementation free) each run a session-subset with identical conftest loading and import modes. Worker sees `PYTEST_CURRENT_TEST` normally; worker-count visible via a runner-specific env var (documented; not `PYTEST_XDIST_*`).
- **Scope semantics:** session/package-scoped fixtures instantiate **per worker** (xdist semantics — must be documented prominently; suites assuming one session setup must opt into `loadfile`/`-n0`).
- **Report path:** worker reports stream to controller via the serializable report format (§8); controller renders terminal incrementally (live progress, not batch-at-end), aggregates counts, writes junitxml/cache centrally.
- **Interactions:** `-x`/`--maxfail` stop signal propagates to workers; `--lf/--ff` computed pre-dispatch; keyboard interrupt tears down workers then prints partial summary, exit 2; session-finish callbacks (conftest) run on controller with aggregated exit status **[tbc — reference xdist semantics is the arbiter]**.
- **Acceptance:** outcome-map equality vs serial run (modulo ordering for `load`), exit-code equality, no hangs, worker crash → clear ERROR + exit 1 or 2 (not 3) **[tbc]**.

## 23. Public API surface (`import pytest`)

Trimmed `__all__` (~70 names):

- **Authoring functions:** `approx, deprecated_call, exit, fail, fixture, importorskip, mark, param, raises, register_assert_rewrite, register_fixture, skip, warns, xfail, yield_fixture, main, cmdline, console_main, __version__, version_tuple, freeze_includes`.
- **Objects:** `Mark, MarkDecorator, MarkGenerator, ParameterSet, HIDDEN_PARAM, RaisesExc, RaisesGroup, ExceptionInfo, CallInfo, UsageError, FixtureLookupError, Stash, StashKey, ExitCode, Config, Session, Dir, Directory, Package, File, Module, Class, Function, Item, Collector, CollectReport, TestReport, SubtestReport, FixtureDef, FixtureRequest, ScopeName, MonkeyPatch, CaptureFixture, LogCaptureFixture, TempPathFactory, TempdirFactory, Cache, WarningsRecorder`.
- **Warnings:** the 12 `Pytest*Warning` classes of §17.
- `Config` retains `getoption/getini/getvalue/getvalueorskip/inicfg/inipath/rootpath/add_cleanup` — reading is public; extending (addoption/addini) is not.
- Removed names → `AttributeError` with a pointer to the sibling plugin-ful edition if a suite needs them.

## 24. Deferred phases

M5+: doctests (`--doctest-modules`/`--doctest-glob`/ini options), pdb (`--pdb`/`--trace`/`set_trace`), `unittest.TestCase` support (if corpus demands), native async, `--random-order`, `--reruns`.

## 25. Performance and resource requirements

Same program as sibling spec §25, plus: parallel efficiency target — **≥ 0.75× linear speedup at `-n=cores`** for CPU-bound no-op/fixture-light corpora on the bench harness (measured; captures controller/IPC overhead budget). Startup SLOs (≤ 40 ms `--version`, ≤ 120 ms empty run), per-test ≤ 0.3 ms no-op overhead, streaming reports with O(1) growth, ≤ 0.5× reference RSS at 10k tests, assertion-rewrite pyc reuse, zero imports of pygments/logging/junitxml machinery unless enabled. Bench harness is a repo deliverable; every perf claim cites a harness run.

## 26. Conformance and validation

- **Tier 0:** numbered contract tests `C-<AREA>-NN` resolving every `[tbc]`.
- **Tier 1:** differential vs reference pytest on generated corpora (fixture graphs, parametrize shapes, marks/skip/xfail, failing asserts per operator family, conftest layering, import modes, `--lf` state transitions) — compare exit code, outcome map, junitxml modulo times, cache contents.
- **Tier 2:** real suites — the target Spark suite (primary), curated OSS suites (pluggy, iniconfig, attrs, click) *excluding plugin-using tests*.
- **Tier 3 (parallel):** §22 acceptance — serial vs `-n` outcome equality across `--dist` modes.
- Golden files from reference pytest for: D6 terminal grammar, `FixtureLookupError` message, junitxml families, cache layout.

## 27. Milestones and open questions

| Milestone | Scope | Gate |
|---|---|---|
| **M0** | CLI (§4), config (§5), conftest fixture loading (§6), plain collection/run, exit codes, minimal terminal | Tier-1 diff passes on no-fixture corpus; startup ≤ 120 ms |
| **M1** | Fixtures (§9), parametrize (§10), marks (§11), selection, skip/xfail, conftest callbacks (§6) | Outcome-map equality on fixture/parametrize corpus |
| **M2** | Assertion rewriting (§14), capture (§15), tmp/monkeypatch/caplog (§12) | Assertion golden corpus green |
| **M3** | Terminal (§21), junitxml (§20), cache+`--lf` (§18), warnings (§17), logging (§16) | Golden files + artifact equality |
| **M4** | Native parallel (§22) | Tier-3 acceptance |
| **M5** | Perf program (§25), deferred features (§24) per demand | SLOs met |

**Open questions**

1. Binary/package name (`pytest` alias via shim? console-script collision policy when real pytest is co-installed?).
2. Reference pin 9.2 vs 8.4 (target suite's CI version decides).
3. Parallel default `--dist` for the Spark suite (`load` vs `loadfile` — session-scoped Spark fixtures may force `loadfile`/`loadscope`-style grouping; xdist has `loadscope` — consider adding it to §22).
4. Confirm corpus truly avoids plugins (grep imports/pytest_plugins in the suite) — otherwise this edition is a dead end and the sibling spec is the real target.
5. `--random-order`, `--reruns`, native async: build in-tree (scope creep) or accept as not provided?
6. String skipif/xfail conditions: confirm no corpus usage before dropping (§10 deviation).

---

## Appendix A — pytest 8.4 ↔ 9.2 delta **[src]**

Relevant after plugin removal (full detail in sibling spec Appendix A): hook specs identical across lines (moot here); 9.x adds exit 6 (`--max-warnings`/`max_warnings`), `pytest.toml` config file, ini strictness options (`strict*` were CLI-only in 8.4; `xfail_strict`→`strict_xfail` alias), `parametrize_long_str_id_strategy`, `assertion_text_diff_style`, `faulthandler_exit_on_timeout`; `pytest.__all__` adds `Approx, ParameterSet, PytestApproxDecimalToleranceWarning, register_fixture, ScopeName, SubtestReport, Subtests`; async-without-plugin and return-not-None fail (8.4+); long-string auto-id strategy (9.x).

## Appendix B — provenance

Same probe set as the sibling spec (2026-12-18, Python 3.13.5, pytest 8.4.2 + 9.2.0 installed from PyPI): dumps at `~/pytest-dropin-probes/` — `out-8/out-9.txt` (`__all__`, hookspecs, ExitCode, builtin plugin list, class APIs), `help-8/help-9.txt` (CLI + ini + env vars), `fixtures-9.txt` (builtin fixture set), `dump_contract.py`. Raw venvs under `~/.hermes/cache/scratch/pytest-probe/` (ephemeral). `[tbc]` items resolve via Tier-0 tests; where reference behavior contradicts this document, reference wins and the doc is amended — except where §0 defines an explicit, documented deviation (plugin removal, conftest multi-callback semantics, native parallelism).
