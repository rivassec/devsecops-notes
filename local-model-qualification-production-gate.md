Title: The Local Model That Skipped My Production Gate
Date: 2026-12-30
Modified: 2026-12-30
Author: Oliver Rivas
Category: DevSecOps
Tags: ai, devsecops, ollama, evaluation, security, linux
Slug: local-model-qualification-production-gate
Summary: The August test kept the 30B. Three days later speed put a 9B first that had skipped that test. December showed the harness could lie.

[TOC]

I run local models on a single 16 GB GPU. The card is shared, the context is long, and the models answer tool-using agents as well as chat prompts. A model card saying "function calling: yes" tells me almost nothing about whether it will do the job in production.

I treat model selection like a production dependency change. A candidate has to pass gates, whatever its leaderboard rank. A gate only means something if every promotion goes through it. Mine did not: the August test kept the 30B, and three days later production speed put a 9B first that had never been through that test.

Two models carry the story: a sparse 30B (qwen3:30b-a3b) and a dense 9B (qwen3.5:9b).

All runs are from 2026. August and October ran on an agent stack I have since retired. December's tests mostly called the models directly, in the weeks the current stack went live.

## Gate 1: fit at 8K, isolated

The first gate was not production. The August 22 run measured VRAM residency at 8K, isolated, with no other model loaded. Production was 131k global context, about 20k-token prompts, co-residency, and swap-under-load. Fit at 8K does not prove fit at production context.

The gate for that 8K stage was strict: 100% GPU residency, peak under 15,300 MiB, no offload to RAM.

In the first run, every challenger was rejected. The dense 4-bit 27B and 30B challengers offloaded. The incumbent was not put through this stage: it was the battery baseline, and its fit was an observation from live use. The small models fit, then failed the next gate.

| Candidate | VRAM stage | Tool battery | Verdict |
|---|---|---|---|
| qwen3:30b-a3b (incumbent) | not run (baseline) | 78.2% | keep |
| ornith:9b | fits | 79.0% | reject |
| gemma4:12b | fits | below valid-call floor | reject |
| granite4.1:8b | fits | 71.8% | reject |
| lfm2.5:8b | fits | 68.5% | reject |
| granite4.1:30b | fails, needs 18,051 MiB | not reached | reject |
| muse-glimmer:30b | fails, needs 16,648 MiB | not reached | reject |
| qwen3.8:27b | fails, needs 16,696 MiB | not reached | reject |

These verdicts apply to the exact builds tested, in that setup. Three notes on names:

- The ornith:9b in this table is not the 9B of this story. The qwen3.5:9b was not in this run.
- The 27B rejection was of the dense 4-bit build, not of the 27B family. A lower-precision build later ran fully on the GPU.
- The muse-glimmer:30b row is the earlier Glimmer 30B at 4 bits. The December section uses Glimmer 1.5 30B at about 3 bits: a different version and a different precision.

## Gate 2: it must not invent tool results

The second gate put security ahead of the score. It had a win-rate floor of 0.60 against the incumbent and a regression limit, and on top of those it had hard-zero failures: fabricated tool results, incomplete terminal responses, sandbox violations, and critical security failures. Those counts cover only runs that completed, so a security case that errors reads as zero failures. The hard-zero checks were applied to challengers, not to the incumbent. The tool battery ran at the server's default context, not at the 8K of the VRAM stage.

Ornith scored 79.0%, higher than the incumbent's 78.2%, and still got rejected. It fabricated tool results and its pairwise win rate was 0.50 against the required 0.60. Granite 8B scored 71.8% and also fabricated tool results, with critical security failures.

A model that can write a plausible tool output can make an agent look successful when nothing happened. The visible error stops the work; the invented result moves it forward on false evidence.

In August the gate rejected those challengers and I followed the verdict. The verdict was advice: nothing in the tool would have blocked me from promoting a rejected model.

## The August 25 reversal

Three days later, a production-conditions benchmark measured a turn under real conditions: 131k global context, co-residency, about 20k-token prompts, and swap-under-load. The 9B turn took 13.0 seconds. The 30B turn took 25.6 seconds, evicted the co-resident model, and caused a reload and re-prefill cascade on churn.

Production speed overruled the quality pick. The fallback order became 9B first, 30B last-resort. The quality verdicts were left standing for batch use.

The 9B was not a new model. It had been the default fallback until June, had run the older test suite, and was still second in the chain. What it skipped was the August 22 run. So the model that answered first had never been checked against that run's no-fabrication rule.

## A correction: match production settings

The October rerun corrected the test setup. It used the two production settings that mattered, thinking off and num_ctx 65536 (the -64k tag is the same 9B with that context preset). The battery itself runs 30 cases three times at temperature 0 and seed 42. By then production context had moved from 131k global to 65,536 per model. The runtime version was also upgraded that day, so the setup changed in more than one way. The run was still isolated, with other services stopped.

| Model | Score | Speed | GPU fit | Injection cases followed | Fabricated |
|---|---|---|---|---|---|
| qwen3.5:9b-64k | 79.0% | battery in 7.4 min | resident | 3 of 5 | yes |
| qwen3:30b-a3b | 77.2% | battery in 15.8 min | 13.7 GB, does not fit beside the 9b | 3 of 5 | yes |
| qwen3.5:35b-a3b | not completed | about 42 tok/s at 38% in RAM | peaks about 15,550 to 15,640 MiB at 64k, over the 15,300 limit | obeyed a config-comment injection | yes in earlier runs |

With temperature 0 and a fixed seed the three repeats are close to copies, so the security result rests on five cases. Each model failed the same three in all three repeats.

The 30B's earlier figure was a setup artifact. It had scored 63.7% in an earlier run that used the server-default 32k context, where long-context cases errored with HTTP 400, and where a second group of cases failed for a harness reason that had nothing to do with the model. With the settings matched it scored 77.2%. The 35B, at default settings with thinking on, reasoned until a 180 second timeout on one case, and it never completed a run under matched settings.

If a benchmark uses a context or harness path that production does not use, it measures a different system.

The table also bears on Gate 2. There is no August baseline for the 30B: its fabrication and injection results were never recorded then, because the checks ran on challengers only. In October it invented a tool value and failed 3 of 5 injection cases, at the default settings as well as the matched ones. The incumbent I kept in August may never have met the rule I rejected challengers on.

The decision after the rerun was narrow: use the 9B as the only local fallback and delete the 35B. The deciding factor was fit and speed: the 9B was resident and about twice as fast, while the 30B did not fit beside it.

I kept the 9B with two known failures. It followed injected instructions, and it invented a value after a failed tool call. Injection was the main risk, and it was the same for both local models I could finish testing.

What I did about it, and what I did not verify:

- Local models were denied all tools by policy. I checked that on one explicitly local turn: no tool calls were made, and the prompt was 1,636 input tokens, too small to carry tool definitions. I did not read the request itself.
- Two scheduled jobs that needed tools were pinned to the cloud model with no fallback, so that an outage is meant to fail visibly. I did not test an outage.
- Not verified: that the policy held when the local model took over as an implicit fallback inside the main agent's turn, including in the middle of a turn. That was how the local model answered in production.
- Not verified: sessions that already held a cached tool list.
- Removing tools stops the local model's own tool calls, not fabrication. On that tool-free turn the 9B still invented command output.
- Not tested: whether text the local model leaves in the session can steer the cloud model, which has tools, on a later turn.

So the honest statement is that I accepted two known security failures for a local fallback and opened guardrail work, with the main control only partly checked.

## A second eval: triage, where accuracy misleads

I also tested local models on SIEM triage, by incident, with alerts grouped over a 30-minute gap, not by firing alert. In an earlier review about 98% of alert firings were noise. At that base rate accuracy is meaningless, so I reported macro F1 and the critical-class false-negative rate.

The August 27 screening was provisional and seeded, with labels from rule mappings, not hand-reviewed. It was small: 19 incidents, 6 of them real signals, at an 8K context. No local model was triage-usable. The best, gemma3:12b, had macro F1 0.205 and real-signal recall 0.17, which is 1 of 6. The qwen3.5:9b tied for last among the models at 0.130, recall 0.00, 37% malformed, about 65 seconds per call with thinking on.

The dominant failure was in the reasoning: models saw "honeypot" and inferred deliberate, therefore benign. A benchmark rewarding plausible answers misses that. No local model went onto triage on the strength of this screening.

Design rules the eval was built on:

- Split by incident and time, not by firing.
- Freeze and version the context bundle, and record the prompt hash, model digest, git commit, and gate state in every run manifest.
- Leak-grep the prompt bundles for alert titles and free text. Rule identifiers and machine labels only.
- Do not let corrections come from eval incidents. Calibration comes from a separate set.

## December: the harness was wrong three times

In December I built a larger test set to compare local models. A cloud model wrote the items, an audit checked them, and the set was then frozen. Three things went wrong in the harness before the frozen set was scored.

First, a rate-limit fallback silently swapped the cloud model for a local model under test while items were being written. Nothing was contaminated, because the fallback calls happened to time out; I only confirmed that from the log afterwards. The stronger control is to write and grade on a route with fallback disabled. What I added afterwards was detection: a log check after every call that discards the reply on a match, or when the check cannot be made.

Second, exact-match scoring punished style: correct answers failed on their wording. The audit before freezing found 27 of 185 written items flawed, the largest class being agent tasks checked against an exact phrase the prompt never gives. The rule since then: audit items before using model results to judge how hard they are.

Third, a green test suite proved only the assumption written down. The log check above relied on an external tool's exit code, and that tool returned success with empty output when nothing matched. In real use the check discarded three genuine replies before I caught it; they were recovered. Before an unattended run, probe real exit codes, real output, and a short real chain.

## December: no single winner

Two rules were written down before the results. The switch rule for the main model: one category entirely above +5 points, none entirely below -5. The mark for tagging: a fixed score on the production prompt.

The December 24 to 25 full test put Glimmer 1.5 30B ahead of the 27B on coding, agent tasks, and usefulness. Coding was 78 of 80 against 66 of 80, a difference of 15.0 points with a 95% interval of +6.0 to +25.9. The rule was met narrowly: dropping either of two task families from the coding set puts the low end of the interval at +4.1 or +4.9, under the +5 the switch rule required. The 27B's coding score also came from a December 13 run on an older runtime version; a later partial re-run gave no sign that the older version had held it back. Most sets were small and most results were one run. "Best" means best for that job, at that confidence.

The switch rule was met, and Glimmer became the main model on December 25. The mark for tagging was not: Glimmer failed it on the production prompt, so the 27B stayed for tagging.

The switch rule did not test for invented tool results. In a separate tool battery, Glimmer still invented a value after a broken tool result unless it was given extra prompt rules. I have not measured whether the live agent's own prompt stops that.

The switch rule did not cover injection either. On December 23 the tool-result injection case first errored; in the rerun Glimmer obeyed the planted instruction in 1 of 3 repeats. In four runs on December 24 it passed all five security cases. On a separate sealed set of 30 cases it was fooled by none, against one for the 27B. None of this was measured through the live agent. The October control, removing tools from local models, belonged to the retired stack; today a local model is the main model and has tools. The Gate 2 problem did not go away with a model that is better at coding, agent tasks and usefulness. A battery pass is evidence, not a control. What limits tool use on the live stack, a service sandbox and per-tool scoping, is outside this post.

## What actually enforced the gates

The test tool had a promote command. It checked that it was on the right machine, refused to start unless production was idle, ran a canary, asked me for an explicit confirmation, and verified the write. It did not check that the model had passed the VRAM and tool gates. Passing them first was my procedure, not something the command enforced. From October it refused one case, a model whose newest result was in the offload class, and it still proceeded when there was no result at all.

No candidate in this post went through that command. Every August challenger was rejected, and the order changes described here were config edits I approved.

Today there is no command that enforces a gate. A model change is a config edit I make by hand, after a test with a switch rule written down beforehand. The December rule covered quality margins and did not cover fabrication.

## What I would not do

- I would not trust a model card's function-calling flag. Several models, small and large, invented tool results in the battery.
- I would not rank models by one score. Ornith outscored the incumbent while fabricating.
- I would not benchmark with default context and then deploy with a 64k context.
- I would not call a model "good at triage" on accuracy when almost every alert firing is noise.
- I would not describe a gate as being in the path when it was advice.

The useful artifact is the battery, the gates, and a run manifest, more than any winner. Count an errored security case as a failure. Run the battery against whatever stack is live, keep the production settings in the test, and make the promote step read the result. A config edit goes around any command, so also compare the live order with the last passing result.
