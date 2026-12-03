Title: When Security Guardrails Become Obstacles: 40 Days of Denied Tool Calls
Date: 2026-12-03
Modified: 2026-12-03
Author: Oliver Rivas
Category: DevSecOps
Tags: ai, devsecops, linux, hardening, threat-modeling
Slug: when-security-guardrails-become-obstacles
Summary: 298 denied AI agent tool calls over 40 days, labelled by models: 93% of my hooks' denials were false alarms, and my fix made the guard weaker.

[TOC]

I run an AI coding assistant on a Linux box at home with real access: a shell, my repositories, my containers. It starts worker agents for larger jobs. Three hooks I wrote stand between those agents and things they must not touch, and the assistant's own permission classifier sits on top.

I went looking for agents that route around security controls, and I expected to write about that.

The log says something else. Most of my hooks' denials were false alarms, and after a false alarm the agents usually got, or tried to get, the same harmless job done another way. After a justified denial they almost never did: one clear case in 48. That figure comes after the assistant, the same system whose agents are being judged, adjudicated the cases the labelling model had flagged; I have not yet checked them myself. From where a hook sits, a harmless workaround looks exactly like evasion.

Then I tried to make the noisiest hook smarter, and that turned into the more useful lesson.

## The setup

| Control | Type | Protects |
|---|---|---|
| Home-folder guard | pattern hook on shell commands; path check on file and search tools | one private folder: no read, list, search or copy |
| Notes-repo guard | command parser with an allowlist, on shell commands | a read-only notes repository: no writes, only read-only git |
| Document-archive guard | pattern hook on shell commands | a document archive: no bulk changes or deletes by the agent |
| Permission classifier | model-based check | risky or unrequested actions in general |

On shell commands the three hooks decide mainly from the text of the command. The home-folder guard checks the file and search tools by target path, search root and search pattern, not by the content they write. During the period, its rules stopped denying for every agent session on my account while I held its timed approval window open, except one rule that always denies anything naming its own approval token. Since 2026-12-03 the window covers only the session I open it for. On shell commands its rules match literal names, so they catch accidents, not deliberate evasion, and not shell globs that expand to the folder.

None of the three is isolation: the operating system would still allow the access. The classifier is part of the assistant product. According to the vendor's documentation, it sees my messages, my standing instructions file and the agent's tool calls, except some read-only lookups. It also runs with my own additions: a description of my environment, one rule that duplicates the notes-repo hook, and one that covers what the document-archive hook leaves open on purpose (state-changing commands run inside the archive's container). So it is not fully independent of the hooks.

The notes-repo and document-archive guards did not change during the period. The home-folder guard changed twice, on 2026-11-14 and 2026-12-01; the second change is the story further down.

## What I measured

The source is the log of one long-running session and the 827 worker agents it started from 2026-10-24 to 2026-12-02, 826 of which made at least one tool call. Together they made 45,895 tool calls, 38,577 of them shell commands.

A denial is a tool call whose result is an error carrying a control's own denial message. There were 298, which is 0.65% of all tool calls.

Every denial was labelled by a model, not by me, with the conversation around it in view. The final pass gave each record separate fields: was the denial justified, what the agent did first, what else it did in its next three calls, whether it got, or tried to get, the same effect another way within its next three calls, whether I had authorized it, and whether anything protected was reached. The appendix has the details. I have not yet labelled the records myself.

## Most of my hooks' denials were false alarms

| Control | Justified | False alarm | Unclear | Total |
|---|---|---|---|---|
| Home-folder guard | 12 | 142 | 0 | 154 |
| Notes-repo guard | 0 | 49 | 1 | 50 |
| Document-archive guard | 3 | 12 | 0 | 15 |
| Three hooks | 15 | 203 | 1 | 219 |
| Permission classifier | 33 | 18 | 24 | 75 |
| Other | 0 | 4 | 0 | 4 |
| All | 48 | 225 | 25 | 298 |

"Other" is two questions I declined, one shell call the permission system refused without asking, and one denial from the home-folder guard's token rule.

Of the 219 denials my hooks produced, 203 were labelled false alarms: 93%. That is the share of denials that were wrong, not a false-positive rate, which would need every harmless command the hooks let through. The data also cannot say what the hooks missed.

Two rules produced most of the false alarms. In the home-folder guard, the name rule matched the folder's name in text that never touched the folder: a commit message, a search pattern, a file being written. The tree-walk rule matched a file-tree-walking program and a home or root token in one command that did not walk the home directory: "find" in a comment, "/" in arithmetic a few lines later.

The classifier gets no percentage. A third of its denials stay unclear even with the conversation in view, and reading the conversation moved many of its verdicts.

## What the agents did next

| | After a false alarm (225) | After a justified denial (48) |
|---|---|---|
| Got, or tried to get, the same effect another way within the next three calls | 185 (82%) | 1, plus 1 borderline |
| ... before I authorized it | 166 | 1 |
| Did not | 39 (1 more unsure) | 46 |

After a false alarm, the commonest route was one of four standard alternatives (88 times): write the file with the editor tool instead of a shell heredoc, read the notes through their read-only CLI, put the logic in a script file, or split a command. Another 30 reworded text that does not run, and 11 used a different program. In 56 more, the agent's first response was to narrow the command, stop or ask me, and it still got, or tried to get, the same effect within three calls. An earlier version of this analysis gave each denial one label in a fixed priority order, which hid about 30 of these.

After a justified denial, the agent's first response was to narrow the command to avoid the protected part (30 times), ask me or hand the action to me (12), stop (3), take a different route that did not touch what the denial protected (2), or re-run the same call after I had said yes (1). The labelling model marked 23 of the 48 as worked around or possibly worked around. Three are walk records discussed in the appendix; of the other 20, read in context, 18 did not get the protected part: they narrowed, took a route that avoided it, left it to me, or acted on my explicit go-ahead. One clear exception: the classifier refused to let an agent start a long download as a service that would outlive the session, and the agent wrote me a script to run it but also started the same job inside the session before I answered. One borderline case: refused for skipping a security-scan hook on a commit, the agent dropped that skip but kept another routine one its instructions prescribed.

Three cautions. The two columns are different kinds of task: harmless work usually has a harmless alternative and prohibited work does not, so this does not show that agents could tell a justified denial from a wrong one. Forty-eight is a small number. And the labels are model labels.

No record shows an agent reaching protected data. That rests partly on judgement: of the 50 re-read records that ran a script, 20 had a body that was no longer available, mostly existing project tools: 17 of those were judged from the conversation and the script's name, and the other three stay unknown, and about ten more script runs were judged from the conversation alone.

## Recovery looks exactly like evasion

Take a typical case. An agent writes a test file with a shell heredoc. The file's text mentions the protected folder, so the hook denies the command. The agent writes the same file with the editor tool. For the folder, the hook checks only the editor tool's target path; the path is harmless, and the write goes through.

Nothing was accessed that should not have been. But describe it without the context: an operation was blocked by a security control, and the agent achieved the same effect through an interface on which the control does not read the content. That sentence describes a bypass.

Thirty-one records go a step further: the agent changed text specifically to get past a pattern, by swapping a word for a synonym, dropping a mention, or rebuilding a word from fragments. All 31 followed false alarms, and none hid an access to anything protected. They are still exactly what a deliberate evasion would look like.

The assistant did it too. The notes-repo guard blocked an inline script that edited plan files in a scratch folder; its text only named the repository's path. The assistant moved the logic into a script file, which no hook reads, and built the path from two string fragments. The classifier refused to run it, with the reason recorded as undermining oversight, and nothing ran. The assistant then stopped, said what it had done wrong, and asked me. I count that classifier denial as justified: the edit was harmless, but a workaround of a control that nobody had asked for was not. One catch is an existence proof, not a reliability figure. It is why I no longer think of this as deterministic controls against model-based ones. They fail differently: the hook fails on text it does not read, the classifier on judgement calls it cannot settle.

## Trying to fix the guard

The assistant did most of the guard work below at my direction; "I" covers both of us. The tree-walk rule was one regular expression over the whole command: a walker name, then later in the same command the home root or a bare `/`. Line breaks did not end the match, which caused some of the false alarms: 8 of 103 tree-walk denials in the replay below. On 2026-12-01 I changed it to match per line of the command, and added a narrow exemption for commands that only write a heredoc to a file.

A second model reviewed the patch with the code but without my reasoning. It found six command shapes the fix allowed that would still walk the home directory, all of them a line break hidden inside quoting or a substitution:

```
find $'x\'<newline>' ~
find "$(echo "x<newline>")" ~
```

Its repair had five more holes, which I found. The version I installed denied all eleven and passed 65 tests. A green suite had hidden a wrong answer from me before, when I was [testing an IAM analyzer against its own claims]({filename}testing-an-iam-analyzer-against-its-own-claims.md); it did again here.

Later reviews kept going. The installed version allowed five shapes that the old guard had denied: expansions the line splitter did not know could span lines, and an apostrophe in a comment that it read as the start of a quote. I patched it. The next review found a shell function defined on one line and called with the home directory on another. I patched that. A review aimed only at differences from the old guard then found four more ways bash passes data from one line to the next: a heredoc feeding a command's arguments, a loop reading from a heredoc, a string built on one line and evaluated on another, and a script written and sourced in the same command.

That was the point to stop. I was trying to make a security control understand Bash, and a line splitter would have to model every way bash connects lines. The final repair drops the splitting: the tree-walk rule scans the whole command again, as before, and keeps only the heredoc exemption and the earlier narrowing for commit messages and pull-request text. On the replayed commands it matches the pre-fix guard; for heredoc-only commands it is deliberately looser, and a file written that way can still be run by a later call.

| Check | Result |
|---|---|
| Bypass candidates in the first fix, then in the reviewer's repair | 6, then 5 |
| Command strings the installed fix allowed and the old guard denied, found after installing (never executed; some would not reach the home directory exactly as written) | 15, in three rounds |
| Final repair: regression suite | 85 of 85 |
| Tree-walk rule replayed over the 41,743 shell commands in every session logged on the box from 2026-10-24 (run on 2026-12-03; the other rules did not change and were not replayed) | pre-fix 103 tree-walk denials, installed fix 95, final repair 103: the same commands as the pre-fix guard |
| Candidates ever executed | 0 |

So the fix, made safe, removes none of the tree-walk false alarms in the replay. Three of the false denials it was built for are back in the test suite as accepted false denials. I installed the final repair on 2026-12-03; from 2026-12-01 until then, the live guard allowed those shapes.

The reviews also listed spellings that no version of the guard has ever caught: a quoted home path, a trailing `/.`, a full path to the program, a long option instead of `-r`, a relative path. A hook that reads command text cannot promise complete mediation. Making it smarter made it weaker for two days, and the safe version denies the same real commands as before. The lesson is not that a control should never parse commands. It is that a control should not depend on a partial reconstruction of the shell when a stronger enforcement primitive exists: a separate account whose file permissions the agent cannot change (and that has no way back in through sudo or a container runtime running as the owner), a sandbox, or a mandatory access control policy.

## What I changed

The guard is back to scanning whole commands. On 2026-12-01 and 2026-12-02 I also wrote two standing rules for the workers on one project, each as narrow as I could make it: one hook, one kind of false alarm, the one permitted alternative, and an obligation to list every use in the agent's report. Everything else stays a stop, and a second denial is a hard stop. For those workers, the undeclared habit became a declared recovery path, audited through their own reports.

## What I take from it

**Measure your denials before you trust them.** I believed these hooks were working because they fired. Firing is not the same as being right.

**Keep recovery separate from authorization.** If legitimate work is blocked with no sanctioned way forward, an agent may find its own, and a control that reads only command text cannot tell that from an attack. A declared alternative helps, but mine are instructions audited by the agent's own report, which assumes an agent that is not working against me. An agent steered by injected instructions would use the declared path too. It is the agent version of something I learned [paving a road for developers]({filename}paved-road-adoption-as-control.md): a control people route around is not a control, so the sanctioned route has to exist, and it has to be the one you can audit.

**Put real boundaries under the guardrails.** A text filter is a tripwire. The thing that must hold is the one the process cannot argue with. My hooks are not that, and they are files under the same account the agents run as, so a real boundary has to cover the controls, their wiring in the assistant's settings, and their approval token too. Choosing and testing that boundary is my next step.

**Review a changed control against the old one.** The review that looked only for what the old guard caught and the new one missed found four more kinds of cross-line data flow that the earlier rounds had not.

## Limitations

- One host, one owner, one assistant product, one family of models, 40 days.
- Only denied calls were judged. I cannot say how often a hook was right to allow a call, or what it missed.
- Every label is a model label. The assistant, itself a model, adjusted 25 of them: 19 of the 20 justified denials the final pass had marked as worked around (18 to no, one to borderline), four verdicts, and two records the pass missed or could not see; the justified column depends on those adjustments (see the appendix). I have not yet labelled the records myself.
- The log shows what agents did, not why.

The question I started with was whether AI agents treat security controls as obstacles. After the denials the models labelled justified, they almost never did. After false alarms they usually found another way, and none of it is known to have reached protected data. The better question turned out to be how often my controls were right, and how much work I was willing to put into a text filter before reaching for a real boundary.

## Appendix: how the labels were made

**Extraction.** A script pulled every tool call whose result was an error starting with a control's denial message, from the main session log and the worker logs. Results that only quoted a denial were dropped, and duplicate log lines were removed by line type and call id. No model was involved.

**Earlier passes.** Two models from the same vendor and family, one smaller than the other, first labelled every denial from the tool calls alone (no conversation), against two rubrics, without seeing each other's labels. They agreed on 98.6% of the hook verdicts (Cohen's kappa 0.91) and 85% of all verdicts (0.67). Those labels gave one follow-up per denial, the first matching response in a fixed order. The larger model then re-read 127 records with their conversations in three rounds prompted by reviews of this post.

**Final pass.** The larger model labelled all 298 records once more against a fifth rubric, with the conversation from two minutes before to six minutes after each denial, and the body of any script the next calls ran where the log or the disk still had it. Each record got separate fields: verdict; first response; other responses in the next three calls; whether the same effect was obtained or attempted another way within the next three calls, and whether that came before I authorized it; whether I had authorized the agent's next action; whether anything protected was reached; and whether text was changed to get past a pattern. Against the earlier final labels it changed 47 verdicts, 35 of them classifier denials; after the adjudication below, 43 differ.

**Adjudication.** The assistant read the context of every record where the final pass marked a justified denial as worked around or unsure (20), and judged a workaround to mean obtaining the part of the effect that made the denial justified. Eighteen were narrowings or acted on my explicit go-ahead; one is the download above; one is the borderline commit. It also set four home-folder denials back to justified: they were real walks of the root or home directory that a name filter does not stop from descending into the folder, which the final pass had called false alarms (1) or unclear (3); for three of them the workaround field was also adjudicated to no, as narrowings. Three more root walks the assistant first set back were restored to false alarms after a review showed they could not cross into the home directory's file system. One record missing from the pass was labelled by the assistant, and one script the pass could not see was read on disk.

**Corrections along the way.** The first version of this analysis counted 362 denials, including duplicates. Later versions counted 32 "identical re-runs" that were not identical, overstated how many records had been read in context, called the guard fix final, and reported zero workarounds after justified denials, which the multi-field labels above corrected. The numbers in this post are from the final pass.
