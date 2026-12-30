---
hide:
  - navigation
  - toc
---

# Cigua

**Catch poisoned AI tooling before it merges.**

Cigua scans a repository for the AI tooling that can run code on your
machine: model files that execute when loaded, MCP servers that launch more
than they should, and malicious Agent Skills. One offline command gates the
pull request, and its SARIF goes to GitHub code scanning. Open source
(Apache-2.0), no account, and by default nothing leaves your machine.

[Get started in 15 minutes](guides/01-getting-started.md){ .md-button .md-button--primary }
[See the results](scanner-results.md){ .md-button }
[Read the FAQ](faq.md){ .md-button }

![cigua ci on examples/vulnerable-agent-repo: 22 findings and RESULT: FAIL](assets/scan.png)

<sub>Real output: `cigua ci` on [examples/vulnerable-agent-repo](../examples/vulnerable-agent-repo/).</sub>

!!! note "Pre-1.0, built from source"

    v0.1 is not tagged yet, so today you build Cigua from source. v0.1 is
    the scanner and the CI gate: the `cigua` command and the GitHub Action.
    The runtime guard, agent security, red teaming, posture and the console
    work and are tested, but are a preview. The [roadmap](roadmap.md) says
    what is done, and [known gaps](known-gaps.md) says what is not.

## What Cigua checks

| It reads | It looks for |
|---|---|
| Model files | Code that runs when the file is loaded |
| MCP configurations | Servers that launch more than they should, such as a download piped into a shell, and poisoned tool descriptions |
| Agent Skills and `AGENTS.md` | Malicious instructions and scripts |
| All of the above | Secrets |

By default the scan is offline: it reads files and calls no service. The
opt-in `--judge claude` sends the text of skills to the Anthropic API
([what is sent](guides/02-scan-in-ci.md#an-opt-in-llm-judge-for-skills)).

## Scan your own project

You need Go 1.21 or later, `git` and `make`. Scanning model files also needs
Python 3.10 or later as `python3`.

```sh
git clone https://github.com/Ayege/Cigua && cd Cigua
make build
./bin/cigua scan /path/to/your/project
```

The exit code is `0` when the gate passes, `1` when it fails and `2` when
Cigua could not run. No findings? Run
`./bin/cigua scan examples/vulnerable-agent-repo` to see what a bad day looks
like.

Next: [install Cigua properly](install.md), then
[gate pull requests in CI](guides/02-scan-in-ci.md).

## How good is it?

Cigua is scored beside other open-source scanners on files it was not tuned
on, and the losses are published too. As of 2026-12-29:

- **Model files.** Cigua catches about as many malicious model repositories
  as modelscan (52 of 56 new ones, against 55, then 28 of 28 each) and more
  than picklescan (44 and 25). It raises more false alarms than either: 0.4%
  of the newest safe files, against 0.1% and none.
- **MCP servers.** Level with Cisco's mcp-scanner on poisoned tool
  descriptions, with far fewer false alarms on genuine servers. Both miss
  attacks that are worded freely.
- **Agent Skills.** On a fourth look at one benchmark's held-out half, Cigua
  catches 66% of generated malicious skills, more than Cisco's skill-scanner
  (50%) and agent-audit (55.5%), and half of the attacks written only as
  instructions. It flags the fewest safe skills. These figures are of the
  rules of fix round 4. Round 5 removed six exemptions that only helped the
  benchmark (safe skills flagged on the development half: 101 of 1,962, 55
  before), and the held-out half was not scored with its rules. Of 559
  published skills from 60 repositories no rule had seen, 25 fail the gate
  (4.5%), 14 of them false alarms (2.5%). Where the
  harm is in code it is ahead of Cisco (71% against 65%) and behind
  agent-audit (79%). It is behind Cisco on skills from the wild (55.5%
  against 63%), and far behind on a second benchmark measured with earlier rules
  (5%). Do not rely on the skill check alone yet.

Every run, with versions, settings and intervals, is in
[scanner results](scanner-results.md). What Cigua does not do yet is in
[known gaps](known-gaps.md).

## Beyond the scanner (preview)

The scanner and the CI gate are the release. The repository also holds
previews for LLM applications and agents: they work and are tested, run from
a source build, and are not release artifacts.

![The Cigua guard blocking a prompt injection, redacting personal data and letting clean traffic through](assets/guard.gif)

<sub>Real output: the guard in front of an LLM, with the OWASP Coraza rules, Presidio and Hugging Face detectors.</sub>

<div class="grid cards" markdown>

-   **An LLM application**

    ---

    Put the guard in front of your LLM: no code change, only a new base URL.
    Block injection and jailbreaks, redact personal data, stop data
    exfiltration.

    [Protect an LLM app](guides/03-protect-an-llm-app.md) ·
    [Red-team it](guides/05-red-team.md)

-   **Agents and MCP tools**

    ---

    Decide which tools an agent may call, with which arguments. Hold risky
    calls for a human, stop a hijacked agent with one command.

    [Secure an agent](guides/04-secure-an-agent.md) ·
    [Agent security reference](agent-security.md)

-   **Your AI supply chain**

    ---

    Fail pull requests that add a poisoned MCP server, a malicious skill or
    model file, or a hijacked AI package.

    [Scan in CI](guides/02-scan-in-ci.md) ·
    [Keep threat intel current](guides/09-keep-threat-intel-current.md)

-   **Previews beyond the scanner**

    ---

    Inventory every model, agent and MCP server. Decide approvals in the
    console. Produce signed compliance evidence.

    [Inventory and posture](guides/06-inventory-and-posture.md) ·
    [Console](guides/07-console.md) ·
    [Compliance](guides/08-compliance-evidence.md)

</div>

## Why Cigua

**Enforcement that holds when detection misses.** Classifiers miss attacks.
Cigua's most important agent controls are rules, not guesses: with the
default flow settings, a value from a tool result or a web page can't fill a
data-sending tool call, even with every detector switched off. An argument
the policy exempts, such as an e-mail body sent to a recipient the user
named, can carry text an injection wrote
([agent security](agent-security.md)).

**Detection measured in public.** Every detector is a plugin, scored on public
datasets by [Cigua Bench](bench.md). The scorecards are published, including
the numbers that fall short.

**Gaps shown per detection.** `cigua coverage` shows, for every threat,
whether a rule, a measured detector or nothing covers it. No detection shows
green without evidence. A scan lists the files of a known model format that no
scanner read (`CG-SC-011`, low, failing in the strict profile), so a model in a
format Cigua does not read no longer passes without a word. It also names the
programs of coding-assistant hooks that it did not read (`CG-SC-015`, low).

**Built on what you already trust.** Cigua wraps proven open-source projects
(OWASP Coraza, Presidio, garak, Envoy, OPA) instead of reinventing them, and
speaks the standards your tools read: OCSF, SARIF, CycloneDX and OpenTelemetry.

## Runs where you are

| Where | How | Kubernetes needed? |
|---|---|---|
| Your laptop | The `cigua` CLI, pre-commit hooks, a local guard for AI coding assistants | No |
| CI | `cigua ci` and a GitHub Action: SARIF to code scanning, a pass/fail gate | No |
| In front of an LLM | The guard as a reverse proxy, or the Scan API from your code | No |
| Production | Envoy Gateway integration, admission control, operator, console (Helm) | Yes |

Works with OpenAI, Anthropic, Gemini and any OpenAI-compatible API, the Model
Context Protocol (MCP) and Agent2Agent (A2A).

## Project status

Cigua is **pre-1.0** and not yet production-hardened. Every phase and its
evidence is on the [roadmap](roadmap.md), and what does not work yet is in
[known gaps](known-gaps.md). Expect breaking changes before 1.0.

## Join in

- **Write a detector plugin in 30 minutes:**
  [the plugin guide](guides/10-write-a-detector-plugin.md). One plugin is a
  complete first contribution.
- Read [how to contribute](https://github.com/Ayege/Cigua/blob/main/CONTRIBUTING.md)
  and the [Code of Conduct](https://github.com/Ayege/Cigua/blob/main/CODE_OF_CONDUCT.md).
- Found a bug or have an idea? [Open an issue](https://github.com/Ayege/Cigua/issues).
- Found a vulnerability? Report it privately, as described in the
  [security policy](https://github.com/Ayege/Cigua/blob/main/SECURITY.md).
