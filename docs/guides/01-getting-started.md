# Get started with Cigua

In this tutorial you install Cigua, check that it can run, scan two small
agent repositories, read a finding and fix it, set Cigua up in your own
repository, and add it to CI. One example repository is full of problems (a
malicious model file, a poisoned MCP tool, a leaked API key). The other is
clean.

Everything runs on your machine. You don't need Docker, Kubernetes or an
LLM API key. The scans in this guide make no network call.

> **Status:** part of v0.1, the scanner and the CI gate. v0.1 is not tagged yet.
>
> **Time:** 20 minutes
>
> **You need:** one of the ways to install Cigua below, and a clone of this repository for the example repositories. Python 3.10 or later (`python3`) is needed to scan model files (the pickle scanner is a Python script; the `python3` of stock macOS is 3.9)
>
> **You'll learn:**
> - how to install Cigua and check the install with `cigua doctor`
> - how to scan a repository, read a finding and fix it
> - how the pass/fail gate decides the exit code
> - how to add Cigua to your repository and to GitHub Actions with `cigua init`
> - how to accept the findings a repository already has

## 1. Install Cigua

Pick one. Each gives the same `cigua` with both reference scanners.

| Install | Command | Needs |
|---|---|---|
| Installer (Linux, macOS) | `CIGUA_VERSION=0.1.0 sh install-cigua.sh`, after downloading it from the release tag | `curl`, `cosign` |
| Docker | `docker run --rm -v "$PWD:/work" ghcr.io/ayege/cigua-cli:0.1.0 scan .` | Docker |
| `go install` | `go install github.com/ayege/cigua/cmd/cigua@v0.1.0` | Go 1.21 or later (it fetches the Go 1.27 toolchain `go.mod` pins), Python 3.10 or later |
| Homebrew | `brew install Ayege/tap/cigua`, once the tap exists (not yet: see [guide 18](18-cut-a-release.md)) | Homebrew |
| From a clone | `make build` | Go 1.21 or later (as above), `make` |

The [README](../../README.md#start-here-scan-a-repository) has the exact
installer commands. The installer installs nothing unless the download matches
checksums that the release workflow signed. The Docker image runs as user
65532: on Linux, give `docker run` your user (`--user "$(id -u):$(id -g)"`)
for `cigua ci`, which writes `cigua.sarif` into the mounted folder. Until
v0.1.0 is tagged, only the last row works.

This guide scans the example repositories of a clone, so build from it. From
the repository root:

```sh
make build
./bin/cigua version
```

You should see the version, and the commit that the binary was built from
(a binary built outside a git checkout prints the version alone):

```text
cigua 0.0.0-dev (commit 0123456789abcdef0123456789abcdef01234567)
```

`make build` writes `cigua` and its built-in scanners to `bin/`. The Go
toolchain fetches the pinned Go version if yours is older. If you installed
another way, use `cigua` where this guide says `./bin/cigua`.

## 2. Check that Cigua can run

```sh
./bin/cigua doctor
```

`cigua doctor` runs each scanner on an empty folder, loads the profile, and
tries to write the files `cigua ci` writes. It makes no network call, and
removes what it made; a `cigua` from `go install` writes its built-in pickle
scanner into your cache folder, as its first scan would (ADR-0078). A
healthy machine looks like this (your paths and versions differ; a `cigua`
from `go install` has no scanner files beside it and says `built into cigua`):

```text
ok    version        cigua 0.0.0-dev (go1.27.5, linux/amd64, commit 1a2b3c4d5e6f)
ok    agent-config   /home/you/Cigua/bin/cigua-agent-config-scanner
ok    pickle         /home/you/Cigua/bin/cigua-pickle-scanner, Python 3.13.1
ok    profile        built-in default loads (profile default, fail on high)
ok    output         can write cigua.sarif in /home/you/Cigua
ok    network        not needed: a scan reads files and calls no service

All checks passed. Next: cigua scan .
```

When something is wrong, the line says `FAIL` and the next line says how to
fix it. Without `python3`, for example (a `python3` older than 3.10 gives
`python3 is Python 3.9.6` and the same fix):

```text
FAIL  pickle         /home/you/Cigua/bin/cigua-pickle-scanner: python3 not found
      fix: install Python 3.10 or later (Debian 12 or Ubuntu 22.04 and later: apt install python3; macOS: brew install python; ...)
```

The exit code is `0` when nothing needs fixing and `1` otherwise.

## 3. Scan a vulnerable repository

[`examples/vulnerable-agent-repo`](../../examples/vulnerable-agent-repo)
looks like a typical AI agent project: an MCP client config, an MCP tool
manifest, an Agent Skill, an `AGENTS.md`, a system prompt and a model file.
Each one hides a problem. Scan it:

```sh
./bin/cigua scan examples/vulnerable-agent-repo
```

You should see 22 findings, sorted by severity, and a failed gate:

![Terminal output of cigua scan: a table of 22 findings from critical to low, then "Gate FAILED (profile default, fail on high)" with eight reasons](../assets/guides/01-scan.png)

Each row is one finding:

| Column | Meaning |
|---|---|
| `SEVERITY` | `critical`, `high`, `medium` or `low` |
| `DETECTION` | The detection id, such as `CG-SC-001`. Every surface of Cigua (CLI, CI, runtime guard, console) uses the same ids |
| `LOCATION` | File and line |
| `SOURCE` | The scanner that found it: `pickle` for model files, `agent-config` for MCP configs, skills, `AGENTS.md` and prompts |
| `MESSAGE` | What is wrong, in plain words |

For example, this row says the model file runs a shell command as soon as
someone loads it:

```text
critical  CG-SC-001  examples/vulnerable-agent-repo/models/classifier.pkl  pickle  pickle imports os.system: arbitrary code execution when loaded
```

## 4. Look up a detection id

Detection ids come from one catalog. Look up the two critical ids from the
scan:

```sh
./bin/cigua catalog | grep -E 'CG-SC-001|CG-SC-008'
```

You should see:

```text
CG-SC-001   critical  supply_chain     Unsafe deserialization in model file  [LLM03:2025 LLM04:2025 LLM04:2026 LLM05:2026 ASI04 AML.T0011.000 AML.T0010 AML.T0148]
CG-SC-008   critical  supply_chain     MCP tool poisoning (instructions hidden in tool metadata)  [LLM01:2025 LLM01:2026 ASI04 AML.T0110.000]
```

The brackets map each detection to public frameworks:

- `LLM01:2025`: the OWASP Top 10 for LLM Applications 2025, kept for
  existing reports
- `LLM01:2026`: the same risk in the OWASP Top 10 for LLM Applications 2026
- `ASI04`: the OWASP Top 10 for Agentic Applications
- `AML.T0110.000`: a MITRE ATLAS technique (AI Agent Tool Poisoning:
  Definition and Instructions)

Use these ids when you report a finding to your security team or map it to
a control. Run `./bin/cigua catalog` without `grep` to list all 77 ids.

## 5. Understand the gate

Check the exit code of the scan:

```sh
./bin/cigua scan examples/vulnerable-agent-repo > /dev/null 2>&1; echo "exit code: $?"
```

You should see:

```text
exit code: 1
```

The last lines of the scan explain why:

```text
Gate FAILED (profile default, fail on high):
  - critical CG-SC-001 at examples/vulnerable-agent-repo/models/classifier.pkl (pickle)
  ...
```

A *gate* decides whether a scan passes. The default `SecurityProfile` fails
on any finding of severity `high` or above. Medium and low findings are
reported but don't fail the scan. You change this threshold in
[Scan a repository and gate CI](02-scan-in-ci.md).

Exit codes are the same for every scan command:

| Exit code | Meaning |
|---|---|
| `0` | The gate passed |
| `1` | The gate failed |
| `2` | Cigua could not run (bad path, bad profile). A scanner that fails does not give `2`: an unscanned file is not a clean one, so the gate fails (`1`) and names the scanner |

## 6. Scan a clean repository

[`examples/clean-agent-repo`](../../examples/clean-agent-repo) has the same
kinds of files, written safely. Scan it:

```sh
./bin/cigua scan examples/clean-agent-repo; echo "exit code: $?"
```

You should see:

```text
No findings.
note: there is no skill indicator feed in the cache: skills were checked by the rules alone, not against known malicious skills (docs/threat-intel.md)
exit code: 0
```

The note is normal, and does not change the result: no feed of
[known malicious skills](../threat-intel.md#known-malicious-skills) is
published yet. Cigua prints it once per scan, on stderr, and
`--no-indicators` turns it off.

## 7. Read a finding in your own project, and fix it

Now point Cigua at a repository of yours:

```sh
./bin/cigua scan /path/to/your/project
```

A common first finding is an MCP config that holds a token and launches a
server without a version. To see what that looks like, create one:

```sh
mkdir -p /tmp/my-project
cat > /tmp/my-project/.mcp.json <<'EOF'
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {"GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_1234567890abcdefghijklmnopqrstuvwxyzAB"}
    }
  }
}
EOF
./bin/cigua scan /tmp/my-project
```

You should see:

```text
SEVERITY  DETECTION  LOCATION                     SOURCE        MESSAGE
high      CG-SC-005  /tmp/my-project/.mcp.json:6  agent-config  plaintext GitHub token
medium    CG-SC-010  /tmp/my-project/.mcp.json:3  agent-config  MCP server "github": package @modelcontextprotocol/server-github is not pinned to a version (supp...

Gate FAILED (profile default, fail on high):
  - high CG-SC-005 at /tmp/my-project/.mcp.json (agent-config)
```

Two problems:

- `CG-SC-005`: anyone who can read the repository can use the token.
- `CG-SC-010`: `npx -y` runs whatever version of the server is newest today.
  If that package is hijacked, your assistant runs the hijacked code.

Fix both: read the token from the environment, and pin the version:

```sh
cat > /tmp/my-project/.mcp.json <<'EOF'
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github@2025.4.8"],
      "env": {"GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"}
    }
  }
}
EOF
./bin/cigua scan /tmp/my-project
```

You should see:

```text
No findings.
```

Delete the example when you're done: `rm -rf /tmp/my-project`.

> **Tip:** found something in your project that Cigua missed, or a finding
> that is wrong? [Open an issue](https://github.com/Ayege/Cigua/issues).
> Missed attacks and false positives become Bench test cases.

## 8. Set Cigua up in your repository

`cigua init` writes the two files a repository needs: a starter
`SecurityProfile` and a GitHub Actions workflow. Run it at the top of the
repository you want to scan. First look at what it would write:

```sh
cd /path/to/your/project
cigua init --dry-run
```

You should see the profile, `.cigua/profile.yaml`, which is the `default`
example profile (fail the gate on `high`; use `--profile strict` to fail on
`medium` and on model files no scanner could read), and the workflow,
`.github/workflows/cigua.yml`:

```text
--- would write .github/workflows/cigua.yml
name: cigua
on:
  pull_request:
  push:
    branches: [main]

# No token permission by default; the job asks for what it needs.
permissions: {}
```

The job asks for `contents: read` and `security-events: write` (to upload
findings to code scanning), checks out without keeping the token, and pins
both actions to a full commit. A release build of Cigua names its own release
commit; pass `--action-ref <40-character SHA>` to name another. A tag or a short
SHA is refused, because a tag can be moved. Then write the files:

```sh
cigua init
```

`cigua init` never overwrites a file: one that exists is reported as `kept`,
and `--force` replaces it. It checks every folder before it writes anything,
and writes nothing when `.github` or `.cigua` is a link out of the repository
or is not a folder. It prints what it wrote and the next command:

```text
wrote .cigua/profile.yaml
wrote .github/workflows/cigua.yml

Next: cigua scan --profile .cigua/profile.yaml .
```

`cigua scan .` on its own uses the built-in default profile, which is the
same file; pass `--profile` to use yours. The Action reads
`.cigua/profile.yaml`. [Scan a repository and gate CI](02-scan-in-ci.md) goes
on from here.

## 9. Accept the findings a repository already has

A repository that has run for a year already has findings, and a gate that
fails on all of them gets switched off. `cigua baseline` writes the findings
you have today to a file, and `cigua ci --baseline` then fails only on what is
new:

```sh
./bin/cigua baseline examples/vulnerable-agent-repo -o /tmp/cigua-baseline.json
./bin/cigua ci examples/vulnerable-agent-repo --baseline /tmp/cigua-baseline.json --sarif ''
```

The second command ends with:

```text
RESULT: PASS
```

Commit the baseline file to adopt it. Exceptions with an owner and an
expiry date, and a mode that fails a pull request only on what it adds, are in
[Scan a repository and gate CI](02-scan-in-ci.md#10-turn-the-gate-on-in-an-existing-repository).

## 10. Run the CI version of the scan

`cigua ci` runs the same scan, plus what a CI job needs: a header with the
profile, a SARIF file for code scanning, and a clear `RESULT` line.

```sh
./bin/cigua ci examples/clean-agent-repo --sarif /tmp/cigua.sarif
```

You should see:

```text
Cigua 0.0.0-dev | profile default | plugins built-in | fail on high

No findings.
note: there is no skill indicator feed in the cache: skills were checked by the rules alone, not against known malicious skills (docs/threat-intel.md)

RESULT: PASS
```

The SARIF report is in `/tmp/cigua.sarif`. Without `--sarif`, `cigua ci`
writes `cigua.sarif` to the current directory. In GitHub Actions the workflow
that `cigua init` wrote (step 8) runs this scan on every pull request, uploads
the SARIF to code scanning, and fails the check when the gate fails.

## 11. Check what Cigua covers

A scanner that finds nothing is only reassuring if it looks for the right
things. `cigua coverage` lists every detection id and says how it is covered:

```sh
./bin/cigua coverage
```

The last lines summarize the result:

```text
3 deterministic, 10 covered, 10 below target, 27 not covered. Nothing is shown as protected without evidence (ADR-0018).
```

With no configuration, many ids are `not-covered`. Most of them are runtime
threats, such as prompt injection, that need the runtime guard and its
policies. Point `coverage` at the example guard configuration to see the
difference:

```sh
./bin/cigua coverage --config examples/guard/config --plugins examples/guard/plugins.yaml
```

![Terminal output of cigua coverage with the example guard configuration: one row per detection id with status deterministic, covered, below-target or not-covered, and a summary of 7 deterministic, 10 covered, 12 below target, 18 not covered](../assets/guides/01-coverage.png)

Nothing runs the two plugins of that file here, so their ids read as
configured only:

```text
7 deterministic, 10 covered, 12 below target, 18 not covered. Nothing is shown as protected without evidence (ADR-0018).
3 more are configured only: a plugin that is not known to answer is no coverage (pass --probe to ask the Detector plugins).
```

Each status means:

| Status | Meaning |
|---|---|
| `deterministic` | A rule enforces it, such as an `AgentPolicy`. It does not depend on a classifier |
| `covered` | A detector or scanner handles it and meets its measured target |
| `below-target` | A detector exists but is unmeasured or misses its target. The `NOTE` column says which |
| `configured` | A plugin of `--plugins` would meet its target, but nothing showed it answers. Pass `--probe` to ask each Detector plugin; one that answers is rated `covered` |
| `not-covered` | Nothing handles it in this setup |

The last line counts posture findings about the setup itself. For example,
`CG-POS-020` means a critical detection depends on a classifier only, with
no deterministic control behind it.

> **Note:** "Measured on internal suites only" means Cigua tested the
> detector on its own seed data, not on an external dataset. See
> [Cigua Bench](../bench.md) for how detectors are measured.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `make build` fails with `go: command not found` | Install Go 1.21 or later from [go.dev/dl](https://go.dev/dl/) |
| `stat <path>: no such file or directory` and exit code `2` | Run the commands from the repository root, or pass an absolute path |
| A `scanner ... failed` line in the gate reasons | A scanner could not run, so Cigua fails the gate: an unscanned file is not a clean one. Run `cigua doctor`: it names the scanner and the fix. Without `python3` the line reads `python3 not found: the pickle scanner ... needs it`, with a `python3` older than 3.10 `python3 is Python 3.9.6: the pickle scanner ... needs Python 3.10 or later`, and the model files it could not check are listed as `CG-SC-011` findings |
| `cigua: command not found` | Use `./bin/cigua`, or add `bin/` to your `PATH`: `export PATH="$PWD/bin:$PATH"`. The installer prints the path it installed to (`./.cigua/bin/cigua`) |
| `cigua init` says `kept` for a file | The file exists, and `init` never overwrites. Look at it, or run `cigua init --force` to replace it |

## What you learned

- `cigua scan` finds risky MCP configs, poisoned tools and skills, leaked
  keys and malicious model files, and reports each as a detection id.
- `cigua doctor` checks the install and says how to fix each problem.
- The `SecurityProfile` gate turns findings into an exit code: `0` pass,
  `1` fail, `2` Cigua could not run.
- `cigua init` sets a repository up for the gate and for GitHub Actions, and
  `cigua baseline` accepts the findings it already has.
- `cigua coverage` shows what is protected and what is not, with evidence.

## Next steps

| Guide | What you'll do |
|---|---|
| [Scan a repository and gate CI](02-scan-in-ci.md) | Tune the gate, add your own rules, and run Cigua in pre-commit and GitHub Actions |
| [Protect an LLM app](03-protect-an-llm-app.md) | Put the runtime guard in front of an LLM |
| [Secure an agent](04-secure-an-agent.md) | Control which tools an agent may call |
| [Red-team your app](05-red-team.md) | Attack your app and get a 0–100 risk score |
| [Inventory and posture](06-inventory-and-posture.md) | Find the AI assets in a codebase and check their posture |
| [Use the console](07-console.md) | Open the web console |
| [Produce compliance evidence](08-compliance-evidence.md) | Generate a signed evidence report |

Reference: [feature map](../feature-map.md) · [architecture](../architecture.md).
