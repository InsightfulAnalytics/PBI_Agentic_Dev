<h1 align="center">Power BI Agentic Dev</h1>

<p align="center">
  A personalized fork of Kurt Buhler's Power BI &amp; Microsoft Fabric skills marketplace <br></br>
  <i>Teach AI agents like Claude Code, GitHub Copilot, or OpenAI Codex to work with Power BI and Microsoft Fabric</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-26.25-blue" alt="Version">
  <img src="https://img.shields.io/badge/Power_BI-F2C811?logo=powerbi&logoColor=000" alt="Power BI">
  <img src="https://img.shields.io/badge/Microsoft_Fabric-008272" alt="Microsoft Fabric">
  <img src="https://img.shields.io/badge/Tabular_Editor-2E7D32" alt="Tabular Editor">
  <img src="https://img.shields.io/badge/license-GPL--3.0-green" alt="License">
</p>

> [!NOTE]
> This is **Tim's personalized fork** of [`data-goblin/power-bi-agentic-development`](https://github.com/data-goblin/power-bi-agentic-development), renamed to `power-bi-agentic-dev` so it can coexist with the original. It carries the upstream plugins plus additional personal skills, and tracks Kurt's releases selectively rather than following his weekly cadence. Full credit for the original work goes to Kurt Buhler — see [Attribution](#attribution).
>
> A guided tour of the plugins and how to install them: [binexus.net/power-bi-agentic-dev](https://binexus.net/power-bi-agentic-dev/).

---

### What is agentic development?

- *Agentic development* is when you use AI agents to help build, manage, and optimize artifacts and software — semantic models, reports, and everything around them (workspaces, deployment pipelines, and processes).
- A *marketplace* hosts *plugins* you can install. A plugin is a bundle of resources that help coding agents perform better: skills, subagents, hooks, and MCP servers focused on a topic or task.
- This marketplace is focused on making your agent work well with **Power BI and Fabric** — Power BI skills, Fabric skills, subagents, and hooks for coding agents.

## Installation

Add the marketplace in Claude Code — run this in the terminal:

```bash
claude plugin marketplace add InsightfulAnalytics/PBI_Agentic_Dev
```

This registers the marketplace under the name **`power-bi-agentic-dev`** (from the repo's `.claude-plugin/marketplace.json`). Note that the GitHub repo slug (`PBI_Agentic_Dev`) differs from the marketplace name (`power-bi-agentic-dev`) — the slug is used only in the `marketplace add` command above; the install commands below reference the marketplace name.

### Claude Code

After adding the marketplace, install plugins interactively via `/plugin` → **Marketplaces** → select `power-bi-agentic-dev` → install the plugins you want. You can also enable auto-update per marketplace there.

Or install from the command line:

```bash
claude plugin install semantic-models@power-bi-agentic-dev
claude plugin install reports@power-bi-agentic-dev
claude plugin install pbip@power-bi-agentic-dev
claude plugin install custom-visuals@power-bi-agentic-dev
claude plugin install tabular-editor@power-bi-agentic-dev
claude plugin install pbi-desktop@power-bi-agentic-dev
claude plugin install fabric-cli@power-bi-agentic-dev
claude plugin install fabric-admin@power-bi-agentic-dev
claude plugin install paginated-reports@power-bi-agentic-dev
claude plugin install etl@power-bi-agentic-dev
claude plugin install fabric-data-app@power-bi-agentic-dev
claude plugin install fabric-apps@power-bi-agentic-dev
claude plugin install dashboards@power-bi-agentic-dev
```

Verify what's installed with `claude plugin list`, and inspect a plugin's contents and token cost with `claude plugin details <plugin>`.

**Updates.** Every release is listed in [CHANGELOG.md](CHANGELOG.md) and published as a GitHub Release, so to hear about new ones, choose **Watch → Custom → Releases** on this repository. To update, run `claude plugin marketplace update power-bi-agentic-dev`, then `claude plugin update <plugin>@power-bi-agentic-dev` for each plugin you use, or turn on auto-update for the marketplace in `/plugin`.

### Copilot CLI

The standalone [Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli) supports plugin installation from GitHub repos. Copilot CLI reads the same `.claude-plugin/marketplace.json` manifest this repo uses, so the marketplace and child-plugin layout works without modification.

<details>
<summary><strong>Windows long paths</strong></summary>

TMDL files can produce repository-relative paths over 260 characters. Windows' legacy MAX_PATH blocks `git clone` from writing them unless long path support is enabled at both the OS and git level. Without this, `copilot plugin install` aborts with `Filename too long`.

See [`useful-stuff/agent-scripts/enable-windows-longpaths.ps1`](useful-stuff/agent-scripts/enable-windows-longpaths.ps1) for an example script you can run from an elevated PowerShell session to enable long paths (a reboot is recommended after the registry change). This is a Windows OS limitation, documented at [Maximum Path Length Limitation](https://learn.microsoft.com/en-us/windows/win32/fileio/maximum-file-path-limitation).

Also set the git-level flag:

```powershell
git config --system core.longpaths true
```

</details>

<details>
<summary><strong>Additional installation instructions (Copilot CLI)</strong></summary>

This repository is an [Anthropic-format plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces) (a set of plugins), not a single distributable plugin, so the root `.claude-plugin/` contains only `marketplace.json`. Two documented install paths work:

**1. Register the marketplace once, then install named child plugins:**

```bash
copilot plugin marketplace add InsightfulAnalytics/PBI_Agentic_Dev
copilot plugin install tabular-editor@power-bi-agentic-dev
```

**2. Or install a single plugin directly from its subdirectory, no marketplace registration needed:**

```bash
copilot plugin install InsightfulAnalytics/PBI_Agentic_Dev:plugins/pbip
```

Both forms are documented in the [Copilot CLI plugin reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference) and the [plugins how-to](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/plugins-finding-installing). Inside an interactive Copilot session, `/plugin install PLUGIN-NAME@power-bi-agentic-dev` is the equivalent of (1). The bare `copilot plugin install InsightfulAnalytics/PBI_Agentic_Dev` (no qualifier) will not install anything useful, because the root is a marketplace catalog, not a plugin.

</details>

<details>
<summary><strong>Verify installation in Copilot CLI</strong></summary>

Inside Copilot CLI:

```
/env                    # Loaded instructions, MCP servers, skills, agents, plugins, LSPs, extensions
/plugin list            # Installed plugins
/skills list            # Available skills
/skills info pbip       # Details for a specific skill
/agent                  # Browse installed agents
```

</details>

<details>
<summary><strong>Compatibility notes</strong></summary>

- **Skills** load identically; Copilot CLI reads `skills/<name>/SKILL.md`.
- **Agents** use the `*.agent.md` extension required by Copilot CLI's documented convention. Claude Code matches any `*.md` file in `agents/`, so the dual extension works in both tools.
- **MCP servers** load from `.mcp.json` (plugin root) or `.github/mcp.json`. Two plugins ship MCP declarations: `fabric-cli` (`microsoft-learn`, HTTP) and `custom-visuals` (`pbiviz`, stdio via `npx`).
- **Hooks** ship twice. Claude Code reads `hooks/hooks.json` (with per-hook `if` path filters). Copilot CLI reads `.github/plugin/plugin.json`, which points it at `hooks/copilot-hooks.json`: the same scripts, wired with explicit `bash` and `powershell` commands so a Windows host without Git Bash on `PATH` gets a clean no-op instead of a failed launch. Copilot has no `if` filter and denies a tool call on any non-zero PreToolUse exit, so every script also re-applies its own path and command filters and exits 0 on anything unrelated. Requires Copilot CLI **>= 1.0.26** (2026-04-14) for `CLAUDE_PLUGIN_ROOT` ([changelog](https://github.com/github/copilot-cli/blob/main/changelog.md)); older builds skip the hooks rather than fail. Native Windows bash users may also hit a separate path-format bug tracked upstream at [claude-code#11984](https://github.com/anthropics/claude-code/issues/11984).
- **Scope** is always user-wide in Copilot CLI: plugins install to `~/.copilot/installed-plugins/` and their hooks run in every session on the machine. There is no per-project install, so the "prefer project scope" advice below applies to Claude Code only; in Copilot, install a plugin only while you need it.

</details>

<details>
<summary><strong>Uninstalling in Copilot CLI on Windows</strong></summary>

`/plugin rm` or `copilot plugin uninstall` can fail with `Access is denied. (os error 5)`. This is an open Copilot CLI bug, not a plugin problem: the installer swaps the plugin folder by renaming it, and Windows refuses the rename while another process holds a handle on it. VS Code's Copilot extension keeps directory watchers on every installed plugin's `hooks/`, `agents/` and `skills/` folders, and a second Copilot CLI session does the same. Tracked at [github/copilot-cli#4095](https://github.com/github/copilot-cli/issues/4095) and [#4151](https://github.com/github/copilot-cli/issues/4151).

1. Close every VS Code window and every other Copilot CLI session, then retry the uninstall.
2. If it still fails, delete the plugin by hand: remove its folder under `%USERPROFILE%\.copilot\installed-plugins\` (or `%COPILOT_HOME%\installed-plugins\`) and restart Copilot CLI.
3. To stop the hooks without uninstalling, delete the plugin's `hooks` folder from that same location.

</details>

### GitHub Codespaces and other Linux hosts

Most of what these skills know is about TMDL, the PBIR JSON schemas, and the Fabric and Power BI
REST APIs, none of which care about the operating system. A Codespace on this repository picks the
skills up with no setup: [`.devcontainer/devcontainer.json`](.devcontainer/devcontainer.json)
installs Claude Code and runs the bootstrap.

For a Codespace on a **Power BI project** repository, which is the usual case, copy the
`devcontainer.json` block from [`.devcontainer/README.md`](.devcontainer/README.md). To set an
existing Linux or macOS machine up by hand:

```bash
git clone --depth 1 https://github.com/InsightfulAnalytics/PBI_Agentic_Dev.git ~/.pbi-agentic-dev
bash ~/.pbi-agentic-dev/scripts/bootstrap-agent-env.sh
```

The bootstrap registers the marketplace, installs the toolchain that exists on the platform, and
prints a capability report naming what does **not**, so an agent learns the limits before its first
turn rather than by failing:

| | Linux | Windows with Desktop |
|---|---|---|
| `fab`, `te`, `az`, the REST APIs | yes | yes |
| TMDL validation (bundled `tmdl-validate` binary) | yes | yes |
| Server-side report render (`ExportTo` to PDF, then pymupdf to PNG) | yes | yes |
| ADOMD or TOM over XMLA against a **published** model | yes | yes |
| `pbir` CLI | **no**, and there is no wheel or sdist to install | yes |
| Power BI Desktop, local `msmdsrv`, DAX Studio, Tabular Editor 2 and 3 | **no** | yes |

On Linux, author PBIR by hand from the `pbip:pbir-format` examples, publish with `fab import`, and
verify by rendering server-side. [`.devcontainer/README.md`](.devcontainer/README.md) has the detail.

### OpenAI Codex

Codex supports the same open [Agent Skills standard](https://learn.chatgpt.com/docs/build-skills) these plugins use, so the skills work there too — installed with a small script instead of a plugin marketplace:

```bash
git clone https://github.com/InsightfulAnalytics/PBI_Agentic_Dev.git
cd PBI_Agentic_Dev
python codex/install.py --check    # dry run: preview what will be installed
python codex/install.py            # skills -> ~/.agents/skills, adapter -> ~/.codex/AGENTS.md
python codex/install.py --mcp      # optional: also add the MCP servers to ~/.codex/config.toml
```

Keep the clone — it's the runtime store for bundled scripts and validators that the copies in `~/.agents/skills` reference. After a `git pull`, re-run the installer (idempotent) to refresh. The full guide — project-scoped installs, junction mode, uninstall, and troubleshooting — is in [`codex/README.md`](codex/README.md).

<details>
<summary><strong>Verify installation in Codex</strong></summary>

Inside a Codex session:

```
/skills                 # list available skills (the Power BI skills should appear)
$tmdl                   # invoke a skill explicitly by name
/mcp                    # MCP servers (if installed with --mcp)
/status                 # loaded AGENTS.md, model, config
```

</details>

<details>
<summary><strong>Compatibility notes (Codex)</strong></summary>

- **Skills** load identically — Codex reads `~/.agents/skills/<name>/SKILL.md` and auto-activates from the description, or on `$name`.
- **Hooks** don't fire on file edits in Codex, so the installer converts the TMDL/PBIR/RDL validation hooks into rules in `~/.codex/AGENTS.md` for the agent to run after edits.
- **Subagents** aren't spawned; the eight reviewer/validator agents become inline checklists the agent reads from `plugins/*/agents/*.agent.md`.
- **Slash commands** are ported as skills (`$audit-context`, `$suggest-rule`, `$migrating-fabric-trial-capacities`) since Codex deprecated custom prompts.
- **MCP servers** are added to `~/.codex/config.toml` with `--mcp` (`microsoft-learn` over HTTP, `pbiviz` over stdio).
- **Skills kept outside this repo** (e.g. personal skills Claude loads from `~/.claude/skills`) are not touched by the installer — copy any you want Codex to have into `~/.agents/skills` yourself.
- The `codex/` layer only reads from `plugins/`; **Claude Code behavior is unchanged.**

</details>

## Overview

The repo contains **skills**, **agents**, and **hooks**.

- **Skills** teach agents domain knowledge and workflows. They activate automatically based on task context, or can be invoked manually with `/skill-name`. In Claude Code, skills and commands have coalesced; commands are simply more prescriptive skill workflows.
- **Agents** are autonomous subprocesses that handle complex, multi-step tasks independently; typically used for review and validation.
- **Hooks** run automatically after tool use to validate files and catch errors early. They are deterministic — they fire when a specific pattern is matched, not by LLM judgment.

Hook checks can be individually toggled via config files. Set any check to `false` to disable it:
- `plugins/pbip/hooks/config.yaml` — PBIR, TMDL, and report-binding validation
- `plugins/pbi-desktop/hooks/config.yaml` — DAX references, measure metadata, referential integrity, metadata cache
- `plugins/paginated-reports/hooks/config.yaml` — RDL validation

### Available plugins

> [!WARNING]
> Don't install every plugin. Each skill competes for the agent's attention and context window, so install a plugin only when you need it and remove it when you don't. Prefer installing plugins scoped to a project rather than to your user, so each project carries only the skills it actually uses.

<details>
<summary>📊 <strong>semantic-models</strong> &ensp; DAX, Power Query, naming, lineage, refresh, and model auditing</summary>

| Type | Name | Description |
|------|------|-------------|
| Skill | [`semantic-model`](plugins/semantic-models/skills/semantic-model/) | Design, build, refresh, and review semantic models through a `te`-first tool cascade |
| Skill | [`date-table`](plugins/semantic-models/skills/date-table/) | Drop a ready-made 58-column DimDate (calendar, ISO week, fiscal, to-date flags) plus the `Dates Selected` title measure into any PBIP model |
| Skill | [`dax-standard`](plugins/semantic-models/skills/dax-standard/) | The house style for authoring measures: table-first DAX, formatting via dynamic format strings, worked recipes |
| Skill | [`dax-optimisation`](plugins/semantic-models/skills/dax-optimisation/) | Debug and optimize DAX performance (server timings, anti-patterns, tuning) |
| Skill | [`power-query`](plugins/semantic-models/skills/power-query/) | Write M expressions, debug query folding, execute M locally or via Fabric API |
| Skill | [`organize-semantic-model`](plugins/semantic-models/skills/organize-semantic-model/) | Organize a model end to end: names, folders, hierarchies, descriptions, formats, UDFs, perspectives, translations, roles |
| Skill | [`refresh-semantic-model`](plugins/semantic-models/skills/refresh-semantic-model/) | Trigger or troubleshoot refreshes |
| Skill | [`lineage-analysis`](plugins/semantic-models/skills/lineage-analysis/) | Trace downstream reports from a semantic model across workspaces |
| Agent | [`semantic-model-auditor`](plugins/semantic-models/agents/semantic-model-auditor.agent.md) | Audit semantic models for quality, memory, DAX, and design issues |

</details>

<details>
<summary>📈 <strong>reports</strong> &ensp; Report authoring, themes, visual verification, design, and review</summary>

| Type | Name | Description |
|------|------|-------------|
| Skill | [`pbir-cli`](plugins/reports/skills/pbir-cli/) | Programmatic report manipulation via the [`pbir` CLI](https://github.com/maxanatsko/pbir.tools), including live Power BI Desktop refresh and page screenshots |
| Skill | [`create-pbi-report`](plugins/reports/skills/create-pbi-report/) | End-to-end workflow for building a report from scratch with the pbir CLI |
| Skill | [`pbi-verify-loop`](plugins/reports/skills/pbi-verify-loop/) | Refresh → settle → screenshot loop to visually verify report edits (optional mockup diff) |
| Skill | [`power-bi-theme`](plugins/reports/skills/power-bi-theme/) | Browse a preset-theme gallery and apply a chosen theme to a report |
| Skill | [`modifying-theme-json`](plugins/reports/skills/modifying-theme-json/) | Edit, enforce, audit, and re-theme report theme JSON |
| Skill | [`workout-wednesday`](plugins/reports/skills/workout-wednesday/) | Turn a [Workout Wednesday](https://www.workout-wednesday.com/) challenge link into a built, verified, published report — see [Try it end-to-end](#try-it-end-to-end) |
| Skill | [`pbi-report-design`](plugins/reports/skills/pbi-report-design/) *(WIP)* | Power BI report best practices, design, and style |
| Skill | [`review-report`](plugins/reports/skills/review-report/) *(WIP)* | Review Power BI reports for usage metrics and best practices |
| Agent | [`deneb-reviewer`](plugins/reports/agents/deneb-reviewer.agent.md) | Review Deneb specs for Vega/Vega-Lite syntax and conventions |
| Agent | [`svg-reviewer`](plugins/reports/agents/svg-reviewer.agent.md) | Review SVG DAX measures for syntax and design quality |
| Agent | [`r-reviewer`](plugins/reports/agents/r-reviewer.agent.md) | Review R visual scripts (ggplot2) for Power BI conventions |
| Agent | [`python-reviewer`](plugins/reports/agents/python-reviewer.agent.md) | Review Python visual scripts (matplotlib/seaborn) for Power BI conventions |

</details>

<details>
<summary>🎨 <strong>custom-visuals</strong> &ensp; Deneb, Python, R, SVG, and pbiviz custom visuals</summary>

| Type | Name | Description |
|------|------|-------------|
| Skill | [`deneb-visuals`](plugins/custom-visuals/skills/deneb-visuals/) | Author Deneb visuals with Vega and Vega-Lite specs |
| Skill | [`deneb-pbir`](plugins/custom-visuals/skills/deneb-pbir/) | Round-trip tooling: extract/embed a Deneb spec in visual.json and offline-render it |
| Skill | [`performant-matrix`](plugins/custom-visuals/skills/performant-matrix/) | Diagnose a slow financial matrix, then choose between a bridge model fix, a native restructure, or a Deneb grid |
| Skill | [`python-visuals`](plugins/custom-visuals/skills/python-visuals/) | Custom Python visuals (matplotlib/seaborn) in Power BI reports |
| Skill | [`r-visuals`](plugins/custom-visuals/skills/r-visuals/) | Custom R visuals (ggplot2) in Power BI reports |
| Skill | [`svg-visuals`](plugins/custom-visuals/skills/svg-visuals/) | SVG visuals via DAX measures in Power BI reports |
| Skill | [`powerbi-custom-visuals`](plugins/custom-visuals/skills/powerbi-custom-visuals/) | Develop, build, and package `.pbiviz` custom visuals with the pbiviz toolchain |

</details>

<details>
<summary>📁 <strong>pbip</strong> &ensp; Author and validate TMDL, PBIR, and PBIP project files</summary>

| Type | Name | Description |
|------|------|-------------|
| Skill | [`pbip`](plugins/pbip/skills/pbip/) | Power BI Project (PBIP) format, structure, and file types |
| Skill | [`tmdl`](plugins/pbip/skills/tmdl/) | Author and edit TMDL files directly |
| Skill | [`pbir-format`](plugins/pbip/skills/pbir-format/) | Author and edit PBIR metadata files directly (visual.json, report.json, themes, filters, report extensions, visual calculations) |
| Agent | [`pbip-validator`](plugins/pbip/agents/pbip-validator.agent.md) | Validate PBIP project structure, TMDL syntax, and PBIR schemas |
| Hook | PBIR validation | Validates PBIR structure, required fields, naming conventions, and schema URLs |
| Hook | Report binding validation | Validates semantic model binding (byPath directory exists; byConnection model exists via `fab exists`) |
| Hook | TMDL validation | Validates TMDL structural syntax |

</details>

<details>
<summary>🧮 <strong>tabular-editor</strong> &ensp; BPA rules, C# scripting, and CLI automation for Tabular Editor</summary>

| Type | Name | Description |
|------|------|-------------|
| Skill | [`bpa-rules`](plugins/tabular-editor/skills/bpa-rules/) | Create and improve Best Practice Analyzer rules for models |
| Skill | [`c-sharp-scripting`](plugins/tabular-editor/skills/c-sharp-scripting/) | C# scripting and macros for TE |
| Skill | [`te-cli`](plugins/tabular-editor/skills/te-cli/) | Cross-platform Tabular Editor CLI (`te`, preview) for semantic models from the terminal |
| Skill | [`te2-cli`](plugins/tabular-editor/skills/te2-cli/) | Tabular Editor 2 CLI usage and automation (not TE3) |
| Skill | [`te-docs`](plugins/tabular-editor/skills/te-docs/) | Tabular Editor documentation search, TE3 config files. Uses [`pbi-search`](https://github.com/data-goblin/pbi-search) CLI |
| Command | [`/suggest-rule`](plugins/tabular-editor/commands/suggest-rule.md) | Generate BPA rules from descriptions |
| Agent | [`bpa-expression-helper`](plugins/tabular-editor/agents/bpa-expression-helper.agent.md) | Debug and improve BPA rule expressions |

</details>

<details>
<summary>🖥️ <strong>pbi-desktop</strong> &ensp; Connect to, query, and modify models in Power BI Desktop</summary>

| Type | Name | Description |
|------|------|-------------|
| Skill | [`connect-pbid`](plugins/pbi-desktop/skills/connect-pbid/) | Explore, query, and modify a model in Power BI Desktop, and reload/screenshot the report canvas via the Desktop Bridge |
| Agent | [`query-listener`](plugins/pbi-desktop/agents/query-listener.agent.md) | Capture DAX queries from Power BI Desktop visuals in real time |
| Hook | DAX reference validation | Validates table, column, and measure references against the connected model; suggests corrections |
| Hook | Measure metadata enforcement | Blocks adding measures without DisplayFolder, Description, and FormatString |
| Hook | Referential integrity check | Reports unmatched many-side keys after relationship or column changes |
| Hook | Metadata cache refresh | Auto-snapshots model metadata on TOM connect or model modification |
| Hook | Compatibility level check | Reports features available by upgrading; optional auto-upgrade |

</details>

<details>
<summary>⚡ <strong>fabric-cli</strong> &ensp; Remote operations via Fabric CLI; works on Pro, PPU, or Fabric</summary>

| Type | Name | Description |
|------|------|-------------|
| Skill | [`fabric-cli`](plugins/fabric-cli/skills/fabric-cli/) | Fabric CLI (`fab`) for any remote operation in Power BI or Fabric (works fully on Pro/PPU; Fabric not required) |
| Command | [`/audit-context`](plugins/fabric-cli/commands/audit-context.md) | Review project context files (CLAUDE.md, agents.md, memory files) |
| Command | [`/migrating-fabric-trial-capacities`](plugins/fabric-cli/commands/migrating-fabric-trial-capacities.md) | Migrate workspaces from trial to production capacity |

</details>

<details>
<summary>🛡️ <strong>fabric-admin</strong> &ensp; Tenant settings audits and governance; requires fabric-cli</summary>

| Type | Name | Description |
|------|------|-------------|
| Skill | [`audit-tenant-settings`](plugins/fabric-admin/skills/audit-tenant-settings/) | Audit Fabric and Power BI tenant settings, delegated overrides, and Entra security group membership |

</details>

<details>
<summary>🧾 <strong>paginated-reports</strong> &ensp; Author, validate, publish, and test paginated (RDL) reports</summary>

| Type | Name | Description |
|------|------|-------------|
| Skill | [`paginated-report`](plugins/paginated-reports/skills/paginated-report/) | Author, validate, publish, and render Power BI paginated reports (RDL) |
| Hook | RDL validation | Validates RDL structure on edit |

</details>

<details>
<summary>🔀 <strong>etl</strong> &ensp; Execute code and queries on Fabric compute: Spark via Livy and DuckDB</summary>

| Type | Name | Description |
|------|------|-------------|
| Skill | [`executing-spark`](plugins/etl/skills/executing-spark/) | Run Python/PySpark on Fabric Spark compute via ephemeral Livy sessions (no notebook artifact) |
| Skill | [`using-duckdb`](plugins/etl/skills/using-duckdb/) | Query Fabric lakehouse/warehouse Delta data with DuckDB, locally or in a Fabric notebook |

</details>

<details>
<summary>📱 <strong>fabric-apps</strong> &ensp; Build Fabric Apps (Rayfin) over a published semantic model</summary>

| Type | Name | Description |
|------|------|-------------|
| Skill | [`fabric-app-workflow`](plugins/fabric-apps/skills/fabric-app-workflow/) | Where an app's DAX queries, Vega-Lite specs and factories live, and the mockup to production pipeline |
| Skill | [`rayfin-fabric-cli`](plugins/fabric-apps/skills/rayfin-fabric-cli/) | `rayfin` and `fabric-app-data` CLI traps: safe scaffolding, TLS errors, query syntax, turning on writeback |
| Skill | [`vega-lite-app-gotchas`](plugins/fabric-apps/skills/vega-lite-app-gotchas/) | Fixes for Vega-Lite charts in a React app: month sorting, multi-series tooltips, theming, clipped axes |

Pairs with `fabric-data-app`, whose `/fabric-app-pane` shows every app under your working directory in a sidebar.

</details>

<details>
<summary>📊 <strong>dashboards</strong> &ensp; Query Fabric and Power BI semantic models for Claude Dashboards</summary>

| Type | Name | Description |
|------|------|-------------|
| Skill | [`querying-fabric`](plugins/dashboards/skills/querying-fabric/) | DAX (and T-SQL) queries through a Fabric connector or MCP server for Claude Dashboards: reuse the model's measures, give every KPI a target and a trend, crossfilter every visual through query parameters, with a DAX lint script and a test loop |
| Skill | [`creating-good-dashboards`](plugins/dashboards/skills/creating-good-dashboards/) | Dashboard comment etiquette and an overview-first visual style: one screen, KPIs with target and trend, one accent colour, direct labels, crossfiltering |

</details>

## Try it end-to-end

If you want to *feel* what agentic Power BI development is actually like, the best starting point is the [`workout-wednesday`](plugins/reports/skills/workout-wednesday/) skill in the `reports` plugin.

[Workout Wednesday](https://www.workout-wednesday.com/) publishes a weekly Power BI challenge: a requirements list, a source dataset, and a screenshot of the target visual. Paste the challenge link and the skill drives the whole pipeline in one go — parse the requirements, download the data, scaffold the PBIP project, author the TMDL model, build the visuals (usually Deneb/Vega), validate, screenshot the live canvas and diff it against the original, then publish to your Fabric workspace.

```
example promopt:
Build this week's Workout Wednesday: https://www.workout-wednesday.com/pbi-<challenge-link>/
Use this directory for the power bi project files (c:\-<filesdirectory>)
```

It's a genuinely good way to experience Claude building a whole report end-to-end in a single pass, and it exercises most of this marketplace at once — `pbip`, `reports`, `custom-visuals`, and `fabric-cli` all get pulled in along the way. The challenges are small enough to finish in one session and specific enough that you can tell immediately whether the result is right.

## Useful stuff

General-purpose agent resources that don't fit into a plugin: defensive hooks, patterns, and tools. See [`useful-stuff/`](useful-stuff/).

## Use or re-use of these skills

These plugins are licensed **GPL-3.0** and intended for free community use.

The one exception is [`examples/pl-switch-lab/`](examples/pl-switch-lab/), a sample Power BI
project that is original work and is licensed **MIT** so you can lift its patterns into your own
reports without copyleft. Its own [LICENSE](examples/pl-switch-lab/LICENSE) governs that
directory; everything else here is GPL-3.0.

This is a fork; the original work is Kurt Buhler's. If you copy these skills — manually or by using an agent to rewrite them — you must retain attribution and a link to the [original project](https://github.com/data-goblin/power-bi-agentic-development), per the license. Modifications relative to upstream are listed in [FORK-CHANGES.md](FORK-CHANGES.md).

<br>

---

<p align="center">
  <em>Built with assistance from <a href="https://claude.ai/claude-code">Claude Code</a>. AI-generated code has been reviewed but may contain errors. Use at your own risk.</em>
</p>

## Attribution

<p align="center">
  A personalized fork maintained by <strong>Tim · InsightfulAnalytics</strong>.<br>
  Original work by <a href="https://github.com/data-goblin">Kurt Buhler</a> · <a href="https://data-goblins.com">Data Goblins</a> · part of <a href="https://tabulareditor.com">Tabular Editor</a>.
</p>
