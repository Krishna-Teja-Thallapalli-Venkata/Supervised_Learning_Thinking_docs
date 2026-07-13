# Intelligent System Design Summary

## Problem
SDV middleware stacks (Eclipse S-CORE, Kanto, Chariott, Kuksa) scatter service dependencies across configs in multiple formats. Engineers spend 80–100 hours per bring-up cycle manually tracing missing bindings, port conflicts, and version mismatches. Config bugs that slip through cause failed on-vehicle tests ($4,000–8,000 per failure).

## Domain
Generic open-source SDV middleware (primarily Eclipse S-CORE).
**Users**: SDV engineers doing Yocto/QEMU bring-up + config validation.
**Scope**: Pre-deploy CI gate AND runtime bring-up diagnostic.

---
## Layer 1 — Data
### Input Sources (Static, CI-time)
- S-CORE Bazel BUILD / MODULE.bazel (Starlark) ← PRIMARY for S-CORE
- Kanto container manifests (JSON)
- Kuksa databroker configs (YAML + .proto)
- Chariott provider metadata (JSON)
- docker-compose.yaml, systemd .service, Yocto .bb/.bbappend
- README.md (LLM extraction for implicit deps)

### Input Sources (Dynamic, Runtime Bring-up)
- journalctl, systemctl status, kanto-cm list
- Container/databroker/Chariott logs
- Port scan (ss -tlnp)

### Key Features (The 5 That Matter Most)
1. `service_name`
2. `required_services` (depends_on)
3. `exposed_ports` (host + container)
4. `required_version` vs `provided_version`
5. `endpoint` (host:port string — localhost detection)

### Data Gaps to Close (Feedback Loop)
- `issue_confirmed` (was it a real bug?)
- `root_cause_match` (did it cause the bring-up failure?)
- `time_to_resolve_hours`
- `llm_suggestion_helpful`

### Known Data Quality Issues
- Naming inconsistency across repos (kuksa vs kuksa-databroker vs databroker) → canonical-name map required
- Implicit deps via env vars (KUKSA_ADDR) → LLM extraction layer
- 4 different version-string formats → version normalizer required
- Bazel BUILD files are Starlark, NOT YAML ← biggest parser gap
- Configs split across repos → multi-repo scanning required

### Time Windows
CI-time (minutes) + Bring-up (seconds-to-minutes). Both loops designed; CI-time is primary for the 14-hour demo.

---
## Layer 2 — Prediction
### Model Output
Structured issue list (NOT a boolean classifier). Each issue:
```
{type, severity, confidence (0–1), source_service, target_service, evidence, source_files, time_window, suggested_fix (filled L4)}
```

### Prediction Approach
Rule engine (deterministic detection) + LLM (extraction of hidden deps from messy configs + fix text generation). The LLM does NOT prioritize and does NOT decide severity.

### Loss Function Alignment
**Objective**: Reduce 80–100 hr manual debugging + prevent on-vehicle test failures.
- **High recall** on High-severity types (never miss a missing-service or version mismatch)
- **Lower precision** acceptable on Low-severity types
- **LLM confidence score** is the false-positive control (suppresses low-confidence Low issues from blocking CI)

### "Good Enough" Threshold (Business Metric)
1. Detects all 4 critical issue types on demo workspace (zero FN)
2. < 2 false positives per 50-service workspace
3. LLM suggestions specific enough to act without re-reading config
4. Full scan + graph + issues rendered in < 30 seconds

---
## Layer 3 — Decision
### Policy
5 tiers based on severity × confidence + EV math.

| Tier | Severity | Confidence | Action |
|------|----------|------------|--------|
| T1   | High     | ≥ 0.02     | DISPLAY + FIX + BLOCK CI |
| T2   | High     | < 0.02     | DISPLAY + FIX (manual review) |
| T3   | Medium   | ≥ 0.20     | DISPLAY + FIX + BLOCK CI |
| T4   | Medium   | < 0.20     | DISPLAY + FIX (manual review) |
| T5   | Low      | Any        | DISPLAY ONLY (no LLM call) |

### EV Thresholds (Break-Even Analysis)
- **High block**: P(real) > 0.02 (cost $100 FP block vs $5,000 prevented)
- **Medium block**: P(real) > 0.20 (cost $100 FP block vs $500 prevented)
- **Low block**: NEVER (cost $100 > $50 value — always loses money)

### LLM Role
Generates fix **text** only. NEVER decides to block. Confidence is computed from **evidence provenance**, NOT from the LLM self-reporting.

### Confidence Provenance Table
| Source                  | Confidence |
|-------------------------|------------|
| explicit_config_field   | 1.00       |
| env_var_pattern         | 0.85       |
| source_code_inference   | 0.70       |
| docs_inference          | 0.50       |
| naming_pattern          | 0.30       |
| multi_signal_boost      | +0.15 (cap 0.95) |

---
## Layer 4 — Action
### Execution Surfaces
CI pipeline (GitHub Actions) + Web UI (React)

### Tier-Specific Actions
- **T1**: RED node + issue row + AI panel (auto-expanded) + CI BLOCK
  - LLM generates concrete fix instruction (1–3 sentences, copy-pasteable)
  - SLA: < 30s total (5s rule + 24s LLM for 12 issues)
  - Volume: ~2–6 per scan

- **T2**: AMBER node + "Review required" badge + AI panel
  - NO CI block. Manual confirm/reject buttons feed Layer 5
  - Volume: ~0–1 per scan

- **T3**: ORANGE node + issue row + AI panel + CI BLOCK
  - Same LLM prompt as T1
  - Example (port conflict): "Change telemetry-service.yaml ports[0].host_port from 55555 to 55556. Kuksa-databroker already claims 55555."
  - Volume: ~2–6 per scan

- **T4**: LIGHT-ORANGE node + "Low confidence — review" badge + AI panel
  - NO CI block. Manual confirm/reject buttons feed Layer 5
  - Volume: ~2–8 per scan

- **T5**: GRAY node + collapsed row + "Hide Low" toggle
  - NO LLM call (skipped — marginal EV, adds latency)
  - NO CI block. NO feedback tracking
  - Volume: ~2–10 per scan

### LLM Prompt Skeleton
```
"You are an SDV middleware configuration expert for Eclipse S-CORE.
Issue: {type}, Source: {source}, Target: {target},
Evidence: {evidence}, Known services: {service_list}.
Generate a concrete fix instruction: file + field + new value.
One alternative if first is not applicable. No preamble."
```

### CI Block
- 15 lines of GitHub Actions YAML
- Fallback (template-based suggestions) built FIRST to ensure the block fires even if the LLM API is down
- **Rule engine (not LLM)** is the source of truth for the block decision

### Key Audit
**NO tier asks the LLM to decide. LLM = pen. Policy = mind.**

---
## Layer 5 — Feedback
### Logging
`sdv_graphiq_issue_log` table (~25 fields across 4 groups)
- **Core issue fields**: type, severity, confidence, tier, evidence
- **CI-time feedback**: pr_id, pr_merged, override_used, issue_confirmed, time_to_resolve_hours, fix_applied_diff
- **Bring-up feedback**: bringup_session_id, runtime_log_correlated, root_cause_match, bringup_resolved, time_to_bringup_fix_hours
- **Outcome metrics**: estimated_cost_prevented, actual_engineer_hours_saved, fp_cost_incurred

### Retraining (3 Levels)
1. **Rule engine** — DRIFT-BASED:
   - FP rate > 30% per rule type → tighten rule
   - FN discovery > 2x/2 weeks → add new rule pattern
   - Root-cause mismatch > 50% → downgrade severity

2. **Confidence weights** — MONTHLY:
   - Recalibrate provenance→confidence map against actual FP rates from last 200 confirmed issues

3. **LLM fine-tuning** — QUARTERLY (Phase 2 only):
   - Need 500 confirmed issue + accepted-suggestion pairs
   - LoRA/QLoRA on StarCoder2-7B or Qwen2.5-Coder-7B
   - Fine-tune for **fix text generation only**, NOT detection/confidence

### Ownership
- **PREDICT**: SDV-GraphIQ maintainer (tools engineer)
- **DECIDE**: Integration tech lead (separation of powers; threshold changes require PR + review with EV justification)
- **ACT**: DevOps (CI integration) + maintainer (LLM endpoint)
- **OBSERVE**: Maintainer (builds confirm/reject) + engineers (click them)
- **UPDATE**: Maintainer deploys + tech lead signs off (two-person rule)

### Drift Signals (Domain-Specific)
1. **Manifest format drift**: Parser fails to read new S-CORE schema
   - Detector: parse-failure spike OR services-per-workspace drop

2. **Naming convention drift**: Canonical-name map goes stale
   - Detector: "Missing service" FP rate spikes

3. **Version-schema drift**: Non-semver strings silently pass
   - Detector: version-mismatch count drops to ~0 across all workspaces (suspicious)

### Catastrophic Failure Mode
**False-calm**: A "0 issues — clean" report when the parser has drifted is **worse** than 50 false positives because it removes engineer vigilance. Parse failures are **T1 issues** (loud), NEVER silent skips.

---
## What Makes This Agentic
The system closes **TWO loops**

### Loop 1 (CI-Time)
Config commit → analyzer scans → issues detected → policy tiers assigned → CI blocks or proceeds → PR merged or rejected → issue_confirmed logged → confidence weights retuned monthly → rules tightened/loosened → next scan is smarter.

### Loop 2 (Bring-Up Runtime)
QEMU boot fails → engineer runs bring-up diagnostic → tool correlates runtime logs with static issues → root_cause_match identified → engineer applies fix → bring-up succeeds → bringup_resolved logged → root-cause-prone issue types get severity boosts → next bring-up diagnostic prioritizes them.

**Without Layer 5**, SDV-GraphIQ is a static lint checker. **With Layer 5**, it learns which issues actually cause failures and prioritizes them — the tool gets smarter every bring-up cycle.

The policy thresholds can be updated as cost structures change (e.g., if on-vehicle test costs rise to $15K, the High break-even drops from 0.02 to 0.007 — block even more aggressively).

---
## Hackathon Build Priority
1. Sample configs (the 4 demo issues — these are your test cases)
2. Parser + rule engine (Layers 1–2 — deterministic detection first)
3. Severity matrix + confidence provenance (Layer 2 Part C)
4. Policy tier assignment in backend (Layer 3 — the 5-tier logic is ~30 lines of Python)
5. Graph API + issues API (Layer 4 — Actions E + A)
6. React Flow graph + issues table + AI panel (Layer 4 — UI)
7. CI block GitHub Action (Layer 4 — Action B)
8. Feedback schema + confirm/reject buttons (Layer 5 — minimum viable loop, even if just a SQLite table for the demo)
9. Demo polish + pitch

### Skip for 14 Hours
- LLM fine-tuning (Phase 2)
- Neo4j (NetworkX is enough)
- Bring-up log correlation runtime (design it in the pitch, mock it in the demo)
- Multi-repo Git scanning (use fixed sample workspace)

---
The full 5-layer agentic system design for **SDV-GraphIQ** is complete. The design document above specifies every layer, threshold, action, and feedback loop needed to build a tool that goes beyond "I built a model" to "I deployed a system that closes the loop."