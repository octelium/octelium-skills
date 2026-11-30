# Octelium Agent Skills

Official [Agent Skills](https://agentskills.io) for [Octelium](https://octelium.com), the open
source, self-hosted zero trust secure access platform, and for Cordium, the sandbox platform built
on it. They teach AI coding agents (Claude Code, OpenAI Codex, and any agent that supports the
Agent Skills format) to install, operate, manage and use Octelium Clusters and Cordium Workspaces
correctly and safely.

Explore the login page, Portal, Enterprise console and Cordium in the
[live demo](https://demo.octelium.com) before installing a Cluster.

## Skills

| Skill | Use it to | Main tools |
| --- | --- | --- |
| [`octelium-quick-install`](skills/octelium-quick-install/SKILL.md) | Install, resume, repair or remove a single-node Cluster on one Linux VM with the official quick installer; DNS, TLS and first login | `install-cluster.sh`, `octops cert` |
| [`octelium-kubernetes-install`](skills/octelium-kubernetes-install/SKILL.md) | Install a production Cluster on existing (multi-node) Kubernetes: node roles, CNI/Multus, datastores, Bootstrap, `octops init`, DNS, TLS | `octops init`, `kubectl` |
| [`octelium-cluster-ops`](skills/octelium-cluster-ops/SKILL.md) | Upgrades, certificates, packages, health checks, nodes/Gateways, access recovery, uninstall | `octops`, `kubectl` |
| [`octelium-management`](skills/octelium-management/SKILL.md) | Services, Policies, Users, Groups, IdentityProviders, Credentials, Sessions, Secrets, ClusterConfig | `octeliumctl` |
| [`octelium-connect`](skills/octelium-connect/SKILL.md) | Log in, connect, publish and serve Services, eSSH, containers/Kubernetes/CI clients, client troubleshooting | `octelium` |
| [`enterprise`](skills/enterprise/SKILL.md) | Set up Slack and Jira reviews, directory provisioning, SIEM export, SecretStores and DeviceManagers | Enterprise web console, Octelium Agent |
| [`cordium`](skills/cordium/SKILL.md) | Install Cordium, run Workspaces (sandboxes) for developers, agents and CI, Workspace/Template YAML, Spaces, Templates, Secrets, GitProviders, storage, Cordium ClusterConfig | `cordium` |

Each skill is self-contained (`SKILL.md` plus on-demand `references/`, and for management and
Cordium `scripts/` and `assets/`), so skills can be installed individually or together.

## Install

### Claude Code

```bash
claude plugin marketplace add octelium/octelium-skills
claude plugin install octelium@octelium
```

Or inside a session: `/plugin marketplace add octelium/octelium-skills`, then
`/plugin install octelium@octelium`. Skills are namespaced as `octelium:<skill>`.

### OpenAI Codex

```bash
codex plugin marketplace add octelium/octelium-skills
```

Then install the **Octelium** plugin from that marketplace in the Codex plugin browser (`/plugins`).

### Other agents

Any agent that reads the Agent Skills format can use the directories under `skills/` directly,
for example with the [`skills`](https://skills.sh) CLI:

```bash
npx skills add octelium/octelium-skills
```

or by copying/symlinking `skills/<skill-name>` into the agent's skills directory (e.g.
`~/.claude/skills/`, or `.agents/skills/` in a repository for agents that read that location).

### Requirements

The skills drive the real CLIs: `octelium`, `octeliumctl`, `octops`
(`curl -fsSL https://octelium.com/install.sh | bash`), `cordium`
(`curl -fsSL https://octelium.com/install-cordium.sh | bash`), plus `kubectl` for Kubernetes work.
The management and Cordium helper scripts need Python 3.9+ with `pyyaml` and `jsonschema`; with
[uv](https://docs.astral.sh/uv/) they run as `uv run <script>` and install their own dependencies.

## How the skills are designed

- **Workflows and judgment in `SKILL.md`, facts in references.** Each `SKILL.md` stays small (about
  1k to 2k tokens): scope and hand-offs, ground rules, the workflow, and a routing table to reference
  files that agents load only when needed.
- **Verified against the implementation.** Behaviors were checked against the Octelium source and
  v0.51.0 release binaries, not only the prose docs. Examples: `octeliumctl apply` replaces whole resources;
  `apply --prune` deletes missing resources of *every* included kind (including
  the built-in `root` User, `root-init` Credential and `allow-all` Policy); since v0.50.0,
  `octops init` resumes an interrupted initialization with the same inputs and refuses a completed
  Cluster (older versions reset the namespace/datastores); `octops` confirmation prompts
  are skipped when there is no TTY; web login blocks waiting for a browser. Cordium follows its
  current documentation, with a task index linking configuration pages and worked examples,
  CLI workflows, SDK guidance and the built-in Agent. `cordium` drops
  unknown YAML fields silently, spec references such as `fromSecret` need full
  `<name>.<space>.<owner>` names, `cordium man apply` replaces the whole ClusterConfig spec, and
  `cordium ssh`/`cp` need an `octelium connect` tunnel. The bundled v0.20.0 help includes
  Volumes, snapshots and `cordium code`.
- **Native checks and supporting tools.** Prefer `octeliumctl validate` and
  `octeliumctl apply --dry-run` (v0.44.0+); older clients use the helpers below. Validation is
  local; dry-run reads current state without mutations and does not guarantee server acceptance.
  `octelium-management` also ships
  `scripts/validate_resources.py` (validates YAML against the published JSON Schemas; `apply` only
  warns and drops unknown fields) and `scripts/plan_apply.py` (read-only preview of what `apply`
  would create, replace and prune, flagging dangerous deletions), plus `scripts/export_resources.py`
  (paginated, apply-ready configuration export). The planner compares metadata and spec;
  data and status are intentionally ignored except for the Secret update marker. `cordium` ships
  `scripts/validate_resources.py`, which validates Workspace, Template and ClusterConfig YAML
  against the published Cordium schemas and mirrors the API server's checks.
- **Sources of truth, in order:** the installed CLI's `--help` for syntax; the JSON Schemas at
  `https://octelium.com/schemas/octelium/latest/core.v1.<Kind>.schema.json` and
  `https://octelium.com/schemas/cordium/latest/cordium.v1.<Kind>.schema.json` for resource
  structure; the docs indexes `https://octelium.com/docs/octelium/latest/llms.txt` and
  `https://octelium.com/docs/cordium/latest/llms.txt` (every page has a `.md` twin) for current
  behavior; the bundled references as an offline snapshot.
  For product overviews and comparisons, use `https://octelium.com/llms.txt` and
  `https://octelium.com/solutions/llms.txt`. Product, solution and blog pages also have Markdown
  alternates (`<page-url>.md`, `/index.md` for the homepage), or accept `Accept: text/markdown`.
- **Safety rules, not a security boundary.** The skills keep agents conservative (no access
  broadening to "fix" denials, no secrets in arguments or unprotected files, explicit consent
  for destructive flags, no interactive logins run by the agent). What an agent can actually do is decided by
  Octelium's own authentication and Policies, and by the credentials the user gives it.

## Compatibility and versioning

- Root `plugin.json` follows the portable [Agent Plugins format](https://agent-plugins.org/specification).
  OpenAI presentation is under `extensions.com.openai`; derived Codex and Claude compatibility
  manifests are retained. Installation doesn't log in to an Octelium Cluster.
- The skill bundle is versioned independently of Octelium (semver, see [CHANGELOG.md](CHANGELOG.md)).
- Each skill records what it was verified against in `metadata.verified-against`
  (currently Octelium v0.51.0, quick installer 2.3, Enterprise v0.41.0 and Cordium v0.20.0).
  Newer versions are
  expected to work; version-specific behavior is called out in the references.
- The generated CLI references (`references/cli-*.md`) and the JSON Schema snapshots are refreshed
  per Octelium release (per Cordium release for `cordium`); a weekly CI job reports drift.

## Repository layout

```text
plugin.json              Portable plugin manifest and shared metadata source
.claude-plugin/          Claude Code plugin manifest + marketplace (plugin = repository root)
.codex-plugin/           Codex plugin manifest
.agents/plugins/         Codex marketplace
skills/<name>/           The skills (Agent Skills format)
evals/                   Routing, safety and negative test cases (`claude plugin eval` format)
scripts/                 Maintainer tooling: validation, CLI reference generation, schema sync
tests/                   Helper, protected workflow and maintenance regression tests
.github/workflows/       CI: validation on every change, weekly freshness checks
```

## Development

```bash
uv run scripts/validate_repo.py                     # spec, links, manifests, YAML examples vs schemas, evals
python3 -m unittest discover -s tests
python3 scripts/generate_plugin_manifests.py [--check]
python3 scripts/generate_cli_reference.py --bin-dir <dir-with-release-binaries> --version vX.Y.Z
python3 scripts/generate_cli_reference.py --bin-dir <dir> --version <cordium-version> --only cordium
scripts/sync_schemas.sh [--check] [--set octelium|cordium]   # refresh/check the bundled JSON Schemas
python3 scripts/validate_cordium_docs.py --set octelium --docs-dir <docs/octelium/latest>
python3 scripts/validate_cordium_docs.py --docs-dir <docs/cordium/latest>
claude plugin validate --strict .                   # Claude Code manifest checks
claude plugin eval . --no-publish --runs 3 --max-cost-usd 5
```

Model evals use credits; choose the budget. They test routing/advice, while the offline tests
exercise helpers and maintenance behavior. See CONTRIBUTING for limits and private reports.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the release checklist and writing guidelines.

## License

Apache License 2.0. See [LICENSE](LICENSE).
