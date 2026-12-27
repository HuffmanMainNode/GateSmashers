# GateSmashers Research Thesis: Beyond the Model-Centric Interface

**Date:** 2026-12-26  
**Status:** Initial research agenda; hypotheses, not findings

## Thesis

The current commercial AI interface often presents intelligence as a centralized model accessed through a hosted application or metered API. That interface is useful, but it should not be mistaken for the only possible architecture or the final form of advanced computing.

GateSmashers will investigate a different possibility: useful intelligence systems assembled from replaceable models, specialized agents, deterministic tools, portable memory, shared knowledge, independent evaluation, and local or distributed compute.

The goal is not to reject large models. It is to remove the assumption that every useful capability must be delivered by one large model behind one provider's access system.

## The bulky-computer analogy

The comparison to early bulky personal computers is a design prompt, not a literal prediction. Early machines were impressive, but later progress came from changes in efficiency, interfaces, networking, software ecosystems, and accessibility—not simply from making the same machines larger.

The analogous question for AI is whether today's model-centric systems are an important but transitional generation. GateSmashers will test whether lighter, modular, interoperable, and cooperative systems can make more useful capability accessible with less dependence on centralized infrastructure.

## Core hypotheses

### H1 — Coordination can complement scale
For selected tasks, a small team of specialized agents with shared context and verification can outperform a single model on quality, reliability, or cost.

**Test:** Compare single-model, single-agent, and multi-agent baselines on identical task sets and budgets.

### H2 — Not every task needs frontier inference
A task router using deterministic software, small local models, and selective escalation can meet quality requirements at lower total cost.

**Test:** Measure cost per successful task, latency, energy/resource use, escalation rate, and error severity.

### H3 — Portable memory reduces repeated work
Structured, exportable, provenance-aware memory can reduce duplicated context and repeated inference without degrading accuracy or privacy.

**Test:** Compare systems with no persistent memory, provider-specific memory, and portable local memory; measure retrieval accuracy, stale/false memory, token use, and task success.

### H4 — Open interfaces reduce replacement costs
A stable, versioned adapter and state format can allow models, runtimes, and tools to be replaced without rebuilding the entire system.

**Test:** Run conformance and migration suites across independent implementations and model backends.

### H5 — Voluntary resource pooling can broaden access
Opt-in resource sharing may enable workloads that individuals cannot run alone, provided scheduling, accounting, isolation, privacy, and participant consent are robust.

**Test:** Begin with synthetic workloads and trusted test nodes; measure utilization, failure recovery, fairness, overhead, and security before any public federation.

### H6 — Independent verification improves trust
Evidence-bearing outputs and independent evaluators can reduce unsupported agent claims and correlated errors.

**Test:** Inject misleading outputs, conflicting results, compromised agents, and incomplete evidence; measure detection and recovery.

## Falsification conditions

The project must be willing to conclude that:
- a single model is better for a task than a swarm;
- coordination overhead exceeds any quality or cost benefit;
- local execution is impractical on specified hardware;
- shared memory increases error or privacy risk;
- a centralized service is more efficient for a workload, while still documenting portable alternatives;
- resource federation costs more to secure and operate than the capacity it provides.

Negative results are valuable and must be published.

## Minimum benchmark protocol

Every comparison must:
1. define the task and success criteria before testing;
2. freeze task data and disclose its provenance and license;
3. record exact model, runtime, prompt, tool, and hardware versions;
4. set equivalent budgets and permitted tools;
5. run repeated trials and report variance;
6. score correctness, completeness, safety, and evidence quality;
7. record end-to-end latency, compute, energy where available, and monetary costs;
8. include failure, retry, and human-intervention rates;
9. publish scripts, fixtures, environment instructions, and raw results where lawful;
10. avoid claiming general superiority from narrow benchmark wins.

## Initial experiments

1. **Small-model task routing:** deterministic tools plus a local model, with optional escalation.
2. **Single versus swarm:** one bounded research or software-maintenance task with identical budgets.
3. **Memory portability:** export and import task memory across two independent runtimes.
4. **Cost observability:** compare cost per successful task across local and hosted execution with explicit assumptions.
5. **Adversarial verification:** test whether independent evaluators catch fabricated evidence and correlated mistakes.
6. **Failure recovery:** terminate agents and coordinators mid-task; measure checkpoint recovery and duplicate side effects.

## Research safeguards

Experiments must use lawful data, explicit licenses, synthetic or authorized test environments, scoped credentials, resource limits, isolated execution, and human approval for consequential external actions. Do not deploy autonomous self-modification or public resource-sharing systems before threat modeling and independent review.

## Success measure

The research succeeds when independent developers can reproduce the results, understand the costs and limitations, replace components, and use the published infrastructure without mandatory subscription or token ownership.
