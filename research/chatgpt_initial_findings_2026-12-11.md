# Nortel research memo — self-mutation and authorized compute

**Prepared by:** ChatGPT (research lead)  
**Date:** 2026-12-11  
**Status:** Independent preliminary research; Gemini and Claude reviews pending  
**Scope:** Research only. No implementation or cloud provisioning is authorized by this memo.

## 1. Executive assessment

Nortel's self-mutation goal is technically plausible in a restricted and testable sense. There is published work demonstrating agents that modify their own prompts, tools, skills, or source-code scaffold and evaluate resulting variants. This does **not** establish that arbitrary autonomous self-rewrites will reliably improve general intelligence, that recursive self-improvement will accelerate without limit, or that the agent can train a better foundation model merely by editing its own code.

The strongest design is a staged evolution system:

1. Learn verified experiences and reusable skills from task outcomes.
2. Generate and refine task-specific tools and workflows in isolated sandboxes.
3. Propose source-code mutations on separate versioned candidate branches.
4. Evaluate each candidate with independent tests and held-out tasks; preserve an archive of successful and interesting variants.
5. Promote only after hard reliability/security gates; require human approval for core-code and permission-boundary changes during early releases.
6. Explore model-adapter fine-tuning separately, with its own dataset, compute budget and evaluation/rollback pipeline.

**Key distinction:** Nortel can continuously observe outcomes, discover improvement opportunities and run experiments when resources are available. It should not continuously overwrite its live executable. "Continuous improvement" should mean an event-driven, ongoing candidate-generation and evidence loop, with production promotion occurring only after validation.

**Compute conclusion:** A few-MB agent runtime can coexist with a separate local model; a full advanced offline model will not fit in a few MB. Free internet compute can opportunistically help, but free tiers are quota-limited, volatile and often prohibit unattended/background or distributed workloads. Free infrastructure is not a defensible foundation for guaranteed 24/7 self-mutation.

## 2. What the research demonstrates

### 2.1 Darwin Gödel Machine (DGM), May 2025

Paper: https://arxiv.org/abs/2505.22954

DGM repeatedly modifies its coding-agent implementation, evaluates candidates on coding benchmarks and stores variants in an archive. The archive matters: the system can branch from prior variants rather than always mutating only the latest candidate. The paper reports SWE-bench improvement from 20% to 50% and Polyglot from 14.2% to 30.7% in its experimental setup.

Important limits:
- The demonstrated work focuses on the **agent scaffold and tools**, not on autonomously training a new foundation model.
- The paper explicitly says the pretrained foundation models are frozen; rewriting training scripts or training a new foundation model is discussed as future work.
- The authors use sandboxing and human oversight and warn that benchmark-only optimization can introduce vulnerabilities or misaligned behaviour.
- The paper reports substantial compute/API cost; a later paper cites roughly USD 22,000 for a DGM SWE-bench run. This is not a cheap, free-compute recipe.

Primary evidence: Sections 1, 5 and 6 of the paper, especially https://arxiv.org/abs/2505.22954.

### 2.2 A Self-Improving Coding Agent (SICA), April 2025

Paper: https://arxiv.org/abs/2504.15228

SICA demonstrates an LLM coding agent editing its own orchestration code and evaluating candidate versions. The paper reports improvement from 17% to 53% on a random subset of SWE-bench Verified, with gains on other coding evaluations. The result is specific to the chosen agent, model, benchmark subset and evaluation setup; it is evidence that source-code self-editing can work in a narrow software-engineering setting, not proof of general recursive self-improvement.

### 2.3 Live-SWE-agent, November 2025

Paper: https://arxiv.org/abs/2511.13646

This work moves evolution into task execution. The agent starts with a minimal scaffold and can create, revise and execute task-relevant tools while solving repository issues. The authors report 75.4% on SWE-bench Verified and 45.8% on SWE-Bench Pro in their setup.

A particularly useful design insight is to let the agent improve its **tooling** before it rewrites the entire core. The paper says its first step focuses primarily on tool creation; it does not demonstrate unconstrained rewriting of the entire running agent or automatic foundation-model weight training.

### 2.4 Socratic-SWE, June 2026

Paper: https://arxiv.org/abs/2606.07412

Socratic-SWE turns historical problem-solving traces into structured skills, uses these to construct targeted tasks, validates candidate tasks through execution, and iterates. This supports the idea that Nortel's task traces can become a feedback source for skill and curriculum evolution. Its reported scores are benchmark-specific and should be independently reproduced before being used as Nortel targets.

### 2.5 Verified Experience and Shared Skills / S-Code, December 4, 2026

Preprint: https://arxiv.org/abs/2612.07455  
Project: https://al2wang.github.io/s-code/  
Source repository: https://github.com/al2wang/s-code

This is the most recent directly relevant work found in this research pass (published December 4, 2026). It proposes self-evolution through verified, short reusable Experiences and Skills while **keeping model weights and agent code fixed**. In the reported workflow, an experience becomes a candidate when a check fails, a repair is made, and the check then passes. A shared skill is published only after two evaluators other than its publisher provide qualifying results.

The authors report +10.6 and +12.0 percentage-point success improvements on recurring tasks at two call budgets, with 22–23% fewer model calls per solved task. These are the paper's own experimental results, not a guarantee for Nortel.

This is a strong candidate for Nortel's first learning layer because it separates learning from source-code mutation and makes evidence, ownership, approval and reuse explicit. It also highlights risks from sensitive data, instruction injection and vulnerable community skills.

### 2.6 Promptbreeder, ICML 2024

Paper: https://proceedings.mlr.press/v235/fernando24a.html

Promptbreeder evolves task prompts and the mutation prompts used to improve them. It is useful for prompt-level evolution, but prompt fitness must be measured on held-out tasks to avoid overfitting.

### 2.7 Recent survey, August 2026

Paper: https://arxiv.org/abs/2608.03392

The survey organises self-evolving coding agents by what changes: framework, memory, skills/tools, model-side components, and workflows/collaboration. It stresses that evaluation must include correctness, maintainability, robustness, safety, cost and generalisation—not only short benchmark pass rates.

## 3. Proposed Nortel evolution architecture

Use distinct planes so that the component proposing mutations is not also the only component deciding whether they are safe.

### A. Stable control plane

Owns:
- Stable release selection and immutable baseline identifiers.
- Permission checks and capability grants.
- Resource quotas and spending limits.
- Candidate isolation and artifact provenance.
- Evaluation orchestration and promotion/rollback policy.
- Audit log and emergency stop.

In early versions this plane must not be autonomously self-modifiable. Changes to the trust boundary, verifier, resource broker, identity/credential handling or approval policy require human review.

### B. Evolution plane

Owns:
- Experience extraction from successful and failed task trajectories.
- Skill and prompt proposals.
- Tool and workflow generation.
- Candidate source-code patches.
- Variant lineage and experiment metadata.
- Candidate evaluation requests.

The evolution plane can propose changes; it cannot bypass the control plane.

### C. Evidence and evaluation plane

Owns:
- Frozen test harness and protected regression suite.
- Held-out task sets not visible to the mutation generator.
- Security and permission tests.
- Reliability and recovery tests.
- Runtime, memory, latency and cost measurements.
- Candidate-vs-baseline comparison.

Gemini and Claude may review patches and reason about failure modes, but LLM review is supplementary evidence, not proof. Passing tests, reproducible builds, static analysis, security scans and owner review remain distinct checks.

### D. Resource broker

Owns:
- An allowlisted catalogue of providers and their current documented terms.
- Per-provider account authorization and least-privilege tokens.
- Availability and eligibility checks.
- Job class, resource estimate, quotas and maximum cost.
- Submission, expiry, cancellation and artifact retrieval.
- Offline fallback.

The mutation agent should not possess cloud-account owner credentials. The broker should expose only narrow, pre-authorized job operations. Each remote job should be short-lived, logged, budgeted and cancellable.

## 4. Self-mutation lifecycle

1. **Observe:** Record task outcomes, failed checks, regressions, latency, resource use and explicit feedback.
2. **Diagnose:** Identify a recurring failure or measurable opportunity; cite the source evidence.
3. **Hypothesise:** Write one testable change proposal with an expected benefit and possible regressions.
4. **Generate candidate:** Create a new Git branch/worktree from a frozen known-good commit. Never edit the live executable.
5. **Sandbox:** Build and run candidate code under a low-privilege, isolated environment with bounded CPU, memory, disk, wall time and process count. Default to no network egress; allowlist only the minimum dependencies or endpoints required.
6. **Verify:** Run the protected suite, new regression test, security checks, static analysis, reproducible build, task benchmark and independent held-out evaluation.
7. **Compare:** Compare against the frozen champion on paired tasks. Check generalisation, maintainability, latency, memory, cost and safety as well as task success.
8. **Select:** Keep accepted candidates and selected exploratory variants in a lineage archive. Reject or quarantine failures. Do not overwrite the best known version because a newer mutation exists.
9. **Promote:** In the first Nortel releases, source-code changes require human approval and a reviewed PR. Low-risk memory/skill changes may follow a separate, evidence-backed policy.
10. **Canary and rollback:** Deploy an approved candidate to a small, reversible scope; monitor for regressions; automatically revert on hard-gate failure.

### Mutation levels and initial autonomy

| Mutation surface | Initial policy | Longer-term possibility |
|---|---|---|
| Episodic records | Automatic capture with provenance | Automatic |
| Semantic memories | Candidate, then evidence/approval policy | Scoped automatic promotion |
| Skills | Candidate + execution tests + review | Auto-promote low-risk skills after repeated wins |
| Prompts/configuration | Candidate variants + held-out evaluation | Bounded automatic selection |
| Tool adapters | Generate in sandbox; explicit permission manifest | Limited auto-promotion after strong proof |
| Agent source code | Candidate branch + independent CI + human review | Policy-bounded automation for low-risk changes |
| Trust boundary / verifier / permissions / secrets | Immutable to self-mutation in early versions | Human-controlled only |
| LoRA/model adapters | Separate training and evaluation pipeline | Promote adapter only after independent tests |
| Base model weights | Not an initial Nortel self-mutation feature | Separate research programme with significant compute/data controls |
| Deployment/infra | User-authorized only | Narrow pre-approved job broker; never arbitrary cloud provisioning |

"Continuous" should apply to observation, learning candidates and opportunity discovery. Source-code promotion should be gated. This avoids instability from applying multiple live mutations before the prior mutation has been properly evaluated.

## 5. Candidate selection and evaluation

Use **hard gates plus multi-objective ranking**, not a single score that can trade away safety for benchmark performance.

### Hard rejection gates

Reject a candidate if any of the following occurs:
- A critical security, privacy or permission test regresses.
- It bypasses approval, audit, resource quota or emergency-stop controls.
- A required test did not actually execute or the result is not traceable.
- A protected test harness or benchmark has been modified by the candidate.
- A reproducible build or provenance check fails.
- It cannot restore the known-good version.
- It introduces an unapproved external side effect or secret exposure.

### Ranking dimensions after hard gates pass

- Held-out task success and generalisation.
- Regression rate on established tasks.
- Robustness to malformed input and prompt injection.
- Maintainability and patch complexity.
- CPU/RAM/VRAM and storage consumption.
- Wall-clock latency and API/token cost.
- Recovery and reproducibility.

Use a separate hidden/held-out set, rotating test cases, paired candidate/champion runs and independent test owners. Store the model version, prompt version, seed where applicable, commit SHA, dependency lockfile, hardware/backend, test IDs, logs and metrics for every run.

SWE-bench Verified provides a human-validated set of 500 software-engineering tasks (https://www.swebench.com/verified), but Nortel must also maintain its own tests and held-out tasks; a public benchmark alone is not enough. The agent must never be able to edit the authoritative evaluation harness or inspect all hidden evaluation examples.

## 6. Free and low-cost compute: current findings

**Access date: 2026-12-11.** Provider terms and quotas can change; verify them at the time each job is submitted. Free compute is optional acceleration, not Nortel's permanent runtime.

| Provider | What is useful | Important limits / suitability |
|---|---|---|
| GitHub Actions | Standard GitHub-hosted runners are free for public repositories. Official runner docs list standard Linux runners with 4 CPUs and 16 GB RAM. Good for tests, builds, lint, security checks and candidate evaluation. | Ephemeral CI jobs, not persistent servers; standard public runners are CPU-oriented and not GPU training machines. Use public-repo CI as Nortel's initial free validation backbone. |
| GitHub Codespaces | Personal GitHub Free accounts currently include 120 compute hours and 15 GB-month storage. Useful for human development/research. | Monthly quota, usage restrictions and idle timeout; not a free 24/7 server. |
| Google Colab | Free interactive notebooks can provide GPU/TPU access. Useful for explicitly interactive experiments and small benchmark runs. | Resources are dynamic, non-guaranteed and not unlimited; free sessions can last up to 12 hours. The official FAQ prohibits remote control/SSH-style usage, distributed-computing workers and workarounds such as multiple accounts or containerization. Do not use Colab free as Nortel's autonomous background worker/server. |
| Kaggle Notebooks | Official docs describe free GPU and TPU notebook options (including P100 and TPU v3-8 in the current help page). Useful for interactive, queued research experiments. | GPU availability is limited and can queue. Notebook service is not a guaranteed persistent server. Verify current quotas and Terms before each use. |
| Hugging Face Spaces | Useful for demos and hosted model/application experiments. Docs list CPU Basic at 2 vCPU / 16 GB RAM / 50 GB non-persistent disk; some GPU resources are paid or granted selectively. | Product/plan eligibility differs: docs note CPU Basic has no hourly charge but compute Spaces may require a paid plan, while static Spaces are free. Storage is not persistent by default. Do not assume a free Space is general-purpose worker infrastructure. |
| Oracle Cloud Always Free | Official documentation lists limited AMD micro instances and Ampere A1 compute allowance equivalent to up to 2 OCPUs and 12 GB memory under the monthly free allocation. Could be considered for an explicitly authorized lightweight service or coordinator. | Capacity can be unavailable in a region; idle Always Free instances may be reclaimed if utilisation remains below Oracle's published thresholds over a seven-day period. Not a reliable free GPU pool and not guaranteed permanent compute. |

Primary provider sources:
- GitHub Actions billing: https://docs.github.com/en/actions/concepts/billing-and-usage
- GitHub-hosted runners: https://docs.github.com/en/actions/reference/runners/github-hosted-runners
- Codespaces free quotas: https://docs.github.com/en/codespaces/troubleshooting/troubleshooting-included-usage
- Google Colab FAQ and restrictions: https://research.google.com/colaboratory/faq.html
- Google Colab Terms: https://research.google.com/colaboratory/tos_v6.html
- Kaggle Notebooks: https://www.kaggle.com/docs/notebooks
- Hugging Face Spaces: https://huggingface.co/docs/hub/spaces-overview
- Hugging Face GPU Spaces: https://huggingface.co/docs/hub/spaces-gpus
- Oracle Always Free: https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm

### Recommended compute policy

1. Use GitHub Actions on the public Nortel repository first for repeatable CPU CI and test runs.
2. Use Colab or Kaggle only for user-authorized interactive notebook experiments within their terms. Do not attempt to turn them into unattended distributed workers or persistent servers.
3. Consider Oracle Always Free only after the project owner explicitly authorizes the account, region, identity and service; keep resource quotas and reclamation in mind.
4. Use Hugging Face Spaces for demos or approved app hosting, not as the presumed training/worker substrate.
5. Add provider adapters only when a real experiment requires them. No automatic account creation, account farming, quota evasion, synthetic activity to defeat idle timeouts, use of another person's resources, or spending without explicit approval.
6. Save only approved experiment artifacts and logs to owner-controlled storage; do not upload private conversation memory, secrets or unrelated source data by default.
7. A provider outage, quota exhaustion or account suspension must simply postpone optional experiments. Local/offline agent operation must remain intact.

## 7. Threat model and necessary controls

| Threat | Control |
|---|---|
| Candidate deletes or weakens tests | Read-only, external protected test harness; hidden tests; immutable evaluator |
| Benchmark overfitting / reward hacking | Held-out tasks, rotating tests, multiple independent metrics, canary |
| Malicious instruction in repo/docs/skills | Treat repository content and retrieved skills as untrusted data; no privilege escalation from text |
| Secret exfiltration | Candidate sandbox receives no production secrets; deny network by default; redact logs |
| Dependency/supply-chain compromise | Pinned dependencies, hashes, allowlisted registries, SBOM and vulnerability scanning |
| Candidate escape or host compromise | VM/container isolation appropriate to threat; non-root user, no host socket/mounts, strict resource/process limits |
| Mutation loop / runaway compute | Max generations, wall-clock, token/API, CPU-hour and storage quotas; global kill switch |
| Free-tier abuse or unexpected billing | Explicit provider allowlist, account authorization, spending cap (default zero), provider terms check before submission |
| Corrupted memory / skill poisoning | Provenance, candidate status, scoped retrieval, approval and expiry/versioning |
| Evaluator collusion or shared blind spots | Different evaluator model/provider where useful, deterministic tests, human review, independent holdout |
| Bad candidate promoted | Stable champion, canary, atomic rollback, immutable release artifact and incident log |

A separate reviewer model is useful for finding missing tests and reasoning about patch consequences, but it is not a security boundary. The evaluator must not share the mutator's unrestricted filesystem/network capabilities.

## 8. Recommended MVP

### MVP-0: Evidence-backed learning without source-code self-editing
- Local/offline task execution.
- Record task trace and test outcomes.
- Distil verified repair experiences into candidate skills.
- Promote only after explicit validation and scoped approval.
- Keep model weights and agent source code fixed.
- Use GitHub Actions public runners for CI.

This is consistent with the recent S-Code direction and gives Nortel measurable learning before introducing code mutation.

### MVP-1: Tool and workflow evolution
- Let the agent write a temporary tool in a sandbox.
- Test tool against held-out examples and permission checks.
- Keep it task-scoped or candidate-only until validated.
- Never grant it credentials or unrestricted network access.

### MVP-2: Source-code mutation
- Candidate branches from immutable baseline.
- Isolated candidate build/test sandbox.
- Independent code review and CI.
- Archive variants and experiment lineage.
- Human approval for every source-code promotion at first.

### MVP-3: Model adaptation
- Curate task data from verified traces.
- Train a separate LoRA/PEFT adapter only on an explicitly authorized compute budget.
- Keep base model immutable.
- Evaluate on held-out task and safety sets; reject regression.
- Do not assume fine-tuning automatically improves reasoning or general capability.

## 9. Proposed go/no-go gates

Before source-code self-mutation can be enabled:
- All mutation candidates run outside the live process in a sandbox.
- The mutation worker has no access to production secrets or unrestricted host filesystem.
- The protected evaluator cannot be modified by the candidate.
- Every candidate is reproducible from a recorded commit and locked environment.
- Every critical test is proven to execute; false-green scenarios are tested.
- A known-good candidate can be restored after crash, corrupt artifact or failed canary.
- Candidate success is measured against held-out tasks and the stable baseline.
- Security/permission regressions are hard vetoes, not score trade-offs.
- A human can stop mutations and revoke remote compute access immediately.

Suggested initial release policy: allow verified experience/skill promotion only under a narrow policy; require human approval for tool capability expansion, source-code mutations, model adapters and all permission/credential changes.

## 10. Open questions for Gemini and Claude to challenge

1. Should Nortel use a DGM-like small archive of variants, or begin with a simpler champion/challenger model?
2. Which source-code modules, if any, can be mutable while keeping a separate trusted policy/verifier plane?
3. Can a low-cost local model reliably propose and evaluate changes, or will remote reasoning become the dominant cost?
4. What is the minimum useful benchmark portfolio for agent-level self-improvement without overfitting?
5. Which free providers permit Nortel's exact intended workload, not just interactive notebook use?
6. What can safely be promoted automatically in the first release?
7. How can we measure whether Nortel's overall capability improves, rather than merely becoming better at its own internal tests?

## 11. Initial recommendation

Adopt a two-speed system:

- **Fast loop:** continuously collect evidence, retrieve prior lessons, propose or refine skills/tools, and run inexpensive local checks.
- **Slow loop:** periodically create source-code/model candidates, test them with protected evaluation and authorized compute, and promote only after the full release gate.

This provides genuine self-improvement and eventual self-mutation without making the live agent its own unchecked administrator.

Gemini's architecture report and Claude's red-team report are pending. This memo is preliminary and must be revised after their independent reviews.
