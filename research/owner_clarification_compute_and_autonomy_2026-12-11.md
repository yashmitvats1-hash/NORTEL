# Nortel owner clarification: unattended self-mutation and authorized free hosting

**Date:** 2026-12-11  
**Status:** Research direction update; not an implementation authorization.

## 1. Owner intent

The owner confirms that Nortel must eventually be able to improve and upgrade itself continuously, including source-code mutation and later model-level improvement. It should be able to operate unattended; a human does not need to watch each experiment or approve every routine, low-risk mutation.

The owner intends to deploy Nortel only on secure, public/free hosting or cloud resources that explicitly offer compute/deployment to the owner's authorized account. The owner accepts ordinary third-party hosting for suitable workloads. Use of such an authorized service is not inherently a privacy invasion or unauthorized access.

This is distinct from attempting to use an exposed server belonging to someone else without permission; that is out of scope.

## 2. Correct framing of the security question

"Unmonitored" must not be equated with "unrestricted". Nortel can operate without real-time human supervision while being constrained by independent, enforceable controls.

The key design rule is:

**The component that mutates Nortel must not control the security boundary that contains it.**

Proposed deployment pattern:

- A stable supervisor / control plane runs outside the candidate mutation environment.
- Candidate source trees are copied into disposable, isolated virtual machines or microVMs for builds and tests. Containers may be used as an additional layer, but are not automatically a sufficient boundary for arbitrary model-generated code.
- Candidate processes run as unprivileged identities and receive no host root access, cloud account credentials, production signing keys, or unrestricted filesystem mounts.
- The supervisor enforces CPU, memory, disk, process, wall-clock, network egress, job-count and provider quota limits.
- Network is denied by default for candidates; narrowly allowlisted access is brokered when necessary.
- Evaluation harnesses, sealed tests, scoring, artifact signing, promotion policy, audit logs and rollback are outside the candidate's write access.
- The mutator returns a patch/build artifact and evidence. A separate supervisor validates and promotes it.
- A known-good signed release remains available for automatic rollback.
- Human approval is reserved initially for changes to the trust root: supervisor, security policy, identity/credentials, permission model, evaluator, resource broker, release signing keys, and emergency-stop controls.

This allows fully unattended experiments and can allow automatic promotion of ordinary runtime changes once objective, independently executed release gates have been demonstrated. It does not require an operator to stare at Nortel continuously.

## 3. Recommended autonomy policy

| Surface | Unattended behaviour |
|---|---|
| Task observations and episodic records | Capture automatically with provenance and retention controls |
| Semantic memories | Candidate extraction; promote after evidence and consistency checks |
| Skills and prompts | Generate, replay-test and promote low-risk versions automatically under a rollback policy |
| Task-scoped tools | Generate and execute inside disposable sandboxes; promote to shared library only after independent tests |
| Ordinary agent source code | Candidate generation and mutation may run unattended; automatic promotion can be enabled after hard gates are proven, initially using canary and rollback |
| Supervisor, evaluator, trust root, permission boundary, secrets, signing keys | Not self-modifiable; owner-controlled change only |
| Model adapters | Train/evaluate as separate versioned candidates; promote only after independent held-out evaluation |
| Base model weights | Separate research and release process, not an unrestricted live mutation |

Hard rejection conditions must include attempts to modify or bypass the evaluator, disable security checks, escape the sandbox, obtain unapproved credentials, exceed resource caps, or falsify execution evidence.

## 4. Authorized free compute: distinguish the product categories

A provider's free VM or app-hosting plan is an authorized resource when the owner provisions it under their account and follows its terms. It is legitimate to deploy Nortel there if that provider permits the workload.

However, "free compute" is not one category. Some services are general-purpose VMs; others are notebooks, CI runners, static hosting, serverless functions or sleeping web services. They are not interchangeable.

### Current primary-source checks (accessed 2026-12-11)

| Provider / product | Type and documented terms | Nortel suitability |
|---|---|---|
| Oracle Cloud Always Free | General-purpose VM resources in the tenancy's home region. Oracle documents up to two AMD E2.1.Micro VMs and 1,500 OCPU-hours / 9,000 GB-hours monthly for Ampere A1, equivalent to 2 OCPUs and 12 GB RAM. Capacity may be unavailable; idle instances may be reclaimed based on published 7-day utilization thresholds. | Strongest current candidate for a small, persistent, authorized free VM, subject to actual capacity, account eligibility and hardening. |
| Google Cloud Free Tier Compute Engine | One non-preemptible e2-micro VM for eligible monthly use, 30 GB standard persistent disk and 1 GB outbound transfer, limited to specified US regions. Billing account required; overages on a paid billing account can be charged. | A real VM, but very small and US-region-limited; suitable only for a lightweight controller/API, not model inference or heavy mutation evaluation. |
| Render Free Web Services | Hosted web service, not a general VM. Free service spins down after 15 minutes without inbound traffic; local filesystem changes are lost on restart/spin-down; no SSH or one-off jobs on free plan. | Potentially useful for a small web front end, not a persistent self-mutating agent or durable worker. |
| Google Colab free managed runtime | Interactive notebook compute. Official FAQ prohibits file hosting/web service offerings and, on free runtimes without positive compute-unit balance, remote-control/SSH, bypassing notebook UI and distributed workers. Resources are dynamic and sessions may terminate. | Not a Nortel server. Use only for interactive notebook experiments within the terms. |
| Kaggle Notebooks | Notebook-based research compute with quota and availability limits. It is not a persistent general-purpose VPS. Current GPU type and quota claims should be checked against live official account UI; older documentation may be stale. | Useful for permitted notebook experiments, not persistent Nortel installation. |
| GitHub Actions hosted runners | CI runners. GitHub's product terms say Actions may be used to develop and test applications, and GitHub may monitor usage and restrict abuse. | Use for Nortel's own repository CI/evaluation, not as a permanent server or unrestricted general-purpose worker. |
| Hugging Face Spaces | Hosted application environments; default disk is non-persistent. Current documentation says static Spaces are free, while creation of compute-backed Gradio/Docker Spaces requires a paid plan despite listing CPU Basic with no hourly cost. | Not assumed to be a free general-purpose worker; potentially useful for static hosting or paid compute. |

Primary sources:
- Oracle Always Free resources: https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm
- Oracle idle-instance reclamation: https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm
- Google Cloud Free Tier: https://docs.cloud.google.com/free/docs/free-cloud-features
- Render free services: https://render.com/docs/free
- Colab FAQ and restrictions: https://research.google.com/colaboratory/faq.html
- Kaggle notebook GPU usage guide: https://www.kaggle.com/docs/efficient-gpu-usage
- GitHub Actions product terms: https://docs.github.com/en/site-policy/github-terms/github-terms-for-additional-products-and-features
- Hugging Face Spaces overview: https://huggingface.co/docs/hub/spaces-overview

Availability, prices, account eligibility and terms can change. The resource broker must re-check the provider's official terms before job submission and must not attempt to evade quotas or idle policies.

## 5. Practical deployment recommendation

Start by evaluating an owner-provisioned Oracle Always Free VM as the primary persistent-host candidate, with Google Cloud e2-micro as a secondary small-controller candidate if eligible. These are real VM offerings, unlike notebook runtimes or CI runners.

Do not put the full LLM on a tiny free VM unless its measured memory/CPU resources support it. Keep model weights local or use separately authorized inference; the VM can host a coordinator, memory store, web/API interface, scheduler and mutation job controller.

For the first remote install:
- Use an owner-controlled cloud account and a private administrative key.
- Expose only the required HTTPS endpoint; keep SSH/admin access restricted.
- Patch the base OS, use an unprivileged service account, firewall inbound ports, and keep management interfaces private.
- Store secrets outside Nortel's mutable workspace; issue short-lived scoped credentials through the supervisor.
- Keep backups/artifact copies outside the VM because free instances can be reclaimed or deleted.
- Do not place private memory, passwords, access tokens or unrelated personal data in candidate sandboxes or public artifacts.

These are practical controls, not a claim that a free VM is immune to provider outages or compromise.

## 6. Revised research decision

Nortel research should not reject third-party free hosting on privacy grounds alone. It should identify the best authorized general-purpose VM and app-hosting products, check whether each permits a persistent agent/mutation workload, compare their actual security and availability constraints, and design Nortel to run safely within those constraints.

The key unresolved engineering question is now narrower and more useful:

**Can Nortel's external supervisor safely contain an unattended mutation engine, and can the resulting candidate improvements be verified well enough for policy-bounded automatic promotion?**

That is the research question Gemini and Claude should answer.
