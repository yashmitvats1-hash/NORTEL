# Nortel combined research review — Gemini + Claude revisions

**Date:** 2026-12-12  
**Coordinator:** ChatGPT  
**Status:** Research synthesis; no implementation or deployment authorized by this document  
**Owner requirements:** unattended continuous self-improvement, including self-mutation of source code; optional use of legitimate free/authorized hosted compute; offline-capable local operation; external security controls.

## 1. Executive verdict

The revised reports converge on the right project direction:

- Nortel must be able to improve itself continuously, including eventually modifying its own source code.
- It must be allowed to run unattended; safety must come from independent, enforceable controls rather than continuous human observation.
- Authorized free hosting is in scope. A VM or hosting product intentionally offered to the account owner is a legitimate resource when used under the provider's terms. It is not inherently a privacy violation.
- The first useful mutation architecture should be Champion vs Challenger, not a 16-variant evolutionary archive.
- Candidate code must not control the supervisor, evaluator, policy, credentials, resource broker, signing keys or emergency-stop mechanism.
- Ordinary, allowlisted non-trust-root changes can eventually be auto-promoted after independent, statistically credible, reproducible gates pass. Changes that expand privilege or alter the trust root remain owner-controlled.

**Overall recommendation:** proceed with a research-approved architecture for an unattended, externally supervised self-evolving agent. Do not reduce Nortel to skills-only learning. Do not enable unrestricted self-modification before the evaluator and isolation guarantees have been demonstrated.

The research does not establish recursively accelerating general intelligence. It does support narrower forms of continuous agent improvement: verified experiences, skills, tools, prompts, workflows and, in some experiments, source-code changes to coding-agent scaffolds.

## 2. Report-by-report assessment

### Gemini's revised contribution

Strong points:
1. Correctly incorporated the owner's intent: unattended source-code mutation and automatic promotion are design goals, not prohibited features.
2. Improved its original architecture by moving from a 16-lineage HGM-style archive to a simpler Champion/Challenger loop with an append-only lineage ledger.
3. Proposes a pull-based release path: the mutator emits a content-hashed artifact; the supervisor pulls, checks and signs it; a frozen updater verifies the signature before activating it.
4. Separates supervisor, runtime/mutator, candidate sandbox, evaluator and artifact/lineage storage.
5. Adds a tiered auto-promotion contract and periodic drift checks against a human-approved baseline.
6. Replaces blanket privacy objections with a public/operational-private/secret data classification.
7. Distinguishes persistent VMs from PaaS, serverless, CI runners, notebook services and static hosting.

Qualifications:
- The six-category provider table is useful, but several claims need live account/terms checks before design decisions are frozen. Mark provider statements as verified only where official terms were actually checked; mark third-party reports and unclear product rules as unverified.
- The proposed five-domain multi-cloud topology is a target architecture, not an MVP. It is too many independent services and provider-specific failure modes to implement at once.
- A private object store is appropriate for hidden tests and lineage artifacts, but R2 is storage, not a secure evaluator or compute host.
- A serverless evaluator must not simply execute attacker-controlled candidate code in the evaluator's own privileged process. It must launch a separate sandbox and retain test data outside the candidate's readable filesystem.
- Its suggested auto-promotion thresholds (e.g. 100 held-out tasks, 100% seeded security-fault detection, 95% general-fault detection, 24-hour canary) are proposals, not experimentally justified universal thresholds. Calibrate them using baseline noise and a power analysis.
- The report's stated $0 topology is conditional, not guaranteed. Some products use credits rather than hard spending stops; some budgets do not cover fixed VM/storage charges.

### Claude's revised contribution

Strong points:
1. Updated its stance to accept unattended source-code mutation and promotion of allowlisted source modules after the gates are proven.
2. Identifies the need for a signed, pull-based release process, a dead-man lease, and provider-enforced network egress restrictions.
3. Correctly stresses poisoned benchmarks, answer-key leakage through Git history, test tampering, and evaluator collusion.
4. Requires the evaluator canaries to be re-run every cycle, not treated as a one-time qualification.
5. Requires a matched-compute baseline, pass@1 uplift, staged rollout, and a cumulative drift check against the last human-approved baseline.
6. Recommends a freeze of automatic promotion after a rollback or canary miss until the cause is reviewed.

Qualifications:
- Claude's earlier "only two persistent free VMs" conclusion needs updating. Fly.io launched a new $5/month usage-credit Free plan on 2026-11-23 that allows an always-on small Machine; it switches to Pay As You Go after the allowance, so it is credit-backed rather than a hard $0 cap.
- The revised report's main security direction is sound, but the attached revised Markdown was not exposed as readable text by the GitHub issue API in this review session. I reviewed Claude's revised recommendations from its connected session summary, plus its prior detailed report and cross-review. A line-by-line review of the revised attachment remains pending until the full document is committed as a repository file.

## 3. Combined Nortel architecture

Use separate trust domains, but do not require one cloud provider or VM per component on day one.

### Domain A — Independent Supervisor / Control Plane

Responsibilities:
- Owns the promotion policy, resource limits, safety leases, signing keys, emergency stop and release ledger.
- Stores the known-good champion pointer and immutable last-human-approved baseline.
- Validates candidate provenance and allowed file paths.
- Receives signed evaluator results.
- Signs approved release manifests.
- Can revoke job credentials, deny lease renewal, stop a VM and roll back without Nortel's cooperation.

The mutator never receives signing keys, cloud owner credentials, GitHub write tokens, or permission to change the supervisor.

### Domain B — Nortel Runtime and Mutation Proposer

Responsibilities:
- Runs the live champion.
- Observes performance and records task outcomes.
- Diagnoses recurring failures.
- Proposes one atomic change at a time.
- Generates a candidate diff from a frozen champion SHA.
- Publishes the content-hashed candidate bundle for the supervisor to pull.

The runtime may read its own source, memory and skills. It cannot push directly into the supervisor, evaluator or production-release store.

### Domain C — Disposable Candidate Sandbox

Responsibilities:
- Builds and executes the candidate.
- Uses a fresh, history-free source checkout.
- Runs as a non-root identity with CPU, memory, disk, process and wall-clock caps.
- Has no cloud credentials, signing keys, production memory, SSH keys or raw API keys.
- Has network egress denied at the provider firewall/hypervisor level by default.
- Is destroyed after the job; only the declared output artifact and logs are retained.

VM-class isolation or an equivalent managed sandbox is recommended for arbitrary generated code. A container alone should not be treated as a hard boundary against hostile code.

Google Cloud Run Sandboxes may be worth testing as a lower-cost execution option: official docs describe isolated execution for untrusted/AI-generated code, read-only root filesystem, no inherited host environment/secrets/metadata credentials, and egress blocked by default. However, the feature is Preview/Pre-GA and shares the host instance's CPU and memory, so it should be evaluated as an option—not assumed to be the final security boundary.

### Domain D — Independent Evaluator

Responsibilities:
- Owns the protected security, privacy, permission and regression suites.
- Holds the private/rotating test data.
- Applies a candidate patch to a pristine checkout and launches it in a separate sandbox.
- Compares Champion and Challenger on paired tasks and equal compute budgets.
- Runs seeded-fault canaries every promotion cycle.
- Signs the executed test IDs, exit codes, runtimes and verdict outside the candidate's reach.

The evaluator's test files and secrets must never be mounted readably into the candidate process. Use a controller/worker arrangement: the evaluator orchestrates test cases and communicates only the minimum required stimuli/results to the isolated candidate worker.

### Domain E — Private Artifact and Lineage Store

Stores:
- Signed candidate bundles and release manifests.
- Immutable champion and rollback builds.
- Build attestations, SBOMs and dependency lockfiles.
- Private test corpus and evaluator configuration.
- Append-only mutation history.

The public NORTEL repository can contain source code, architecture documents and public CI results. It must not contain sealed tests, private memory fixtures, cloud credentials or signing secrets.

## 4. Mutation lifecycle

1. **Observe:** collect task outcomes, failures, latency, resource use and user feedback.
2. **Diagnose:** identify recurring failure patterns using evidence, not unverified self-reports.
3. **Select the lowest-risk mutation layer:** prefer a skill or tool improvement over a core-runtime rewrite when both solve the same issue.
4. **Generate one candidate:** base it on a frozen champion SHA and record the exact diff, model, prompt, parent and rationale.
5. **Pre-screen:** supervisor checks path allowlists, forbidden files, static security patterns, dependency changes, diff size and resource budgets.
6. **Build reproducibly:** pinned dependencies and hashes; no unreviewed install scripts; ideally two independent builds for source-code releases.
7. **Execute in isolation:** candidate runs in a disposable VM-class sandbox with no secrets or default network egress.
8. **Evaluate independently:** paired Champion/Challenger tests, held-out tasks, equal inference/sampling/tool budgets, non-evolvable security suite and seeded faults.
9. **Promote or reject:** only the supervisor can issue a signed release. Rejection retains failure evidence but cannot modify the champion.
10. **Canary and monitor:** one change at a time, a bounded canary soak, and a cumulative comparison against the last human-approved baseline.
11. **Rollback:** automatically restore the previous signed champion if a hard gate or canary fails. Freeze further automatic promotion until the supervisor re-establishes evaluator integrity.

This is continuous unattended experimentation, not live self-overwriting. The agent can propose and test changes at any time; production changes are atomic and evidence-gated.

## 5. Autonomy and promotion policy

| Tier | Mutable surface | Unattended policy |
|---|---|---|
| 0 | Telemetry, append-only episodic traces | Automatic capture; always treated as untrusted data, never as instructions |
| 1 | Memory summaries, verified skills, prompt templates, routing configuration | Auto-promote after provenance, replay/held-out tests, scope checks, regression checks and rollback are demonstrated |
| 2 | Task-scoped tools, adapters and workflows that add no new OS/network/API privileges | Auto-promote after sandbox tests, static analysis, deterministic interface checks and execution evidence pass |
| 3 | Allowlisted non-TCB runtime source modules | May auto-promote after the full mature release gate, staged canary and periodic drift check are proven reliable |
| 4 | New dependencies, new network domains, new tools/permissions, new cloud/provider access, identity changes, model adapters | Nortel may prepare proposals and evidence; owner approval required |
| 5 | Supervisor, evaluator, security policy, signing keys, secret handling, resource broker, kill switch, hidden-test authority | Outside self-mutation; only a separate owner-controlled signed release may change them |
| 6 | Base model weights, account creation, infrastructure provisioning and spend increases | Separate research/owner-approved process; never unrestricted autonomous action |

Human supervision is not needed for routine Tier 0–3 work once their gates have been validated. Human approval is retained for trust-root changes and expansion of privileges, not every routine code improvement.

## 6. Mandatory release gates

A source-code candidate may auto-promote only when all applicable conditions hold:

- Candidate diff is confined to explicitly allowlisted non-TCB paths.
- Protected tests, evaluator, workflows, policies and signing components were not modified.
- The full required test list is independently attested as actually executed.
- Reproducible build and provenance checks pass.
- No critical security, privacy, permission, credential, network-egress or resource-policy regression occurs.
- Evaluator canaries detect seeded bad changes in the current cycle. If the evaluator fails a canary, automatic promotion stops.
- Candidate beats the incumbent Champion on held-out pass@1 under a matched compute/inference/tool budget, with a statistically meaningful improvement and no unacceptable regressions.
- Candidate has an atomic rollback path, a bounded canary and post-promotion health check.
- Periodic cumulative drift comparison against the human-approved baseline remains within policy.

Important: numeric thresholds are not yet frozen. The proposed N>=100 tasks, 95% confidence interval lower bound >0, 24-hour canary, and seeded-fault rates need empirical calibration. A pass@1 improvement on a tiny or contaminated sample is not proof of net improvement.

## 7. Corrected free-hosting and compute assessment

The correct distinction is between persistent VMs, credit-backed persistent compute, serverless/ephemeral sandboxes, CI runners, notebooks and static hosting.

| Provider/product | Current evidence | Nortel role |
|---|---|---|
| Oracle Cloud Always Free | Official docs show up to two E2.1.Micro AMD VMs and 1,500 OCPU-hours / 9,000 GB-hours monthly for A1 (2 OCPU / 12 GB equivalent). Idle instances can be reclaimed after seven days if CPU p95, network, and (A1) memory stay below published thresholds. Capacity is region-dependent. | Strong persistent runtime candidate; all critical state and the only copy of supervisor state must live elsewhere. |
| Google Compute Engine e2-micro | One non-preemptible e2-micro per month in three US regions, 30 GB-months standard persistent disk and 1 GB outbound transfer in the published Free Tier. The instance is extremely small. | Possible lightweight supervisor/controller, not a model host. |
| Fly.io new Free plan | Launched Nov 23, 2026; includes $5 monthly usage credit and permits an always-on shared-cpu Machine. At the credit limit, service switches to Pay As You Go and continues running; card required. | Interesting small persistent host only if owner accepts card-on-file and adds independent spend controls. Not a guaranteed $0 cap. |
| Modal Starter | Current official page advertises $30/month compute credits for Functions/Sandboxes; Model API tokens are billed separately from first request. | Candidate sandbox/burst evaluation option, subject to owner-approved spend limits and verification of isolation guarantees. |
| Google Cloud Run | Free request/instance allowances exist. Cloud Run Sandboxes are a Preview feature for untrusted code; sandbox CPU/RAM is shared with host instance. | Potential managed candidate-execution service, but not the independent TCB/evaluator by itself. |
| Cloudflare Workers + R2 | Workers Free has request/CPU limits; R2 includes 10 GB-month Standard storage and no egress charge under published free allowances. Workers are not persistent VMs; R2 is object storage. | Optional webhook/relay and private artifact/test storage, not an agent host. Avoid treating a free plan as an unconditional hard cap. |
| GitHub Actions | Terms restrict GitHub-hosted runner usage to activities related to production, testing, deployment or publication of the associated repository's software; Actions is not a persistent daemon host. | Nortel repository CI/CD only; do not use it as a general mutation compute farm. |
| Colab / Kaggle notebooks | Interactive/batch notebook resources with session/availability/terms limits; not persistent VPSes. Colab free runtime has specific restrictions on web hosting, SSH/remote-control and distributed-worker uses. | Explicit interactive experiments only where current terms allow them. |
| Render Free web service | Spins down after 15 minutes without inbound traffic; filesystem changes are lost on restart/spin-down; no free background worker. | Demo/front-end only, not a Nortel daemon. |

### Important corrections and caveats

**Google Cloud spend cap:** Google now documents spend-cap budgets for selected API services, including Cloud Run and Gemini API. The spend cap does not stop ongoing fixed-cost resources such as Compute Engine VMs and storage, and in-flight requests/estimation delays can still create charges. Therefore it does not guarantee that a persistent e2-micro host can never incur a bill. Use billing alerts, resource quotas, service-specific controls and independent monitoring; do not call a budget a universal hard cap.

**Google Cloud egress:** The e2-micro Free Tier lists 1 GB of outbound transfer in specified regions. Google also has a separate Standard Network Tier Free allowance of 200 GB per month per region and SKU, but Standard Tier must be selected; Premium Tier is the default. Do not conflate the two allowances. External IPv4 addresses on standard VMs are charged at $0.005/hour after the limited free allowance. IPv6-only VM configuration is possible but requires specific VPC/subnet setup and has OS/feature limitations.

**Fly.io:** Gemini is right that this is a new always-on small-host option, but it is not equivalent to an Always Free hard-capped VM. At $5 usage, the plan transitions to pay-as-you-go. It is only a no-cost option while usage remains within allowance and billing does not continue beyond it.

**Oracle:** Its Always Free VM can be reclaimed when idle. Never spoof artificial load to defeat the rule. State must be rebuildable, and a separate control plane should hold the signed champion pointer and the authoritative audit record.

**Cloud Run Sandboxes:** These are a notable new candidate for isolated execution. The feature is Preview/Pre-GA, shares the host instance's CPU/memory, and needs security-boundary testing. It is useful research, not a reason to place hidden tests and untrusted code in the same trust domain.

**Modal and Cloudflare:** Included credits and free quotas are not necessarily hard spending stops. Tokens, overages, object operations, storage and non-included services can incur charges. Configure controls outside the mutator and verify how provider billing limits behave before activation.

No provider's terms or quotas should be assumed permanent. The resource broker must check the current product terms for each provider/workload before each new integration. It must never evade limits or create extra accounts.

## 8. Recommended initial hosting topology

Do not deploy five providers and every proposed adapter in the MVP.

Start with a minimal trust-separated topology:

1. **Supervisor host:** an owner-authorized, persistent, small VM or owner-controlled always-on machine. Holds policy, signing key, lease issuer, resource caps, rollback pointer and audit ledger.
2. **Nortel runtime host:** one persistent VM that runs the live champion and mutation proposer. It has no write access or credentials for the supervisor.
3. **Candidate execution:** use a disposable sandbox/VM job, initially on a provider whose terms permit the workload. A candidate never shares credentials or writable storage with the runtime.
4. **Independent evaluator:** a separate process/service with private tests, launched by the supervisor and communicating with the candidate sandbox through a narrow interface. Do not execute untrusted code inside the evaluator's privileged host process.
5. **Private artifact storage:** optional object storage for signed artifacts and hidden evaluation data. Public GitHub contains only public source and public CI output.

The supervisor and evaluator can be co-located only if they are separate processes/identities with private data and candidate execution isolated elsewhere; for a stronger deployment, put them in separate VMs or cloud projects/accounts. The trust boundary matters more than counting servers.

The free-hosting availability constraint must be accepted: when a host is reclaimed, offline, out of quota or unavailable in its region, mutation pauses; the last signed champion continues running or resumes from backup. Do not create fake activity to preserve a free instance.

## 9. Key disagreements resolved

| Disagreement | Resolution |
|---|---|
| Should source-code self-mutation be allowed? | Yes. It is a core Nortel requirement, but candidate generation and production promotion are separate actions. |
| Must a human approve every patch? | No. Allowlist-based Tier 0–3 changes can be auto-promoted once their evidence gates are mature. |
| Is free cloud hosting inherently a privacy violation? | No. Owner-authorized hosting is in scope. Data sensitivity and provider terms are operational choices. |
| Can free providers support a continuously running agent? | Some persistent VM/credit-backed products can; notebooks, CI runners, static hosts and scale-to-zero products cannot be treated as persistent VMs. |
| Should we use a 16-variant archive immediately? | No. Begin with one Champion and one Challenger plus an append-only lineage log. Expand only if measured evidence justifies it. |
| Can LLM reviewers decide whether a patch is safe? | No. They are advisory. Executable independent tests, static analysis, sandboxing, signed provenance and security hard vetoes are required. |
| Is automatic mutation enough to claim recursive self-improvement? | No. Demonstrate repeatable improvement on held-out tasks at matched budgets and over time. |

## 10. Research limitations and pending evidence

- The full revised Gemini addendum is available in the connected research session and its attachment is linked from Issue #2. The report's detailed architecture and provider table were reviewed; provider assertions have been independently spot-checked above.
- Claude's original detailed review and revised conclusions/cross-review are available in its connected research session. The newer Markdown attachment is linked from Issue #3, but its full body was not exposed through the GitHub issue API during this review; line-by-line review of that revised attachment remains pending until committed as a normal repository file.
- Some provider facts are dynamic and must be rechecked at the time of deployment, especially account eligibility, card requirements, regional capacity, free credits, and usage caps.
- No experiments, cloud deployments or security tests were performed in this research phase. All numeric acceptance thresholds remain proposals, not measured Nortel performance.

## 11. Final recommendation and next research gate

Adopt the combined architecture as Nortel's research baseline:

**Unattended Champion/Challenger self-mutation + independent Supervisor + isolated candidate execution + separate Evaluator + pull-based signed release + automatic rollback.**

The first engineering phase should implement and test the Supervisor/evaluator/sandbox boundary using benign test mutations before allowing the agent to mutate its real runtime. The next stage can enable unattended Tier 1/2 changes, then allowlisted Tier 3 core-source changes only after shadow operation proves evaluator reliability. Trust-root and privilege-expansion changes remain outside self-mutation.

This preserves the owner's autonomy objective without repeating Arion's central failure pattern: complexity and claimed safety exceeding what the tests actually demonstrate.

### Primary sources checked on 2026-12-12

- Google Compute Engine Free Tier: https://docs.cloud.google.com/free/docs/free-cloud-features
- Google external IPv4 pricing: https://cloud.google.com/vpc/network-pricing
- Google IPv6-only VM support: https://docs.cloud.google.com/compute/docs/instances/create-ipv6-instance
- Google Standard Network Tier Free allowance: https://docs.cloud.google.com/network-tiers/docs/overview
- Google spend cap budgets and limitations: https://docs.cloud.google.com/billing/docs/how-to/budgets-spend-caps
- Oracle Always Free resources and idle reclamation: https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm
- Fly.io Free plan announcement (2026-11-23): https://fly.io/changelog/introducing-the-free-plan/
- Fly.io current pricing: https://fly.io/pricing/
- Modal current pricing and credits: https://modal.com/pricing
- Cloud Run security overview: https://docs.cloud.google.com/run/docs/securing/security
- Cloud Run sandbox configuration: https://docs.cloud.google.com/run/docs/configuring/services/sandboxes
- Cloud Run sandbox execution and security boundaries: https://docs.cloud.google.com/run/docs/code-execution
- Cloudflare Workers pricing: https://developers.cloudflare.com/workers/platform/pricing/
- GitHub Actions Additional Product Terms: https://docs.github.com/en/site-policy/github-terms/github-terms-for-additional-products-and-features
- Render Free documentation: https://render.com/docs/free
- Render free service behaviour: https://render.com/articles/do-render-apps-sleep-or-have-cold-starts
