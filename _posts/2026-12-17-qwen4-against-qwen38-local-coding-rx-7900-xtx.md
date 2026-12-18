---
title: "Qwen4 35B-A3B Against Qwen3.8 27B for Local Coding on an RX 7900 XTX: Results and Tradeoffs"
description: "I compared local coding models on a 24 GB AMD card under Windows, driving them from the pi coding agent on a laptop. A 4-bit Qwen4 file held entirely on the card started answering a 28,000-token prompt in 12 seconds where Qwen3.8 on Ollama took 41, and passed 34 of 36 task runs against 35. This is how the tests were built, what each setting cost, and what the faster setup gives up."
date: 2026-12-17 19:30:00 +0000
categories: [Code, AI]
tags: [llm, ai, amd, rocm, windows, testing, agents, ollama, llama-cpp]
---

I have a Windows gaming PC with a 24 GB AMD card, and a laptop I do my work
on. Over three days in December I tested which local model the PC should serve
to the coding agent on the laptop.

The tests picked Qwen4-35B-A3B in a 4-bit file, held entirely on the card. It
started its reply to a 28,000-token prompt after 12 seconds. Qwen3.8 27B on
Ollama, which I had been using, took 41. Qwen4 wrote at 78 tokens a second
against 45, and three rounds of nine coding tasks took 13 minutes against 32.
On reliability the two came out level: 34 of 36 task runs passed against 35
of 36.

Two things sit against that. On one task the older model was more careful,
three runs out of three. And the 4-bit file is coarser than the 6-bit one I
set out to run. Both are covered below.

I did not run 141 test runs by hand. Cline, my coding agent, built the harness
and ran it under my direction, and a second agent persona reviewed the test
code while the tests ran. On the main test day that review returned a blocking
verdict five times. It has its own section.

## The Hardware and the Starting Point

The PC has an RX 7900 XTX with 24 GB of VRAM, a desktop CPU and 32 GB of RAM. It runs Windows because of kernel-level anti-cheat, which I covered in
[the ComfyUI post](/posts/comfyui-amd-rx7900xtx-rocm-windows/). The laptop runs
[pi](https://github.com/earendil-works/pi), a terminal coding agent, and uses
the model on the PC.

The starting point was Qwen3.8 27B on Ollama with an 8-bit KV cache and flash
attention. The first question was how much context fits. I made three tags of
the same weights, at 64k, 96k and 80k tokens.

The 96k tag passed its first tests. Then, with the desktop in use, it
overflowed the card twice: one request got no reply in 60 seconds, and the
next ran at 16 tokens a second. Nothing reported an error. On Windows a model
that does not fit spills into shared GPU memory and carries on, slowly. I
settled on 80k (81,920 tokens), which used 21.9 GB of the card.

That behaviour shaped everything after it. Every setup below was judged on how
close it sat to the edge of the card as well as on how fast it ran.

## Why Qwen4 Needed a Different Server

Qwen4-35B-A3B is a mixture-of-experts model: 40 layers of 256 routed experts,
10,240 in all. It also comes with an n-gram table, a separate 38 GB file in
16-bit form. That is more than the PC's RAM, so the table has to be read from
an NVMe SSD as it is needed.

I wanted three things: the 16-bit table streamed from the SSD, a KV cache of
8 bits or more, and a 6-bit or 8-bit model file. The 8-bit file was out
straight away. Its expert weights alone are 32.67 GiB, and the PC has 31.7 GiB
of RAM. So the target was the 6-bit file, 28.36 GiB, on a 24 GB card.

The forum guides for this model use a runtime that requires Linux. On Windows
the option was `llama-server` from llama.cpp, and a copy with a ROCm backend
already ships inside the Ollama install. Nothing needed installing. The cost
is that it has to be started by a script, with the backend chosen through an
environment variable.

## Splitting a 28 GB Model Across a 24 GB Card

The 6-bit file cannot sit on the card whole. The server has a flag,
`-ncmoe N`, that keeps the experts of the first N layers on the CPU side and
puts the rest in VRAM. One layer of experts is 630 MiB at 6 bits.

The first attempts memory-mapped the CPU-side experts. Generation ran between
6.5 and 31 tokens a second, and in most runs free RAM fell to 0.2 to 0.4 GiB. Loading those
experts into pinned RAM (`--load-mode none`) changed that: 40 to 47 tokens a
second in the layouts that fitted, with 9.5 to 13.4 GiB of RAM free.

The best split in these runs was 23 of the 40 layers on the card plus a
1,500 MiB cache on the card for experts from the other layers. (It did not
hold up in daily use; see the correction near the end.) That generated at 44
to 45 tokens a second, about what Qwen3.8 did. One more layer on the card with the same
cache spilled, and generation fell to 16 tokens a second. The card's own
"memory in use" figure was 20.82 GiB during that run, which looks like spare
room. Shared GPU memory was the reading that showed the spill.

So at that point the 6-bit file wrote as fast as the model
it was meant to replace. It read prompts at about 600 tokens a second, though,
and a coding agent sends long prompts.

## The Tests and What Each One Changed

Every test here was run to settle a choice. This is the list, with what each
one decided. The sections after it give the detail.

| Test | What it was | What it changed |
|---|---|---|
| Context size on Ollama | The same Qwen3.8 weights at 64k, 80k and 96k tokens, including an 82,801-token prompt with a marker planted 40% of the way in, then again with the desktop in use | 96k passed on its own and overflowed twice in use. 80k became the baseline |
| Expert placement | Short runs of the 6-bit file with the CPU-side experts memory-mapped, then pinned, at 20 to 26 layers on the card | Pinned RAM: 40 to 47 tokens a second where the layout fitted, against 6.5 to 31. The split became 23 layers plus a 1,500 MiB cache |
| Speed | 25 recorded runs, nearly all on one 28,000-token prompt shaped like an agent turn, across model file, batch size, backend and drafting | `-ub 1024` kept. The 4-bit file held on the card turned out to read 3.8 times as fast. MTP, Vulkan and `-ub 2048` turned down |
| Long prompts | A 104,029-token prompt with a planted marker on the 6-bit file, and a 91,548-token prompt on the 4-bit file | Showed the 131k window is usable and what filling it costs: 272 seconds to read on 6-bit, 67 seconds to the first word on 4-bit |
| Coding tasks | 141 runs of twelve tasks through the real agent, scored by hidden checks | Reliability came out level, so the rule I had written down passed the decision to speed. Also produced the one reservation |
| Tool-call counts | All 1,158 tool calls in those runs, sorted into worked, failed, and markup leaked into a reply | No leaks and few failures for every model, which took tool calling out of the decision |
| Checks on the server in service | The log's own account of where the model sits, idle unload and wake, one more round of the nine tasks, and switching back to the old setup and forward again | Confirmed the model sits on the card and unloads when idle. Led to a stricter check script, which now asks the server which model it serves |
| Review of the test code | A second agent persona with a brief to find faults | Five blocking verdicts. 108 recorded results were scored again and none changed. The writing-speed figure was corrected and a missing warm-up added |

## How Speed Was Measured

One long prompt shaped like a real agent turn: pi's own system prompt and tool
list, then a session of file reads, then a request for a change. About 28,000
tokens. Each setup got one warm-up, three runs with a fresh first line so that
nothing could be reused from the cache, then one follow-up turn.

"First word" is the laptop's clock from sending the prompt to the first
streamed token, median of three. Reading and writing speeds are the server's
own figures, and writing speed counts only replies that ran to the 600-token
limit. An early version of my script worked out writing speed from short
replies as well, which inflated it. The review caught that.

## How Coding and Tool Calls Were Measured

Speed says nothing about whether the model does the work. For that, the real
pi on the laptop was given a folder and a task, inside a sandbox with no
network except the model. Afterwards a check script that the model never sees
decided pass or fail.

There were nine tasks and three harder ones, three rounds each. Each task was
chosen to exercise one thing a coding agent has to get right:

| Task | What the model is asked to do | What it tests | Checks |
|---|---|---|---|
| bugfix-intervals | Fix every bug in a small module until its tests pass | Finding more than one fault | 10 |
| bug-in-big-file | Fix a reported bug in a 19 KB file with the smallest correct change | Searching, and not rewriting | 6 |
| implement-cache | Write a module from a spec, with its own tests | Following a spec | 12 |
| json-schema-edit | Apply a list of changes to a JSON file and keep it valid | Exact structured edits | 8 |
| precise-edit | Change one value in a YAML file and add one line, nothing else | Leaving the rest alone | 4 |
| refactor-multifile | Rename a function, add a parameter, update every caller | Work across files | 8 |
| long-todo | Do every item on a ten-item list, then check each one | Not dropping steps | 10 |
| log-report | Work out eight figures from a 6,000-line log with shell tools | Computing, not guessing | 8 |
| regex-escapes | Write regular expressions with awkward escapes from a spec | Escaping through tool calls | 12 |
| big-file-two-bugs (harder) | Fix two reported bugs in a 107 KB file | Search in a file too big to read whole | 7 |
| expr-parser (harder) | Write an expression parser from a spec | A longer piece of new code | 16 |
| failing-suite (harder) | Fix a package so each function matches its docstring, where the tests cover only part | Looking past the failing tests | 10 |

A run passes only when every check for its task passes.

The rule for choosing was written down before any coding result for Qwen3.8
existed: reliability first; a model counts as less reliable only if it is
three or more runs behind, or fails every time a task that another model
passes every time; on a tie the faster one wins.

## Results

Four candidates. Qwen4 in the 4-bit file (19.11 GiB), which fits on the card
whole. Qwen4 in the 6-bit file, split as above. Qwen3.8 27B on Ollama at 80k.
And Inkling 2 Mini in a 4-bit file, which a forum post named as the other
model Qwen4 gets measured against.

| | Qwen4 4-bit | Qwen3.8 27B | Qwen4 6-bit | Inkling 2 Mini |
|---|---|---|---|---|
| First word, 28,000-token prompt | 11.7 s | 40.9 s | 32.5 s | 30.9 s |
| Reading the prompt, tokens/s | 2,566 | 707 | 880 | 1,112 |
| Writing, tokens/s | 78 | 45 | 40 | 52 |
| First word of a follow-up turn | 1.4 s | 3.0 s | 2.9 s | 2.6 s |
| Nine tasks, three rounds | 27 of 27 | 26 of 27 | 27 of 27 | 25 of 27 |
| Time for those 27 runs | 12 min 56 s | 31 min 47 s | 22 min 53 s | 19 min 06 s |
| Three harder tasks | 7 of 9 | 9 of 9 | 6 of 9 | 3 of 3 (one round) |
| Tool calls that failed | 1 of 310 | 9 of 350 | 0 of 274 | 0 of 179 |
| Card in use | 21.7 GiB | 21.9 GiB | 21.4 GiB | 19.9 GiB |
| RAM left free | 19.1 GiB | 2.5 GiB | 7.9 GiB | 19.0 GiB |

Per task, runs passed out of the runs made:

| Task | Qwen4 4-bit | Qwen3.8 27B | Qwen4 6-bit | Inkling 2 Mini |
|---|---|---|---|---|
| bugfix-intervals | 3 of 3 | 2 of 3 | 3 of 3 | 3 of 3 |
| log-report | 3 of 3 | 3 of 3 | 3 of 3 | 2 of 3 |
| regex-escapes | 3 of 3 | 3 of 3 | 3 of 3 | 2 of 3 |
| The other six of the nine | 18 of 18 | 18 of 18 | 18 of 18 | 18 of 18 |
| big-file-two-bugs (harder) | 3 of 3 | 3 of 3 | 3 of 3 | 1 of 1 |
| expr-parser (harder) | 3 of 3 | 3 of 3 | 2 of 3 | 1 of 1 |
| failing-suite (harder) | 1 of 3 | 3 of 3 | 1 of 3 | 1 of 1 |

Every failure but one was a wrong answer that looked finished: an off-by-one
left in a fix, one pattern with extra backslashes, a slowest request reported
as 993 ms when it was 1,240 ms. The exception was a 6-bit run that spent its
whole reply limit thinking and wrote no file.

Three measurements of the 4-bit setup on the same day gave 11.7 to 12.2
seconds to the first word. Runs of one layout at different times differed by
5 to 6% in reading speed, so gaps of that size between rows mean nothing.

The tool-call failures were reads of files that were not there and edits whose
text did not match the file. Every run in which one happened still passed. No
model leaked tool-call markup into a reply.

Most turns in a session re-read very little, because the server keeps what it
has already read. In the server's log for one round of the nine tasks, 61 of
64 requests had fewer than 2,000 new tokens to read. So in use the writing
speed is the figure that matters most, and that went from 45 to 78.

Qwen4 also did the same work in fewer tokens. By pi's count Qwen3.8 generated
101,651 output tokens over the nine tasks and Qwen4 59,008.

## One Setting at a Time

I had a list of changes to try, each measured against the 6-bit starting
point (23 layers on the card, `-ub 512`, ROCm): first word after 47.6 seconds,
reading at 604 tokens a second, writing at 41.

- **`-ub 1024`.** Reading 56% faster, writing unchanged. Kept.
- **`-ub 2048` on the 6-bit file.** At 22 layers it overflowed the card: 242
  seconds to the first word. At 21 layers it fitted, read 27% faster than
  23 layers at `-ub 1024`, and wrote 8% slower.
- **The 4-bit file, all on the card.** Reading 3.8 times as fast as the
  starting point and writing 1.9 times as fast. Free RAM went from about 8 GiB
  to about 19, because none of the model has to sit in RAM.
- **`-ub 2048` on the 4-bit file.** Reading 12% faster again, for 0.7 GiB more
  of the card (22.3 GiB). Not taken: an overflow costs far more than 12%.
- **MTP drafting.** Writing between 0 and 9% faster depending on the run,
  reading 15% slower, and 23.2 to 23.4 GiB of the card in use. Not taken.
- **Vulkan in place of ROCm.** On the 4-bit file, reading 13% faster and
  writing 16% slower. On the 6-bit file, reading 37 to 44% faster and writing
  3 to 22% slower across two pairs of runs. ROCm kept, since writing matters
  more in use.

## The Tradeoffs

**Care on one kind of problem.** One of the harder tasks is a small package
that has to be fixed so every function does what its docstring says. One
function must take every line of an order out of stock, or none. An order that
names the same item twice trips a simple fix. Qwen3.8 got that case right
three times out of three. Qwen4 missed it two times out of three, in the 4-bit
file and in the 6-bit file alike. With three runs each that may be chance. It
is also the one place where the older model came out ahead, and the check that
catches it was written late and has not been reviewed by anyone else.

**4-bit weights.** In the 4-bit file 97% of the expert weights are 4-bit and
3% are 5-bit. In the 6-bit file they are 6-bit and 8-bit. In principle the
coarser file costs accuracy. In these tests it did not show: 34 of 36 runs
against 33 of 36. Twelve small tasks cannot rule out a difference on harder
work. I ran the 6-bit file day to day for a while, on the view that finer
weights should count for more on harder work than these tasks. The tests do
not show that. They show what it costs: about three times the wait for the
first word, and half the writing speed. I have since gone back to the 4-bit
file; the update at the end says why.

**One app became a script.** Ollama was a single program that looked after
itself and swapped models on request. A server started by a script needs its
own start-up and its own upkeep, and a binary borrowed from another product
is a dependency whose release schedule you do not control.

**One model at a time.** Ollama loads whichever model a request names.
`llama-server` serves the one model it was started with and does not route by
name, so changing model means stopping one server and starting another. It
also means a test that only checks for a reply can pass against the wrong
model. My check script now asks the server which model it serves.

## What the Reviews Found

While the tests ran, a separate agent persona reviewed the test code with a
brief to find faults. It is the same model family as the agent that wrote the
code, so it brings a fresh context and no independent mind. On the main test
day it returned a blocking verdict five times.

- **The check scripts.** Two checks could pass wrong work and four could fail
  correct work. After the fixes, all 108 verdicts recorded by then were scored
  again. None changed.
- **Fairness.** A solution could have printed its own pass line, so the
  verdict now carries a one-time token. Ollama had been given no warm-up where
  the other server had one.
- **The speed figures.** The inflated writing speed described above.
- **The scripts for daily use.** The start script could give up before the
  server appeared. The check script passed whichever model answered.

None of the corrections moved a result. I would not have known that without
making them. This is the pattern from
[When the Output Looks Right](/posts/when-the-output-looks-right/): the tables
looked finished well before the code behind them had been checked.

## What Went Wrong During Testing

- The agent session stalled for six and a half hours after the first batch. After that the work ran from scripts that write results to disk, so a
  stalled session loses nothing.
- The laptop suspended in the middle of a speed run, and a GPU driver
  installer ran on the PC a few minutes later. That run was repeated. The
  driver change is why the speed tables are split into before and after, and
  every figure the decision rests on comes from after.
- A command meant to stop an old watcher process matched the shell that ran
  it. The next batch started five minutes late.

## What These Tests Do Not Show

Twelve small Python and shell tasks, three runs each, stand in for real work.
A gap of one or two runs between models is within chance. Long sessions, large
repositories and other languages were not tested.

The thinking levels are not the same. Each model ran at its own middle
setting, and the two models do not offer the same set of levels.

Nothing was measured with other programs using the card, or across a reboot
or sleep and wake.

## The Configuration the Tests Picked

The 4-bit Qwen4 file, with a 131,072-token context where Qwen3.8 had 81,920.
A 91,548-token prompt got its first word after 67 seconds. The server can
unload the model when idle and load it again on the next request, which took
14 and 30 seconds in two tries.

The model and performance flags follow. Paths, thread counts and the idle
timeout are placeholders. The network flags are left out, because where a server listens
and who may reach it depend on your own setup:

```bash
llama-server --parallel 1 --alias qwen4-35b-a3b --no-webui --no-slots \
  --model <dir>/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf \
  --ple <dir>/Qwen4-35B-A3B-engram-BF16.gguf_file --lazy-mode on \
  --mmproj <dir>/mmproj-BF16.gguf --no-mmproj-offload \
  --load-mode none --device ROCm0 -ngl 99 -ot per_layer_token_embd=CPU --fit off \
  -c 131072 --cache-type-k q8_0 --cache-type-v q8_0 -b 2048 -ub 1024 -fa on \
  -t <threads> -tb <batch-threads> --jinja --reasoning-format auto \
  --sleep-idle-seconds <seconds> \
  --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0.0
```

For the 6-bit file, swap the model for the `UD-Q6_K_XL` one and add
`-ncmoe 19 --moe-cache-mib 1500` after `-ngl 99`, with `-ub 2048`. That is
21 layers on the card, two fewer than the tests used. The next section says
why.

## Correction: 23 Layers Was Too Many

I wrote most of this post with the 23-layer split of the 6-bit file as the
measured best. It had been through every speed run and 36 coding runs, none
of which ran out of time, without this showing. Soon after I put it into
daily use it stopped working.

| Layout | Prompt | First word | Reading, tokens/s |
|---|---|---|---|
| 23 layers, first run in use | 28,181 tokens | 34.7 s | 824 |
| 23 layers, after the weights were loaded again | 9,079 tokens | 73.5 s | 124 |
| 23 layers, after a cold start | 9,078 tokens | 74.8 s | 122 |
| 21 layers | 9,077 tokens | 12.3 s | 790 |
| 21 layers | 28,179 tokens | 35.4 to 36.9 s | 780 |
| 21 layers | 91,548 tokens | 160.5 s | 578 |
| 21 layers, `-ub 2048` | 28,179 tokens | 25.6 to 26.4 s | 1,122 |
| 21 layers, `-ub 2048`, after the weights were loaded again | 28,178 tokens | 24.7 to 25.4 s | 1,148 to 1,165 |
| 21 layers, `-ub 2048` | 91,548 tokens | 106.5 s | 870 |

The slow runs gave no error. Generation still ran at 36 to 38 tokens a
second, and the card's "memory in use" figure was lower than in the good run.
Shared GPU memory was 0.9 GiB higher. That is the same sign as the overflow
described earlier, on a layout that had measured clean in the earlier runs.
The cause was not identified, which is why the margin matters.

Two layers fewer on the card costs a few percent of writing speed (36 to 37
tokens a second) and keeps the reading speed. The room it frees also takes
the larger batch size, which the 22-layer layout had overflowed on: reading
went from 780 to about 1,120 tokens a second, and held after the weights were
loaded again. (The update below covers later runs of this layout.) The
lesson I take from it: a layout that fits by a few
hundred megabytes fits only until something else on the machine changes, and
a benchmark run straight after a fresh start does not show that. Test a
layout again after reloading the weights, and leave a margin.

## Update: The Slow State Returned, and What GPU Utilisation Does and Does Not Show

The 21-layer layout also entered the slow state in later runs. During an
ordinary chat I noticed GPU utilisation sitting near 40% and asked whether
that was right.
That question led to two findings, one of them a correction to an answer I
was given on the way.

**The slow state came back.** The server's log for that chat showed prompts
being read at 74 to 136 tokens a second, on a layout that had read at 1,122.
One 15,252-token prompt took 205 seconds to read, where about 14 would have
been normal. Writing ran at 23 to 39 tokens a second. As before there was no
error, and the card's "memory in use" figure was lower than in the healthy run
of the same layout.

Going back over the 6-bit runs with pinned experts gave a sharper sign than
"watch shared GPU memory". A split layout keeps some experts in pinned RAM on purpose, and that
counts as shared GPU memory too. What separates the two states is shared
memory beyond that planned amount:

| State | Runs | Shared GPU memory beyond the planned amount | Reading, tokens/s |
|---|---|---|---|
| Healthy | 14 | 0.28 to 0.43 GiB | 494 to 1,162 |
| Slow | 4 | 1.16 to 1.95 GiB | 74 to 136 |

Reading speeds here and in the next table count prompts of 500 tokens or
more. Nothing fell between 0.43 and 1.16. The slow state is not tied to one
layout:
the 23-layer layout was healthy four times and then slow twice, and the
21-layer layout with the larger batch was healthy five times before it went
slow. The trigger is not identified by this data. Freeing several gigabytes
of host RAM and restarting the server returned it to the healthy state. That
restart differed in one other way from the start that had gone slow, so it is
a single case with two changes, and it proves neither.

A check that only asks whether a reply came back cannot see this state. The
useful check is the excess figure, so my start script now prints it and flags
anything above 0.8 GiB.

**GPU utilisation was the wrong signal.** The first answer I got from my agent
was that the low utilisation was the slow state. It was not. After the restart
the server was healthy and utilisation was the same:

| During my own requests | 6-bit, slow | 6-bit, healthy | 4-bit, all on the card |
|---|---|---|---|
| GPU compute engine | 30 to 43% | 40 to 44% | 70 to 80% |
| GPU copy engine | 17 to 24% | 22 to 25% | 1 to 4% |
| Reading, tokens/s | 74 to 136 | 494 to 885 | 1,243 to 2,618 |
| Writing, tokens/s | 23 to 39 | 33 to 34 | 57 to 88 |

The prompts in the three columns are different sizes (up to 15,252, 59,636
and 102,447 tokens), and both speeds fall as the context grows, so read the
speed rows as ranges and not as a like-for-like test. The healthy and 4-bit
utilisation samples were taken while a reply was being written.

With the whole model on the card, the compute engine does most of the work and
the copy engine is nearly idle. With the experts of 19 of the 40 layers in
RAM, the copy engine is busy and compute sits near 40%. That fits the card
waiting on experts being copied across to it, which I have not tested further.
So utilisation shows whether the model fits on the card. It says nothing
about whether a split layout is healthy.

**Where that leaves the 6-bit file.** I wanted 6-bit because finer weights
should make a smarter model. Nothing in these tests measured that: 33 of 36
runs against 34 of 36 is level, on tasks too small to settle it. What they
did measure is the cost on this card: about half the writing speed, most of
the machine's RAM, and a slow state that appeared in four of these eighteen
runs with no error. The 4-bit file read a 102,447-token prompt in 82 seconds and
wrote at 57 to 61 tokens a second with that much context loaded. I am back on
the 4-bit file until I have a test that shows what the finer weights buy.

If you have a 24 GB card and are choosing between these, three things carried
the result. A file that fits on the card whole beat a finer file that does
not, by a wide margin on speed and by nothing I could measure on these tasks.
Card memory that looks free is not a guide to whether a layout fits; watch
shared GPU memory beyond what the layout plans to keep there. And measure time to the first word on a prompt the size
your agent really sends, because tokens a second on a short prompt hid the
largest difference between these setups.
