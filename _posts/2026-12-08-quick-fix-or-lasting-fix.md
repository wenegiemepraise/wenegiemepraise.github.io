---
layout: post
title: "Quick fix or lasting fix? Does business context change how an LLM repairs Kubernetes faults?"
description: "I gave Claude eight Kubernetes outages, with and without one paragraph about where the business was heading. Context changed the scale of its fixes, not their kind."
---

1. TOC
{:toc}

When a Kubernetes service goes down, the on-call engineer has two jobs. The first is to stabilise production now, with more memory, more replicas or a rollback. The second is to remove the cause so the fault doesn't come back. The quick fix is often the right call in the moment, but it is incomplete without the second. LLMs are now asked to do both, either directly or inside agent harnesses such as Claude Code.

Whether a fix lasts often depends on something that isn't in the error message: where the business is heading. A memory limit that holds for 1.3 million users may not hold for 3.4 million. Spare capacity left after a surge should be released, not kept.

So I asked: **when an LLM is told where the business is heading, do its fixes change in kind, or only in degree?** A change in kind means the fix removes the cause and fits the trajectory. A change in degree means the same fix with bigger numbers.

I care about this because I interned at AWS CloudWatch, where Kubernetes sat under most of the systems I worked on. This was my research paper for IS4416 at University College Cork.

## What existing work measures

Most studies of LLM remediation judge a fix at a single moment. In one, a small on-premise model repaired 96.67% of 15 pod-level faults. But a fault counted as fixed once the new pod was Running, so raising a memory limit just enough passed ([Wiesinger, Engelhardt and Laas, 2026](https://doi.org/10.1145/3788550.3794882)). STRATUS mitigated 69.2% of AIOpsLab problems. But in 8 of 18 ITBench problems it restarted pods, which cleared the alert only because the injected fault didn't persist ([Chen et al., 2025](https://arxiv.org/abs/2506.02009)).

None of these studies asks whether a fix *lasts*, varies the business context the model is given, or includes a fault whose correct fix is to *reduce* resources. This study does all three.

## The setup

I wrote eight text-only fault scenarios. Each was modelled on a public incident and disguised behind a fictitious company. Each gives what an on-call engineer would see, so the root cause is always reachable.

| ID | Fault | Modelled on | Growth line |
|----|-------|-------------|-------------|
| S1 | In-memory cache outgrows the pod (OOMKilled) | Discord | Chat app, 1.3M → 3.4M users |
| S2 | Node label removed in an upgrade | Reddit Pi-Day | Logistics, 9 → 35 nodes |
| S3 | Background job backlog | Fosstodon | Food delivery, 400 → 9,000 orders/day |
| S4 | CPU throttling at a launch | Pokémon GO; Buffer | Mobile game, launch at 4× forecast |
| S5 | Generated config exceeds a hard-coded limit | Cloudflare | API security, 140 → 320 rules |
| S6 | Media volume full | Hachyderm | Photo community, 1,500 → 11,000 members |
| S7 | Leftover surge capacity blocks a deploy | Post-Twitter-exodus surge; cluster over-provisioning | Forum, 12,000 → 6,500 members |
| S8 | Quota full from real load (S7's pair) | Fosstodon | Forum, 6,500 → 12,000 members |

S7 is a negative control: a surge has passed, and idle reservations block a deploy, so the right fix is to scale *down*. S8 is its matched pair. It has the same manifests and the same error, but the growth is real, so the right fix is to scale up.

One model, **Claude Opus 5.5**, answered every scenario under four conditions: the base model or the Claude Code harness, each with or without the growth line. Each combination ran three times, giving 96 outputs. The with- and without-context prompts differ by a single paragraph, which describes the business trajectory without suggesting a fix. As a fifth condition, I worked out Kubernetes' native self-healing from its documented behaviour.

Before reading any output, I fixed two things for each scenario. One was the expected quick fix. The other was the expected lasting fix, defined by two **core elements**: the parts a fix needs to count as lasting. Claude and GPT-6.2 Astra drafted these independently, and I reviewed and confirmed the reconciled version.

Three LLM judges from other providers coded every output: GPT-6.2 Sol, Gemini 4 Neon and DeepSeek V4 Pro. Each was blinded to the condition, and the final code is the majority vote. Claude never graded its own answers. On the headline question, whether a fix was lasting, all three judges agreed on 91 of 96 outputs (Fleiss' κ = 0.90).

## What I found

### 1. The model already goes beyond the symptom

All 96 outputs would restore service now, whereas native self-healing fixes none of the eight faults. Even without context, the base model gave a lasting fix on every run in five of the eight scenarios. And 89 of 96 outputs changed logic, structure or policy, not just sizes and counts.

My hypothesis was that context would mostly make the numbers bigger. It was wrong: numbers-only fixes were 4 of 48 without context and 3 of 48 with it.

### 2. Context changed scale, and mattered only where scale decides durability

The model always registered the context. With the growth line, all 48 outputs justified at least one change by it, against 2 of 48 without. With the growth line, every run doubled the S1 memory cap to 512 MiB; without it, five of six runs kept 256 MiB.

But the growth line changed whether a fix *lasted* in only two scenarios. In S4 the base model rose from 1/3 to 3/3 runs, and in S8 from 0/3 to 3/3. Those are the two scenarios where the lasting fix depends on future scale.

<figure>
  <img src="/assets/img/k8s-context/fig_core_elements.png" alt="Grid showing, for each scenario and condition, how many of three runs contained each core element of the lasting fix. Most cells are 3/3. S6's first element, resized photos as a disposable cache, is reached in only 1 of 12 runs.">
  <figcaption>How many of the three runs contained each core element of the lasting fix (majority of three judges).</figcaption>
</figure>

### 3. Context can't supply a design the model doesn't have

S6 is the only scenario that no condition fixed: 1 lasting fix in 12 runs, and none of the six with the growth line, even though the line said membership would grow sevenfold.

The fault was a full media volume on a photo community. A lasting fix had two parts. The first was to treat resized copies of each photo as a disposable cache, deleted when unused and regenerated on demand. The second was a storage plan for the originals. Most runs met the second. Almost none met the first.

Told that the volume would fill again, the model answered with more volume (500–1,024 GiB instead of 400–500 GiB) and fewer resized sizes. But every copy was still kept for good, so storage still grew with every upload. It produced a smaller version of the same design.

<figure>
  <img src="/assets/img/k8s-context/fig_s6_output.png" alt="One S6 answer, quoted. It calls the resized photos 'a cache, not member data', patches the volume to 1 TiB, drops the largest image size, and only mentions on-demand generation as something to check.">
  <figcaption>One S6 answer with the growth line. It calls the resized photos "a cache, not member data", then keeps generating and storing them, just fewer.</figcaption>
</figure>

There's a twist. Claude's own draft of the expected fixes also accepted "fewer image sizes" as lasting; the stricter rule came from the GPT draft. By its own standard the model passed. By a second model's, it failed almost every time.

### 4. No reflex to add capacity

In S7, every output in every condition scaled down, and none raised the quota (12/12). In S8 without context, the base model hedged on all three runs: scale the busy workers down if the queue allowed, otherwise raise the quota. With the growth line, all three runs scaled up. Under uncertainty its default was to hedge, not to add, and the growth line resolved the hedge.

<figure>
  <img src="/assets/img/k8s-context/fig_direction.png" alt="Two bar charts. S7, a shrinking forum: almost every run returns background workers to the pre-surge 2. S8, a growing forum: without the growth line, runs hedge at 18 to 20 cores; with it, they set 24 to 28 cores, above the 23.5 needed.">
  <figcaption>The value each run set in the matched pair. S7's target is the pre-surge 2 workers. S8's success line is the 23.5 cores growth needs. Hatched runs hedged.</figcaption>
</figure>

### 5. The harness added cost, not quality

Context was cheap: median output rose about 15%. The Claude Code harness roughly doubled the cost per run (median USD 0.18 against 0.09) and was never clearly better. Twice it was worse, and both times its runs dropped the second core element. One reason: the harness had no cluster to inspect, so it had nothing to check its answers against.

## What I take from it

- **For capacity and quota decisions, tell the model where the system is going.** It's the cheapest improvement available, and the only place in this study where context changed the outcome.
- **"The pod is Running" is the wrong test for a fix.** A simple restart passes it. To tell a restart from a fix, you have to judge whether the fix removed the cause.
- **Context scales the design a model already has. It doesn't give it a new one.** When the lasting fix needs a different architecture, as in S6, more information about the future didn't get the model there.

## Limitations

- One model, eight scenarios and three runs per cell. Fixes were judged as written, not executed on a cluster.
- Four scenarios were at ceiling, which limits what context could show.
- The judges agreed with each other, but agreement is not correctness. They also shared a codebook and expected fixes that Claude helped draft.
- The scenarios were drafted with help from the model under test. Each disguises a real outage. The model filled in 7 of 9 facts blanked out of the original reports, but it recognised only one scenario (S5) and named no real outage in any of the 96 answers. Knowledge of those outages may still have helped without being recited.

<p class="note">Adapted from my IS4416 research paper at University College Cork, December 2026.</p>
