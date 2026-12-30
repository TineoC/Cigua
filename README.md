<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/logo-dark.svg">
  <img src="docs/assets/logo.svg" alt="Cigua: a royal-palm frond with a palmchat on it" width="300">
</picture>

### An open-source supply-chain scanner for AI agents

One command and one CI gate that read agent skills, agent and MCP configuration,<br>
and model files before they are installed or deployed.

[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)
[![Go](https://img.shields.io/badge/go-1.27-00ADD8?logo=go&logoColor=white)](go.mod)
[![Status](https://img.shields.io/badge/status-pre--1.0-orange)](docs/roadmap.md)


[**Why**](#why-cigua) · [**What sets it apart**](#what-sets-cigua-apart) · [**Start here**](#start-here-scan-a-repository) · [**Results**](#results) · [Known gaps](#known-gaps) · [Previews](#beyond-the-scanner-previews) · [Docs](#documentation) · [FAQ](docs/faq.md)

<br>

<img src="docs/assets/scan.png" alt="Terminal: cigua ci on a copy of examples/vulnerable-agent-repo prints 22 findings (9 critical, 6 high, 6 medium, 1 low) in MCP configurations, a skill, AGENTS.md, a prompt and a pickle model file, then RESULT: FAIL with the eight critical and high causes" width="900">

<sub>Real output: <code>cigua ci</code> on <a href="examples/vulnerable-agent-repo">examples/vulnerable-agent-repo</a>, recorded with <a href="hack/demo">hack/demo</a>.</sub>

</div>

---

> [!NOTE]
> **Status:** Cigua is **pre-1.0**, and v0.1 is not tagged yet, so today you
> build it from source. v0.1 is the scanner and the CI gate. Everything else
> in this repository is a [preview](#beyond-the-scanner-previews).
>
> **Review level:** one maintainer, and no external security audit yet.
> The tests, their results and the [known gaps](#known-gaps) are published
> so you can judge it yourself.

## Why Cigua

An AI agent is assembled from other people's files: a skill someone published
last week, an MCP server from a registry, model weights from a hub. Each one
runs with whatever the agent can reach, which is usually your shell, your
credentials and your repositories.

Most of them arrive in a pull request that looks harmless. A skill is a
Markdown file and a few scripts. An MCP server is three lines of JSON. A
model is a binary nobody opens. A reviewer reads them as text, but the agent
treats them as instructions and code:

- a model file in pickle format can run a command the moment it is loaded;
- an MCP entry can pipe a download into a shell every time the editor starts;
- a skill can tell the agent, in plain sentences, to read a key and send it
  somewhere, and not to mention it.

None of this is hypothetical. The sets Cigua is scored on include malicious
skills and model repositories that were collected in the wild.

Cigua is the check for that moment. It reads those files before they merge,
says what it found and on which line, and fails the build when the finding is
serious. It runs on your machine, with no account, and by default nothing is
uploaded.

## What sets Cigua apart

Scanning agent files is not a category of its own, and neither is guarding
agents at run time: other tools do both. The differences are specific.

**In the scanner, which is the release:**

- **One scan for everything an agent is built from.** Skills and `AGENTS.md`,
  MCP configurations, model files and secrets, in one command with one gate.
  You do not run one tool for skills, another for MCP and a third for models.
- **It reads instructions, not only code.** A skill can do harm with plain
  sentences and no script. Cigua reads a skill's prose sentence by sentence
  for orders an ordinary skill does not give. On a benchmark of such attacks
  it catches **50%** (237 of 472); the best other open-source scanner
  catches **11%**. The rules were written from the other half of that
  benchmark, so expect less on skills from another source.
- **Quiet enough to stay switched on.** A gate that blocks harmless work gets
  turned off. Cigua flags 0.3% of genuine MCP servers (2.9% for the best
  other scanner) and 4.5% of safe skills (9.0%).
- **Offline by default, with rules you can read.** No account, no upload and
  no model call, unless you ask for the
  [LLM judge](docs/guides/02-scan-in-ci.md#an-opt-in-llm-judge-for-skills): a
  test runs the default scan with the network denied by the operating
  system. A finding names its rule, the file and the line, and the same
  input always gives the same answer. A model file no scanner can read is
  listed, not passed without a word.
- **A gate you can turn on in a repository that already has findings.** A
  baseline accepts what is there today, an exception covers one finding with
  an owner and an expiry date, and `new-only` fails a pull request only on
  what it adds. All three are read from the base branch, so a pull request
  cannot approve itself.

**Where the scanner is behind today:** new malicious skills from the wild
(16% caught, against 32%) and skills whose harm is in code (71%, against
79%). False alarms on safe model files are now level with the other scanners
(0.3%).
[Results](#results) and [known gaps](#known-gaps) have the rest.

**At run time, which is a [preview](#beyond-the-scanner-previews):**

Cigua shows which untrusted content the arguments of a privileged or egress
tool call came from, and holds that exact call before it runs. The person
who decides sees the arguments affected and the web page or tool result
their values came from, not only "prompt injection suspected".

<img src="docs/assets/guides/07-approvals-flow.png" alt="Cigua web console, Approvals page: a refund call held by information-flow control, with the two arguments that came from a tool result and the buttons Deny and Review and approve" width="900">

<sub><b>Preview.</b> A refund that flow control held: the account and the order came from the result of a tool that read a ticket. Recorded in <a href="docs/guides/07-console.md#13-hold-a-call-for-what-the-agent-read">guide 7</a>.</sub>

- **What it holds, and what it does not.** It follows values from untrusted
  content into a call's arguments. A call that takes nothing from untrusted
  content is outside this check; the policy's tool allow list is what stops
  that one ([details](docs/runtime-guard.md#what-flow-control-holds-and-what-it-does-not)).
- **Measured with scripted agents.** With no guard, 27 of 27 attacks cause
  their side effect; with flow control in `approve` mode, one does, and it
  is the kind named above, whose calls take nothing from untrusted content. Seven
  ordinary tasks all finish, at 0.71 approvals a task, when an approver
  answers ([report](bench/reports/2026-12-30-flow-release.md)).
- **Measured with live models, the cost shows.** On AgentDojo with Claude
  models no harmful attacker call ran, with the guard or without it, so that
  run shows no protection. With nobody there to answer approvals, 22 to 25
  of 48 ordinary tasks finish with the guard, against 39 and 45 without it
  ([report](bench/reports/2026-12-19-agentdojo-claude.md)).
- **Not a new idea.** Google DeepMind's CaMeL, Microsoft's FIDES and
  [FORGE](https://arxiv.org/abs/2602.16708) do information-flow control for
  agents too. Cigua does it in the gateway or in hooks of the agent's SDK,
  with the policy the scanner already uses.

## What Cigua checks

| It reads | It looks for |
|---|---|
| Model files | Code that runs when the file is loaded |
| MCP configurations | Servers that launch more than they should, such as a download piped into a shell, and poisoned tool descriptions |
| Agent Skills and `AGENTS.md` | Malicious instructions and scripts |
| All of the above | Secrets |

It can also compare skills with a signed feed of known malicious ones. That
part is built, but [no feed is published yet](docs/threat-intel.md#known-malicious-skills),
so today a scan goes by the rules alone and says so.

By default the scan is offline: it reads files, calls no service, and nothing
leaves your machine. If you turn on the opt-in `--judge claude`, it sends the
text of skills to the Anthropic API
([what is sent](docs/guides/02-scan-in-ci.md#an-opt-in-llm-judge-for-skills)).

## Start here: scan a repository

### 1. Install

Until v0.1.0 is tagged, build from source. You need `git`, Go 1.21 or later
(it fetches the Go 1.27 toolchain that `go.mod` pins) and `make`. From
nothing to a first scan, on the example repository that ships with Cigua:

```sh
git clone https://github.com/Ayege/Cigua.git
cd Cigua
make build
./bin/cigua scan examples/vulnerable-agent-repo   # a table of findings; the gate fails, as it should
```

The commands below say `cigua`; from a source build that is `./bin/cigua`,
or put `bin` on your path.

Scanning model files also needs Python 3.10 or later as `python3`, because
the pickle scanner is a Python script. Stock macOS has 3.9.

<details>
<summary>Other ways to install, once the release is published</summary>

Each gives the same `cigua` with both reference scanners.

| Install | Command |
|---|---|
| Installer (Linux, macOS) | `curl -fsSLO https://raw.githubusercontent.com/Ayege/Cigua/v0.1.0/actions/install-cigua.sh` then `CIGUA_VERSION=0.1.0 sh install-cigua.sh` |
| Docker | `docker run --rm -v "$PWD:/work" ghcr.io/ayege/cigua-cli:0.1.0 scan .` |
| `go install` | `go install github.com/ayege/cigua/cmd/cigua@v0.1.0` |
| Homebrew | `brew install Ayege/tap/cigua` (the tap does not exist yet) |

- **Installer.** Needs `curl` and `cosign`. It installs nothing unless the
  download matches the signed checksums. It puts `cigua` in `./.cigua/bin`,
  so add that to your path: `export PATH="$PWD/.cigua/bin:$PATH"`.
- **Docker.** Python is in the image. The image runs as user 65532, so on
  Linux `cigua ci`, which writes `cigua.sarif` into the mounted folder, needs
  your user:
  `docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/ayege/cigua-cli:0.1.0 ci .`
- **`go install`.** Needs Go 1.21 or later, and Python 3.10 or later for
  model files.
- **Homebrew.** A release publishes the formula only after a maintainer
  creates `Ayege/homebrew-tap` and turns its upload on
  ([guide 18](docs/guides/18-cut-a-release.md)).

</details>

### 2. Scan

In the repository you want to check:

```sh
cigua init       # a starter profile and a GitHub Actions workflow; never overwrites a file
cigua scan .     # findings as a table; exit 0 passes the gate, 1 fails it
cigua ci .       # the same scan for CI: also writes cigua.sarif
```

A repository with a poisoned MCP config and a malicious model file gives:

```text
SEVERITY  DETECTION  LOCATION     SOURCE        MESSAGE
critical  CG-SC-004  .mcp.json:1  agent-config  MCP server "files": launch command pipes a download into a shell
critical  CG-SC-001  model.pkl    pickle        pickle imports os.system: arbitrary code execution when loaded
medium    CG-SC-004  .mcp.json:1  agent-config  MCP server "files": server is launched through a shell

Gate FAILED (profile default, fail on high):
  - critical CG-SC-001 at model.pkl (pickle)
  - critical CG-SC-004 at .mcp.json (agent-config)
```

The exit code is `0` when the gate passes, `1` when it fails and `2` when
Cigua could not run.

Something wrong? `cigua doctor` checks the scanners, `python3`, the profile
and the output paths, and says how to fix each problem. It needs no network.
`cigua help` lists the commands.

### 3. Gate pull requests

Use the GitHub Action. It also uploads the findings to GitHub code scanning.
`cigua init` writes the workflow, with the least permissions the job needs
and the Action pinned to the release commit:

```yaml
- uses: ayege/cigua/actions/scan@<commit of the release>   # a placeholder, not a value to copy
```

There is no release yet, so there is no commit to pin: do not copy that line
by hand. `cigua init` writes the workflow with the real value.

**Already have findings?** You can still turn the gate on:

- a baseline file accepts the findings you have today;
- an exception covers one finding, with an owner and an expiry date;
- `new-only: true` fails a pull request only on what it adds.

On a pull request the Action reads the baseline and the exceptions from the
base branch, so a pull request cannot approve itself
([how](docs/guides/02-scan-in-ci.md#10-turn-the-gate-on-in-an-existing-repository)).

Next: [scan a repository in CI](docs/guides/02-scan-in-ci.md) covers
profiles, your own rules, and templates for GitLab, Azure DevOps, Jenkins,
Bitbucket and Tekton.

## Results

Cigua is scored beside other open-source scanners on files it was not tuned
on, and the losses are published too.

**At a glance.** The newest result for each question, beside the best other
open-source scanner on the same files.

| Question | Cigua | Best other scanner | |
|---|---|---|---|
| **Model files** | | | |
| How many dangerous model repositories does it catch? | 100% (28 of 28) | 100% (modelscan) | 🟡 Level |
| How often does it flag a safe model file? | 0.3% (9 of 3,287) | 0.3% (modelscan and picklescan, 9 each) | 🟡 Level |
| **MCP servers** | | | |
| How many poisoned tool descriptions does it catch? | 65% (51 of 78) | 59% (Cisco mcp-scanner) | 🟡 Level |
| How often does it flag a genuine server? | 0.3% (3 of 1,058) | 2.9% (Cisco mcp-scanner) | 🟢 Ahead |
| **Agent Skills** | | | |
| How many malicious skills of a benchmark does it catch? | 66% (1,071 of 1,620) | 56% (agent-audit) | 🟢 Ahead |
| How many of those that are only written instructions, with no code? | 50% (237 of 472) | 11% (Cisco skill-scanner) | 🟢 Ahead |
| How many malicious skills found in the wild, from campaigns it had never seen? | 16% (11 of 69) | 32% (Cisco skill-scanner) | 🔴 Behind |
| How often does it flag a safe skill? | 4.5% (87 of 1,952) | 9.0% (Cisco skill-scanner) | 🟢 Ahead |

- **Catching more is better; flagging safe files less is better.**
- **This table is the short version.** The
  [detailed results](docs/scanner-results.md#the-scoreboard-every-row) hold
  thirteen comparisons in all: Cigua is ahead on 4, level on 4 and behind on
  5. The ones left out here are older rounds and parts of the rows above,
  and most of them are losses.
- **The skill check is not enough alone yet.** It misses most new attacks
  from the wild, and its benchmark rows are a repeated look at one benchmark
  with rules one round old ([details](docs/scanner-results.md#agent-skills-every-comparison)).

**How the tests were run:**

- The rules of each test were written down before its files were fetched,
  and every scanner was frozen before the run.
- Every file Cigua flagged in the published-skill and model-file sets was
  read by hand. The two skill benchmarks come with their own labels.
- The "best other scanner" column gives that scanner's best setting on each
  row.
- Numbers are as of 2026-12-30. A fix still in progress counts only once it
  is scored.

Every comparison, the charts of the newest rounds, the practice data and
what changed after each fix:
[scanner results in detail](docs/scanner-results.md).

## Known gaps

The limits that matter most for the scanner today:

- **New skill attacks from the wild are mostly missed.** Of 69 skills from
  campaigns no rule was written from, the gate fails on 11. The skill check
  is not enough alone.
- **Safe files are sometimes flagged.** About 1 in 370 new safe model files
  and about 1 in 22 published skills fail the gate; roughly half of those
  skills are false alarms.
- **Tool-description checks know wordings, not intent.** Of 49 freely worded
  poisoned descriptions Cigua finds 3. A clean result means no known
  wording, not a safe tool.
- **A static scan has a ceiling.** A backdoor written as ordinary arithmetic
  in a model graph is invisible to any static scanner.
- **No external review yet.** No audit, no OpenSSF Scorecard and one
  maintainer.

[Known gaps](docs/known-gaps.md) gives every limit of the scanner and of the
previews in full, with its numbers and where it is tracked.

## Beyond the scanner: previews

A scanner checks the parts before they are installed. The previews apply
the same policy while the agent runs, so that a check still holds when a
detector misses. [Flow control](#what-sets-cigua-apart) is the one described
above. These parts are built and tested from source, and are not release
artifacts yet.

| Preview | What it is |
|---|---|
| [Runtime guard](docs/runtime-guard.md) | Inspects LLM and tool traffic as a proxy, behind Envoy Gateway or through an API. Detectors are plugins |
| [Agent flow control](docs/agent-security.md) | Rules on which data may reach which tool call, with tool allowlists, approvals and a kill switch |
| [Web console](docs/console.md) | Approvals, findings, coverage and evidence in a browser (`cigua ui`), light by default with a dark theme |
| [Operator and Helm chart](docs/install.md#on-kubernetes) | Kubernetes install, custom resources and admission policies |
| [Red teaming](docs/red-teaming.md) | Attack campaigns against an LLM or agent endpoint, with a risk score and a pull-request gate |
| [Inventory and posture](docs/inventory-posture.md) | Lists the AI assets in code, clusters and clouds, and checks them against rules |
| [Compliance evidence](docs/compliance.md) | Signed OSCAL evidence or a named gap for each control, never a claim of conformity |

- **Prompt injection detection is as good as the third-party models it
  runs.** Cigua trains and ships no model of its own, and you can
  [bring your own detector](docs/adr/0079-bring-your-own-detector.md).
- **Not offered:** a model of Cigua's own, paid judges, or the breadth and
  support of a commercial platform.

The [feature map](docs/feature-map.md) lists every feature and the engine
behind it, and the [roadmap](docs/roadmap.md#priorities-maintainer-2026-12-28)
what comes next.

### Quick start

To try the previews from a source build (`make build`):

```sh
hack/demo/start-stack.sh   # Coraza + CRS, Presidio + HF models, mock LLM/MCP, local guards
hack/demo/guard-demo.sh    # prompt injection, PII redaction, command injection, topics
hack/demo/agent-demo.sh    # MCP goal hijack, AgentPolicy, zero trust
./bin/cigua ui --config examples/guard/config   # the console: prints its sign-in link
```

On a new kind cluster, `hack/e2e/quickstart-k8s.sh` installs Envoy Gateway,
Cigua and a mock LLM, then sends an attack that the guard must block. On a
cluster of your own, start with the
[install guide](docs/install.md#on-kubernetes). The [guides](docs/guides/)
cover each preview step by step.

## How Cigua is built

- **One policy.** A `SecurityProfile` and one Rego bundle decide on a laptop,
  in CI and, in the previews, at admission and in the guard
  ([what differs on purpose](docs/one-policy.md)).
- **Parts you can replace.** The core imports only the Go standard library,
  which CI enforces. Scanners and detectors are plugins that run in their
  own process; the two reference scanners are
  [`agent-config-scanner`](plugins/agent-config-scanner) and
  [`pickle-scanner`](plugins/pickle-scanner).
- **Built on what exists.** Where a good open-source project exists, Cigua
  wraps it (OWASP Coraza, Presidio, OPA, Envoy).
- **Standards.** Output as SARIF 2.1.0 and OCSF 1.8; inventory and evidence
  as CycloneDX 1.7 ML-BOM and OSCAL 1.1; mapped to the OWASP Top 10 for LLM
  and for Agentic Applications, MITRE ATLAS, NIST AI RMF, ISO/IEC 42001 and
  the EU AI Act. CI templates for GitHub Actions, GitLab CI, Azure DevOps,
  Jenkins, Bitbucket Pipelines and Tekton.

More: [architecture](docs/architecture.md) · [C4 model](docs/c4-model.md) ·
[threat model](docs/threat-model.md) · [ADRs](docs/adr/) ·
[providers](docs/providers.md) · [integrations](docs/integrations.md).

### Repository layout

<details>
<summary>What each top-level folder holds</summary>

```
contracts/   gRPC plugin contract (Detector, Extractor, TargetAdapter), OCSF profile, pinned standards
catalog/     detection taxonomy, control mappings (OWASP LLM / Agentic, MITRE ATLAS, OCSF, frameworks), LLM provider catalog, the model file formats a scan reports as not read
core/        domain, use cases, ports: standard library only
adapters/    inbound (CLI, ext_proc, Scan API, proxy, operator, events, web console), outbound, presenters
internal/    wiring shared by the binaries; small helpers (standard library; gRPC shutdown drain)
cmd/         cigua, cigua-guard, cigua-operator, cigua-worker, cigua-broker (wiring only)
api/         CRD types (cigua.dev/v1beta1; v1alpha1 served, deprecated)
policies/    Rego bundle; JSON Schemas of typed rule inputs (generated from Go types)
plugins/     reference detector, extractor and scanner plugins (+ optional cloud-guardrails, Tier D)
redteam/     attack library
bench/       Cigua Bench: suites, scorecards, reports, and the numbers behind the results charts
sdk/         Python plugin SDK and framework hooks; generated Scan API clients (Go, TypeScript, Python)
conformance/ plugin conformance kit (detectors, extractors)
console/     Backstage plugin, tabbed (the built-in console lives in adapters/inbound/console)
actions/     GitHub Actions (scan, red-team gate), CI templates (GitLab, Azure DevOps, Jenkins, Bitbucket, Tekton), verified installer
deploy/      Helm chart, gateway, SPIRE, Falco, Custodian, OTel (+ SIEM pipelines), Grafana (Tetragon policies are rendered by `cigua agent containment`)
examples/    sample agent repositories (vulnerable and clean), guard configs, profiles, workflows
hack/        CI gates, the CI change filter (ci-changes.sh), e2e suites, demo, benchmark harnesses (hack/eval), skill indicator feed builder (hack/skill-feed), results chart generator (hack/benchcharts)
.github/     workflows (CI, release, daily threat intel, the skill indicator feed); actions/go: the Go toolchain with one module and build cache per job
docs/        guides, reference (docs/reference: generated by hack/refgen), ADRs, threat model, roadmap, scanner results, known gaps
```

</details>

## Status

Cigua is **pre-1.0**: it is not yet released or production-hardened, and
breaking changes are possible before 1.0. The [roadmap](docs/roadmap.md)
holds every phase with its evidence, and the [changelog](CHANGELOG.md) every
change.

- **Scanner and CI gate:** built and tested. v0.1 is not tagged. It will ship
  the `cigua` command for Linux, macOS and Windows, its two reference
  scanners (agent configuration and model files) and the GitHub Action, as
  signed release archives.
- **Feed of known malicious skills:** the mechanism is built and tested with
  made-up skills ([ADR-0086](docs/adr/0086-skill-indicator-feed.md)). The
  workflow that signs it has not run, no feed is published, and its effect is
  not measured. It will find copies, not new campaigns.
- **Previews:** built and tested from source, with parts open. Some checks
  still wait on an end-to-end run on a cluster, and SIEM pipelines, cloud
  guardrails and cloud posture are tested against fakes.
- **Reviews:** a black-box test on 2026-12-02 found about 70 ways around the
  guard's inspection, all closed and kept as regression tests
  ([ADR-0015](docs/adr/0015-inspect-by-default.md)). A hardening review on
  2026-12-04 found 67 gaps, of which two wait on upstream releases. There has been no
  external audit.

## Documentation

| Area | Pages |
|---|---|
| **Use** | [Install](docs/install.md) · [FAQ](docs/faq.md) · [User guides](docs/guides/): get started, scan in CI, protect an LLM app, secure an agent, red team, inventory and posture, console, compliance evidence, threat intel, sign and verify a model, search findings and decisions, inspect images, documents and audio |
| **Results** | [Scanner results in detail](docs/scanner-results.md) · [Known gaps](docs/known-gaps.md) · [Cigua Bench](docs/bench.md) · [Reports](bench/reports/) |
| **Contribute** | [Developer how-tos](docs/guides/README.md): write a detector plugin in Python or Go, add a detection id, write a posture rule, add an LLM provider, add an alert channel, cut a release, write an ADR · [CONTRIBUTING.md](CONTRIBUTING.md) |
| **Reference** | [Runtime guard](docs/runtime-guard.md) · [Multimodal](docs/multimodal.md) · [Agent security](docs/agent-security.md) · [Credentials](docs/credentials.md) · [Providers](docs/providers.md) · [Integrations](docs/integrations.md) · [Red teaming](docs/red-teaming.md) · [Inventory and posture](docs/inventory-posture.md) · [Threat intel](docs/threat-intel.md) · [Console](docs/console.md) · [Compliance](docs/compliance.md) · [Search](docs/query.md) · Generated: [CLI](docs/reference/cli.md), [server flags](docs/reference/servers.md), [CRDs](docs/reference/crds.md), [detection catalog](docs/reference/detections.md), [Helm values](docs/reference/helm-values.md), [metrics](docs/reference/metrics.md), [plugin contract](docs/reference/plugin-contract.md) |
| **Operate** | [Operations](docs/operations.md) · [Production support profiles](docs/production-support.md) · [Compatibility and upgrades](docs/compatibility.md) · [Test suites](docs/test-suites.md) · [Security self-assessment](docs/security-self-assessment.md) |
| **Design** | [Architecture](docs/architecture.md) · [C4 model](docs/c4-model.md) · [Threat model](docs/threat-model.md) · [ADRs](docs/adr/) · [Security-critical code](docs/security-critical-code.md) · [Review checklist](docs/review-checklist.md) · [Brand](docs/brand.md) |
| **Plans and history** | [Feature map](docs/feature-map.md) · [Roadmap](docs/roadmap.md) · [Changelog](CHANGELOG.md) |

## Contributing

Contributions and design discussions are welcome. The quickest first
contribution is a detector plugin:
[write one in 30 minutes](docs/guides/10-write-a-detector-plugin.md). A
false alarm or a missed detection on a real file is just as useful: the
[issue forms](.github/ISSUE_TEMPLATE/) ask for what is needed to reproduce
it, and [CONTRIBUTING.md](CONTRIBUTING.md#where-to-start) lists where to
start.

```sh
make test-changed   # vet, test and lint only what a change affects
make ci             # the full gate CI runs
make lint           # golangci-lint with the layer rules and gosec
make docs-test      # run every guide end to end and check its output
```

[CONTRIBUTING.md](CONTRIBUTING.md) lists every `make` target, the checklist
for a change and which CI jobs a docs-only change skips. Sign off your
commits (DCO) and follow the [Code of Conduct](CODE_OF_CONDUCT.md).
[GOVERNANCE.md](GOVERNANCE.md) and [MAINTAINERS.md](MAINTAINERS.md) say how
decisions are made and by whom.

## Security

Report vulnerabilities privately, as [SECURITY.md](SECURITY.md) describes;
do not open a public issue. The [threat model](docs/threat-model.md) lists
what Cigua defends against and what it does not, and the
[security self-assessment](docs/security-self-assessment.md) covers the
project's own supply chain.

## License

Cigua is open source under the [Apache License, version 2.0](LICENSE).
Copyright 2026 Ayesha Yege.

- **Use it for anything.** Run it, change it, ship it inside a product or
  offer it as a service, free of charge and without publishing your source.
- **Give credit.** If you distribute Cigua or something built from it, keep
  the copyright notices and include the [`NOTICE`](NOTICE) file, which names
  Cigua and its author, with what you ship. Mark the files you changed.
- **SDKs and plugins** carry the same license, [`sdk/`](sdk/) and the plugin
  that `cigua plugin new` generates included.

The reasons are in [ADR-0095](docs/adr/0095-apache-license-with-attribution.md).
The license does not cover the name Cigua or its logo.

*Cigua* is named after the *cigua palmera* (palmchat), the national bird of
the Dominican Republic. Palmchats live in communities that build one shared
nest in the royal palm. The logo is a royal-palm frond with one perched on it. See the
[brand guide](docs/brand.md).
