# JetBrains Inspection API

A plugin that exposes JetBrains IDE inspection results via HTTP API for automated tools and AI assistants.
It bundles an MCP server so AI clients can call the IDE's classic inspection pipeline and enabled batch-capable tools,
including IDE-only batch inspections such as PyCharm's Odoo plugin checks.

Project priorities and contribution boundaries live in [DIRECTION.md](DIRECTION.md),
under the Director's [overall direction](https://github.com/cbusillo/direction/blob/main/DIRECTION.md).
Agents follow [AGENTS.md](AGENTS.md); setup and API usage are documented here.

## Features

- **Real-time HTTP API access** to inspection results
- **Scope-based inspection and filtering** (whole project, current file, directory, changed files, or specific files)
- **Severity filtering** (error, warning, weak_warning, info, or all)
- **File/path filtering** for targeted inspection analysis
- **JetBrains IDE support** (IntelliJ IDEA, PyCharm, WebStorm, etc., within the build range configured in `build.gradle.kts`)
- **MCP integration** for seamless AI assistant access
- **JetBrains batch inspection framework** - drives the IDE's Inspect Code / InspectionProfile pipeline
- **Batch-capable tool coverage** - reports enabled classic inspection-profile tools and local inspection tools that the IDE exposes for batch execution
- **IDE-only batch inspections** - brings PyCharm-specific checks such as Odoo plugin inspections into automated tooling

## Quick Start

### 1. Install Plugin
**From Marketplace:**
Search for **Inspection API** in `Settings` → `Plugins` → `Marketplace`.
The normal Stable listing is the distribution path; local source builds may
contain changes that have not yet been accepted on Marketplace.

**From Releases:**
1. Download a `.zip` file from [Releases](https://github.com/cbusillo/jetbrains-inspection-api/releases)
2. In your IDE: `Settings` → `Plugins` → `⚙️` → `Install Plugin from Disk...`
3. Select the downloaded file and restart the IDE

**Build from Source:**
```bash
git clone https://github.com/cbusillo/jetbrains-inspection-api.git
cd jetbrains-inspection-api
JAVA_HOME="${JAVA_HOME_21:-$(/usr/libexec/java_home -v 21)}" ./gradlew buildPlugin
# Plugin will be in build/distributions/
```

This builds the full archive. Add `-PinspectionBuild=stable` to build the
Marketplace Stable archive, which leaves out internal IntelliJ APIs that
JetBrains has not exempted for this plugin (see
[Stable and full builds](TESTING.md#stable-and-full-builds)).

If `/usr/libexec/java_home -v 21` fails, set `JAVA_HOME_21` to your JDK 21
path and rerun the command. Direct Gradle calls read `JAVA_HOME`, not
`JAVA_HOME_21`; the example uses the override before macOS Java discovery.

### 2. Configure IDE Built-in Server
1. **Open IDE Settings**: `File` → `Settings` (or `IntelliJ IDEA` → `Preferences` on macOS)
2. **Navigate to**: `Tools` → `Web Browsers and Preview`
3. In the **Built-in Server** section:
   - Set the **Port** (example: `63340`)
   - The HTTP examples below use this same port.
   - **✅ Check**: "Can accept external connections"
   - **✅ Check**: "Allow unsigned requests"
4. **Apply** settings

### 3. Set Up MCP Client

The plugin bundles the MCP server as a JVM jar. Agent workflows generally prefer the `codex-skills` `jetbrains-inspection` helper, while MCP remains fully supported.

Fast path: on the first run you’ll see a notification with a **Copy MCP Setup** button.
You can also run `Tools` → `Copy MCP Setup`, pick your MCP client, then paste the command into your terminal.
`Copy MCP Setup` uses a layered discovery chain (`CODE_SOURCE` → `CLASS_RESOURCE` → `PATH_MANAGER_CLASS` → `PLUGIN_ROOT_SCAN`) to locate `jetbrains-inspection-mcp.jar`. If discovery fails, the action dialog and IDE logs list redacted strategy outcomes with user home paths replaced by `~`.

Manual examples:

```bash
# Codex CLI
codex mcp add inspection-jetbrains -- "/path/to/java" -jar "/path/to/plugin/lib/jetbrains-inspection-mcp.jar"

# Claude Code
claude mcp add --transport stdio inspection-jetbrains --scope user -- "/path/to/java" -jar "/path/to/plugin/lib/jetbrains-inspection-mcp.jar"

# Gemini CLI
gemini mcp add -s user inspection-jetbrains "/path/to/java" -jar "/path/to/plugin/lib/jetbrains-inspection-mcp.jar"
```

Notes:
- Use the IDE's bundled Java (from `java.home`) or any Java 21 on your PATH.
- The jar is installed with the plugin under the IDE's plugins directory.
- For source builds, the jar is at `mcp-server-jvm/build/libs/jetbrains-inspection-mcp.jar`.
- By default, the MCP server runs in auto mode and routes by project across discovered JetBrains IDEs.
- To pin one MCP server to one IDE for debugging, add `IDE_PORT=<port>` to the MCP command.

## Usage

### With an MCP client
```python
# Trigger a full project inspection
inspection_trigger()

# List discovered IDE projects and project keys
inspection_list_projects()

# Check inspection status
inspection_get_status()

# Wait for inspection to finish
inspection_wait()

# Get all problems in project (after triggering)
inspection_get_problems()

# Get problems with severity filtering
inspection_get_problems(severity="error")

# Get problems for the selected editor file
inspection_get_problems(scope="current_file")

# Specify which project to inspect
inspection_get_problems(project="MyProject")

# Prefer a project path/key when multiple IDEs or duplicate project names are open
inspection_trigger(project_path="/Users/me/Developer/MyProject")
inspection_get_problems(project_key="path:/Users/me/Developer/MyProject")

# Combine project and severity filtering
inspection_get_problems(project="odoo-ai", severity="error")
```

Note: in MCP auto mode, the router prefers `project_key`, then an exact
`project_path` or `worktree_path`, then a containing `cwd`, then a unique
`project` name. Use `inspection_list_projects` to discover exact roots and keys;
use `cwd` when starting from a nested directory. Blank or omitted selectors
follow the last triggered project when possible, then the MCP process working
directory or the focused/active open project only when unambiguous.

### Direct HTTP API
These examples use the `63340` port from the setup example above. If you
configured a different IDE built-in server port, use that port in each URL.

```bash
# Trigger inspection
curl "http://127.0.0.1:63340/api/inspection/trigger"

# Check inspection status
curl "http://127.0.0.1:63340/api/inspection/status"

# Wait for inspection to finish (long-poll)
curl "http://127.0.0.1:63340/api/inspection/wait?timeout_ms=180000&poll_ms=1000"

# Get all problems in project
curl "http://127.0.0.1:63340/api/inspection/problems"

# Get problems for current file only
curl "http://127.0.0.1:63340/api/inspection/problems?scope=current_file"

# Get only error-level problems
curl "http://127.0.0.1:63340/api/inspection/problems?severity=error"

# Specify which project to inspect
curl "http://127.0.0.1:63340/api/inspection/problems?project=MyProject"

# Trigger inspection for specific project
curl "http://127.0.0.1:63340/api/inspection/trigger?project=odoo-ai"

# Inspect IDE/plugin identity and open project metadata
curl "http://127.0.0.1:63340/api/inspection/identity"

# Resolve a stateless client route before trigger/wait/problems
curl "http://127.0.0.1:63340/api/inspection/route?cwd=/Users/me/Developer/MyProject"
```

Stateless skill or script clients should resolve a route, then pass the returned
`project_key` and `session_id` to trigger, wait, status, and problems calls. If
the IDE restarts, those calls return HTTP 409 with `session_drift: true`; resolve
again and re-trigger before trusting cached results. After trigger accepts a
run, pass its `run_id` as `inspection_run_id` to wait and problems so replacement
runs fail closed instead of substituting evidence.

## Result Schema

Typical response (truncated):
```json
{
  "status": "results_available",
  "project": "MyProject",
  "project_key": "path:/abs/path/to/MyProject",
  "session_id": "4c171eb1-2f1f-4b0c-9b5b-0dd1d5b9e2a8",
  "timestamp": 1766165367310,
  "total_problems": 1320,
  "problems_shown": 100,
  "problems": [
    {
      "description": "Unresolved reference 'x'",
      "file": "/abs/path/to/file.py",
      "line": 42,
      "column": 12,
      "locationKnown": true,
      "severity": "warning",
      "category": "Python",
      "inspectionType": "PyUnresolvedReferencesInspection"
    }
  ],
  "pagination": {
    "limit": 100,
    "offset": 0,
    "has_more": true,
    "next_offset": 100
  },
  "filters": {
    "severity": "all",
    "scope": "whole_project",
    "problem_type": "all",
    "file_pattern": "all"
  },
  "route": {
    "port": 63340,
    "base_url": "http://127.0.0.1:63340/api/inspection",
    "session_id": "4c171eb1-2f1f-4b0c-9b5b-0dd1d5b9e2a8",
    "project_key": "path:/abs/path/to/MyProject",
    "project_name": "MyProject",
    "base_path": "/abs/path/to/MyProject",
    "focused": true,
    "ide": {
      "name": "IntelliJ IDEA Ultimate",
      "product_code": "IU",
      "channel": "stable",
      "plugin_version": "1.14.0",
      "plugin_build_fingerprint": "abc123def456abc123def456abc123def456abcd-clean"
    }
  },
  "method": "enhanced_tree"
}
```

Notes:
- Missing execution proof makes the overall HTTP and MCP verdict `UNKNOWN` in both builds. When missing execution proof is the blocking reason, `inspection_verdict_reason` is `execution_not_proven`; existing run, freshness, and empty-scope semantic-coverage failures keep their precedence. Current findings remain in `problems`, with unchanged counts and pagination; their coverage is unproven. `inspection_proof.status: "failed"`, `capture_complete: false`, and `proof_failures` retain the proof failure. RED / `actionable_findings` requires execution proof as well as current findings. A terminal no-retry result applies to this run; request a fresh inspection after resolving its reported prerequisite.
- `locationKnown=false` means the IDE did not provide a stable file/line (often stale results). Use `locationNote` and re-run inspection.
- `status: "no_results"` uses the same pagination, filters, `total_problems`, `problems_shown`, and `problems` fields as result responses, with an empty problems list. Without a run-attributed snapshot, `/problems` does not promote a live tool-window scrape to current evidence; the verdict remains `UNKNOWN` even if a generic Problems/Inspection tree contains findings.
- `GREEN` and `RED` cover run-attributed classic inspection-profile results and enabled local inspection tools that the IDE exposes for batch execution. They do not include every editor or Problems-view diagnostic source. LSP-backed or daemon-only diagnostics, such as PyCharm Ruff diagnostics, may appear in the editor or Problems view without being part of the API verdict unless the IDE also exposes those checks as batch-capable inspections.
- On the tested IntelliJ Platform, a local inspection whose `buildVisitor` throws causes `InspectionEngine.inspectEx` to propagate the exception instead of returning an empty clean result. This is a platform-return guarantee, not a claim that the plugin can independently detect a future platform version that suppresses the failure without exposing a supported failure signal. Separately, broad native execution that aborts remains unproven even after partial completion events.
- `status: "capture_incomplete"` means an inspection finished, but the plugin could not conclusively capture the IDE results. Re-run the inspection or open the Problems/Inspection Results view before treating the project as clean. `capture_incomplete_reason` is a stable machine-readable bucket: `view_not_ready`, `view_updating_unreadable`, `unreadable_tree`, `extractor_failure`, `non_empty_unmapped_tree`, `scope_not_covered`, `current_run_psi_churn`, `inspection_inputs_changed`, `language_sdk_missing`, `project_analysis_not_ready`, `timeout`, `profile_resolution_error`, `inspection_trigger_empty_model`, `helper_plugin_error`, `execution_not_proven`, or `unknown`. Use `capture_diagnostic` only when debugging capture or extractor behavior; normal agent workflows should use the external helper's compact `agent_result` envelope.
- For a selected Python scope with a real executable at the project-root `.venv`, that interpreter must be the effective SDK for every selected Python file before inspection starts; a system or other unrelated Python SDK does not satisfy readiness. SDK identity preserves the normalized project-root interpreter path, so resolving a `.venv/bin/python` symlink to its global target does not make that target a worktree-local SDK. The plugin gives PyCharm an initial ten-second SDK-readiness observation window before stable input fingerprinting. Registration, scope resolution, and module/project assignment are captured in one IDE read observation, and each forward transition can extend the observation-start deadline to at most thirty seconds from settle start. No new observation starts at or after that deadline; an IDE read that began earlier may finish afterward, but a late result is discarded and remains fail-closed. Once settling is needed, readiness requires two consecutive ready observations. A missing or invalid local interpreter fails immediately, a valid candidate that never registers remains terminal `language_sdk_missing`, and a registered SDK whose assignment is still propagating remains `project_analysis_not_ready`. Debug payloads expose per-file local assignment, mismatched SDKs, registration, deadline-extension, and `python_sdk_settle_*` evidence. Inspection, status, and readiness endpoints do not write JetBrains' global SDK table. The explicit lease-bound Python SDK preparation endpoint described below is the only API path that can register and assign an SDK.
- For `current_file`, `files`, and `changed_files` scopes, the plugin first converts globally enabled local and global-simple tools into exact tool/file obligations. Profile-disabled and positively language-inapplicable tools are excluded. Local obligations use `InspectionEngine.inspectEx`; global-simple obligations use the public `InspectionEngine.runInspectionOnFile` route with observed callback completion and both finding channels. All obligations execute in parallel by exact file with isolated copied wrappers and one shared 25-file/60-second deadline. Global-simple replay adds to this shared budget in both builds, even when the native pass already ran the tool. Unreadable global-tool metadata prevents classification and keeps the run UNKNOWN. Fully mapped global-simple findings may refer to another file; only findings in the requested scope affect its verdict, while missing mappings still block clean proof. Every copied wrapper is cleaned up after execution, and all workers finish or cancel before proof returns. The native API omits clean tools from its sparse descriptor map, so clean proof comes from explicit submitted/executed obligation accounting rather than an empty map alone and does not require an Inspection Results or Problems tool window to have been created in the current IDE session. A presentation model that is unreadable or reports unmapped descriptors remains fail-closed because it may hide diagnostics outside the exact bounded denominator. If JetBrains returns no batch wrapper for an `isUnfair` tool that is not a `PairedUnfairLocalInspectionTool`, the plugin records that exact tool/file obligation as intentionally non-batch-capable and excludes it from the batch denominator. It is never counted as executed or as clean evidence. Paired unfair tools with an unavailable counterpart, fair missing wrappers, and unreadable metadata remain fail-closed. GREEN still requires at least one real batch execution in the scope and at least one real batch execution for every requested file with an applicable obligation; a file containing only excluded applicable tools remains `UNKNOWN`/`execution_not_proven`, while a file with no applicable tools does not create a false blocker. An `ExternalAnnotatorBatchInspection` tool (such as ShellCheck, ESLint, Stylelint or the clion-radler C++ inspections) is executed by calling its public `checkFile` on the file, outside a read action and within the shared deadline, as the batch runner does. Its descriptors are findings. A normal return proves that tool/file pair ran only when the tool keeps the platform's `checkFile`, which runs the external annotator paired with it (ShellCheck does). A tool that replaces `checkFile` (clion-radler, ESLint, Stylelint) can return nothing without having analysed the file, so its empty result proves nothing and the pair stays unproven; a live run of clion-radler returned nothing for C++ with a missing return and an unused variable. When the tool itself decides there is nothing to do, for example because its external program is not configured, it returns nothing, just as it does in the IDE's own inspection run. Two more conditions apply before that proof counts. The requested profile must be the IDE's current profile, because external annotators such as ShellCheck read their settings from the current profile. The call must also take less than nine seconds, because ShellCheck gives up after ten seconds and then returns nothing, exactly like a clean file. A `checkFile` that throws or runs out of time leaves the pair unexecuted. The batch-annotator rule described for broad scopes below then applies only to pairs that did not run this way. Exact scopes report `execution_proof_mode: "exact_bounded"` with candidate/applicable/executed scope-file counts, runnable/executed/non-batch obligation counts, and bounded blocking, non-batch, and non-applicable examples.
- Exact bounded local execution includes injected PSI discovered by `InspectionEngine.inspectEx`. For resolved batch wrappers executed through that API, language applicability includes host roots and their injected fragments, so a tool declared for an injected language is not excluded merely because the host uses a different language. The selected profile is still checked against the host file; the platform applies injected and host suppression, and injected descriptors are mapped back to host paths and positions. Each tool/host pair remains one execution obligation under the shared deadline, including its fragments. The shared local executor also includes injected descriptors in targeted file fallback. The native pass remains necessary: this does not establish parity with every native inspection kind or every product's injection provider. Batch external annotators still use `checkFile` on the host, and global counterparts use the host-file fallback. Those execution paths retain host-only language applicability, including when selected by a paired unfair local tool; this change does not prove they inspected injected fragments. Missing wrappers and intentionally non-batch tools are still classified against host and injected languages without counting an execution. Nested injections beyond the platform's own discovery are not separately enumerated.
- `capture_diagnostic.execution_proof_descriptor_count` counts descriptors returned to exact-proof mapping, including descriptors retained from incomplete obligations. The count precedes mapping, scope filtering and deduplication.
- Scoped findings from completed exact bounded proof participate in deduplicated result settling even when a cold Inspection Results tool window is empty. Finding-bearing capture retains the existing 15-second result wait and five-second stability requirement; no-evidence capture remains fail-closed on the existing fallback path.
- The Marketplace Stable build cannot run native-run attestation. It returns `UNKNOWN` for `whole_project`, `directory` and `all` runs with `execution_proof_block_reason: "stable_build_cannot_prove_broad_scope"`, once its captured results have been stable for five seconds instead of waiting out the capture deadline; any findings it captured stay in the response. For `current_file`, `files` and `changed_files`, both builds prove local and global-simple inspections per file through public APIs. Every applicable obligation must complete before GREEN; a skipped or failed inspection remains UNKNOWN. That UNKNOWN is also returned once captured results have been stable for five seconds, with its findings. The identity metadata reports the build in `plugin_build_edition` (`stable` or `full`). The full build from GitHub releases or the Marketplace `agents` channel can also prove broad scopes.
- For `whole_project` and `directory`, GREEN requires native-run attestation from the request's `GlobalInspectionContext` plus a run-bounded subscription to the JetBrains inspection event topic. The synchronous run must traverse at least one physical scope file, complete at least one applicable local or global-simple file inspection, return normally, report no inspection failures or unmapped problem counts, and survive the existing run/session/scope/profile/input freshness checks. Global-only completion or lifecycle activity without file traversal is not proof. Tools implementing `ExternalAnnotatorBatchInspection` (for example the C/C++ inspections of the CLion Radler plugin) are run by the batch runner through `checkFile` without an inspection-finished event, so their completion cannot be attested. When the scope contains a C/C++ source file (one whose IDE file type is `C/C++`, `C/C++ Header`, `C++` or `ObjectiveC`, whose language is `C++`, `C` or `ObjectiveC`, or, as a fallback, whose extension is a core C/C++ one such as `.c`, `.cpp`, `.cxxm`, `.h`, `.hpp`, `.m`, `.mm` or `.cu`) on which such a tool is enabled and language-applicable, clean proof is withheld with `execution_proof_block_reason: "native_cpp_batch_annotator_unproven"`, giving `UNKNOWN`/`execution_not_proven`. Any other file that an enabled batch tool applies to, because the tool declares the file's language (for example ESLint on JavaScript or Stylelint on CSS) or has an external annotator paired with it (for example ShellCheck on a shell script), withholds proof with `"native_batch_annotator_unproven"`. A batch tool that declares no language and has no paired annotator, such as the clion-radler C++ inspections, counts only on C/C++ files; if the check cannot complete within its two-second budget, which is enforced for every file, proof is withheld with that reason too. Either reason lists up to 12 blocking pairs as `{tool, file}` in `execution_proof_unproven_batch_annotators`. The verdict's next action names them. Scopes without such files are unaffected.

  Broad-scope GREEN also requires every candidate tool/file pair to have reported finishing. Candidates are the enabled, language-applicable tools for each traversed file, plus enabled global tools. A missing finish is excused only when rebuilding that tool's visitor for the file yields the platform's empty visitor, which the platform never reports as finished, or when the tool is a batch annotator that does not apply to the file. Any other missing finish, a candidate or completion count over 100,000, an enumeration over 200,000 PSI elements, or an enumeration or classification over its two-second budget withholds clean proof with `execution_proof_block_reason: "native_tool_completion_unproven"`. Large projects can therefore return `UNKNOWN` where they previously returned GREEN. The `native_tool_completion_observation` diagnostic reports the counts and examples behind the decision. A settled empty Problems/Inspection Results presentation remains insufficient by itself. Missing, aborted, failed, zero-file, or zero-file-scoped-tool attestation remains `UNKNOWN`/`execution_not_proven`. Broad-scope diagnostics use `execution_proof_mode: "native_attested"` plus native completion, file, aggregate inspection completion, distinct tool, problem, and failure counts. Per-kind completion and activity counters are no longer emitted; they were diagnostic only and never qualified a clean verdict. Targeted bounded scopes use the exact obligation counts described above.
- Broad-scope captures also include `native_tool_completion_observation` (schema 1, `mode: "report_only"`), pinned to `inspection_run_id`. It compares post-run profile/PSI candidate tool/file pairs with observed finishes by wrapper identity and file, and records language/scope exclusions and bounded examples. Candidate enumeration, retried when an IDE write preempts it, has a two-second cooperative budget, 200,000 PSI-element limit, and 100,000 candidate/completion limit; partial observations have no `candidate_rule_would_block_clean` comparison. It does not rerun inspections or alter profiles. Its counts and fields stay diagnostic (the `mode` value is kept for helper compatibility); the completion rule described above reads the same enumeration and classification to decide clean proof. Missing finishes are not failures by themselves. Local events can overlap other project inspections; injected files, external annotators, and aggregate hooks are not modeled. A fully matched observation is not additional proof that every enabled inspection ran. When enumeration is complete, each missing local tool/file pair is then classified by rebuilding that tool's visitor once through the public `InspectionEngine.createVisitor` inside a probe run by the supported `InspectionEngine.inspectEx`. Probes run one at a time on a settings copy of the tool, initialized with the run's own inspection context, and never visit the file. `missing_classification_counts` separates `empty_visitor` (a silent skip) from `non_empty_visitor`, `external_annotator_batch` (tools implementing `ExternalAnnotatorBatchInspection`, which the batch runner calls through `checkFile` without publishing a finish event; not probed and still unexplained), and `not_probed` (non-local tools, files the native run did not traverse, or probes the platform did not reach). `silent_skip_rule_would_block_clean` compares clean against the remaining unexplained pairs. Classification has its own two-second budget, enforced by cancelling the probe, and records `missing_classification_unavailable_reason` instead of a comparison when it cannot finish. A rebuilt visitor shows what the tool decides now, not what the original run did.
- Response filters may hide findings, but they cannot hide missing proof: if severity, type, path, or pagination filtering reduces an unproven snapshot to zero current findings, the verdict remains `UNKNOWN`/`execution_not_proven`, not `GREEN`/`no_matching_findings`. An exactly empty `changed_files` scope is the intentional exception because there are no files to inspect.
- Targeted file-scope capture emits at most 25 detailed file rows through `scope_file_diagnostics`, while `scope_file_semantic_coverage` records aggregate evaluated, unproven, missing, and project-metadata counts plus bounded missing-file examples for the complete resolved scope. `scope_file_diagnostics_truncated` therefore means only that detail rows were bounded; `scope_file_semantic_evidence_complete` proves whether every resolved file contributed semantic-coverage evidence. A valid recognized dependency lockfile receives `coverage_role: "excluded_dependency_lockfile"` only when `ProjectFileIndex.isExcluded(file)` is true; that narrow metadata classification does not require language-aware PSI. The same basename without explicit IDE exclusion, any arbitrary source file outside content, malformed roles, and all other proven TextMate/PlainText, invalid, outside-content, or diagnostic-error gaps remain `UNKNOWN`/`scope_semantic_coverage_missing`. HTTP and MCP stay fail-closed; the external helper may explicitly allow text-only coverage with `--allow-text-only-coverage`.
- Finding-bearing snapshots retain the same scope diagnostics and aggregate proof. If later severity or problem filters reduce those findings to zero while aggregate evidence is incomplete or reports semantic gaps, the filtered response remains `UNKNOWN` with `scope_semantic_coverage_truncated` or `scope_semantic_coverage_missing` instead of becoming GREEN.
- `status: "stale_results"` means project files changed after the last inspection. It is not a clean result. Cached findings are withheld by default; call `/problems?include_stale=true` only when explicitly diagnosing cached data.
- `snapshot_change_kind` explains freshness classification when present. `snapshot_predates_current_trigger` and `unsaved_documents` are stale. `current_run_psi_churn` means the plugin proved that a PSI tick was benign for the originating inspection; `files` captures must select files covered by the content tracker; excluded and outside-root files retain their stale baseline. `files` and `changed_files` captures require unchanged inspection inputs and authoritative scoped results; an exact-file execution proof completed entirely in smart mode can establish the `files` result without an Inspection Results window; `changed_files` also revalidates its resolved file set. Indexing transitions can advance the PSI counter without editing source files. The plugin reconciles that counter only while publishing the originating run after validating project content, roots, SDKs, profiles, and results. Later unverified changes still make the snapshot stale.
- `session_drift: true` means the client sent an old `session_id`; the IDE/plugin session restarted or the port was reused.

## API Reference

### Route Endpoint
**URL**: `GET /api/inspection/route`

Resolves selectors to the current IDE port, project, and session metadata. This
is intended for stateless HTTP clients that cannot rely on MCP process-local
routing state.

**Parameters**:
- `project_key` (optional): Stable project key from `/identity`, `/route`, or response metadata.
- `project_path` (optional): Exact project root or reported `project_file_path`.
- `worktree_path` (optional): Exact project/worktree root.
- `cwd` (optional): Current or nested working directory; the deepest containing
  open project wins.
- `project` (optional): Project name; use `project_key` or path selectors when names are duplicated.
- `ide` (optional): IDE name or product-code substring, useful when multiple IDEs are open.
- `session_id` (optional): Expected IDE session. A mismatch returns HTTP 409 with `session_drift: true`.

**Response**:
```json
{
  "status": "resolved",
  "route": {
    "port": 63340,
    "base_url": "http://127.0.0.1:63340/api/inspection",
    "session_id": "4c171eb1-2f1f-4b0c-9b5b-0dd1d5b9e2a8",
    "project_key": "path:/Users/me/Developer/MyProject",
    "project_instance_id": "4c171eb1-2f1f-4b0c-9b5b-0dd1d5b9e2a8:123456789",
    "project_name": "MyProject",
    "base_path": "/Users/me/Developer/MyProject",
    "focused": true,
    "ide": {
      "name": "IntelliJ IDEA Ultimate",
      "version": "2025.1.1",
      "product_code": "IU",
      "channel": "stable",
      "plugin_version": "1.14.0",
      "plugin_build_fingerprint": "abc123def456abc123def456abc123def456abcd-clean"
    }
  },
  "registry": {
    "instances_dir": "/Users/me/Library/Caches/jetbrains-inspection-api/instances",
    "environment": {
      "registry_dir": "JETBRAINS_INSPECTION_REGISTRY_DIR",
      "ports": "JETBRAINS_INSPECTION_PORTS"
    },
    "ttl_ms": 60000
  }
}
```

### Identity And Registry Metadata
**URL**: `GET /api/inspection/identity`

Identity responses and registry instance files share the same schema:
`session_id`, `started_at_ms`, `heartbeat_ms`, `pid`, `port`, `ide_name`,
`ide_version`, `ide_product_code`, `ide_channel`, `plugin_version`,
`plugin_build_fingerprint`, `plugin_build_commit`, `plugin_build_short_commit`,
`plugin_build_dirty`, `plugin_build_time`, `python_sdk_preparation_version`, and
`open_projects`. `python_sdk_preparation_version: 1` advertises support for the
explicit lease-bound endpoint below. `ide_channel` is
`stable` or `eap`. The build fingerprint uses the full source commit plus its
clean/dirty state so same-version local or unreleased plugin builds remain
distinguishable when diagnosing stale running IDE processes. Repeated route
summaries include the IDE channel and plugin fingerprint; clients that need full
build provenance should call `/identity` or read the registry instance file.
Each project includes `project_key`, `name`, `base_path`, `project_file_path`,
`project_instance_id`, and `focused` as a JSON boolean. `project_instance_id` is
opaque and only stable for the lifetime of that IDE process; clients should use
it only to guard route/session ownership.

Registry files live under the OS cache directory by default:
`jetbrains-inspection-api/instances/<session_id>.json`. Override the directory
with `JETBRAINS_INSPECTION_REGISTRY_DIR`. Clients that cannot reach a known IDE
port can read fresh registry files, verify `heartbeat_ms` is within about 60
seconds, and optionally scan `JETBRAINS_INSPECTION_PORTS` such as
`63340-63350` as a fallback.

### Helper Lifecycle Endpoints

`GET /api/inspection/memory` returns the IDE `session_id` and `ide_memory`
without waiting for a project or an IDE read action. Identity advertises
`ide_memory_diagnostic_version: 1`. The memory status is `exhausted` after an
`OutOfMemoryError` observed as the root throwable of a severe log record in
the IDE process, `low_memory` for thirty seconds after an overloaded-GC signal,
or `normal` when neither has been observed. This is diagnostic evidence, not
a guarantee of available memory. Exhaustion stays recorded for the diagnostic service lifetime;
IDE restart or plugin reload creates fresh in-memory diagnostic state. The public application-frame
lifecycle callback starts an application service that observes logging
continuously, so later log output and rotation cannot
erase an observed OOM. Message text and nested remote build failures do not
prove IDE exhaustion. The log handler and low-memory watcher are disposed with
the service. Errors not logged as a root throwable remain unobserved. The response includes heap
usage and a next action that names the Java heap space project-opening dialog
and restart prerequisite. The endpoint never dismisses a dialog or restarts
the IDE. If the IDE cannot serve HTTP at all, clients retain the original
transport failure rather than guessing that memory exhaustion caused it.

The helper lifecycle endpoints are for automation that needs to open an exact
worktree, run inspection, and clean up only the IDE project it opened. Ordinary
clients should keep using `/route`, `/trigger`, `/wait`, `/status`, and
`/problems`; those endpoints never open projects by themselves.

- `GET /api/inspection/lifecycle/open`: accepts `project_path` or
  `worktree_path`, returns immediately after scheduling an IDE open when the
  exact path is not already open, and uses the worktree directory name as the
  project frame name. Helper-owned opens run JetBrains project configurators
  with VFS refresh enabled so raw directories can establish their module and
  content-root model. Scheduling a new open requires the current `session_id`
  from `/identity`, the registry, or a prior `/route` response. Omitting it
  returns HTTP 400 with `reason: "missing_session_id"`; a stale value returns
  HTTP 409 with `session_drift: true`. Scheduled/opening responses include
  `project_root`; helpers must poll `/route` with that exact `project_path` or
  `worktree_path` and the same session until it appears before inspecting. An
  already-open exact project can be returned without scheduling a new open.
  Helpers that may later close the project also pass their pre-persisted
  `lease_id`. Identity and endpoint responses advertise
  `lifecycle_ownership_protocol: "lease_bound_v1"`; an
  `ownership_registered: true` open response records only the pending request,
  not ownership of the eventual project instance. A same-target probe during
  or after an attempt may also include the bounded
  `lifecycle_open_diagnostic` object with safe lifecycle phase/outcome,
  timestamps/elapsed time, state booleans, and a project instance identifier
  when available. It reports progress such as `scheduled`, `edt_started`,
  `readiness_wait`, and `ready`, plus terminal null, mismatch/reuse,
  unresolved, and failed outcomes; it is diagnostic only and does not grant
  close authority. Pass `probe=true` for a strictly read-only state query; the
  probe never trusts, opens, schedules, or claims a project.
- `GET /api/inspection/lifecycle/claim`: resolves the same selectors as
  `/route` and verifies optional `project_instance_id`. It returns a one-use
  `close_token` only when the supplied `lease_id` is bound to the exact project
  created by that lifecycle open. The authoritative response includes
  `ownership_proven: true`; preexisting, coalesced, mismatched, and untracked
  projects return `status: "not_owned"` without a close token. Helper-owned
  routes and claims also include `lifecycle_readiness`; automation must wait
  for `ready: true` before inspection. Lifecycle readiness proves only project,
  route, module, and content-root structure; its `analysis_reason` is
  `deferred_to_inspection_scope` once that structure is ready. The inspection
  preflight then evaluates language support, SDK assignment, and analysis state
  against the resolved requested scope. Unrelated project Python files therefore
  do not block targeted Kotlin/Java inspections, while selected Python remains
  fail-closed with bounded scope, Python file, SDK, start-state, and ownership
  diagnostics. For a helper-owned raw directory whose
  configurators leave no usable module/content root, the plugin may install a
  non-persistent fallback module rooted at the requested worktree. Repair is
  limited to the exact lease-bound project instance; preexisting, coalesced,
  and outside-root projects remain untouched. The fallback exists only for that
  IDE project instance and does not create tracked `.idea` or `.iml` files. A
  normal imported module that covers the requested worktree may coexist with
  unrelated sibling-module content roots. An unrelated root still blocks
  readiness when target coverage comes only from the lifecycle fallback. A
  project that remains
  `no_content_roots` or `content_roots_outside_target` fails preparation while
  retaining lease-bound close authority for cleanup. Readiness that appears too
  close to the guard deadline remains fail-closed as
  `project_configuration_unstable` until cleanup.
- `POST /api/inspection/lifecycle/prepare-python-sdk`: explicitly prepares the
  Python SDK for a helper-opened and claimed project. It requires the exact
  `project_key`, `project_instance_id`, `session_id`, `lease_id`, and
  `close_token` returned by lifecycle routing and claim. The endpoint accepts no
  request body or interpreter path. It derives `.venv/bin/python` (or
  `.venv/Scripts/python.exe` on Windows) from the claimed project root, requires
  `pyvenv.cfg`, an executable interpreter, a trusted project, and a stable set
  of real `PYTHON_MODULE` modules. It refuses a different valid project or
  module SDK before any registration and rechecks ownership, model identity,
  conflicts, and duplicate SDKs at the final write boundary. An inspection
  already in progress returns HTTP 409 without cancellation, and a run that
  starts during setup prevents the final registration and assignment. SDK path setup
  runs on a cancellable background worker; the bounded response deadline is 60
  seconds. If the IDE has just registered the exact local SDK and is still
  populating its version and class roots, preparation observes that same SDK
  for up to ten seconds without mutating it; identity or registration-count
  changes fail closed. An SDK that remains incomplete can be recovered only
  when its exact identity and interpreter home are recorded as created by the
  helper for this worktree, no other open project uses it, and only one SDK
  matches that home. Ownership and conflict refusals return HTTP 409;
  unexpected setup failures keep the preparation-failed response. Recovery configures a
  detached candidate with the same serialized Python/uv association, then
  copies its complete roots and version onto the original SDK only after
  rechecking ownership and unchanged SDK state under the write action.
  Its `detail` names the last observed missing setup requirement or the exceeded
  observation deadline. Observations
  that finish after the setup or request deadline cannot establish readiness.
  The endpoint does not create Python modules. A helper-owned project that has
  no `PYTHON_MODULE` after its files are prepared must be closed and reopened
  through the lease-bound lifecycle before retrying preparation. Successful
  responses use `status: "prepared"`,
  `sdk_preparation_version: 1`, and `operation: "created"`, `"reused"`, or
  `"already_assigned"`, with registration and assignment readback counts.
  A successful version 1 response has one unique registered and assigned local
  SDK, `project_sdk_assigned: true`, and an
  `assigned_python_module_count` equal to `python_module_count`.
  New SDKs are registered before assigning module root models, so the IDE can
  resolve their SDK dependencies when those models commit.
  Preparation evidence does not imply an inspection verdict; clients must run
  and assess an independent inspection. For a uv-created `.venv`, new detached
  SDKs load uv association data through the SDK type's serialization API before
  path setup. The association must survive serialization readback; unsupported
  providers return `python_sdk_preparation_unsupported` before registration. Existing SDKs are never converted to another provider. Unowned SDKs
  remain observation-only; helper-owned recovery keeps the registered SDK object and its native
  additional data, subject to the SDK model's own copy semantics. The provider
  class and serialized association remain unchanged. Failures use a
  `python_sdk_preparation_*` reason and remain fail-closed. A newly configured
  SDK that fails setup returns HTTP 500 with
  `python_sdk_preparation_setup_incomplete`; `detail` identifies the first failed
  requirement: matching interpreter home, nonblank Python version, or populated
  `CLASSES` roots. The 60-second limit
  bounds the HTTP response and requests cancellation. The scheduled timeout and
  worker results with `python_sdk_preparation_timeout` return HTTP 408;
  ownership and concurrency refusals remain HTTP 409. On timeout,
  `python_sdk_preparation_diagnostic` records the stage,
  stage and total elapsed milliseconds, and the active worker's name. A separate
  deadline observer also captures its state and bounded stack before cancellation.
  A returned worker omits state and reports an empty stack rather than evidence
  of a stall. The scheduled timeout's `python_sdk_preparation_in_progress`
  reports current preparation activity for the project instance, matching the
  lifecycle close guard; it can
  be `false` when the timeout response wins after worker cleanup. It can reflect
  a successor preparation for that same instance, rather than the timed-out worker.
  A worker that has not started reports
  `stage: "queued"` without worker identity. These are preparation diagnostics,
  separate from native inspection stage and execution proof.
  If platform SDK setup
  does not honor cancellation promptly, the worker remains marked active and
  lifecycle close remains blocked until that worker exits, preventing a late
  SDK write against a closed project. SDK preparation failures use the same
  bounded attribution envelope as other lifecycle anomalies: missing IDE or
  project configuration is `configuration_blocked`, ownership and concurrency
  refusals are `legitimate_fail_closed`, and plugin setup/commit/readback
  failures are `tool_caused`. Before returning `prepared`, the worker makes a
  synchronous request through the public IDE API to save application settings;
  a reported save exception fails preparation with the observed registration
  and assignment readback. This is a save attempt, not a direct write to the
  IDE SDK table file. A prepared response is lifecycle evidence only and is
  never classified as a decisive inspection result.
- `GET /api/inspection/lifecycle/close`: requires `project_key`,
  `project_instance_id`, `session_id`, and `close_token`, and accepts the
  original `lease_id` for an additional binding check. It closes the project
  only when all supplied values still match the lease-bound plugin claim.
  Token or supplied lease mismatch, session drift, or route ambiguity returns a
  skipped/error response and leaves the project open. Close work runs off the
  built-in HTTP server event loop so a slow IDE close cannot block identity,
  route, or status requests from other agents. An active Python SDK preparation
  also returns HTTP 409 with `python_sdk_preparation_in_progress: true`; the
  claim remains available for a later cleanup retry after the worker exits.
  Helper-owned projects close without saving IDE project settings. Immediately
  before every close attempt, the plugin checks unsaved documents on the IDE
  event thread against the claimed worktree, project base path, and all project content roots,
  including external and symlinked roots. Matching or unresolved document
  ownership returns HTTP 409 with `unsaved_documents`,
  `unsaved_document_association_unknown`, or
  `unsaved_document_guard_unavailable`; the project, claim, and ownership stay
  intact for a later retry. Unsaved local documents proven outside those roots
  do not block cleanup.
  This removes the helper's forced save on close, including its former
  application-wide document save. The IDE may still persist `.idea` settings
  through autosave or other lifecycle events before cleanup; the worktree
  mutation gate remains authoritative and this close behavior is not a
  clean-worktree guarantee.
- `GET /api/inspection/cancel`: accepts the normal route selectors plus the
  required `inspection_run_id` and requests cancellation only when that exact
  run is still active for the project. It returns `cancel_requested`,
  `not_running`, `run_changed`, or `cancellation_unavailable`; callers should
  poll `/status` until `inspection_in_progress` is false before closing a
  helper-owned project.

The plugin checks again on the IDE event thread immediately before opening,
hides the target route while the open call is unresolved, and snapshots the
existing project instances. It binds ownership only when the reported opened
project is the exact object returned by the call, was absent from that snapshot,
and still resolves to the requested canonical root. This prevents a user-opened
same-path project from being claimed or closed during the asynchronous
scheduling window. The contract lets script helpers preserve projects that
were already open before automation started while cleaning up helper-opened
worktrees after readiness inspection.

Agent-triggered inspections use a non-modal progress indicator. Long-running
inspection work therefore remains cancellable without blocking lifecycle opens,
closes, or the IDE built-in HTTP server event loop.
Project settings are saved on the inspection worker before the event-thread
document and PSI refresh. Saving settings inside that refresh can create modal
progress while holding write intent, blocking a concurrent Python project save
and leaving subsequent worktree opens queued.
When an open is still queued, lifecycle probes name a visible blocking trust,
invalid Python SDK, missing-project, or settings-save dialog in `reason`.
Unrecognized modals report `modal_dialog`; their titles and contents are not
returned. This observation never dismisses dialogs or grants project ownership.

### Helper-owned project cache retirement

`POST /api/inspection/lifecycle/retire-project-caches` requires the current
`session_id`, one absolute `worktree_path`, and an explicit `dry_run=true|false`.
IDE identity advertises `helper_project_cache_lifecycle_version`. The plugin
seals private cache directories immediately after verified helper-owned disposal,
on the same EDT close invocation, before another open can reuse them. A future
open uses a fresh project-cache directory; shared file and SDK indexes stay warm.
Preview lists sealed directories and byte sizes. Apply deletes their contents
off EDT. Before removing the final empty directory, it atomically moves the
single ownership marker to the parent, removing that marker only after the
directory is gone. Partial failure and IDE restart remain recoverable. Unsealed directories are never
retirement targets. A cache-sealing failure preserves the directory and appears
as `cache_recording_status: "unavailable"` in the close attempt.
Unreadable or corrupt sealed ownership records are preserved and reported as
`ownership_unavailable`, even when their worktree cannot be determined. Readable
records still retire independently. Inaccessible cache contents refuse that cache
with an unknown byte count while readable peers proceed. Restore permissions or
recover the original marker contents before retrying; never infer ownership from its name.
The maintained helper retires sealed caches before Git worktree removal.

Shared file/SDK indexes and caches without an ownership record remain intact.
Closing a project and retiring its private cache do not shrink the IDE's shared
index files. Older plugins preserve their caches and report unavailable cache
retirement support. This operation neither closes foreign projects nor prunes
legacy SDK registrations; SDK retirement remains separate below.

### Helper-owned Python SDK retirement

`POST /api/inspection/lifecycle/unregister-python-sdk` accepts the current
`session_id`, an explicit `dry_run=true|false`, and either an absolute
`worktree_path` or `orphans=true`. Preview with `dry_run=true` before applying.
The response lists each SDK's name, interpreter, worktree, disposition, and
reason, with before/after global SDK counts. `helper_sdk_lifecycle_version` in
IDE identity advertises support. A refused SDK returns HTTP 409. Modal scheduling that exceeds the bounded
wait returns `sdk_lifecycle_busy`; close the modal and start a fresh preview.

The plugin records ownership in application state only when preparation adds a
new SDK; reused SDKs remain unowned. SDKs prepared in a nested project are
attributed to their containing Git worktree and retired with that worktree. It unregisters through the running IDE's
SDK table and persists settings, refusing changed identities and SDKs used by
any open project. Orphan cleanup requires the recorded worktree to be absent
and its parent accessible. Older SDKs without ownership records remain untouched,
including entries named `Inspection .venv`; a name or interpreter path alone
is not ownership evidence. Unregister a closed prepared worktree before deleting
it, or use orphan cleanup after removal. This operation never edits IDE settings
files outside the IDE.

### Problems Endpoint
**URL**: `GET /api/inspection/problems`

**Parameters**:
- `scope` (optional): `whole_project` (default) | `current_file` | `files` | `directory` | `changed_files` | custom path filter.
  - For `files`, pass one or more `file=...` values or a comma/newline-separated `files=...` value. Relative paths resolve from the project root and match exact files.
  - For `directory`, pass `dir`, `directory`, or `path`. Relative directories resolve from the project root and match that directory boundary, not same-prefix siblings.
  - For `changed_files`, the plugin resolves the current VCS changed-file set using `include_unversioned`, `changed_files_mode`, and `max_files`.
  - Unknown/custom scope text remains a legacy path-substring filter; prefer the explicit scopes above or `file_pattern` for new clients.
- `severity` (optional): `error` | `warning` | `weak_warning` | `info` | `grammar` | `typo` | `all` (default)
- `problem_type` (optional): Filter by inspection type (e.g., `PyUnresolvedReferencesInspection`, `SpellCheck`, `Unused`).
  Use `all` or leave blank to disable the filter.
- `file_pattern` (optional): Filter by file path pattern. Plain strings are literal;
  globs and regexes are supported (e.g., `app.py`, `*.py`, `src/.*\.js$`).
  Use `all` or leave blank to disable the filter.
- `limit` (optional): Maximum problems to return, `1..1000` (default: 100)
- `offset` (optional): Number of problems to skip for pagination, `>=0` (default: 0)
- `include_stale` (optional): `true` returns cached stale findings for diagnostics when `status` is `stale_results`. Defaults to `false`; stale findings must not be treated as current.
- `project` (optional): Blank or omitted uses the focused or active open project. Nonblank values must match an open project.
- `project_key`, `project_path`, `worktree_path`, `cwd` (optional): Route selectors for stateless clients.
- `session_id` (optional): Expected IDE session; mismatches return HTTP 409 with `session_drift: true`.
- `inspection_run_id` (optional): Expected run accepted from trigger (`run_id`). If another run or snapshot replaced it, the response is `run_changed`/`UNKNOWN` and withholds verdict-grade findings.
- `client_run_id` (optional): Caller-owned UUID used to correlate a multi-request helper or MCP run. Non-UUID values are returned only as a short SHA-256 correlation hash.

For stale responses, the same scope filters are applied before cached counts and
optional cached findings are returned. A scoped `include_stale=true` response is
still `UNKNOWN`/`stale_results`; it is diagnostic data, not current proof.

Generic inspection descriptors use the selected profile severity for the affected element, including `info` and `weak_warning`. Explicit descriptor severities retain their severity floor; unavailable profile data falls back to the descriptor severity. Profiles using `DO_NOT_SHOW` normalize to `info`; unrecognized profile severity names retain the descriptor fallback. Profile lookup uses the descriptor PSI element; host-file scope overrides for injected code have not been validated.

Invalid `limit`, `offset`, `severity`, boolean, `changed_files_mode`, or pattern
values return HTTP 400 with `error`, `parameter`, and `message` fields. Explicit
`files`, `directory`, `current_file`, and `changed_files` scopes are resolved
before filtering; missing or invalid targets return HTTP 400 instead of widening
to whole-project findings. An empty valid changed-file set matches zero findings.
Unexpected endpoint failures return HTTP 500 with a generic public message and
an `UNKNOWN` verdict. The exception remains private to the IDE log.

### Verdict Attribution

Every plugin-generated `GREEN`, `RED`, or `UNKNOWN` response and every lifecycle
cleanup anomaly includes a bounded `inspection_attribution` object with
`schema_version: 1`. The stable fields are `source`, `classification`, `code`,
`phase`, `endpoint`, `http_status`, `request_id`, optional `client_run_id`,
session/project/run evidence IDs, and plugin/IDE provenance including
`plugin_version`, `plugin_build_fingerprint`, `ide_product_code`, `ide_version`,
and `ide_channel`. `classification` is one of `decisive`,
`configuration_blocked`, `legitimate_fail_closed`, `tool_caused`, or
`unattributed`; decisive responses use `clean_confirmed`,
`no_matching_findings`, or `actionable_findings` as their code.

The plugin generates a new `request_id` for each HTTP request and logs internal
exceptions against that ID plus endpoint, session, project instance, and
inspection run context. Responses never include stack traces or exception
messages. Close tokens and unrestricted selector paths are excluded from the
attribution object; project keys are represented by a full SHA-256 hash.

**Examples**:
```bash
# Get only Python unresolved reference errors
curl "http://127.0.0.1:63340/api/inspection/problems?problem_type=PyUnresolvedReferences&severity=error"

# Get problems in test files only
curl "http://127.0.0.1:63340/api/inspection/problems?file_pattern=.*test.*\.py$"

# Paginate through large result sets
curl "http://127.0.0.1:63340/api/inspection/problems?limit=50&offset=0"
curl "http://127.0.0.1:63340/api/inspection/problems?limit=50&offset=50"

# Combine filters for precise results
curl "http://127.0.0.1:63340/api/inspection/problems?severity=error&file_pattern=src/&problem_type=TypeScript"

# Diagnose cached stale findings without treating them as current
curl "http://127.0.0.1:63340/api/inspection/problems?include_stale=true"
```

### Trigger Endpoint
**URL**: `GET /api/inspection/trigger`

**Parameters**:
- `project` (optional): Project name to target when multiple projects are open
- Blank or omitted `project` uses the focused or active open project. Nonblank values must match an open project.
- `project_key`, `project_path`, `worktree_path`, `cwd` (optional): Route selectors for stateless clients.
- `session_id` (optional): Expected IDE session; mismatches return HTTP 409 with `session_drift: true`.
- `scope` (optional):
  - `whole_project` (default)
  - `current_file` (inspect the currently selected editor file)
  - `directory` (requires `dir`, `directory`, or `path`)
  - `files` (inspect only the provided file list)
  - `changed_files` (inspect the files changed in VCS)
- `dir` | `directory` | `path` (optional): Directory to inspect. Relative paths resolve from the project root; absolute paths are accepted.
- `file` (repeatable, optional): File path when `scope=files`. Can be repeated multiple times.
- `files` (optional): Comma or newline‑separated list of file paths when `scope=files`.
- `include_unversioned` (optional): `true|false` when `scope=changed_files` (default `true`).
- `changed_files_mode` (optional): `all|staged|unstaged`. Staged/unstaged Git classification is bounded; timeout, nonzero exit, unavailable Git metadata, or excess output returns HTTP 400 instead of widening to `all`.
- `max_files` (optional): Positive integer to cap files inspected for responsiveness. Invalid values return HTTP 400 with `error`, `parameter`, and `message` fields.
- `profile` (optional): Name of inspection profile to use. If an explicitly requested profile is missing or cannot be verified, the result is `UNKNOWN`/`capture_incomplete` rather than silently falling back to another profile.

Targeted trigger scopes fail closed. Every requested file must resolve to a valid
local file, directory scopes must resolve to a directory, and `current_file`
requires a valid selected project file. Unsupported scopes and malformed boolean
or mode values return HTTP 400 before an inspection run is created. A valid empty
`changed_files` scope completes as an exact clean empty inspection without
running a whole-project analysis.

Only one inspection may run for a project at a time. A concurrent trigger returns
HTTP 409 with `error: "inspection_in_progress"`; wait for that run to finish or
request cancellation with `/cancel`, passing `inspection_run_id` plus the same
`project_key` and `session_id`. Poll `/status` with those project/session
selectors until `inspection_in_progress` is false before triggering another
profile or scope. Cancellation is cooperative.

**Examples**:
```bash
# Whole project (default)
curl "http://127.0.0.1:63340/api/inspection/trigger"

# Current editor file only
curl "http://127.0.0.1:63340/api/inspection/trigger?scope=current_file"

# A specific directory (relative to project)
curl "http://127.0.0.1:63340/api/inspection/trigger?scope=directory&dir=src"

# A specific directory (absolute path)
curl "http://127.0.0.1:63340/api/inspection/trigger?scope=directory&dir=/full/path/to/addons/hr_employee_name_extended"

# Only files you specify
curl "http://127.0.0.1:63340/api/inspection/trigger?scope=files&file=src/app.py&file=tests/test_app.py"
curl "http://127.0.0.1:63340/api/inspection/trigger?scope=files&files=src/a.py,src/b.py"

# Only changed files (fast inner loop)
curl "http://127.0.0.1:63340/api/inspection/trigger?scope=changed_files&include_unversioned=true&max_files=50"

# Use a lighter inspection profile by name
curl "http://127.0.0.1:63340/api/inspection/trigger?profile=LLM%20Fast%20Checks"
```

**Response**:
```json
{
  "status": "triggered",
  "message": "Inspection triggered. Wait 10-15 seconds then check status",
  "scope": "directory",
  "directory": "src"
}
```

### Status Endpoint  
**URL**: `GET /api/inspection/status`

**Response**:
```json
{
  "project_name": "project-name",
  "is_scanning": false,
  "has_inspection_results": true,
  "clean_inspection": false,
  "inspection_in_progress": false,  
  "time_since_last_trigger_ms": 5000,
  "indexing": false,
  "problems_window_visible": true
}
```

**Key Status Fields**:
- `clean_inspection`: `true` when a fresh, completed clean snapshot has execution and semantic-coverage proof
- `is_scanning`: `true` while IDE indexing or the inspection run is active
- `has_inspection_results`: `true` when a fresh, captured snapshot is available, including a zero-finding snapshot; read `inspection_verdict` to distinguish GREEN, RED, and UNKNOWN
- `time_since_last_trigger_ms`: Time since last inspection was triggered
- `inspection_stage`: Current inspection work for the reported `inspection_run_id`: `sync`, `smart_wait`, `python_sdk_readiness`, `native_configure`, `native_execute`, `exact_proof`, `result_settling`, or `publish`. `smart_wait` covers both the IDE smart-mode wait and a bounded project quiescence wait (no indexing, PSI changes, or project file events for a 2-second window, at most 20 seconds). The window starts only after the IDE has launched the project's background startup activities, which it runs a few seconds after open and which can rebuild the project model (PyCharm's project sync, for example), so inspections of freshly opened projects start from settled inputs; when the bound expires the run proceeds and the existing staleness checks still apply
- `inspection_stage_elapsed_ms` and `inspection_run_elapsed_ms`: Monotonic elapsed time in the current stage and run; these values do not depend on wall-clock changes
- `inspection_stage_history`: Bounded completed-stage timings for diagnosing a slow run
- `inspection_terminal_outcome`: Frozen execution outcome after the run stops: `completed`, `timed_out`, `preempted`, `cancelled`, or `failed`. Exact-file proof yields to an IDE write and resumes with a fresh read attempt within its proof budget; exhausting that budget marks `timed_out`. An escaped write preemption marks `preempted`. A caller wait timeout alone does not determine the execution outcome. A cancellation request remains diagnostic evidence; it marks the terminal outcome `cancelled` only when execution observes cancellation.

## Proper Usage Workflow

Resolve the exact project, pin the accepted run, and use a bounded wait. Read
`inspection_verdict` and its reason even when `wait_completed` is true: a
completed wait can report UNKNOWN.

### Recommended Pattern

Run this Bash example from the project root with the project already open in
the IDE. It requires `curl` and `jq`.

```bash
(
API="http://127.0.0.1:63340/api/inspection"
ROUTE=$(curl --fail-with-body --silent --show-error --max-time 10 --get "$API/route" \
  --data-urlencode "project_path=$PWD") || { printf '%s\n' "$ROUTE" >&2; exit 1; }
PROJECT_KEY=$(printf '%s' "$ROUTE" | jq -er '.route.project_key // error("No exact project route; check the project root and IDE port")') || exit 1
SESSION_ID=$(printf '%s' "$ROUTE" | jq -er '.route.session_id') || exit 1

TRIGGER=$(curl --fail-with-body --silent --show-error --max-time 10 --get "$API/trigger" \
  --data-urlencode "project_key=$PROJECT_KEY" \
  --data-urlencode "session_id=$SESSION_ID" \
  --data-urlencode 'scope=whole_project') || { printf '%s\n' "$TRIGGER" >&2; exit 1; }
RUN_ID=$(printf '%s' "$TRIGGER" | jq -er '.run_id') || exit 1

# A terminal UNKNOWN ends this wait too; it must never be reported as clean.
WAIT=$(curl --fail-with-body --silent --show-error --max-time 190 --get "$API/wait" \
  --data-urlencode "project_key=$PROJECT_KEY" \
  --data-urlencode "session_id=$SESSION_ID" \
  --data-urlencode "inspection_run_id=$RUN_ID" \
  --data-urlencode 'timeout_ms=180000' \
  --data-urlencode 'poll_ms=1000') || { printf '%s\n' "$WAIT" >&2; exit 1; }
printf '%s' "$WAIT" | jq '{wait_completed, timed_out, inspection_verdict,
  inspection_verdict_reason, inspection_verdict_next_action}'

curl --fail-with-body --silent --show-error --max-time 10 --get "$API/problems" \
  --data-urlencode "project_key=$PROJECT_KEY" \
  --data-urlencode "session_id=$SESSION_ID" \
  --data-urlencode "inspection_run_id=$RUN_ID" \
  --data-urlencode 'scope=whole_project' | jq .
)
```

If you trigger a targeted scope, repeat its scope-defining parameters when
fetching problems. A session or run mismatch requires resolving and triggering
again. A wait timeout leaves any active worker running; follow the cancellation
notes below before helper-owned project cleanup.

### Understanding Status Response

The status endpoint includes a `clean_inspection` field that makes the outcome explicit:

```json
{
  "is_scanning": false,
  "has_inspection_results": true,
  "clean_inspection": true, 
  "time_since_last_trigger_ms": 15000
}
```

**Status Indicators**:
- `is_scanning: true` → Inspection running, wait
- `results_may_be_stale: true` → Project changed after the last inspection; trigger again before trusting results
- `snapshot_change_kind: "current_run_psi_churn"` → The plugin observed a PSI modification-count tick from the originating run. During an active run it is still verifying the result; for a completed `files` or `changed_files` run, the marker means exact scope, input, and result equivalence was proven. Any later unverified tick makes the snapshot stale.
- `capture_incomplete_reason: "..."` → The subsystem bucket behind an inconclusive capture. IDE-state/retry buckets are `view_not_ready`, `view_updating_unreadable`, `unreadable_tree`, `scope_not_covered`, `current_run_psi_churn`, `inspection_inputs_changed`, `project_analysis_not_ready`, `timeout`, and `inspection_trigger_empty_model`; `language_sdk_missing` requires configuring the selected files' language SDK; profile configuration bucket is `profile_resolution_error`; bounded execution proof bucket is `execution_not_proven` (see below); plugin/helper investigation buckets are `extractor_failure`, `non_empty_unmapped_tree`, `helper_plugin_error`, and `unknown`.
- `clean_inspection: true` → Inspection complete; `inspection_verdict` is `GREEN` for the selected scope/filter
- `has_inspection_results: true` → A fresh snapshot is available; retrieve `/problems` and use its verdict, not this flag or a zero count alone
- If scanning has stopped without usable results, read `inspection_triggered`,
  `capture_incomplete_reason`, and the verdict reason. Elapsed time alone cannot
  distinguish a missing run from a failed or incomplete capture.

### Wait Response Notes
`/api/inspection/wait` always includes `wait_completed`, `timed_out`,
`completion_reason`, `wait_ms`, `timeout_ms`, and `poll_ms`. `timeout_ms`
defaults to 180,000 and is bounded to 1,000–300,000 milliseconds.

Common completion reasons:
- `results`: inspection completed and problems are ready to fetch.
- `clean`: inspection completed and a clean empty result was confirmed.
- `no_results`: inspection finished, but no trustworthy result was captured. Treat this as `UNKNOWN`, not clean; rerun inspection or open the Inspection Results view for the exact worktree.
- `capture_incomplete`: inspection finished, but the plugin could not conclusively capture the IDE results. The response includes `capture_incomplete_reason` when a bucket can be assigned; re-run the inspection or open the Problems/Inspection Results view.
- `scope_semantic_coverage_missing` or `scope_semantic_coverage_truncated`: inspection finished and the semantic-coverage gap is terminal `UNKNOWN` evidence, not an active inspection timeout. Fetch `/problems` for the scoped diagnostics; the external helper may explicitly accept only generic text coverage with `--allow-text-only-coverage`.
- `stale_results`: cached results exist, but project files changed after the last inspection. Trigger again before trusting findings. Wait responses expose cached counts as `cached_total_problems`, not `total_problems`.
- `no_recent_inspection`: no inspection run is known for the selected project. Trigger one first.
- `no_project`: no matching project was open during the wait period. This is not reported as `timed_out`; open a project or pass the exact project name.

When a bounded wait times out while `inspection_in_progress` is true, automation
may call `/api/inspection/cancel` and wait briefly for cancellation to settle.
This keeps a stalled inspection from holding the project and HTTP lifecycle
queue indefinitely.

While the run remains active, a wait timeout and an accepted cancellation include
`inspection_failure_diagnostic`. It preserves `inspection_stage_at_failure`,
the stage and run elapsed times, the current dumb-mode flag, and up to 64 stack
frames from the inspection worker. Exact-proof interruption records capture the
active tool worker before cancellation unwinds it, with `inspection_tool_short_name`
(up to 160 characters), `inspection_file` (up to 4096), and
`inspection_worker_phase=execution`. This is the first observed interruption;
it is not a complete dump of every parallel worker or a platform scanner signal.
Its `source` distinguishes `wait_timeout`, `capture_deadline`,
`exact_proof_deadline`, `exact_proof_write_preempted`, and `cancellation` observations. If later observations follow a timeout, the first
timeout remains the primary diagnostic and `inspection_failure_history` retains
up to three observations. These observations can remain on a subsequently
completed run because they describe what a caller saw, while
`inspection_terminal_outcome` describes how execution ended. The fields do not
change the deadline, retry policy, or inspection verdict.
The proof diagnostic also reports `execution_proof_write_preemption_count` and
`execution_proof_first_write_preemption` (tool and file), including when the
read resumes successfully or repeated writes exhaust the proof deadline.

Exact local inspections yield cooperatively to pending IDE writes. An interrupted
read attempt does not establish execution proof. The same obligation resumes
with a fresh read within the original proof budget; this is not an outer
assessment retry. Already captured findings remain available with their proof
gap. Tools that ignore
cancellation can still delay completion; worker diagnostics do not claim forcible
termination. The existing 60-second capture budget includes proof execution,
but clean-result settling counts only observations after proof returns. Diagnostics
separate `polling_elapsed_ms` (settling) from `capture_elapsed_ms` (total).

For agent-facing reports from the plugin API, use `inspection_verdict` and the
companion `inspection_verdict_reason`, `inspection_verdict_message`, and
`inspection_verdict_next_action` fields. The verdict is `GREEN` when inspection
worked and found no actionable findings for the selected scope/filter, `RED`
when inspection worked and returned actionable current findings, and `UNKNOWN`
when the IDE/plugin/helper did not produce a trustworthy result. `UNKNOWN` is
not clean and not red; report the included reason and next action.

### Freshness Notes
- The plugin saves documents and refreshes external file changes before starting a new inspection run. For `files`, `changed_files`, and `current_file`, it also compares scoped PSI text with decoded disk contents before execution and publication. A mismatch (including a timestamp-preserving external edit the VFS has not detected), unavailable scoped file/PSI, or disk-read failure returns `UNKNOWN` with `capture_incomplete_reason: "inspection_inputs_changed"` and a diagnostic `exit_reason` (`disk_psi_content_mismatch`, `scoped_file_unavailable`, `scoped_psi_unavailable`, or `scoped_disk_read_failed`); findings are withheld. Disk decoding uses replacement characters like the IDE, so malformed bytes alone do not block a matching PSI result. Structured next-action guidance names the recovery: resolve unavailable files, save intended editor changes, and synchronize through Reload from Disk in the exact IDE project, or rewrite with an updated modification time, then request a new inspection. The guard checks run cancellation between scoped reads and checks VFS/PSI validity under the PSI read lock; invalidation withholds findings under the same reason. This content check does not extend to `directory` or `whole_project`.
- `/api/inspection/status` refreshes project state before evaluating cached snapshots.
- `/api/inspection/problems` reads the current snapshot without forcing a refresh first, so immediately fetched just-completed results are not made stale by an unrelated refresh tick.
- If the project changed after the last inspection, `/api/inspection/status` sets `results_may_be_stale: true` and `/api/inspection/problems` returns `status: "stale_results"`. By default, the response includes cached metadata such as `cached_total_problems` and withholds `problems`; `include_stale=true` returns cached findings for diagnostics while keeping `status: "stale_results"`.
- Fresh snapshots are tied to inspection run metadata and the scope actually inspected. A `/problems` query outside that captured scope returns `status: "scope_mismatch"` with an `UNKNOWN` verdict and requires a fresh compatible trigger. A PSI modification-count change can be reconciled only while its inspection run is still active; changes after completion make the snapshot stale.
- A completed, attested native inspection first attempts to reconcile an in-run PSI change by rereading its own inspection context, falling back to the Inspection Results window when that evidence does not match. Every enabled presentation must remain readable, scoped finding identities must match, and the existing content, SDK/profile, scope, unsaved-document, and final-state checks must all pass. A clean result additionally requires a clean native model. Successful publication records `final_input_reconciliation_source` as `native_context`, `inspection_results`, or `exact_proof` (including proved empty changed-files scopes). A `directory`, `whole_project` or `all` answer that is already `UNKNOWN` has no result evidence to match, so it records `inputs_only`: a PSI tick during the run, such as the file-properties push that follows an IDE settings save, keeps it current only when the content, SDK/profile, scope, unsaved-document and final-state checks all pass, no document is unsaved anywhere in the IDE (including library sources outside the project), and nothing on disk changed under any project, content, source, library or SDK root during the run, excluded folders such as a project-local `.venv` included. It stays `UNKNOWN` with its findings, and a later change still makes it stale. Missing execution proof or changed inputs still fail closed.
- Inspection Results windows are authoritative for run-specific capture. Generic Problems-window contents may provide editor, daemon, or LSP diagnostics for debugging, but they cannot replace run-attributed Inspection Results evidence or expand the verdict contract beyond classic inspection-profile and batch-capable local inspection tools.

## MCP Server Details

The bundled JVM MCP (Model Context Protocol) server provides integration for any MCP-capable client.

### Tools Provided
- **`inspection_list_projects()`** - Lists discovered JetBrains IDE sessions and open projects for routing/disambiguation
- **`inspection_trigger(scope?, dir?)`** - Triggers an inspection (whole project by default; supports `scope=current_file` or `scope=directory&dir=...`)
  - Also supports `scope=files` with `files=[...]`, and `scope=changed_files` with `include_unversioned`, `changed_files_mode`, and `max_files`.
- **`inspection_get_status()`** - Checks inspection status
- **`inspection_wait(timeout_ms?, poll_ms?)`** - Long-poll until results or timeout
- **`inspection_get_problems(scope?, dir?, files?, include_unversioned?, changed_files_mode?, max_files?, severity?, problem_type?, file_pattern?, limit?, offset?, include_stale?)`** - Gets inspection problems with filtering and pagination. It supports the same targeted scope-defining parameters as trigger; omitted scope arguments reuse the accepted trigger scope. `include_stale` returns cached stale findings for diagnostics only.

All four routed inspection tools accept `project_key`, `project_path`,
`worktree_path`, `cwd`, `project`, and `ide`. Prefer the exact key or root from
`inspection_list_projects`; use `cwd` for nested-directory containment. A
selector-less trigger, wait, status, or problems call stays pinned to the last
successfully triggered project while that IDE session remains valid.

After `inspection_trigger`, MCP also pins the accepted `run_id` as
`inspection_run_id` through wait and problems retrieval. A replacement run or
snapshot is returned as `run_changed` with an `UNKNOWN` verdict, and replacement
findings are withheld. Unless the caller supplies a new problems scope, MCP also
reuses the trigger's `scope`, `dir`, `files`, `include_unversioned`,
`changed_files_mode`, and `max_files` values so targeted runs do not widen or
produce a deterministic scope mismatch. A concurrent 409 run is foreign and
remains `UNKNOWN`; MCP does not pin it without configuration proof. Terminal
wait/problems responses that omit run identity also fail closed as
`run_identity_missing`.

`inspection_trigger(profile=...)` expects the exact inspection profile name.
Omit it to use the target project's current profile. The trigger acknowledges
scheduling immediately; if the requested profile cannot be resolved, the
subsequent status, wait, or problems result is `UNKNOWN` with
`reason=profile_resolution_error`. Verify that the profile exists and is loaded
in the target project before rerunning.

### Requirements
- **Java 21+** (or the IDE's bundled runtime)
- **JetBrains IDE** with this plugin installed
- **IDE built-in server** enabled and configured

### Debugging
```bash
# Test the MCP server directly
echo '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | java -jar /path/to/plugin/lib/jetbrains-inspection-mcp.jar

# Pin to one IDE instead of auto-routing
IDE_PORT=63340 java -jar /path/to/plugin/lib/jetbrains-inspection-mcp.jar

# Override auto-discovery registry/scan range when debugging
JETBRAINS_INSPECTION_REGISTRY_DIR=/tmp/inspection-ides java -jar /path/to/plugin/lib/jetbrains-inspection-mcp.jar
JETBRAINS_INSPECTION_PORTS=63340-63350 java -jar /path/to/plugin/lib/jetbrains-inspection-mcp.jar
```

## Test gates

Use the focused local command and complete CI command declared in
`.github/github.json`; [testing](TESTING.md#local-commands) explains selection,
required safety modules and the optional legacy commit hook. The full gate runs
on every PR head.

## Known Limitations

### Inspection Coverage Boundaries
- **TypeScript service delegation**: When the enabled unresolved-reference inspection delegates to the TypeScript editor language service, the API withholds complete coverage and lists a bounded sample of affected files plus an omitted count. It returns `UNKNOWN`/`execution_not_proven` with the current findings retained and their coverage labelled unproven. A completed classic visitor does not prove that delegated diagnostics were collected. Use stock `inspect.sh` in an isolated profile, or turn off the TypeScript language service in the exact project's settings and request a fresh API inspection. Keep the unresolved-reference inspection enabled. The API does not change that setting, and this recovery does not add editor-only service diagnostics to its batch-inspection contract. Prerequisite reads remain cancellable and yield to IDE writes; retries are bounded by the number of preemptions, independently of time spent traversing the scope. If that read fails, report its diagnostic and let IDE writes settle before a separately requested assessment, or use the isolated stock route.
- **Verdict scope**: `GREEN` means no actionable findings were proven for the selected scope and filters within the plugin's batch-inspection contract; it does not mean every diagnostic source configured in the IDE is clean.
- **LSP and editor diagnostics**: Editor-only, daemon-only, and LSP-backed diagnostics such as PyCharm Ruff warnings are outside the trusted verdict unless the IDE also exposes them as enabled batch-capable inspection tools.
- **Inspection tree extraction**: Some classic inspection categories, particularly "Entry Points" and some Java-specific inspections, may not be captured from the IDE's inspection tree.
- **IDE-specific variations**: Available batch-capable inspections and capture completeness vary between IntelliJ IDEA, PyCharm, WebStorm, and installed plugins.
- **Additional checks**: Review the IDE editor or Problems view and run configured external linters separately when those diagnostic sources are required.

## Testing

See [TESTING.md](TESTING.md) for unit, platform and automated IDE tests, and
[Local plugin rollout](MAINTAINING.md#local-plugin-rollout) for an authorized
shared IDE installation.

## Releases

### Full builds and automatic IDE updates

[DIRECTION.md](DIRECTION.md) and [Director decision Q341](https://github.com/cbusillo/jetbrains-inspection-api/issues/506#issuecomment-6199420498)
set the agreed finish line: publish a full build on GitHub after each merge to
`main`; Marketplace Stable publication remains Chris's decision.

The **CI** workflow calls **Full Build Release** after its commit gate passes
for each push to `main`. Each build is the full edition (the default
`-PinspectionBuild=full`) and includes all features, including internal API
uses still awaiting Marketplace Stable approval. It does
not publish to Marketplace Stable or change existing Marketplace updates.

Versions use `pluginVersion` from `gradle.properties` plus the first-parent
commit count, for example `1.14.2.123`. The matching tag is
`agents/v1.14.2.123`. The base version changes through a PR; the fourth component increases automatically as `main` advances, without
a version-only commit after every merge. Gradle patches the packaged descriptor
and records that exact version and clean source commit in build provenance.

To receive updates in PyCharm (or another supported JetBrains IDE):

1. Open **Settings → Plugins → ⚙ → Manage Plugin Repositories**.
2. Add this URL once:
   `https://github.com/cbusillo/jetbrains-inspection-api/releases/latest/download/updatePlugins.xml`
3. Refresh the plugin list and install or update **Inspection API**. Restart
   when the IDE requests it. Subsequent releases appear in the IDE's normal
   plugin update checks; the repository does not force an installation/restart.

The zip and `updatePlugins.xml` come from the same verified artifact. The feed
uses the packaged plugin ID, version, dependencies and IDE range. The release
also records `SHA256SUMS`. The supported range remains in `build.gradle.kts`.
This follows JetBrains' [custom repository format](https://plugins.jetbrains.com/docs/intellij/custom-plugin-repository.html).
Each full build also goes to the Marketplace `agents` channel at
`https://plugins.jetbrains.com/plugins/agents/29580`. After the GitHub release
is published, the workflow's `marketplace` job downloads that release's archive,
checks it against the release's `SHA256SUMS`, feed and clean source provenance,
and uploads exactly those bytes to `agents` with
`scripts/agents-release.py marketplace`. It runs in the `agents-marketplace`
GitHub environment, which holds the upload token. It never targets Stable and
never changes another Marketplace update. A version already on `agents` is not
uploaded again, and a build older than the newest `agents` build is skipped.
A Marketplace failure fails only this job; the GitHub release and update feed
stay published. Rerun the failed job to retry.

An upload is not approval. Marketplace auto-approves `agents` uploads only while
the plugin has an approved Stable update less than 120 days old. The job reports
an update still waiting for moderation, and warns 30 days before and after that
window closes. Gradle's `publishPlugin` remains restricted to the existing
Stable policy.

For recovery, dispatch **Full Build Release** on `main`; it reruns the commit
gate. For a publication-only failure, rerun failed jobs while the original
workflow artifact is retained (30 days). Existing assets are verified and never
replaced. CI reruns reuse a complete published build after checking its source,
digests and feed. Partial draft uploads resume from the retained workflow
artifact; a rebuild with different timestamps intentionally refuses replacement.
If that artifact has expired, confirm the retained draft is unpublished and
targets the intended source commit, delete only that draft with
`gh release delete agents/vX.Y.Z.N --repo cbusillo/jetbrains-inspection-api --yes`
(using repository automation for agent work), then dispatch on `main` again.
Keep the source tag; published releases are preserved and reused instead.
Parallel builds publish separate releases, and the latest feed advances only
to a higher version. To roll back an affected
install, remove the custom repository and use **Install Plugin from Disk** with
a retained earlier GitHub release zip; re-add the repository after a corrected
release. This is a manual downgrade, not an automatic downgrade policy.

### Marketplace Stable releases

Before release preparation or publication, read [DIRECTION.md](DIRECTION.md)
for the current release direction and stop boundaries. The commands below
describe the release mechanics.
Pushing a release tag starts the publication workflow described below.

Release notes live on GitHub Releases:

- https://github.com/cbusillo/jetbrains-inspection-api/releases

Release publishing is tag-based, but release preparation must go through a pull
request. `scripts/release.sh` creates a `release/vX.Y.Z` task branch, runs the
release-specific gates, pushes that branch, and opens a PR into the protected
default branch. After the PR merges, its separate `tag` mode verifies that the
tag and `pluginVersion` match before pushing the tag.
The tag-triggered GitHub Actions workflow also proves the tag points at the
current default-branch commit and repeats the version check. A fresh packaging
job builds one clean, explicitly named Stable-edition plugin zip
(`-PinspectionBuild=stable`) without a Gradle build cache
and runs the structure check before uploading those bytes as a workflow
artifact. A separate verification job downloads that zip, validates its
embedded plugin identity, Stable edition and clean source provenance, runs
Plugin Verifier against the downloaded archive with the Stable internal API
list, and records the plugin zip's SHA-256. The
GitHub Release and Marketplace jobs independently download and recheck that
digest before consuming the same bytes. Release notes are generated under the
runner's temporary directory, not inside the source checkout.

Stable reruns preserve an existing GitHub Release and its notes. Use GitHub's
**Re-run failed jobs** action while the original workflow artifact is retained;
that path reuses the verified zip. A full workflow rerun rebuilds timestamped
plugin bytes and intentionally fails against an existing different asset. If
the expected zip is already attached, the workflow downloads it and requires
its SHA-256 to match before continuing; it never uses a clobbering upload. A
missing asset is attached on rerun, while a mismatched existing asset fails
closed for explicit manual recovery.

The GitHub Release is created before Marketplace publication, preserving the
existing Stable failure semantics. Its job has GitHub contents write permission
but never receives `PUBLISH_TOKEN`. The final Marketplace job uses the
`stable-marketplace` GitHub environment (restricted to `v*` tags, with a required
reviewer), which is the only Stable workflow that receives `PUBLISH_TOKEN`, has read-only repository permission, runs no Gradle tasks, and uploads through the bounded
`scripts/publish-stable-artifact.sh` after revalidating the tag, archive,
embedded clean source commit, and independently recorded digest. Existing
Marketplace updates are never replaced or resubmitted by this workflow change.

For manual verification or recovery, run the trusted scripts from a clean
checkout pinned to the exact Stable tag commit:

```bash
source_sha="$(git rev-list -n 1 vX.Y.Z)"
archive=/path/to/jetbrains-inspection-api-X.Y.Z.zip

./scripts/verify-stable-artifact.sh \
  --archive "$archive" \
  --tag vX.Y.Z \
  --source-sha "$source_sha"

verified_sha256="$(shasum -a 256 "$archive" | awk '{print $1}')"
PUBLISH_TOKEN="$PUBLISH_TOKEN" ./scripts/publish-stable-artifact.sh \
  --archive "$archive" \
  --tag vX.Y.Z \
  --expected-sha256 "$verified_sha256" \
  --source-sha "$source_sha"
```

Before publishing a compatibility-range update, capture the evidence listed in
[compatibility release gates](TESTING.md#compatibility-release-gates).

Shortcut:

```bash
# From a clean task worktree at the current remote default-branch commit
./scripts/release.sh --patch

# After that PR merges and the task worktree is updated to the remote default
./scripts/release.sh tag vX.Y.Z --ide-app /path/to/PyCharm.app
```

Prepare mode never commits or pushes directly to `main` and never creates a
tag. Use `--no-push` to keep the release branch local. It runs the release
compatibility gate and version validation. The full test gate runs in CI on the
release PR and tag. Tag mode builds the Stable and full archives from the exact
commit and runs the [release smoke](TESTING.md#release-smoke) on each in an
isolated copy of the given IDE before it creates the tag; a failed smoke leaves
no tag. Both modes require a clean worktree whose HEAD exactly matches the remote default
branch. Tag mode refuses existing or version-mismatched tags.

## Security reporting

Use the repository's [security policy](https://github.com/cbusillo/jetbrains-inspection-api/security/policy) to report a vulnerability.

Include the IDE name and version. Use a small synthetic project in place of
private source code or inspection output.

### Supported versions

Only the latest Stable release on JetBrains Marketplace is supported. Fixes
ship in a new release built from `main`.

### Scope

Relevant reports include:

- the HTTP API or bundled MCP server being usable by anyone other than the
  local IDE user;
- requests that read files or inspection results outside the open project or
  the requested scope;
- the plugin changing project files or IDE state when asked only to inspect;
  and
- dependency or GitHub Actions supply-chain problems.

Problems in the JetBrains IDE itself should go to JetBrains.

## License

MIT License: see [LICENSE](LICENSE) file for details.
