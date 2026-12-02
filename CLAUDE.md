# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Lab repo for the course "Building Agent Infrastructure" (eight modules, one repo, each lab builds on the last). Learners edit declarative config in `config/` and watch behavior change; no lab asks for a Python change. Python 3.11+ (uses `tomllib`), PyYAML is the only dependency, and no provider account is needed.

## Commands

```
./run.sh setup              # check Python version, install PyYAML if missing (run.ps1 on Windows)
./run.sh check              # run all eight module checkers; exit 0 only if every task passes
./run.sh reset              # restore sample_app/ from scripts/seed/ and delete .state/

python3 moduleN/run.py      # show current state of that module's pillar (N = 1..8)
python3 moduleN/check.py    # PASS/TODO per task; names the file to open, never prints the answer
python3 module5/run.py --live              # real model instead of simulate (needs the env var named in config/providers.yaml)
python3 module5/run.py --no-fix            # agent proposes nothing; loop must hit a stop
python3 sample_app/src/test_inventory.py   # the "functional" gate's command, run directly
```

There is no build step, linter or unit-test suite (the maintainer unit tests were removed). The module `check.py` files are the tests; run one module's `check.py` to test a single area. Every lab runs in deterministic simulate mode by default.

## Architecture

The repo has three parts that only make sense together:

- **`substrate/`** is the platform, built once. It is meant to be read, not edited, by learners. It must never name a vendor; vendor, wire format and credential env var are all config (`config/providers.yaml`).
- **`config/`** holds every pillar as a declarative artifact (YAML, TOML, and `.tf` files). This is what labs change.
- **`moduleN/`** holds `run.py`, `check.py` and a README per lab. Both scripts do `sys.path.insert` of the repo root and import `substrate.*` and `scripts.lab`.

`substrate/config.py` is the only place that reads `config/`. YAML uses PyYAML, TOML uses `tomllib`, and `.tf`/`.hcl` files go through `read_tf_locals`, a deliberately small reader for the top-level `locals {}` block (strings, numbers, booleans, flat string lists only; anything else is silently ignored). So `config/*.tf` files are never real Terraform inputs here, and edits to them must stay within those shapes.

### How a request flows

An agent call goes `identity` (SPIFFE-style credential with TTL and entitlements, `identity.py`) then `ToolGateway.call` (`gateway.py`), which checks in order: operation exists in the registry, its backing system is in `enabled_servers` in `mcp-gateway.tf`, the rate limit, then `PolicyEngine.gate` (`policy.py`, three-check gate with Safe/Moderate/Dangerous tiers, classification by rules and never by a model; unlisted operations default to dangerous), then the handler. Model calls go through the separate `ModelGateway` (`models.py`) with per-path routes, data-class limits, fallback and quotas. Every decision is recorded via `observability.py` (traces, metrics, audit), written under `.state/`.

Adding one tool capability therefore touches five files with different owners: `tool-registry.yaml`, `entitlement-map.yaml`, `mcp-gateway.tf`, `permission-tiers.yaml`, `spiffe-ids.yaml`. Adding a whole new path (Module 7, `/oncall-triage`) needs six config files and no Python.

### Governance vs harness

The central design rule (Module 1): governance parameters (identity scope, tier map, policy rules, egress allowlist, budget cap, audit retention) are granted by the platform and a path cannot widen them; harness parameters (context sources, entitled tools used, iteration ceiling, rubric, definition of done) belong to the path owner inside that envelope. Code enforces it, for example `Orchestrator` clamps `cost_budget_usd` in `orchestrator.yaml` to the ceiling in `budget-policy.yaml` and records the clamp in the audit ledger. Preserve this split when changing `substrate/`.

### The two paths

`substrate/paths/pr_review.py` (read-only; ADR 0007 forbids agent merge, enforced by `permission-tiers.yaml`) and `substrate/paths/validate_change.py` (agent proposes, deterministic gates in `config/gates.yaml` verify, loop repeats). The loop lives in `Orchestrator.run_loop` and stops on iteration cap, stall detection or cost budget; `max_hard_stop` is only a lab safety net and is reported as `still-running`, not a design stop. Gate commands (`scripts/scan_secrets.py`, `scripts/check_hot_path.py`, the sample app tests) are exit-code verdicts with no model involved.

### Sample app and reset

`sample_app/` is the service the paths operate on, with seeded defects and ADRs/tickets (PLAT-418 contains a prompt-injection payload used by Module 3/4). `scripts/seed/sample_app/` is the pristine copy that `./run.sh reset` restores over it. If you change anything in `sample_app/`, make the same change in `scripts/seed/sample_app/` or reset will silently revert it.

### Answer key

`answer-key/README.md` and `answer-key/solved/` hold the solutions for every lab. `solved/config` mirrors `config/`, so keep its filenames in step with `config/`. When helping someone work through a lab, do not read or reveal it unless asked, since learners are told to try first. `check.py` hints must keep naming the file without giving the answer.

## Conventions

- `scripts/lab.py` provides `Checker` (`task(n, name, ok, hint)` then `report()`, returning exit code 0 or 1) and the print helpers (`header`, `section`, `kv`, `bullet`) shared by every `run.py` and `check.py`. New modules and checks should use them.
- `.state/` and `*.prom` are generated runtime output and gitignored. `.env`, `*.pem` and `*.key` are gitignored because the gateway brokers credentials and nothing in the repo should hold one.
- `README.md` is the course overview; `REFERENCES.md` maps each pillar to its source (course textbook is *Thinking in Platforms*).
