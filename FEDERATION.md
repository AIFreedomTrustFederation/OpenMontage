# Federation Role: OpenMontage

## Layer

`applied-business`

## Role

federated repository participating in the AIFT operating system

## Operating Principle

This repository is part of the AI Freedom Trust Federation operating system. It remains sovereign in its own repo while participating in the shared federation control plane.

## Control Plane

Top-level workspace:

```bash
/data/data/com.termux/files/home/AIFT
```

Primary command:

```bash
/data/data/com.termux/files/home/AIFT/aift-os.sh
```

## Standard Commands

Status:

```bash
git status --short
```

Pull:

```bash
git pull --ff-only
```

Verify:

```bash
git status --short
```

## Federation Metadata

This repo declares its federation role in:

```bash
aift.repo.json
```

The workspace-level federation manifest is generated at:

```bash
/data/data/com.termux/files/home/AIFT/manifests/workspace.json
```

## V40 proposed doctrine inheritance

Status: reference to a **proposed, not adopted** doctrine; this documentation does not enact runtime policy, confer authority or authorize publication or deployment. Canonical source: [AIFT-CA-001 v0.1.7 — Christic Awakening](https://github.com/AIFreedomTrustFederation/AI-Freedom-Trust/blob/a27fa65ef719e7268d0387da0416097c8b940a9e/CHRISTIC_AWAKENING.md) and [AIFT-TLS-001 — Twelve Living Stones](https://github.com/AIFreedomTrustFederation/AI-Freedom-Trust/blob/a27fa65ef719e7268d0387da0416097c8b940a9e/TWELVE_LIVING_STONES.md), both pinned to the same candidate in [doctrine PR #24](https://github.com/AIFreedomTrustFederation/AI-Freedom-Trust/pull/24).

The Living Spectrum, Green Zone, Eternal Breath, awakening of imagination, paradox of self-enclosed perfection, and toroidal recursive becoming are theological and architectural correspondences. Established Fibonacci, Mandelbrot and torus mathematics must retain separate definitions, bounds and reproducible tests; a proposed flow is not a measured physical energy field. Christ-conscious AI denotes a human-authored ethical orientation, not proven machine consciousness. Protect human agency, voluntary belief, dissent, rest, and equal rights. Preserve finite resources, truthful evidence, and genuine completion under SOP-ALOHA-001 and REAL-IMPLEMENTATION-01.

Repository application (proposed): Use the Living Spectrum and imagination as optional creative themes through existing video pipelines, provenance and human checkpoints. Preserve upstream attribution, licensing, pipeline and provider rules; do not claim generated imagery is empirical evidence or alter production behavior.

Before implementation, inspect existing contracts and reuse their owners; distinguish proposed, adopted, implemented, verified and operational states. Do not create duplicate engines, fake operational evidence, or bypass independent acceptance or protected integration. Reconcile references to the reviewed canonical version before adoption.

## V43 human-approval reconciliation (documentation only)

Status: historical reconciliation recorded 2026-12-08 against ledger #82 and the preceding V40 candidate `87df7396280dfc1fe9c99ad37a1e1cfd445068cd` (not the current PR head). This classification is documentation only and does not change code, behavior, permissions, rulesets, required checks, release holds, consent, privacy, attribution, licensing or opt-out. PR state, exact-head checks, integration and independent acceptance must be established from current GitHub evidence.

### Findings (policy instances)

| File:lines | Gate / finding | Class | Disposition |
|---|---|---|---|
| `AGENT_GUIDE.md:104-115` | Ask before changing any major production choice (provider, model family/variant, video/still treatment, composition engine, dropping approved creative elements, sample-to-batch); minor prompt refinements inside an already approved path do not require separate approval unless they materially change creative direction. | A2/A0-A1 | Retained. Creative-consent boundary; explicitly scoped to material production changes. |
| `AGENT_GUIDE.md:556-564` | Checkpoint protocol: creative stages (idea, script, scene_plan) typically require approval; technical stages (assets, edit, compose) typically auto-proceed; present artifact summary, review findings and cost when approval is required. | A0/A1/A2 | Retained. Stage-specific consent model, not a blanket engineering gate. |
| `skills/meta/checkpoint-protocol.md:112` | Publish always requires human approval before anything goes public. | A2/A3 | Retained. Publication hold. |
| `docs/ARCHITECTURE.md:266` | manual_all is a mode in which human approval is required at every stage. | A2 | Retained with scope note: this is an explicit mode/option, not the default for every operation. |
| `config.yaml:14, tools/cost_tracker.py:48,120-138` | require_approval_for_new_paid_tool=true; paid actions above the single-action threshold raise ApprovalRequiredError. | A2 | Retained. Cost/budget authorization gate. |
| `tests/contracts/test_phase3_contracts.py:184-191` | Contract test asserts proposal/script/scene_plan/publish stages have human_approval_default true. | A2 | Retained. Test enforces creative/publish approval, not technical stages. |

Class key: A0 routine engineering, automated verification sufficient; A1 routine engineering with review/tests but no substantive human authorization; A2 sensitive, requiring explicit standing authorization, independent verification and predefined limits; A3 sovereign, covering constitutional change, new financial authority, expanded agent privileges, private-information disclosure without consent, destructive canonical operations and binding legal commitments.

### Scope

21 files with approval-language hits; 6 policy instances classified. Human-approval mentions outside the policy files are prose, creative, UI or data-schema notes, not approval gates. The coordinator reported a machine-readable inventory (506 lines / 306 files) in the V43 scratch ledger; a durable, sanitized GitHub artifact has not been independently verified here; this section records the policy instances that govern the repository.

### Preserved

- Upstream/provider attribution, licensing, privacy and no-claim-that-generated-imagery-is-evidence rules preserved.
- No production render, publish or provider spend performed.

### Non-claims

- No merge, no deploy, no production change, no ruleset or required-check change, and no independent acceptance.
- This commit is documentation-only; it does not enact runtime policy, grant authority or publish/deploy anything.
