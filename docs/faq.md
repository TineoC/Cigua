# Frequently asked questions

Short answers to what people ask first, with links to the details.

## Getting started

### What does Cigua do, in one sentence?

It scans a repository for AI tooling that can run code on your machine (model
files, MCP servers, Agent Skills) and fails the pull request that adds it. The
same engine and policy also inspect what goes into and out of your LLMs and
agents at runtime; that part is a preview.

### What is in v0.1, and what is a preview?

v0.1 is the scanner and the CI gate: the `cigua` command and the GitHub
Action. It is not tagged yet, so today you build from source
([install](install.md)). The runtime guard, agent security, red teaming,
posture and the console work and are tested, but are a preview that runs from
a source build.

### Do I need Kubernetes?

No. The CLI, the CI gate, the local guard and the Scan API run anywhere Go
binaries run. Kubernetes adds production features: the Envoy Gateway
integration, admission control for models, the operator and shared state
across guard replicas. Start with [Get started](guides/01-getting-started.md);
nothing in the first nine guides needs a cluster.

### How long does it take to see value?

About fifteen minutes from clone to findings on your own repository
([Get started](guides/01-getting-started.md)), and fifteen to put the guard
in front of an LLM ([Protect an LLM app](guides/03-protect-an-llm-app.md)).

### Do I have to change my application code?

No, if you route traffic through the guard: point your client's base URL at
it, the same way you'd add a proxy. If you can't add a proxy, call the Scan
API from your code instead. Both are in
[Protect an LLM app](guides/03-protect-an-llm-app.md).

### Which LLM providers and protocols does it support?

OpenAI Chat Completions, Open Responses, Anthropic Messages, Gemini, and any
OpenAI-compatible endpoint, including streamed replies. For agents: the Model
Context Protocol (MCP), Agent2Agent (A2A), Agent Skills and `AGENTS.md`.

## Trust and data

### Does Cigua send my prompts or data anywhere?

Not by default. Inspection happens in your environment, by detectors you run,
and a scan makes no network call. Content leaves your network only when you
turn on something that sends it, such as:

- **The LLM judge for skills**, off by default. `--judge claude` sends the
  text files of each skill it rates, with what looks like a secret redacted,
  and the rules' findings to the Anthropic API
  ([what is sent and what is not](guides/02-scan-in-ci.md#an-opt-in-llm-judge-for-skills)).
- **A profile** that explicitly enables a detector outside your network.

Apart from content, the threat-intel sync sends package names and versions to
OSV.dev when you run it, and downloads lists and feeds you ask for
([how Cigua stays current](threat-intel.md)). The runtime guard also forwards
your traffic to whatever upstream LLM you already call.

### Is it free? Is there a paid version I'll be pushed to?

Cigua is free to run in your own organization, with no account and no usage
limits. Every detection, enforcement point and plugin kind that exists today
is in the open-source project, and the whole platform runs on your own infrastructure.
See the [roadmap](roadmap.md) for what exists today.

Paid offerings are planned beside it, not instead of it: a hosted service,
features for teams and auditors, a faster detection feed, and support
([strategy](strategy.md#commercial-plan)). None exists yet.

### Is Cigua open source? Can I put it in my product?

Yes, and yes. The license is the Apache License, version 2.0
([ADR-0095](adr/0095-apache-license-with-attribution.md)).

- You may run Cigua, change it, ship it inside a product or offer it as a
  service, free of charge and without publishing your source.
- The condition is credit. If you distribute Cigua or something built from
  it, keep the copyright notices, include the `NOTICE` file, which names
  Cigua and its author, and mark the files you changed.
- The SDKs in `sdk/` and the plugins carry the same license.
- The license does not cover the name Cigua or its logo.

### Is it production-ready?

Not yet. Cigua is pre-1.0: it is tested end to end against real Envoy,
Kubernetes and detector plugins, but it is not production-hardened and the
interfaces may change before 1.0. The [roadmap](roadmap.md) shows what is done
with evidence, [known gaps](known-gaps.md) says what does not work yet, and the
[backlog](backlog.md) lists every open defect.

## Detection

### How good is the detection?

It depends on the check, so Cigua measures each one and publishes the numbers,
losses included.

- **Scanners.** Scored beside other open-source scanners on files Cigua was
  not tuned on. Model files and MCP servers are about level with the best of
  them; the Agent Skills check is behind, so do not rely on it alone yet
  ([scanner results](scanner-results.md)).
- **Runtime detectors.** [Cigua Bench](bench.md) scores every detector on
  public datasets, and `cigua coverage` shows for each threat whether it meets
  its target, falls below it, or isn't covered. Some are below target today,
  and are labeled that way.

[Known gaps](known-gaps.md) lists what does not work yet.

### What happens when a detector misses an attack?

For agents, the most important controls don't depend on detection. An
`AgentPolicy` decides which tools an agent may call, and information-flow
control stops content from a tool result or a web page from driving a
data-sending tool call. These are rules, so they hold even with every
detector switched off ([Secure an agent](guides/04-secure-an-agent.md)).

### How much latency does the guard add?

With the rules-based detector (OWASP Coraza), about 17 ms at p95 for a chat
message, at over 1,600 requests per second on one laptop process. ML
detectors on CPU are much slower (hundreds of milliseconds), so serve them on
GPU for production. Measured numbers and the method are in
[operations](operations.md#load-baseline).

### What happens if a detector is down or slow?

Each route has a failure mode. By default, tool calls and tool results fail
closed (blocked) and chat fails open (allowed and flagged). Content the guard
can't read, such as an unknown compression or an oversized body, is refused.
See the [runtime guard reference](runtime-guard.md).

### How does Cigua learn about new vulnerabilities and attacks?

Threat data, such as advisories and malicious-package reports, refreshes
daily with `cigua intel sync`, without upgrading Cigua. Detection logic
improves through upgrades that must pass the Bench quality gate. See
[how Cigua stays current](threat-intel.md).

## Compared to other tools

### How is Cigua different from LLM Guard, NeMo Guardrails or Presidio?

Cigua doesn't replace them; it runs them. Detectors are plugins, so Presidio,
Hugging Face classifiers and the OWASP Coraza rules already run behind the
same policy, and others can be added. What Cigua adds around them:
deterministic agent controls, enforcement at the gateway, in CI and at
admission, public measurement of each detector, and standard outputs.

### How is it different from garak or PyRIT?

garak and PyRIT generate attacks. Cigua's red teaming runs attacks against
your endpoint, scores the risk from 0 to 100, gates pull requests on
regressions, and judges attacks with the same detectors your runtime guard
uses. garak runs as a Cigua scanner plugin
([Red-team your app](guides/05-red-team.md)).

### How is it different from osv-scanner, Trivy or Grype?

Those scan all your dependencies, and you should keep using them. Cigua
covers what they don't see: packages launched from MCP client configs,
poisoned MCP tools, malicious Agent Skills and model files, and AI packages
an assistant tries to install at runtime. Cigua reads their SARIF instead of
competing with them.

### How does it compare to commercial AI security platforms?

It covers the same areas: an AI gateway, runtime protection, agent security,
supply chain, red teaming, posture and compliance evidence. The differences
are that it is open source, runs entirely in your environment, publishes its
detection numbers, and uses open standards (OCSF, SARIF, CycloneDX, OSCAL), so
your findings go to the tools you already have.

## Contributing

### How can I help?

The fastest first contribution is a detector plugin:
[Write a detector plugin](guides/10-write-a-detector-plugin.md) takes about
30 minutes. Reports of a missed attack or a false positive are just as
valuable: [open an issue](https://github.com/Ayege/Cigua/issues). Read
[CONTRIBUTING.md](https://github.com/Ayege/Cigua/blob/main/CONTRIBUTING.md)
first.

### Where do I report a security issue in Cigua itself?

Privately, as described in the
[security policy](https://github.com/Ayege/Cigua/blob/main/SECURITY.md). Don't
open a public issue.
