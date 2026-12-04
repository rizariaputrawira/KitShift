# KitShift

**Design together. Review independently.**

**My personal coding-agent kit**: skills, working preferences, harness settings, and MCP connections in one repository. Clone it on another machine, review the configuration, and explicitly install the setup you want to use.

[Oh My Pi (omp)](https://github.com/can1357/oh-my-pi) and [Antigravity CLI (agy)](https://github.com/google-deepmind/antigravity) are the supported harnesses. They supply the coding-agent runtimes; KitShift supplies the configuration, reusable guidance, subagents, and skills. Pi and Claude Code are prospective targets.

Use this kit to keep a consistent setup across projects without copying credentials or tying your live configuration to a checkout. It is not a harness binary, an application template, or an installer for external services.

Start with [design and review](AGENT-WORKFLOW.md#design-and-review) for consequential choices; clear, small changes can take the direct path.

> [!WARNING]
> The omp configuration deliberately uses `tools.approvalMode: yolo`. Selected destructive-Git command patterns still prompt, but they are not a sandbox or complete command coverage. Review [safety and privacy](#safety-and-privacy) before installing.

## In this guide

- [Quick start](#quick-start)
- [Capabilities](#capabilities)
- [How it works](#how-it-works)
- [Agent collaboration](#agent-collaboration)
- [Skills and workflows](#skills-and-workflows)
- [MCP integrations](#mcp-integrations)
- [Safety and privacy](#safety-and-privacy)
- [Updates and troubleshooting](#updates-and-troubleshooting)
- [Verification and known limits](#verification-and-known-limits)
- [Help and maintenance](#help-and-maintenance)
- [Documentation, sources, and licenses](#documentation-sources-and-licenses)

## Quick start

These shell examples target Linux/WSL2. Choose [Oh My Pi (`omp`)](https://github.com/can1357/oh-my-pi#install) or [Antigravity CLI (`agy`)](https://antigravity.google/docs/getting-started?tab=cli#download-and-install), and install that runtime, Node.js 20 or newer, and Git.

Review your effective harness approvals before installing. omp ships with `tools.approvalMode: yolo`; selected destructive Git prompts are not isolation. agy's reference settings are not applied by the installer. See [safety and privacy](#safety-and-privacy).

Clone the kit, select your harness, preview, and install:

```sh
git clone https://github.com/rizariaputrawira/kitshift.git
cd kitshift
harness=omp  # Use harness=agy for Antigravity CLI.
node scripts/install.mjs "$harness" --dry-run
node scripts/install.mjs "$harness"
```

The default destination is `~/.omp/agent` for omp or `~/.gemini/config/plugins/kitshift` for agy. For agy, review [Filesystem root selection](#mcp-integrations) at installation: the initial default is the current directory, which here is the kit checkout.

In your project directory, launch the native harness directly and ask for your task in plain language:

```sh
cd /path/to/your/project
command "$harness"
```

## Capabilities

- **Reusable procedures:** 54 skills covering engineering, data preparation and matching, UI, security, Git, documentation, writing, software licensing and compliance review, task tracking, notebook editing, and handoffs, with their supporting files and attribution.
- **Personal working preferences:** append-only guidance for evidence, scope, verification, communication, and credential privacy, universally applied across harnesses (`APPEND_SYSTEM.md` for omp, `rules/AGENTS.md` for agy).
- **Native harness configurations:** omp cycling model-role selections (`config.yml`), and Antigravity reference host settings (`harnesses/agy/settings.json`).
- **Dedicated subagents:** eight omp and nine agy definitions, including a local data analyst and distinct research, planning, QA and acceptance responsibilities. See the [identity and authority map](AGENT-WORKFLOW.md#responsibility-to-native-identity). Packaged definitions do not prove runtime dispatch, effective tools, model selection or behavior.
- **Portable MCP definitions:** GitHub for omp and LSP, Codegraph, and Filesystem for agy by default, with optional Playwright and local design tooling for both. See [MCP integrations](#mcp-integrations).
- **Explicit installation:** unified `scripts/install.mjs` (or direct `install-omp.mjs` / `install-agy.mjs`) to preview changes, copy files, and apply managed updates. Conflicting files and local edits are rejected rather than silently overwritten.

Skills and guidance are instructions for the agent, not guarantees of compliance, isolation, service availability, or lower cost.

For a custom destination, pass `--target` to the installer; for example, agy supports a workspace plugin at `<workspace>/.agents/plugins/kitshift`. Verify an agy plugin with `agy plugin list` or `agy plugin validate ~/.gemini/config/plugins/kitshift --json`, and toggle it with `agy plugin enable kitshift` or `agy plugin disable kitshift`. Its rules are active while enabled; packaged agent definitions do not prove dispatch. The agy reference settings are available for optional manual adoption and do not modify host application settings.

## How it works

The repository is the source of truth. The installers copy content into the target harness directory or plugin bundle, substitute local paths, and record managed file hashes in a private `.kitshift-manifest.json`. There are no installed symlinks and no automatic two-way synchronization.

| Component | Repository source | omp installed role | agy installed role |
|---|---|---|---|
| Harness settings | [harnesses/omp/config.yml](harnesses/omp/config.yml) / [harnesses/agy/settings.json](harnesses/agy/settings.json) | `config.yml` (model selectors, YOLO mode) | Reference template (never overwrites host settings) |
| Personal guidance | [guidance/APPEND_SYSTEM.md](guidance/APPEND_SYSTEM.md) | `APPEND_SYSTEM.md` appended to prompt | `rules/AGENTS.md` always-on plugin rule |
| Original-material license | [LICENSE](LICENSE) and [scope notice](NOTICE) | Managed root `LICENSE` and `NOTICE` (0644); upstream notices retained in skills | Managed root `LICENSE` and `NOTICE` (0644); upstream notices retained in skills |
| Skills | [skills/](skills/) | `skills/` directory | `skills/` directory (54 canonical skills) |
| Subagents | [harnesses/omp/agents/](harnesses/omp/agents/) / [harnesses/agy/agents/](harnesses/agy/agents/) | `agents/` (eight definitions) | `agents/` (nine definitions); [identity and authority map](AGENT-WORKFLOW.md#responsibility-to-native-identity) |
| MCP connections | [mcp/omp.json](mcp/omp.json) / [mcp/agy.json](mcp/agy.json) | `mcp.json` (GitHub; optional Playwright and OpenDesign) | `mcp_config.json` (LSP, Codegraph, Filesystem; optional Playwright and OpenDesign; GitHub at host level) |
| Installer | [scripts/install.mjs](scripts/install.mjs) | Agent directory preflight and atomic write | Plugin preflight and atomic write |
| Shared core | [scripts/install-common.mjs](scripts/install-common.mjs) | Traversal, manifest validation, atomic writing | Traversal, manifest validation, atomic writing |

### Configuration

Review [the omp configuration](harnesses/omp/config.yml) for its model selectors and other native settings; [the agy settings template](harnesses/agy/settings.json) is available for manual adoption. Model selections are personal configuration, not a performance ranking, entitlement check, or fixed agent-identity policy. Native delegation remains available; KitShift does not impose custom worker routing or a second approval system.

Unspecified settings follow the installed harness version's defaults. Upgrading a harness can change those defaults without changing the repository snapshot.

### Agent collaboration

The selected harness supplies execution and native capabilities; assignments define responsibilities, while skills supply reusable procedures. Neither a skill nor a configured model selector is a fixed worker identity. [How agents work in KitShift](AGENT-WORKFLOW.md) explains direct work, optional delegation, handoffs, conditional independent review and evidence acceptance; the [skill catalog](SKILL-USAGE.md) provides example prompts.

Start with the [daily workflow](AGENT-WORKFLOW.md#daily-workflow) for small corrections, substantial features and externally consequential changes.

## Skills and workflows

Ask for the task directly, or name the relevant skill when you want a specific procedure.

The shared skill procedures are harness- and agent-neutral: cross-skill references are relative file links, and instructions use the selected host's available tools, permissions and approval mechanisms. Read linked canonical sources only when enabled and authorized; a link does not bypass deliberate disablement. The [passive skill contract](skills/agent-guidance/references/skill-contract.md) owns packaging, invocation and permission rules. Runtime-specific checks live in the conditional [omp compatibility companion](skills/docs-engineering/references/omp-compatibility.md) and [agy compatibility companion](skills/docs-engineering/references/agy-compatibility.md). Configuration, deployment and recorded runtime evidence remain with the [omp adapter](harnesses/omp/COMPATIBILITY.md) and [agy adapter](harnesses/agy/COMPATIBILITY.md). Source packaging and native validation do not prove consuming-agent behavior or MCP connectivity.

For example: “Use code-debugging to investigate this failure and verify the fix.”

The [complete skill catalogue](SKILL-USAGE.md) lists the skills, invocation guidance, examples and expected results. [Agent workflows](AGENT-WORKFLOW.md) explains roles and ordinary versus documentation-first work.

For optional omp prompt controls, read [magic keywords](harnesses/omp/MAGIC-KEYWORDS.md). These are version-specific runtime shortcuts, not requirements or activation words embedded in shared skills.

For explicitly selected autonomous documentation-first delivery, the [shared policy](skills/workflow-docs-first-delivery/references/autonomous-delivery.md) carries applicable document generation through authorized implementation, proof and reconciliation without routine stage-advance prompts. On omp, use the [native orchestration shortcut](harnesses/omp/MAGIC-KEYWORDS.md#documentation-first-delivery-with-native-orchestration); KitShift supplies passive readiness/acceptance guidance, not another runtime. A native keyword or coordination alone does not opt into the documentation baseline.

For agy helper commands and limits, read the [task](skills/workflow-task-tracking/references/agy-usage.md), [search](skills/code-search/references/agy-usage.md), or [notebook](skills/code-python-and-notebooks/references/agy-usage.md) companion. On omp, use the native tools through their current schemas. The helpers provide selected capabilities, not complete behavioral parity with omp.


For local-file exploration and question-to-report work, `kitshift-data-analyst` combines an enabled external `data-analysis` owner with [code-python-and-notebooks's execution/artifact handoff](skills/code-python-and-notebooks/references/local-analysis.md). KitShift supplies the local execution contract, not a duplicate methods skill or an analysis application. Jupyter is optional: authorized plain-Python scripts can produce tables and offline reports when it is inaccessible; an explicitly required executed notebook remains a separately reported gap. Missing analysis guidance holds that branch while preparation and matching remain usable.

Original synthetic inputs and the bounded [local-analysis assessment recipe](tests/fixtures/local-analysis/README.md) cover offline reports, notebook freshness/failure and a disabled analysis owner. Generated reports/scripts remain disposable; the fixtures are not an analysis runtime or native-dispatch proof.

For license selection, creating license files, contributor rights and license changes, use `content-software-licensing`; it gives advice or performs explicitly authorized local changes. For dependency/source obligations, release compliance or suspected violations, use `content-license-review`, which stays read-only. Both use primary evidence and report unresolved permissions; neither provides legal clearance.

### Skill naming

Canonical skill directory names match the frontmatter `name` in their `SKILL.md` and use the domain plus what the skill does or produces. They normally start with a functional domain: `agent-`, `code-`, `content-`, `data-`, `docs-`, `git-`, `security-`, `ui-`, `workflow-`, or `writing-`. The KitShift data skills use the `kitshift-data-` prefix.

Harness-specific companions use `references/<harness>-<topic>.md`, with lowercase harness IDs `omp` and `agy` and kebab-case topics: `omp-compatibility.md`, `agy-compatibility.md`, and `agy-usage.md`. Use **Oh My Pi (`omp`)** and **Antigravity CLI (`agy`)** consistently in host-selection labels. Shared procedures stay in the entrypoint or shared reference; load a companion only for its named host and operation. Do not create empty counterpart files merely for symmetry or rename retained upstream source paths.

Request a skill by its canonical name in ordinary language. Use `skill://<name>` or `/skill:<name>` only where the selected host supports that interface; these are not portable requirements. See [SKILL-USAGE.md](SKILL-USAGE.md#how-to-use-this-guide) for invocation guidance and [migrating older skill names](#migrating-older-skill-names) only if your installation still has retired names.

## MCP integrations

These are connection definitions, not bundled servers or proof of a working connection. Fresh installs include GitHub for omp, and LSP, Codegraph and Filesystem for agy. Playwright and local design are independently optional.

From the checkout, add either integration (or combine both sets of flags) to a new install:

```sh
node scripts/install.mjs "$harness" --playwright-cli /absolute/path/to/playwright-mcp/cli.js --browser /absolute/path/to/chromium/chrome
node scripts/install.mjs "$harness" --open-design-cli /absolute/path/to/design-daemon/bin/od.mjs
```

Both Playwright flags must be supplied together. To add or refresh integrations on an installed target, use the chosen flags with `--update --dry-run` first, then repeat with `--update` instead of `--update --dry-run`. Include any custom `--target`. Moving Node or a selected CLI or browser can require re-rendering that integration.

For agy, pass `--workspace-dir /absolute/path/to/project` to choose the Filesystem scope, or a quoted comma-separated list such as `--workspace-dir "/absolute/project-one,/absolute/project-two"`. Roots must be existing absolute readable directories. A fresh install without this flag uses the installer's current directory, not the future agy session's directory. This scope is not a sandbox for other host tools.

Omitted optional definitions and agy Filesystem roots are retained only from an installed configuration whose bytes match its manifest hash. Omission does not remove an existing integration. If installed Filesystem roots cannot be safely preserved, supply `--workspace-dir` explicitly. Local edits and differing unmanaged configurations remain conflicts.

| Integration | Harness | Local requirements and behavior |
|---|---|---|
| Playwright | omp; agy | Readable Playwright MCP JavaScript entry point and executable Chromium. Preserves headless, isolated, and sandbox flags; output goes under the destination's `cache/playwright-mcp`. |
| GitHub | omp template; agy host-managed | omp connects to `https://api.githubcopilot.com/mcp/` and resolves authentication through `gh` on `PATH`; no token is committed. The agy plugin does not define GitHub MCP or configure host authentication. |
| OpenDesign Cloud / Local Codex | omp; agy | Readable local design CLI entry point and daemon expected at `http://127.0.0.1:7456`. Preserves the template's process-scoped privacy environment. |
| LSP | agy | `npx -y @theupsider/lsp-mcp`; package availability, language-server setup and runtime capabilities are not established by installation. |
| Codegraph | agy | `npx -y @colbymchenry/codegraph serve --mcp`; indexing and server connectivity were not exercised by installer validation. |
| Filesystem | agy | `npx -y @modelcontextprotocol/server-filesystem` with the roots rendered from `--workspace-dir`; defaults to the installer's cwd, not the future agy session's cwd. |

Playwright and OpenDesign commands use the Node executable that ran the installer; the three additional agy servers resolve `npx` through runtime `PATH`. Their package versions are unpinned, and `npx -y` may download and execute packages when the host starts the servers. The installer itself does not download or launch them.


## Safety and privacy

- **Review host approval settings before use.** omp ships with `tools.approvalMode: yolo`; its targeted force-push, hard-reset, and Git-clean prompts do not provide OS isolation or cover all tools and shell spellings. The agy reference settings contain `toolPermission: "always-proceed"`; review that setting before manual adoption. The installer does not change agy's host settings.
- **Keep credentials local.** Authentication databases, OAuth tokens, API keys, sessions, caches, backups, and private handoffs are not part of this public kit. Do not add them when updating your setup or reporting an issue.
- **Know which account is used.** The bundled omp GitHub MCP configuration inherits the account available to `gh`; the kit does not reduce that account's permissions. agy's host-managed GitHub connection and authentication are separate and are not configured by this plugin.
- **Keep privacy claims scoped.** The omp configuration disables OTLP telemetry export and AutoQA, denies AutoQA consent, and disables automatic Codex saved-reset redemption. The design MCP has separate process-scoped privacy settings. These are not a guarantee that every external tool sends no telemetry.
- **Preserve local data.** Config, MCP config, and the install manifest use mode `0600`. The installer rejects symlink destinations, does not automatically delete obsolete files, and does not promise transactional rollback after an I/O failure.

## Updates and troubleshooting

### Checkout-backed updates

On Linux/WSL2, Node 20+, Git and util-linux `flock` are required. After installing a harness, register its existing managed target and native executable. Registration and setup do not change the installation or shell startup files. A legacy manifest has an unknown installed revision until a successful managed update.

```sh
node scripts/kitshift.mjs setup
kitshift profile add personal-omp --harness omp --target "$HOME/.omp/agent" \
  --executable /absolute/path/to/omp
kitshift profile list
kitshift status personal-omp
kitshift update personal-omp --check
kitshift update personal-omp
```

For agy, use `--harness agy`, its actual plugin target and native executable, and an explicit `--workspace-dir "/absolute/project-one,/absolute/project-two"`. Save the intended Filesystem roots rather than relying on the updater's working directory. Optionally register the Playwright pair and/or the design CLI using the flags in [MCP integrations](#mcp-integrations); omitted integrations already in hash-matching managed configuration are retained. Use `kitshift profile edit NAME ...`, including `--checks off` or `--checks on`, to change a registration; omitted options remain unchanged. `profile remove NAME` removes only the registration. Set an absolute `KITSHIFT_HOME` or `XDG_STATE_HOME` to isolate state. A moved checkout requires a deliberate private profile-store repair or a new isolated store; the launcher does not relocate it automatically.

State must remain outside the checkout and managed installation targets. An existing state directory must be owned by the current user with mode `0700`; insecure directories are refused rather than automatically changing ownership or arbitrary ancestor permissions. Checks-only profile edits remain available if an unchanged browser or MCP path has moved; applying validates all present saved paths. Changing the effective upstream URL invalidates cached comparisons without storing the URL itself; older caches without an upstream fingerprint refresh from unknown.

`update --check` fetches the configured Git upstream into a private Git ref and caches the result; it does not change checkout files or installed files. Applying may **fast-forward the checkout before preview and confirmation**. It previews all selected targets before applying any; a refusal, cancellation or later I/O failure does not roll back the checkout, and multi-target application is not transactional. Review the configured upstream as executable source: an explicit apply runs installers from the updated checkout. With multiple profiles, an interactive update selects one; use `--all` explicitly for all. Noninteractive application requires `NAME` or `--all` and `--yes`. Restart or reload the harness after installation.

For opt-in launch shortcuts, source the output of `kitshift shell-init --shell bash --omp personal-omp` (or use `--shell zsh`, `--agy NAME`, or both mappings). Zsh is optional: devices without it can use Bash or invoke omp directly; neither installation nor updates require Zsh. Review the output before adding it to a shell startup file. Existing aliases and functions are not overwritten. The shortcut does not select a native profile or plugin target; native discovery, `PI_CODING_AGENT_DIR`, and native profile options still determine what loads. `command omp` and `command agy` bypass the functions.

`kitshift run` gives the native process its own POSIX session while inheriting stdin/stdout/stderr, so the wrapper forwards signals to its original process group exactly once. Inherited terminal input, including raw input, is supported; controlling-terminal `/dev/tty` access and shell job-control semantics are not identical to a direct launch. Use `command omp` if those semantics are required.

An installed, enabled omp extension can check in the main TUI, including direct launches. The agy shortcut checks asynchronously. On a new conversation, the plugin's `SessionStart` hook can send the previous cached result as a user-facing notice, not as model text. A newly fetched result can appear at the next hook invocation, and resumed conversations need not invoke that hook. Direct agy launches remain quiet. These checks download Git objects and update the private ref/cache, never the checkout or installation. `kitshift cache clear` removes cached results, not profiles or manifests.

### Manual updates

Update the checkout, then select the installer for the harness you use:

```sh
git pull --ff-only
node scripts/install.mjs omp --help
node scripts/install.mjs agy --help
```

Select `harness=omp` or `harness=agy` as in [Quick start](#quick-start), then preview with `node scripts/install.mjs "$harness" --update --dry-run` and apply with `node scripts/install.mjs "$harness" --update`. Include any custom `--target`; see [MCP integrations](#mcp-integrations) to change integrations or Filesystem roots.

Keep `.kitshift-manifest.json` in the destination. Updates can replace previously managed files only when they still match the recorded hash. Identical files can be adopted; locally edited files, including MCP configuration, are protected. Host or manual changes in the destination do not flow back into the repository. Files removed from a newer kit are left in place, so an update is not an exact mirror or uninstaller.

To migrate an older agy installation made without MCP, run the update preview and apply commands above. The three default agy definitions are added; optional integrations can be selected as described in [MCP integrations](#mcp-integrations). Choose explicit `--workspace-dir` roots if the installer's current directory is not the intended Filesystem scope. Existing local MCP edits or unmanaged conflicts must be reconciled deliberately; the update does not overwrite them.

### Migrating older skill names

**Only follow this if your installation still contains one of the old names below.** Fresh installations and installations already using canonical names need no skill-name migration. This procedure was originally documented for older omp installations.

<details>
<summary>Expand the historical rename mapping and safe migration steps</summary>

The domain-prefix migration renamed `brand-concepts` to `ui-brand-concepts`, `stitch-design-input` to `ui-stitch-design-input`, `swift-development` to `code-swift-development`, and the `taste-skill` package (previous invocation name `design-taste-frontend`) to `ui-taste-frontend`. That Taste destination was historical and has since been retired in favor of `ui-design` for marketing-site and portfolio work. Use current canonical names through your host's supported invocation interface. Historical verification records and upstream source paths retain their original names.

For an affected installation, do not rename the old directories into the new destinations: the manifest still owns their old paths, so changed files at the new paths are rejected as unmanaged conflicts. Instead:

1. Move each old skill directory to a separate, unused backup location **outside every skill-discovery root**, preserving its contents and local edits. If you already renamed it in place, move that directory to the backup location too. Do not overwrite an existing backup or a separately installed new-name directory.
2. Keep `.kitshift-manifest.json` intact. Preview the normal installer command with `--update --dry-run`, then remove `--dry-run` to apply. With the new destinations absent, the installer creates and manages them; other conflicts still require deliberate reconciliation.
3. Compare the backups with the new packages and reconcile any local edits deliberately. Do not copy an old `SKILL.md` back wholesale, because its old frontmatter name would undo the identity migration. For an older omp installation, restart omp after completing the migration; use the selected host's supported reload procedure otherwise.

The installer does not remove old paths or obsolete manifest entries. Backups left inside a discovery root can expose duplicate skills; keep them outside those roots until you decide they are no longer needed.

</details>

### Retired skill names

Fresh installs omit these names:

- `ui-prototyping` → `ui-design-variants`: explores competing UI designs and, when authorized, builds an isolated picker.
- `workflow-project-setup` → `workflow-project-conventions`: configures tracker, triage, and document-location conventions, not general environment or repository setup.
- `code-python` → `code-python-and-notebooks`: runs authorized Python and inspects or edits Jupyter notebooks.
- `code-tdd` → `code-test-first-development`: implements requested test-first work; TDD and red-green-refactor remain description terms.
- `docs-plan-review` → `docs-design-and-plan-review`: reviews consequential plans and explicitly requested fresh designs; does not implement.
- `git-pr-work` → `git-prepare-pull-request`: prepares bounded implementation and PR material from supplied scope, without implying publication.
- `git-triage` → `git-issue-pr-triage`: triages tracker issues and PRs, not local Git changes.
- `security-intake` → `security-adoption-review`: reviews supplied tooling, bundles, or dependencies for potential adoption or update without approving or running them.
- `security-review` → `security-diff-review`: reviews a supplied diff or bounded base/head change for security risks.
- `ui-browser` → `ui-browser-inspection`: interacts with a real browser to inspect and verify rendered behavior.
- `ui-desktop` → `ui-desktop-verification`: drives and verifies authorized native desktop journeys.
- `ui-mobile-web` → `ui-mobile-web-behavior`: fixes mobile browser/PWA behavior, not general mobile development.
- `ui-sonner` → `ui-sonner-toasts`: sets up, uses, styles, or diagnoses Sonner notifications.
- `workflow-brainstorming` → `workflow-design-discovery`: resolves uncertainty about design or behavior, stress-tests decisions and supports requested design plus fresh review.
- `workflow-delivery` → `workflow-docs-first-delivery`: delivers with an explicitly selected or required documentation baseline, not ordinary implementation.
- `workflow-handoff` → `workflow-handoff-export`: creates a portable snapshot or proposes its contents read-only; `workflow-handoff-read` remains separate.
- `workflow-todo` → `workflow-task-tracking`: tracks lifecycle and evidence through native or packaged tools, not just a to-do list.
- `workflow-wizard` → `workflow-shell-wizard-authoring`: authors reviewed interactive shell wizards for human-only steps; does not run the steps.
- `writing-authenticity` → `writing-review-and-edit`: reviews or edits prose for clarity, fit, and voice; not authorship or AI detection.
- `workflow-skill-selection`: ask “Which skill or workflow fits this task?”
- `writing-explanation`: ask “Re-explain your previous point in plain language.”
- `code-implementation`: ask “Implement the approved change,” or “Implement this settled spec and its dependency-linked work items.”
- `docs-specification` → `workflow-project-planning`: request a specification from settled context.
- `workflow-ticket-planning` → `workflow-project-planning`: request implementation tickets for approved scope.
- `workflow-wayfinder` → `workflow-project-planning`: request a decision map.
- `ui-taste-frontend` → `ui-design`: request marketing-site or portfolio work.

Managed updates retain the old files and their manifest records. For an existing omp or agy target, preview and apply the normal managed update for the actual target. Then move only old directories that are present from its installed `skills/` root to unused backups outside all discovery roots, preserving their local edits and `.kitshift-manifest.json`, and reload the selected host. Missing paths need no action; fresh installs have no migration. Update saved invocations, pinned paths and local host guidance using retired names to the new identities. Do not rename an old directory into the new managed path or overwrite a backup. Existing local content at a new path remains subject to normal unmanaged conflict checks; do not delete, overwrite or rename it to force an update. Applying an update alone does not retire the old names.

### Troubleshooting

| Symptom | What to check |
|---|---|
| Selected path is missing or unreadable | Supply both absolute Playwright paths together when selecting Playwright, and confirm the browser is executable; supply a readable absolute design CLI path when selecting design. The installer does not install dependencies. |
| `Unmanaged file differs` | Compare the named destination with the kit. Preserve the original and reconcile it explicitly; `--update` does not override unmanaged conflicts. |
| `Managed file has local edits` | Preserve your local edits and decide which belong in the canonical repository. The installer will not discard them. |
| `Managed file needs --update` | Preview with `--update --dry-run`, then apply with `--update`. |
| Symlink destination rejected | Choose a real directory path. The installer rejects symlinked files and directory ancestors. |
| omp cannot select a configured model | Authenticate `openai-codex`, check account availability, or change the model selectors. Configured IDs are not proof of access. |
| An MCP connection fails after installation | Check the service, paths, local daemon, and authentication. Successful installation validates files and rendering, not server connectivity. |
| agy's Filesystem server exposes the wrong project | Re-render MCP with `--update` and explicit `--workspace-dir` roots. The fresh-install default is the installer's cwd. |
| Updating omp changes behavior | Review upstream changes and effective settings. The kit does not pin every native default or guarantee compatibility with later versions. |

## Verification and known limits

Run the full installer and helper regression suite from the repository root:

```sh
node --test tests/install-omp.test.mjs tests/install-agy.test.mjs tests/state-helpers.test.mjs tests/search-helper.test.mjs tests/update.test.mjs tests/update-notify.test.mjs tests/update-launch.test.mjs tests/update-safety.test.mjs
```

The updater tests require Git and util-linux `flock`. For a zero-skip run, also make `rg`, util-linux `script`, and Zsh available on `PATH`, and set `AGY_BIN` to a working installed agy executable if it is not at the test's fallback path. Zsh is not a runtime requirement: only its shell-specific tests skip when absent. PTY tests skip if `script` is absent; real-ripgrep checks skip without `rg`. Native agy validation skips if its `--version` probe cannot succeed, including when the configured binary is nonfunctional. A passing run with skips does not exercise those capabilities.

The [KitShift CI workflow](.github/workflows/ci.yml) configures the same suite for pull requests to any branch and pushes to `main`, on Linux (Ubuntu 24.04) with Node 24 and real ripgrep supplied. Fixture-based installer tests and real/fallback search tests run; native agy validation intentionally remains unavailable and should visibly skip on the hosted runner. This does not prove live MCP, model or browser behavior. Creating the workflow does not mean it has run or become a required check; the [human acceptance gates and recommended GitHub setup](AGENT-WORKFLOW.md#human-acceptance-gates) explain the separate merge decision and unconfigured enforcement.

For authorized source-loaded data-skill assessments, use the [synthetic edge fixtures and verification recipe](tests/fixtures/data-skills/README.md). These separately exercise output conflicts and matching relationships/review reuse; they are not part of the installer suite and do not establish native analyst dispatch or generalized matching accuracy.

### Licensing distribution verification

On 2026-10-27, all **117/117 tests passed with zero skips**, including notice preservation, adoption by older managed installations, local-license-edit protection, and native agy validation. Separate disposable upgrades for both harnesses added managed root `LICENSE` and `NOTICE` files in mode `0644`, preserved all 60 existing upstream notice files byte-for-byte, resolved all seven local-source license links from the installed trees, and rejected user-edited scope notices without other writes. The existing MIT terms and copyright line were retained.

Across this README and the seven updated local source records, 227 local links and 42 heading fragments resolved; the 55-skill inventory and collapsible sections were preserved. These checks establish packaging and link behavior, not legal clearance, MCP connectivity or model behavior. No live installation or host settings were changed.

### Historical mandatory MCP verification

In the then-mandatory MCP snapshot on 2026-10-26, the full suite passed **114/114 tests with zero skips**, including required and invalid path handling through both agy installer entrypoints, no-write previews, managed updates, local-edit protection, migration from managed bundles without MCP, and native agy validation of the full five-server bundle. These requirements are not the current installer contract.

A separate disposable CLI smoke exercised a five-server install and managed workspace-root update, then upgraded a real no-MCP bundle installed by `ec92364`. The omp installer, configuration and MCP template remained byte-identical to that snapshot. Across this README and the three compatibility documents, 173 local link occurrences and 31 heading fragments resolved. MCP services and model calls were not launched; live installations and settings were untouched.

The [omp compatibility record](harnesses/omp/COMPATIBILITY.md#observed-agy-integration-isolation), [agy compatibility record](harnesses/agy/COMPATIBILITY.md) and [changelog](CHANGELOG.md) retain the scoped evidence and earlier verification history.

### Earlier verification

<details>
<summary>Expand prior integration checks and historical snapshots</summary>

#### Recorded integration verification

The following checks predate the mandatory-agy-MCP cutover and describe that earlier snapshot, not a fresh verification of the current installer. On 2026-10-26, Linux/WSL2, Node.js 24.20.0 and omp 18.12.6:

- **47/47 tests passed with zero skips**, including task/notebook data-preservation regressions, both search engines, installer conflict/update/symlink scenarios, and required omp MCP paths.
- Native agy validation of a disposable bundle reported 55 skills, four agents, one rule, five MCP definitions and zero errors. This establishes packaging validation, not server connectivity or role dispatch.
- A disposable omp upgrade from pre-agy `main` (`7ad7652`) preserved config and rendered MCP bytes, with all 52 existing skill entrypoints unchanged. Its dry-run wrote nothing; installing agy in a separate target changed no omp target paths or bytes.
- Native omp reads from a separate consumer workspace loaded all 55 installed skill bodies with matching canonical content and no inference. Separate CLI smokes exercised the helper corrections.

No live installation or host settings were changed by these recorded integration checks.

#### Historical verification

The following records describe earlier snapshots and counts, not the current inventory or a fresh rerun.

Initial verification used **Linux/WSL2, Node.js 24.20.0, and omp 18.12.6**:

- Four scenarios passed: no-write preview, unmanaged conflict with no partial writes, managed updates with local-edit protection, and symlink-ancestor rejection.
- A temporary installation produced 185 managed files; private file modes and all three rendered MCP definitions were checked.
- Native omp RPC startup loaded the personal guidance and discovered installed skills with zero messages. It used an explicit model selection and a synthetic startup-only credential; no inference request was sent.
- The startup probe reused the existing omp native library through a temporary link. That runtime dependency is not distributed by KitShift.

After restoring the three packages, the same installer regression scenarios passed again. An isolated install produced **267 managed files across 39 skill packages**; native omp startup discovered `stitch-design-input`, `ui-design`, and `design-taste-frontend` with zero messages. The restored payloads were compared against the installed originals: procedural/helper content was preserved, with only attribution/source records and the added notices changed. The screenshot helper and its full MIT notice passed exact hash checks. MCP connections, helper engines, and skill-driven task behavior were not exercised.

The active Matt Pocock adoption was checked with Node.js 24.20.0 and omp 18.12.6: all 27 published upstream entries map to 24 local owners with the current pin, contributor-tagged descriptions, and byte-exact MIT notices. All 52 skill directory/frontmatter identities match; 463 relative Markdown links and 199 skill pointers resolve outside fenced examples, with historical provenance names preserved. Every repository skill file matches its installed copy, and fresh `omp read` processes load all 52 canonical skill URIs without inference requests. All four installer regression scenarios pass. A synthetic Bash helper smoke confirms denied commands do not execute, approved commands execute, progress is reported, and the secret-clearing helper unsets its variable; secret-entry TTY behavior and real task-specific wizards were not exercised.

The harness-neutral skill revision preserved all 52 entrypoint frontmatters, exact license files and bundled scripts; 773 relative file links/anchors resolved across skill and affected operator documents. Isolated omp 18.12.6 reads loaded all 52 candidate skill bodies and both renamed shared references with exact source equality and no inference requests. A final browser-safety correction was reloaded separately. Ten source-loaded actor runs covered incompatible handoffs without delegation, lightweight ordinary changes, deliberate skill disablement and browser-interface routing without a CLI, including the corrected browser branch and ordinary countercase. Baseline decisions also succeeded; these bounded observations establish no comparative behavioral improvement or other-harness runtime support. The active installation was not updated.

</details>

**Not verified:** MCP connectivity, provider authentication, effective configured tool/model availability or agent dispatch, consuming-agent behavior beyond the recorded synthetic cases, performance/context overhead, other operating systems, prospective harness integrations, or compatibility with other omp versions. The new skill/agent metadata is discoverable in omp; no zero-context-cost claim is made. MCP servers were disabled only for the earlier isolated startup probe. Passing installer tests, agy validation or discovering skills is not proof of end-to-end agent behavior.

## Help and maintenance

Maintained by [@rizariaputrawira](https://github.com/rizariaputrawira) as a personal setup. For KitShift problems or suggestions, [open an issue](https://github.com/rizariaputrawira/kitshift/issues) with the command, relevant versions, and redacted error output. Never attach authentication stores, tokens, or raw session histories.

For omp installation and runtime questions, consult the [omp documentation](https://github.com/can1357/oh-my-pi/tree/main/docs). For agy, consult the [official CLI documentation](https://antigravity.google/docs/getting-started?tab=cli), your installed `agy --help`, and KitShift's [agy compatibility record](harnesses/agy/COMPATIBILITY.md). See the [changelog](CHANGELOG.md) for kit changes. This repository does not promise a support schedule or a compatibility matrix beyond the verification above.

## Documentation, sources, and licenses

### Documentation

| Need | Reference |
|---|---|
| Choose a skill, see use cases, or find the adopted upstream name | [Complete skill catalogue](SKILL-USAGE.md), [Matt Pocock adoption mapping](#matt-pocock-adoption-mapping), and the relevant `skills/<name>/SKILL.md` |
| Work on this repository | [Repository Guidelines](AGENTS.md) |
| Preview, install, or update the kit | [Quick start](#quick-start), [updates and troubleshooting](#updates-and-troubleshooting), [unified installer](scripts/install.mjs), [omp installer](scripts/install-omp.mjs), and [agy installer](scripts/install-agy.mjs) |
| Inspect recorded checks and remaining limits | [Verification and known limits](#verification-and-known-limits), [omp tests](tests/install-omp.test.mjs), [agy tests](tests/install-agy.test.mjs), [state-helper tests](tests/state-helpers.test.mjs), [search-helper tests](tests/search-helper.test.mjs), [omp compatibility](harnesses/omp/COMPATIBILITY.md), [agy compatibility](harnesses/agy/COMPATIBILITY.md), and [changelog](CHANGELOG.md) |
| Change agent guidance without duplicating its owners | [Agent guidance](skills/agent-guidance/SKILL.md), [authoring](skills/agent-guidance/references/authoring.md), and [passive skill contract](skills/agent-guidance/references/skill-contract.md) |
| Understand the license for original and third-party material | [Project license](#project-license), [MIT license text](LICENSE), [source families and notices](#skill-sources-and-retained-notices), and [redistribution limits](#attribution-and-redistribution-limits) |
| Trace copied/adapted material and retained notices | The source-family table below, each applicable skill's `SOURCES.md`, and its full `LICENSE*` files; [UI design notices](skills/ui-design/NOTICE.md) cover the nested UI payloads |

This navigation follows the approach in [Aria OMP Config](https://github.com/rizariaputrawira/aria-omp-config#documentation-sources-and-licenses), not its deployment layout or licensing conclusions. KitShift has no central `config/SKILL-SOURCES.md`; its available evidence is package-local. Historical source records may retain Aria-era paths or former skill names; those are not proof that the old files or integrations exist here.

### Project license

Original KitShift material owned by `rizariaputrawira` is licensed under the [MIT License](LICENSE), Copyright (c) 2026 rizariaputrawira. This covers the holder's original installer/test code, configuration, guidance, documentation and skill material—not ownership of the upstream work adapted or bundled here.

Third-party portions remain subject to their applicable package-local licenses, copyright notices and attribution requirements. This includes MIT and Apache-2.0 components; the root license does not replace those terms. Material whose ownership or licensing is unestablished is excluded from this new default grant; the [source records](#skill-sources-and-retained-notices) and [remaining limits](#attribution-and-redistribution-limits) identify those boundaries.

Both installers include the root `LICENSE` and [licensing-scope notice](NOTICE) in the managed bundle. When redistributing an individual original skill or other substantial portion, carry the MIT copyright and permission notice with it; retain applicable upstream licenses and notices for third-party material too. A license file is not a certification that every historical import or nested component has been cleared.

### Skill sources and retained notices

KitShift selectively adapts material from multiple upstream projects, merging overlapping capabilities rather than installing duplicate workflows, and includes locally authored procedures. The source families below are not additive skill counts: one KitShift skill may combine several contributors. The [skill catalogue](SKILL-USAGE.md) is the inventory; this section records provenance, not another catalog.

This is a mixed-source collection, not a claim that every skill is original KitShift work. The table identifies source families and representative full notices. Each applicable package retains its own notices; its source record defines the exact files, revisions, adaptations, and exclusions. A comparison or license-evidence pin is not necessarily the historical import commit.

| Source | Scope in KitShift | Local evidence and bundled license |
|---|---|---|
| [Matt Pocock skills](https://github.com/mattpocock/skills) | The [Matt Pocock adoption mapping](#matt-pocock-adoption-mapping), plus earlier Matt-derived specification/planning material in `workflow-docs-first-delivery`. Mixed-source owners retain their other notices too. | MIT: [full notice](skills/code-architecture/LICENSE.matt), [current source mapping](skills/code-architecture/SOURCES.md), and [historical delivery mappings](skills/workflow-docs-first-delivery/SOURCES.md). The active pin does not replace every historical baseline. |
| [Superpowers — obra / Jesse Vincent](https://github.com/obra/superpowers) | `agent-guidance`, `code-debugging`, `code-review`, `code-test-first-development`, `workflow-design-discovery`, and `workflow-docs-first-delivery`. Selected procedures, not the upstream plugin. | MIT: [full notice](skills/agent-guidance/LICENSE.superpowers), [guidance source map](skills/agent-guidance/SOURCES.md), and [delivery source map](skills/workflow-docs-first-delivery/SOURCES.md). |
| [Open GSD](https://github.com/open-gsd/gsd-core) | `docs-engineering`, `docs-design-and-plan-review`, `workflow-docs-first-delivery`, `workflow-handoff-export`, `workflow-handoff-read`, and `workflow-retrospective`. Adapted documentation, verification, handoff, and learning procedures—not the GSD runtime. | MIT: [full notice](skills/docs-engineering/LICENSE.gsd), [documentation sources](skills/docs-engineering/SOURCES.md), and [retrospective sources](skills/workflow-retrospective/SOURCES.md). |
| [Ponytail — DietrichGebert](https://github.com/DietrichGebert/ponytail) | `code-simplicity` and its review/debt references. | MIT: [full notice](skills/code-simplicity/LICENSE.ponytail) and [resolved current provenance, adopted source pin, and adaptations](skills/code-simplicity/SOURCES.md). Reconciled against the official source; historical import limits are retained separately. |
| [Emil Kowalski skills](https://github.com/emilkowalski/skills) | `code-swift-development`, `ui-expo-motion`, `ui-gesture-design`, `ui-library-selection`, `ui-mobile-web-behavior`, `ui-design-variants`, `ui-sonner-toasts`, `ui-stress-test`, and `ui-web-motion`. | MIT: [full notice](skills/code-swift-development/LICENSE.emil), [Swift sources](skills/code-swift-development/SOURCES.md), and [dual-source UI-prototyping record](skills/ui-design-variants/SOURCES.md). UI prototyping retains both [Emil](skills/ui-design-variants/LICENSE.emil) and [Matt](skills/ui-design-variants/LICENSE.matt) notices. |
| [Taste family — Leonxlnx](https://github.com/Leonxlnx/taste-skill) | `ui-brand-concepts`, `ui-image-generation`, `ui-image-to-code`, `ui-stitch-design-input`, and passive marketing references in `ui-design` adapted from the expanded Taste baseline. | MIT: [Leonxlnx notice](skills/ui-design/reference/taste/LICENSE.leonxlnx), [brand notice](skills/ui-brand-concepts/LICENSE.taste), [image-source mappings](skills/ui-image-generation/SOURCES.md), [Stitch evidence](skills/ui-stitch-design-input/SOURCES.md), and [expanded Taste evidence](skills/ui-design/reference/taste/SOURCES.md). |
| [Taste Skill — tasteskill/tasteskill](https://github.com/tasteskill/tasteskill) | Retained shorter-source comparison for the passive `ui-design` Taste references, not the identified complete expanded baseline. | MIT, copyright jeettrench: [full notice](skills/ui-design/reference/taste/LICENSE.taste) and [source distinction](skills/ui-design/reference/taste/SOURCES.md). Both Taste notices remain; neither establishes an ownership transfer. |
| [Impeccable — Paul Bakaus](https://github.com/pbakaus/impeccable) | `ui-design`, its command references, and bundled helper material, subject to the nested notices below. | Apache-2.0: [full license](skills/ui-design/LICENSE), [entrypoint comparison pin](skills/ui-design/SKILL.md), and [attribution/modification notices](skills/ui-design/NOTICE.md). |
| [Platform Design Skills — ehmo](https://github.com/ehmo/platform-design-skills) | The iOS/Android references retained inside `ui-design`; separately attributed from Impeccable. | MIT: [full notice](skills/ui-design/LICENSE.platform-design-skills) and [nested attribution](skills/ui-design/NOTICE.md#platform-design-skills). This does not grant rights to all platform documentation, fonts, or trademarks. |
| [modern-screenshot — qq15725/modern-screenshot](https://github.com/qq15725/modern-screenshot) | `ui-design/scripts/modern-screenshot.umd.js`; the local record identifies an exact-byte match to `modern-screenshot@4.7.0`. | MIT, copyright wxm: [full notice](skills/ui-design/LICENSE.modern-screenshot) and [version/hash evidence and limits](skills/ui-design/NOTICE.md#retained-helper-and-data-limits). This is not a dependency-completeness or security verdict. |
| [Cloudflare Security Audit](https://github.com/cloudflare/security-audit-skill) | `security-audit` and its adapted audit references. | MIT: [full notice](skills/security-audit/LICENSE.cloudflare) and [source map](skills/security-audit/SOURCES.md). |
| [NVIDIA SkillSpector](https://github.com/NVIDIA/SkillSpector) | `security-adoption-review` and its source-only checklist; the scanner/install workflow is not included. | Apache-2.0: [full license](skills/security-adoption-review/LICENSE.skillspector) and [attribution/modification record](skills/security-adoption-review/SOURCES.md). |
| [Anthropic Security Review](https://github.com/anthropics/claude-code-security-review) | `security-diff-review` and its adapted review guidance, not the upstream execution pipeline. | MIT: [full notice](skills/security-diff-review/LICENSE.anthropic) and [source map](skills/security-diff-review/SOURCES.md). |

Additional PR-writing attribution is recorded for [Dex Horthy / Humanlayer's `show-me`](https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md) in [the PR source record](skills/git-prepare-pull-request/SOURCES.md). Humanlayer's [current upstream license](https://raw.githubusercontent.com/humanlayer/skills/main/LICENSE) is MIT, but the local record links a moving source rather than an immutable imported revision and no separately pinned Humanlayer notice is retained. The root KitShift license and Matt's retained notice do not resolve that historical rights/notice gap or relicense the Humanlayer-derived portions.

#### Matt Pocock adoption mapping

This is one source-specific mapping, not the full KitShift inventory. Its **27** counts upstream skills; see the [skill catalogue](SKILL-USAGE.md) for current KitShift packages.

<details>
<summary>Expand upstream-to-KitShift mappings and adaptation boundaries</summary>

The 27 active skills declared by [mattpocock/skills at `5beb35b040e3de97e54fa9e386d7e42d15c295c2`](https://github.com/mattpocock/skills/tree/5beb35b040e3de97e54fa9e386d7e42d15c295c2) are selectively adapted into the owners below. Overlapping disciplines are merged rather than installed as duplicate upstream names. The upstream `in-progress/` and `misc/` packages are not part of this active set.

This adoption added 13 skills and merged into 11 existing owners, for 24 adoption owners within the then-52-skill collection. Later additions include the three cross-harness helper skills, the source-license reviewer and software-licensing guidance. The documentation-first delivery workflow reuses the standalone specification content contract instead of maintaining a duplicate.

| Upstream skill(s) | KitShift owner(s) |
|---|---|
| `ask-matt` | [Skill selection](guidance/APPEND_SYSTEM.md#skill-selection) |
| `code-review` | [code-review](skills/code-review/SKILL.md) |
| `codebase-design`, `improve-codebase-architecture` | [code-architecture](skills/code-architecture/SKILL.md) |
| `diagnosing-bugs` | [code-debugging](skills/code-debugging/SKILL.md) |
| `domain-modeling` | [docs-domain-modeling](skills/docs-domain-modeling/SKILL.md) |
| `grill-with-docs`, `grill-me`, `grilling` | [workflow-design-discovery](skills/workflow-design-discovery/SKILL.md) |
| `implement`, `implement-spec` | [Ordinary implementation](guidance/APPEND_SYSTEM.md#scope-authorization-and-questions); [whole-spec implementation](skills/workflow-docs-first-delivery/references/implementation-brief.md#whole-spec-implementation) |
| `pr` | [git-prepare-pull-request](skills/git-prepare-pull-request/SKILL.md) |
| `prototype` | [code-prototyping](skills/code-prototyping/SKILL.md) for logic/state questions; [ui-design-variants](skills/ui-design-variants/SKILL.md) for UI alternatives |
| `research` | [workflow-research](skills/workflow-research/SKILL.md) |
| `retro` | [workflow-retrospective](skills/workflow-retrospective/SKILL.md) |
| `setup-matt-pocock-skills` | [workflow-project-conventions](skills/workflow-project-conventions/SKILL.md) |
| `tdd` | [code-test-first-development](skills/code-test-first-development/SKILL.md) |
| `to-spec` | [workflow-project-planning: specification](skills/workflow-project-planning/references/specification.md) |
| `to-tickets` | [workflow-project-planning: implementation tickets](skills/workflow-project-planning/references/implementation-tickets.md) |
| `triage` | [git-issue-pr-triage](skills/git-issue-pr-triage/SKILL.md) |
| `wayfinder` | [workflow-project-planning: decision map](skills/workflow-project-planning/references/decision-map.md) |
| `wizard` | [workflow-shell-wizard-authoring](skills/workflow-shell-wizard-authoring/SKILL.md) |
| `handoff` | [workflow-handoff-export](skills/workflow-handoff-export/SKILL.md) |
| `teach` | [workflow-teaching](skills/workflow-teaching/SKILL.md) |
| `to-questionnaire` | [workflow-questionnaire](skills/workflow-questionnaire/SKILL.md) |
| `wait-what` | [Communication style](guidance/APPEND_SYSTEM.md#communication-style) |
| `writing-for-agents` | [agent-guidance](skills/agent-guidance/SKILL.md) |

Newly adopted descriptions use a compact `[Matt Pocock]` source tag followed by the capability's trigger. Merged skills retain combined contributor tags. Each adapted owner records its exact source paths, modifications, and full Matt Pocock MIT notice in `SOURCES.md` and `LICENSE.matt`; shared-guidance mappings are recorded by `agent-guidance` and `workflow-docs-first-delivery`. Previous source records and notices remain.

These adopted procedures are passive instructions packaged for both harnesses, not the upstream plugin or its executables. Explicit-only skills retain `disable-model-invocation: true`; merged owners retain their established exposure. Setup is only needed for the tracker/documentation operations that actually depend on it. No automatic commits, pushes, tracker publication, mandatory subagent topology, universal TDD, or implicit documentation-first baseline is adopted. Ask which skill fits for a recommendation; that request does not dispatch work.

</details>

#### Historical provenance checks

These checks explain earlier source investigations of three originally distinct packages, not three current entrypoints or separate installation steps. Taste material now survives as passive references in `ui-design`; see the [skill catalogue](SKILL-USAGE.md) for current skills.

<details>
<summary>Expand historical Stitch, Taste and UI-design evidence</summary>

Three packages were initially excluded while their source records were investigated, then included with scoped attribution and full notices, not a blanket legal or security certification:

| Package | Established evidence and remaining boundary |
|---|---|
| [Stitch input](skills/ui-stitch-design-input/SOURCES.md) | Leonxlnx's MIT source is corroborated by the Google Stitch contribution and an attributed redistribution. The package preserves the locally adapted procedure and illustrative sample; the exact historical import event remains unknown. |
| [Taste frontend](skills/ui-design/reference/taste/SOURCES.md) | Aria's original expanded file exactly matches Leonxlnx's pinned expanded Taste source. The earlier shorter-source comparison did not identify that complete baseline. Both full MIT notices are retained; the current adaptation is passive `ui-design` reference material rather than an import of newer upstream behavior. |
| [UI design](skills/ui-design/NOTICE.md) | Impeccable's Apache-2.0 and nested platform notice remain. The bundled screenshot helper exactly matches `modern-screenshot@4.7.0`, and its full MIT notice is now included. Remaining nested-rights, helper-security, and external-engine limitations are explicitly retained. |

These source comparisons do not prove original authorship, comprehensive rights clearance, or consuming-agent behavior. No expansion is attributed to the kit's owner merely because it appeared in their configuration.

</details>

### Local guidance and research-only references

The records for [Git change status](skills/git-change-status/SOURCES.md), [commit-message guidance](skills/git-commit-message/SOURCES.md), [writing authenticity](skills/writing-review-and-edit/SOURCES.md), [content provenance audit](skills/content-provenance-audit/SOURCES.md), [source license review](skills/content-license-review/SOURCES.md), and [software licensing](skills/content-software-licensing/SOURCES.md) describe locally authored procedures and distinguish conceptual research from incorporated material. Their original KitShift material is covered by the [project license](#project-license); the grant does not extend to third-party research inputs.

The [code-search](skills/code-search/SOURCES.md), [code-python-and-notebooks](skills/code-python-and-notebooks/SOURCES.md), and [workflow-task-tracking](skills/workflow-task-tracking/SOURCES.md) records identify the three helpers as locally authored and link the complete root [MIT notice](LICENSE). These package records describe their source and adaptation history; they do not replace the license text.

The independently authored [ui-desktop-verification procedure](skills/ui-desktop-verification/SOURCES.md) is covered by the root MIT notice; named third-party runners are not included in that grant.

`ui-browser-inspection` and `workflow-upstream-review` currently have no package-level `SOURCES.md` or license notice. Their ownership/source basis remains unestablished by the available records, so they are excluded from the new root MIT grant pending clarification. This does not assert that they lack permission under any other applicable terms.

Research citations are not bundled dependencies or permission grants. In particular, the [delivery record](skills/workflow-docs-first-delivery/SOURCES.md#research-only-ownershipfrontier-evidence--no-titus-text-reused) says no Titus text/template was copied because no covering grant was established. The [writing record](skills/writing-review-and-edit/SOURCES.md#research-only-inputs-and-disposition) separately identifies unlicensed/unknown-grant and GPL-3.0 research/rejection inputs; it does not identify their code or prose as incorporated into KitShift.

### Attribution and redistribution limits

The root [MIT license](LICENSE) has the scope described under [project license](#project-license). It does not replace third-party terms or cure unresolved provenance. Do not describe every file in this mixed-source distribution as exclusively MIT or fully license-cleared.

- Preserve applicable full copyright, permission, license, and attribution notices with copied/adapted material. For Apache-2.0 components, retain the applicable notices and modification records as required by their terms. A source link or picker description is not a substitute for those files.
- Keep mixed-source notices together: for example, Matt/Emil UI prototyping, Matt/Superpowers/GSD delivery, both Taste notices, and Impeccable's separately licensed nested components.
- Preserve unresolved evidence honestly. Ponytail's current source-record issue is [resolved through official-source reconciliation](skills/code-simplicity/SOURCES.md); its unrecovered original import revision is retained as a historical note, not presented as the adopted source pin. The [UI notice](skills/ui-design/NOTICE.md) does not comprehensively establish historical import permissions or every nested right. The [historical provenance checks](#historical-provenance-checks) record the narrower Taste, Stitch, and screenshot-helper evidence without claiming complete clearance.
- Fonts, external engines, tools, services, and dependencies are not cleared by an adjacent skill's license. The bundled font-index JSON files are metadata, not font licenses or a bundled font collection.
- Before relying on redistribution permission where evidence is incomplete, establish the exact applicable source, terms, and notice obligations, or exclude the affected material. Attribution is not endorsement, and local presence is not permission.

This is a documentation and local-evidence summary, not legal advice, a compliance certification, or an exhaustive rights/security audit. Upstream plugin installers, executable runners, and compulsory orchestration are not imported merely because their procedures are adapted. README navigation and relative links follow [GitHub's README guidance](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes).
