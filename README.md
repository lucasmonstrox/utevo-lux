<p align="center">
  <img src="plugins/utevo-lux/assets/logo.png" alt="Utevo Lux" width="172">
</p>

<h1 align="center">Utevo Lux</h1>

<p align="center">Software skills inspired by Tibia. From the first conversation to the fixed PR.</p>

```text
hi → mission → equip → hunt → look → exura
                  bug ↗
```

<img src="plugins/utevo-lux/assets/hi-npc.gif" alt="Cipfried" width="20"> **[hi](plugins/utevo-lux/skills/hi/SKILL.md)** — Opens the dialog with the NPC: one decision at a time until the quest and the route are clear.

<img src="plugins/utevo-lux/assets/mission-scroll.gif" alt="Scroll" width="20"> **[mission](plugins/utevo-lux/skills/mission/SKILL.md)** — Takes the mission from the quest log: finds answers in code, history, and the web, with evidence.

<img src="plugins/utevo-lux/assets/magic-sword.gif" alt="Magic Sword" width="20"> **[equip](plugins/utevo-lux/skills/equip/SKILL.md)** — Gears up for the hunt: steps, dependencies, acceptance criteria, and verifications before anyone attacks.

<img src="plugins/utevo-lux/assets/hunt-dragon.gif" alt="Dragon" width="20"> **[hunt](plugins/utevo-lux/skills/hunt/SKILL.md)** — Attacks the code: executes the plan and loots the proof that it works.

<img src="plugins/utevo-lux/assets/look-golden-helmet.gif" alt="Golden Helmet" width="20"> **[look](plugins/utevo-lux/skills/look/SKILL.md)** — Looks at the item a friend found: PR, issues, and discussions; points out demonstrable problems.

<img src="plugins/utevo-lux/assets/exura-health-potion.gif" alt="Health Potion" width="20"> **[exura](plugins/utevo-lux/skills/exura/SKILL.md)** — Heals the PR wounded on the hunt, including what Codacy and SonarQube report: one commit per change, a reply at the source, and every thread resolved.

<img src="plugins/utevo-lux/assets/bug.gif" alt="Bug" width="20"> **[bug](plugins/utevo-lux/skills/bug/SKILL.md)** — Tracks the bug to its lair and finds the root cause; slays it when asked or with `--fix`.

Use the step the work needs. The sequence is not mandatory.

Briefs, research, plans, progress, and reports stay **in the conversation**. The skills read existing documentation but do not create or update docs, wishlists, or feature records. They do not require a specific stack, ID system, MCP, or model.

## Install as skills — short names

In the project where you want to use the skills, with Node.js 22.20+ and Git available:

```sh
npx skills add lucasmonstrox/utevo-lux --agent claude-code codex cursor --skill '*'
```

The installer lets you choose the destination and method. To install in all your projects, add `--global`. To install for a single agent, keep only its name after `--agent`.

To pick one skill or check the catalog before installing:

```sh
npx skills add lucasmonstrox/utevo-lux --list
npx skills add lucasmonstrox/utevo-lux --agent codex --skill mission
```

In Claude Code and Cursor, use `/hi`, `/mission`, `/equip`, etc. In Codex, select the skill in the picker or mention `$hi`, `$mission`, `$equip`, etc. The invocation format belongs to the agent; the instructions are the same.

The installer is the [Vercel Skills CLI](https://github.com/vercel-labs/skills). Each skill can be installed separately and ships with whatever files it references.

## Install as a plugin from the marketplace

The **repository** is where the files live. The **plugin** is the package of the seven skills. The **marketplace** is the catalog that says where to find that package. No website or server is needed.

This repository provides the catalogs for the three agents, all pointing to the same package in `plugins/utevo-lux/`.

### Claude Code

Inside Claude Code:

```text
/plugin marketplace add lucasmonstrox/utevo-lux
/plugin install utevo-lux@utevo-lux
```

The first `utevo-lux` identifies the plugin; the second, the marketplace. Choose the install scope in the interface and reload plugins when prompted.

Plugins are namespaced in Claude: `/utevo-lux:hi`, `/utevo-lux:mission`, etc. To keep `/hi` and the other short names, use the direct skill install above. Avoid installing both forms in the same scope unless you want duplicate commands. [Official documentation](https://code.claude.com/docs/en/plugins)

### Codex

In the terminal, on a version with plugin support:

```sh
codex plugin marketplace add lucasmonstrox/utevo-lux
codex plugin add utevo-lux@utevo-lux
```

Open a new conversation and select the installed skill. The catalog lives in `.agents/plugins/marketplace.json`; the package manifest lives in `.codex-plugin/plugin.json`. [Plugins in Codex](https://learn.chatgpt.com/docs/build-plugins)

### Cursor

The direct install with `npx skills add` above makes the skills available in Cursor. To test the package as a local plugin, clone the repository and copy the **entire `plugins/utevo-lux` folder** to `~/.cursor/plugins/local/utevo-lux`, then reload the window and check Customize.

The `.cursor-plugin/marketplace.json` catalog prepares the repository for distribution as a plugin. Listing in Cursor's public store requires submission and review; having this repository does not mean it is listed there. [Official documentation](https://cursor.com/docs/plugins)

## Usage

```text
/hi I want to improve the sign-up flow
/mission Compare the options based on the brief above
/equip Plan the direction we chose
/hunt Execute the plan above
/bug The form submits twice --fix
/look https://github.com/owner/repo/pull/123
/exura https://github.com/owner/repo/pull/123
```

Adapt the prefix to your install mode. A new session needs to receive the previous plan/context: the skills do not generate memory files.

`look` delivers the review in the conversation; `--publish` or an explicit request authorizes publishing to the PR. Explicitly invoking `exura` includes reading the code-quality analyzers (Codacy, SonarQube), fixing, testing, committing, pushing, replying, ticking the analyzers' test suggestions with a separate comment for each, and resolving every thread; `--local` prepares the commits and drafts without pushing or commenting. Each one respects the available authorizations and tools.

GitHub reviews need access through the connector or the `gh` CLI. External research needs search/web access. UI verification needs a real browser; unavailability is stated.

## Evidence

Each skill instructs an agent to work a certain way. Those instructions are claims about how a model behaves, and most of them have been measured by someone.

This section collects the papers and benchmarks behind them, one entry per benchmark, grouped by skill. Each entry says what the benchmark measures, what it reports, which step of which skill relies on it, and where the finding stops holding. Every source listed here was opened and checked at the source, not recalled from memory.

### `hi`

<details>
<summary><b>Sharded instructions</b> — what does asking one question at a time cost?</summary>

**Used in** · [`hi` › Discussion mechanics](plugins/utevo-lux/skills/hi/SKILL.md#discussion-mechanics-one-decision-at-a-time) — one question and one decision per message, and the internal record of what is confirmed, provisional, rejected or still open.

**Benchmark** · [LLMs Get Lost In Multi-Turn Conversation](https://arxiv.org/abs/2505.06120) — Laban, Hayashi, Zhou & Neville, 2025 (`arXiv:2505.06120`). 15 models across eight families, over 200,000 simulated conversations, six generation tasks, ten runs per combination.

**What it measures.** A fully specified instruction is cut into "shards" — the first carries the high-level intent, the rest are clarifications — and at most one shard is revealed per turn. That is compared against delivering the same instruction whole. Two metrics separate the effects: aptitude, the 90th-percentile score, and unreliability, the gap between the 90th and 10th percentiles across repeated runs.

**What it reports.** A **39% average performance drop** in the sharded setting. The split is the useful part: "model aptitude degrades in a non-significant way between the full and sharded settings, with an average drop of 16%. On the other hand, unreliability skyrockets with an average increase of 112%." The cause is named: "LLMs often make assumptions in early turns and prematurely attempt to generate final solutions, on which they overly rely" — and "when LLMs take a wrong turn in a conversation, they get lost and do not recover."

**What it means for `hi`.** This is the closest thing to a direct test of the skill's central mechanic, and it points against it. Asking one question per turn is structurally the sharded condition. What `hi` does about it is keep an explicit internal record across turns and consolidate everything into a single brief at the gate, so the final artifact is delivered whole rather than reconstructed from a drifting conversation. Whether that is enough is not measured anywhere.

**Where the benchmark stops.** In the experiment the information already exists and is deliberately withheld; the model is being starved of something knowable. In `hi` the information does not exist yet — the user has not decided. That is a real difference, and it is why the finding is a warning rather than a verdict. But it does not dissolve the risk: the model still accumulates state across turns and still commits early. No study anywhere compares one-question-per-turn against a batched questionnaire on the quality of the resulting decision.

</details>

<details>
<summary><b>Bridge</b> — does a decision structure the user never sees improve the answer?</summary>

**Used in** · [`hi` › Discussion mechanics](plugins/utevo-lux/skills/hi/SKILL.md#discussion-mechanics-one-decision-at-a-time) — modelling the conversation as a decision tree that is never dumped on the user, and the internal record of what is confirmed, provisional, rejected, hypothetical or open.

**Benchmark** · [Bridging the Novice-Expert Gap via Models of Decision-Making: A Case Study on Remediating Math Mistakes](https://arxiv.org/abs/2310.10648) — Wang, Zhang, Robinson, Loeb & Demszky, NAACL 2024 (`arXiv:2310.10648`). Built by cognitive task analysis over 700 real tutoring conversations.

**What it measures.** Experts annotate the decisions they make silently before replying to a student's mistake: error identification, remediation strategy, intention. GPT-4 is then conditioned on that structure — which the student never sees — and its replies are compared against the same model with no structure. A second condition swaps the expert decisions for random ones, holding the format fixed.

**What it reports.** "Responses from GPT4 with expert decisions (e.g., 'simplify the problem') are +76% more preferred than without." With randomised decisions in the same slots, quality falls to **−97% relative to the expert version**. The control is what makes this useful: the benefit comes from what the structure contains, not from having a structure at all.

**Why `hi` works this way.** The skill keeps a running internal record — confirmed, provisional, rejected, factual hypothesis, open — and explicitly forbids dumping the tree on the user, previewing upcoming questions, or narrating the process. Bridge is the closest existing test of that arrangement: state the model reasons over, held out of the reply.

**Where the benchmark stops.** The framework there is expert-authored and specific to math remediation; nothing shows a generic tree helps. And the randomisation result cuts the other way too — a structure filled with the wrong content scored far below having none, so a sloppy internal record is not a free bet. `hi`'s five categories have never been validated as the right ones for a design conversation.

</details>

<details>
<summary><b>Ask-before-Plan</b> — should the agent look it up, or ask?</summary>

**Used in** · [`hi` › Discussion mechanics](plugins/utevo-lux/skills/hi/SKILL.md#discussion-mechanics-one-decision-at-a-time) — "verifiable facts are the agent's work… do not turn 'how do competitors do this?' into a preference question. Value, priority and accepted risk belong to the user."

**Benchmark** · [Ask-before-Plan: Proactive Language Agents for Real-World Planning](https://arxiv.org/abs/2406.12639) — Zhang, Deng, Ren, Ng & Chua, EMNLP 2024 Findings (`arXiv:2406.12639`). 1,000 training and 1,000 test samples with 2,800 dialogue turns, built on travel-planning requests that are deliberately missing details.

**What it measures.** Three things an agent has to get right on an underspecified request: predict that clarification is needed and ask for it, call tools to gather what is discoverable without asking, and produce a plan that satisfies the stated constraints. Scored by delivery rate, commonsense pass rate, hard-constraint pass rate and final pass rate.

**What it reports.** Removing the clarification step from the full framework drops hard-constraint pass rate from **19.2% to 8.4%**, delivery rate from 98.8% to 93.3%, and commonsense pass rate from 64.3% to 53.3%. Asking, and looking things up, roughly doubles how often the resulting plan honours what the user actually required.

**Why `hi` works this way.** The skill splits the work by who can settle it. Anything checkable — what a competitor ships, whether something already exists — is the agent's job, resolved or labelled as a hypothesis. Only value, priority and accepted risk go back to the user as a question. This benchmark is the planning-agent version of that split, and it measures the cost of skipping it.

**Where the benchmark stops.** Final pass rate is **0.1% with clarification and 0% without** — one fully passing plan out of 1,000. Clarifying doubles constraint satisfaction on a task that essentially nobody completes, so the direction is trustworthy and the magnitude is not transferable. And only half the rule is tested here: every number measures task accuracy, none measures user burden. Whether resolving facts yourself actually costs the user fewer turns or less patience is unmeasured, in this paper and everywhere else found.

</details>

<details>
<summary><b>FreshQA</b> — does searching the web beat answering from memory?</summary>

**Used in** · [`hi` › 4. Precedents](plugins/utevo-lux/skills/hi/SKILL.md#4-precedents-who-has-solved-something-comparable) — the mandatory current search, the line that model memory is not evidence, and the rule to open the page instead of trusting a search snippet.

**Benchmark** · [FreshQA](https://github.com/freshllms/freshqa), released with [FreshLLMs: Refreshing Large Language Models with Search Engine Augmentation](https://arxiv.org/abs/2310.03214) — Vu, Iyyer, Wang, Constant, Wei, Wei, Tar, Sung, Zhou, Le & Luong, 2023 (`arXiv:2310.03214`). The dataset is still maintained; it is revised on a rolling basis so the answers stay current.

**What it measures.** Questions sorted by how fast their answer decays — never-changing, slow-changing, fast-changing — plus questions built on a false premise. Grading is strict: a response counts only if every claim in it is correct and current.

**What it reports.** GPT-4 answering from its own parameters scores **28.6%**. The same model with search-augmented prompting scores **75.6%** — a gap of **47.0 points**. GPT-3.5 moves 26.0% → 56.0%. Gains run from +30 points on false-premise questions to +73.6 on never-changing ones.

**Why `hi` works this way.** The precedents stage asks what competitors ship today, whether an API already covers the case, whether the thing already exists. Those answers age, and a model's memory is frozen at training time. FreshQA is the benchmark built for exactly that class of question, which is why `hi` requires a current search there and states that model memory is not evidence.

**Where the benchmark stops.** [When Not to Trust Language Models](https://arxiv.org/abs/2212.10511) (Mallen et al., ACL 2023) finds unassisted models "remain competitive in questions about high-popularity entities" — searching a settled principle is not harmful, just unnecessary. And even with search, GPT-4 reaches only 59.2% on slow-changing questions: search shrinks the error, it does not close it. Search where the fact moves, not by reflex.

</details>

<details>
<summary><b>FollowBench</b> — how many rules can a model hold at once?</summary>

**Used in** · [`hi` › 6. Don'ts](plugins/utevo-lux/skills/hi/SKILL.md#6-donts-make-plausible-mistakes-explicit) — the ban on quotas, and the rule that a constraint only earns its place if a plausible failure justifies it.

**Benchmark** · [FollowBench: A Multi-level Fine-grained Constraints Following Benchmark for Large Language Models](https://arxiv.org/abs/2310.20410) — Jiang, Wang, Zeng, Zhong, Li, Mi, Shang, Jiang, Liu & Wang, ACL 2024 (`arXiv:2310.20410`, [ACL Anthology](https://aclanthology.org/2024.acl-long.257/)). 820 instructions across five constraint categories — content, situation, style, format, example — evaluated over 13 models at temperature 0.

**What it measures.** Constraints are added to a base instruction one at a time, giving five difficulty levels. Hard Satisfaction Rate "measures the average rate at which all constraints of individual instructions are fully satisfied"; Soft Satisfaction Rate "calculates the average satisfaction rate of individual constraints across all instructions". The gap between the two is the interesting part: it separates failing one rule from failing to hold the set.

**What it reports.** GPT-4's average HSR falls from **84.7% at level 1 to 61.9% at level 5**, while its SSR only falls 84.7% → 72.3% — individual rules keep being honoured well after the model stops satisfying all of them together. GPT-3.5-Turbo drops harder, 80.3% → 53.2%. The steepest category is example constraints, where GPT-4 goes from 87.5% to 42.5%.

**Why `hi` works this way.** Step 6 emits a set: invariants, out-of-scope items, unwanted use, prohibited shortcuts, rejected options. Each is a constraint, and the executor has to hold all of them at once. That is why `hi` refuses to write constraints to fill a quota and requires each one to trace back to a plausible failure found in the scenarios — every rule added past what the risk justifies makes the whole set less likely to survive.

**Where the benchmark stops.** It stacks constraints inside a single instruction in one turn, which is not the same shape as a brief handed to a separate agent later. It also varies count, not quality — nothing here says a well-written constraint survives better than a vague one. And it does not separate prohibitions from requirements, so it cannot answer whether a "don't" costs more than a "do".

</details>

<details>
<summary><b>Compositional constraint satisfaction</b> — where does a rule set break, and which rule survives?</summary>

**Used in** · [`hi` › 6. Don'ts](plugins/utevo-lux/skills/hi/SKILL.md#6-donts-make-plausible-mistakes-explicit) — "each constraint must be concrete, local and observable", and the ban on vague constraints and on quotas.

**Benchmark** · [Large Language Models Can Follow Instructions, But Not Many at Once: Phase Transitions in Compositional Constraint Satisfaction](https://arxiv.org/abs/2608.12426) — Vasileva, 2026 (`arXiv:2608.12426`, ARR May 2026 cycle; preprint, not yet a published venue). 15 models, 36 constraint types, 369,753 individual checks.

**What it measures.** Constraints are composed into a single instruction and each one is checked independently, so per-constraint compliance can be separated from all-at-once compliance. A second setting builds deliberately impossible instructions — two rules that cannot both hold — to see which one the model sacrifices.

**What it reports.** Per-constraint satisfaction decays as `mCSR(k) = 72.0% × 0.922^(k−1)` (held-out MAE 0.2pp). At eight constraints the model still passes any given rule about **41%** of the time but satisfies **all eight together only 5.7%** of the time, because "failures are nearly independent, which is what makes the accumulation multiplicative". Reliable following breaks down beyond **five to six** simultaneous constraints. Under forced impossibility, "prohibition beats requirement (N2: 91%, N1: 0%)" and "concrete inclusion beats abstract avoidance (L2: 73%, L1: 0%)".

**Why `hi` works this way.** Two of the skill's rules land exactly here. Constraints must be **concrete, local and observable** — the abstract-avoidance result is what happens to "don't be slow": it is the first thing dropped. And the ban on quotas is the count result: every rule added past what the risk justifies multiplies against all the others, and the set stops holding somewhere around six.

**Where the benchmark stops.** The survival numbers come from artificial impossibility scenarios built on lexical constraints — "no digits" against "sum to an integer", mandatory words against a lipogram. Those are not product invariants, so read the prohibition and concreteness findings as a strong analogy rather than a measurement of design Don'ts. This is also a preprint. And nothing here tests the shape `hi` actually recommends: whether a constraint written as a `wrong → intended` pair survives better than the same rule stated flatly.

</details>

<details>
<summary><b>Contrastive reflection</b> — does showing the intended version beat naming the mistake?</summary>

**Used in** · [`hi` › 6. Don'ts](plugins/utevo-lux/skills/hi/SKILL.md#6-donts-make-plausible-mistakes-explicit) — "when useful, use a short `wrong → intended` example".

**Benchmark** · [Contrastive Reflection for Iterative Prompt Optimization](https://arxiv.org/html/2606.30840v1) — Koh, Mo, Le, Zhan, Zheng, Bevis, Owen, Charney, Liu & Wu (LinkedIn), KDD 2026 Workshop on AI Agents for Information Retrieval (`arXiv:2606.30840`). Measured on HotpotQA exact match.

**What it measures.** Not exemplars inside a prompt — prompt revision. The method locates error-heavy regions of a task, then pairs each failure with a nearby success from the same region before handing both to a teacher model that proposes an edit. The control is the same loop given failures alone. The paper's own framing: "failures decide where the optimizer should look, but successes decide what the edit must preserve."

**What it reports.** Test accuracy goes from a 51.4% baseline to **60.4%** with contrastive pairs (+9.0pp), against **54.6%** for failure-only reflection (+3.2pp) — contrast beats naming the failure by **5.8 points**. The regression count matters as much: contrastive breaks **9** previously correct examples, failure-only breaks **19**.

**Why `hi` works this way.** A constraint that only names the mistake tells the executor what to stop doing and nothing about what to keep. The `wrong → intended` shape carries both halves, which is the same asymmetry this paper isolates: the failure locates the problem, the paired success is what stops the fix from destroying something that already worked.

**Where the benchmark stops.** This optimizes prompts across a dataset; it does not test a `wrong → intended` example written inside a single instruction, which is what `hi` actually does. One benchmark, one task family, a workshop paper. And the margin over an existing optimizer is thin — MIPROv2-light reaches +8.0pp against contrastive's +9.0pp, so the honest claim is that contrast beats failure-only, not that it beats everything.

</details>

<details>
<summary><b>Grounding in communication</b> — when is confirming worth what it costs?</summary>

**Used in** · [`hi` › Shared understanding gate](plugins/utevo-lux/skills/hi/SKILL.md#shared-understanding-gate) — presenting a compact brief, requesting explicit confirmation, and treating silence or a change of subject as not-confirmed.

**Source** · Clark & Brennan, "Grounding in Communication," in *Perspectives on Socially Shared Cognition* (Resnick, Levine & Teasley, eds.), American Psychological Association, 1991. Read in full from [the author's own faculty page](https://psychology.psy.sunysb.edu/sbrennan-/papers/clarkbrennan.pdf). This is theory and field observation, not a benchmark — it is where the confirm-before-proceeding step comes from, not proof that it works for agents.

**What it describes.** The **grounding criterion**: "that we and our addressees mutually believe that they have understood what we meant well enough for current purposes." Not perfect understanding — enough for the task at hand. The chapter then makes confirming expensive on purpose, naming **eleven costs** that shift with the medium: formulation, production, reception, understanding, start-up, delay, asynchrony, speaker change, display, fault and repair. Over all of it sits the *principle of least collaborative effort*: "participants try to minimize their collaborative effort — the work that both do from the initiation of each contribution to its mutual acceptance."

**What it reports.** In British directory-enquiry calls, customers confirmed the number they were given by repeating it back verbatim **over 70% of the time**, and operators did the same back for names, towns and street addresses. Operators also "always divided numbers of seven or more digits into their conventional groupings" before presenting them. Nobody instructed any of this — it is what people converge on when getting it wrong is expensive and the content is literal.

**Why `hi` works this way.** The gate is that behaviour, made explicit. The brief is the verbatim display: a compact restatement handed back before anyone commits, on exactly the content that is costly to get wrong. And silence not counting as confirmation is the grounding criterion taken seriously — mutual belief has to be demonstrated, not assumed.

**Where it stops.** No controlled study anywhere measures rework, disputes or completion time with a terminal confirmation gate versus without one, for humans or for agents. The 70% figure is about grounding a number mid-conversation, not a one-shot summary at the end. The cost framework is also the reason `hi` reads back in full only what is costly to reverse and lets cheap, reversible fields stand on one line — but that proportionality rule is reasoning applied from the chapter, not a result measured in it.

</details>

### `mission`

<details>
<summary><b>Adaptive-RAG</b> — is it worth sizing the investigation before starting it?</summary>

**Used in** · [`mission` › 1. Scope the investigation](plugins/utevo-lux/skills/mission/SKILL.md#1-scope-the-investigation) — writing one line on what would settle the question before the first tool call, and spending to that line.

**Benchmark** · [Adaptive-RAG: Learning to Adapt Retrieval-Augmented Large Language Models through Question Complexity](https://arxiv.org/abs/2403.14403) — Jeong, Baek, Cho, Hwang & Park, NAACL 2024 (`arXiv:2403.14403`). Evaluated on open-domain QA, including multi-hop sets.

**What it measures.** Three strategies are available for any question: answer with no retrieval, retrieve once, or retrieve iteratively. A small classifier predicts the complexity of the incoming question and routes it to one of them. Scoring tracks accuracy **and** cost together — F1 alongside average retrieval steps and seconds per query — so a method cannot win by simply spending more.

**What it reports.** With FLAN-T5-XL, routing reaches **F1 46.94 at 2.17 retrieval steps and 3.60 seconds per query**, against **F1 48.85 at 4.69 steps and 8.81 seconds** for always running the iterative pipeline. Under half the steps and **2.16× faster**, for 1.91 F1. The pattern holds across model sizes.

**Why `mission` works this way.** The skill decides what would settle the question before touching a tool, so a single fact does not get the treatment a market comparison deserves. The classifier's labels come from which strategy actually succeeded most cheaply — the same judgement, made once, up front.

**Where the benchmark stops.** The routing there is a trained classifier; `mission` routes on the model's own judgement of its own question, and nobody has measured that version. The tasks are open-domain QA, not code archaeology or market research, so the tiers transfer as an idea and not as calibration. And the honest shape of the result is a trade: routing is cheaper and slightly *less* accurate than always doing the expensive thing. It wins on cost per answer, not on answers.

</details>

<details>
<summary><b>BEIR and CLARC</b> — does semantic search replace exact match?</summary>

**Used in** · [`mission` › 2. Investigate the repository](plugins/utevo-lux/skills/mission/SKILL.md#2-investigate-the-repository) — searching lexically and semantically without ranking one above the other, and confirming anything decisive with a direct read.

**Benchmarks** · [BEIR: A Heterogenous Benchmark for Zero-shot Evaluation of Information Retrieval Models](https://arxiv.org/abs/2104.08663) — Thakur, Reimers, Rücklé, Srivastava & Gurevych, NeurIPS 2021 Datasets & Benchmarks (`arXiv:2104.08663`), 18 datasets across diverse retrieval tasks. · [CLARC: C/C++ Benchmark for Robust Code Search](https://arxiv.org/abs/2603.04484) — Wang, Huang, Fang & Wang, ICLR 2026 (`arXiv:2603.04484`), six models evaluated on code that has been identifier-anonymized or compiled down to Assembly and WebAssembly.

**What they measure.** BEIR asks how retrieval models behave **out of their training domain** — the situation any tool is in when pointed at a repository it has never seen. CLARC asks a sharper question: when a code-search model finds the right function, is it reading the code or reading the names?

**What they report.** On BEIR, lexical BM25 outperforms DPR on **16 of 18** datasets zero-shot — on TREC-COVID, nDCG@10 **0.656 against 0.332** — and the paper's conclusion is that "BM25 is a robust baseline", with dense models showing "considerable room for improvement in their generalization capabilities". CLARC points the other way first: on ordinary code search the embedding models are far ahead, Voyage-code-3 reaching **86.93 MRR** where BM25 gets **8.20**. Then it removes the names, and reports "sharp drops in retrieval effectiveness" that "highlight the models' persistent reliance on lexical features rather than code semantic understanding".

**Why `mission` works this way.** Read together, neither tool wins. Semantic search finds what you could not name — that is the 86.93 against 8.20. But its advantage leans on the identifiers, so it is the tool that degrades exactly when a rename, a refactor or generated code takes the names away, and exact match is the one that still works there. The skill therefore refuses to rank them, sends identifiers and strings to exact match, and requires a direct read before anything decisive rests on either.

**Where the benchmarks stop.** BEIR is text retrieval, not code, and predates current embedding models. CLARC's degradation varies a great deal by model and by evaluation group, and the tables do not support a single headline drop figure — the reliable claim is the direction and the mechanism, not a magnitude. Neither benchmark evaluates an agent choosing between the two tools, which is the actual decision the skill is instructing.

</details>

<details>
<summary><b>BrowseComp</b> — when nothing turns up, is it missing or did you search badly?</summary>

**Used in** · [`mission` › 2. Investigate the repository](plugins/utevo-lux/skills/mission/SKILL.md#2-investigate-the-repository) — "an empty search does not prove absence", and the rule to change the strategy rather than the words after two failed formulations.

**Benchmark** · [BrowseComp: A Simple Yet Challenging Benchmark for Browsing Agents](https://arxiv.org/abs/2504.12516) — Wei, Sun, Papay, McKinney, Han, Fulford, Chung, Passos, Fedus & Glaese (OpenAI), 2025 (`arXiv:2504.12516`). 1,266 questions after 21 were removed for ambiguous or incorrect ground truth.

**What it measures.** Questions whose answers are verifiable but buried — they require "persistently navigating the internet in search of hard-to-find, entangled information". Difficulty is real rather than rhetorical: human trainers solved only **29.2%** within a two-hour limit.

**What it reports.** GPT-4o with browsing scores **1.9%**. Deep Research scores **51.5%** — same web, a 27× gap, and the difference is persistence rather than access. Running 64 attempts and picking the best recovers roughly **15 to 25 further points**. The decisive experiment is the diagnostic one: the researchers took the unsolved questions, handed the model the ground-truth answer, and asked it to go find supporting evidence. "In most cases, the model succeeded" — those questions were "simply extremely difficult to crack without guidance", not unanswerable.

**Why `mission` works this way.** That last result is the whole argument. A failed search is evidence about the search, not about the world. So the skill treats an empty result as a limitation to report rather than a conclusion to draw, and after two failed formulations it changes the strategy — another layer, the consumer instead of the definition, history instead of the working tree — rather than rephrasing the same query again.

**Where the benchmark stops.** This is open-web browsing, not repository archaeology, and best-of-64 is a sampling result rather than a search-strategy result: it shows persistence pays, not that varying the strategy is what pays. Nobody has run the equivalent experiment on code search, where the space is smaller and the naming conventions are the actual obstacle.

</details>

<details>
<summary><b>Overthinking</b> — does the extra pass cost anything besides time?</summary>

**Used in** · [`mission` › 3. Research external facts when needed](plugins/utevo-lux/skills/mission/SKILL.md#3-research-external-facts-when-needed) — "stop when new results no longer change the decision", and the written pause between search batches.

**Benchmark** · [Do NOT Think That Much for 2+3=? On the Overthinking of o1-Like LLMs](https://arxiv.org/abs/2412.21187) — Chen, Xu, Liang, He, Pang, Yu, Song, Liu, Zhou, Zhang, Wang, Tu, Mi & Yu, 2024 (`arXiv:2412.21187`). Measured on QwQ-32B-Preview across GSM8K and MATH500.

**What it measures.** Overthinking is defined as "excessive computational resources… allocated for simple problems with minimal benefit" — continuing to work after the answer has stopped changing. Accuracy and average generated tokens are reported together, so a method cannot look good by simply doing more.

**What it reports.** On GSM8K, cutting the work nearly in half **improves** the answer: **94.8% at 772.8 tokens becomes 96.0% at 416.6 tokens** — 46% fewer tokens and 1.2 points better. On MATH500 the same treatment cuts 45% of the tokens for 0.2 points (93.0% → 92.8%). Continuing past the point of return is not merely expensive; on the easier set it actively degraded the answer.

**Why `mission` works this way.** The stopping rule is not budget discipline dressed up as method. Work that no longer changes the conclusion is not neutral — it accumulates, drifts, and gives the model more chances to talk itself out of a correct finding. Hence stopping when new results stop moving the decision, and the written pause between batches that forces the question to be asked at all.

**Where it stops.** Two gaps, and both matter. This is reasoning tokens on math problems, not search iterations on an open question — the mechanism transfers as an analogy, the numbers do not. And the paper's fix is a *training* method, not a prompt: it shows models that stop early do better, not that instructing a model to stop makes it stop. Whether a written rule produces the same restraint is untested here and everywhere else found.

</details>

<details>
<summary><b>Intrinsic self-correction</b> — can a model find its own mistake?</summary>

**Used in** · [`mission` › 4. Verify and try to disprove](plugins/utevo-lux/skills/mission/SKILL.md#4-verify-and-try-to-disprove) — attacking the recommendation "from outside the work that produced it", and preferring a check with an independent source of truth.

**Benchmark** · [Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798) — Huang, Chen, Mishra, Zheng, Yu, Song & Zhou (Google DeepMind), ICLR 2024 (`arXiv:2310.01798`). Evaluated on GSM8K, CommonSenseQA and HotpotQA.

**What it measures.** Two conditions, side by side. **Intrinsic** self-correction is the model reviewing its own answer "based solely on its inherent capabilities, without the crutch of external feedback". **Oracle** self-correction gives it one bit from outside: whether the answer was wrong. Cost is tracked as model calls, so a round of reviewing is visibly not free.

**What it reports.** Reviewing itself makes GPT-4 worse on GSM8K: **95.5% at one call, 91.5% at three, 89.0% at five** — five times the calls for 6.5 fewer points. GPT-3.5 on CommonSenseQA collapses **75.8% → 38.1%** after a single round. Told merely *that* it was wrong, the same GPT-4 improves instead, **95.5% → 97.5%** on GSM8K and 49.0% → 59.0% on HotpotQA. The capacity to fix an error is there; the capacity to notice one is not.

**Why `mission` works this way.** The skill's fourth step asks the agent to attack its own recommendation, which is exactly the condition that degrades — unless the attack is anchored to something the agent did not write. So the instruction sends it outside: run the thing, query the data, open the competing document, or hand the attack to a track that never saw the draft and has to find its own evidence. Re-reading is not verification.

**Where it stops.** These are reasoning benchmarks with a single correct answer, where an oracle is well defined. A research recommendation has no oracle — which is why the skill asks for an independent *source of truth* rather than a verdict, and why "no external check was available" has to be reportable as a limitation instead of quietly becoming a self-review.

</details>

### `equip`

<details>
<summary><b>ClarEval</b> — what does an ambiguous instruction cost, and does the agent ask?</summary>

**Used in** · [`equip` › 1. Recover intent and current state](plugins/utevo-lux/skills/equip/SKILL.md#1-recover-intent-and-current-state) — resolving open decisions one at a time instead of hiding them inside steps — and the handoff test in [`equip` › 5. Deliver the plan](plugins/utevo-lux/skills/equip/SKILL.md#5-deliver-the-plan): could another agent execute this without inventing decisions?

**Benchmark** · [ClarEval: A Benchmark for Evaluating Clarification Skills of Code Agents under Ambiguous Instructions](https://arxiv.org/abs/2603.00187) — Li, Wu & Chang, 2026 (`arXiv:2603.00187`). 2,250 instances built from 750 source tasks — 150 from HumanEval, 600 from LiveCodeBench — each injected with one of three realistic ambiguity types: missing goals, missing premises, ambiguous terminology.

**What it measures.** Two things at once. Whether the agent still produces correct code when the instruction is underspecified, and whether it asks well: Average Turns to Clarify, for how few turns it needs, and Key Question Coverage, for whether it asked about the thing that actually mattered.

**What it reports.** "GPT-4o achieves a state-of-the-art Pass@1 of 89.02% on clarified tasks, its performance plummets to 8.94% under ambiguity." Ambiguous terminology is the worst case, at 6.71%. Same model, same problems — the gap is the instruction. The paper also finds that coding ability does not carry over: models that excel at code "often lack the strategic communication skills required for efficient partnership."

**Why `equip` works this way.** A plan is a handoff. `equip` never writes the code, so the only thing it controls is how little the executor has to invent — the exact variable ClarEval isolates. That is why open product decisions get settled during planning instead of buried in a step, and why the plan is measured against "could another agent execute this without inventing decisions?" before it is delivered.

**Where the benchmark stops.** The tasks are function-level, not repository-scale, and the ambiguity is injected rather than naturally occurring — a real feature request is messier than a stripped premise. It also scores asking without pricing it: a low turn count is rewarded, the cost of interrupting a human is not modelled.

</details>

<details>
<summary><b>ClarifyGPT</b> — how do you know the requirement is ambiguous before you build it?</summary>

**Used in** · [`equip` › 1. Recover intent and current state](plugins/utevo-lux/skills/equip/SKILL.md#1-recover-intent-and-current-state) — resolving open product decisions one at a time instead of hiding an unresolved question inside a step.

**Benchmark** · [ClarifyGPT: Empowering LLM-based Code Generation with Intention Clarification](https://arxiv.org/abs/2310.10996) — Mu, Shi, Wang, Yu, Zhang, Wang, Liu & Wang, 2023 (`arXiv:2310.10996`). Evaluated across four code-generation benchmarks.

**What it measures.** ClarEval shows what ambiguity costs; this shows whether the ambiguity can be *found* without anyone pointing at it. The method does not judge the wording. It "first detects whether a given requirement is ambiguous by performing a code consistency check" — generate several solutions from the same requirement and see whether they agree. Solutions that diverge are evidence the requirement admitted more than one reading. Only then does it generate a targeted question, take the answer, and produce the code.

**What it reports.** GPT-4 Pass@1 on MBPP-sanitized rises from **70.96% to 80.80%**. Averaged over the four benchmarks, GPT-4 goes **68.02% → 75.75%** and ChatGPT **58.55% → 67.22%**.

**Why `equip` works this way.** A plan built on an unresolved question does not fail at planning time; it fails later, in an executor that had to guess. The skill therefore settles those questions in step 1 and keeps them out of the steps, and the closing check asks step by step what an executor would still have to invent — the same divergence test, run against a reader instead of against generated code.

**Where the benchmark stops.** The detection mechanism costs several generations of the same task, and `equip` does not do that — it asks the agent to notice ambiguity by reading, which is a different and unmeasured act. The benchmark's questions are also answered by a cooperative simulated user rather than a person with finite patience, so nothing here prices the interruption. And this is code generated from a specification, not a plan handed to another agent; the transfer is by analogy.

</details>

<details>
<summary><b>Agentless localization</b> — how do you find the right place to change?</summary>

**Used in** · [`equip` › 2. Map dependencies and impact](plugins/utevo-lux/skills/equip/SKILL.md#2-map-dependencies-and-impact) — reading actual contracts and schemas before proposing edits, and naming files and symbols rather than line numbers.

**Benchmark** · [Agentless: Demystifying LLM-based Software Engineering Agents](https://arxiv.org/abs/2407.01489) — Xia, Deng, Dunn & Zhang, 2024 (`arXiv:2407.01489`). A three-phase pipeline — localization, repair, patch validation — with "no letting the LLM decide future actions or operate with complex tools". It reached **32.00%** on SWE-bench Lite at **$0.70** per issue, beating the autonomous agents of its moment while being simpler.

**What it measures.** Table 2 scores each localization step by "Contains GT" — whether the ground-truth location survives into the context handed to the next stage. That isolates finding the place from fixing the thing, which is the half `equip` is responsible for.

**What it reports.** Three findings, all about how you narrow. Combining beats choosing: embedding retrieval alone contains the target **70.33%** of the time, an LLM reading repository structure **78.67%**, the two together **81.67%**. Condensing beats dumping: handing the model a **skeleton** of the file rather than the complete file raises related-element localization from **53.67% to 58.33%** — less context, better aim. And staging beats jumping: going directly from file level to an edit location contains the target **47.00%** of the time, against **56.33%** when the narrowing happens in stages.

**Why `equip` works this way.** The plan names where the work lands, and everything downstream inherits that choice — a step pointed at the wrong file cannot be rescued by a good executor. So the skill maps the real contracts and consumers before writing steps rather than inferring them, and it points at files and symbols rather than line numbers, which is the skeleton-over-full-file result in a form that survives a commit.

**Where the benchmark stops.** This localizes for a repair pipeline, not for a plan a human will read and another agent will execute; nothing here evaluates a plan. Agentless is also a fixed pipeline, so the staging is enforced by construction — the numbers say staged narrowing works, not that an instruction to narrow in stages produces it.

</details>

<details>
<summary><b>Format restrictions</b> — what does a fixed schema cost the thinking that fills it?</summary>

**Used in** · [`equip` › 3. Write executable steps](plugins/utevo-lux/skills/equip/SKILL.md#3-write-executable-steps) and the [plan format](plugins/utevo-lux/skills/equip/templates/plan.md) — the per-step fields, their order, and the rule that they record a decision rather than make one.

**Benchmark** · [Let Me Speak Freely? A Study on the Impact of Format Restrictions on Performance of Large Language Models](https://arxiv.org/abs/2408.02442) — Tam, Wu, Tsai, Lin, Lee & Chen, 2024 (`arXiv:2408.02442`). Free-form natural language compared against JSON-mode, XML and YAML across reasoning and classification tasks.

**What it measures.** Not whether structure is good, but what happens to the reasoning when the output has to arrive in a fixed shape.

**What it reports.** On GSM8K, Claude-3-Haiku falls from **86.5% in natural language to 23.4% in JSON-mode**; GPT-3.5-turbo from 76.6% to 49.3%, and to 45.1% in XML. The mechanism is not mysterious, and it is entirely about ordering: "100% of GPT 3.5 Turbo JSON-mode responses placed the 'answer' key before the 'reason' key, resulting in zero-shot direct answering instead of zero-shot chain-of-thought reasoning." The form asked for the conclusion first, so the model produced one first. And the finding does not generalise to structure as such — on classification, JSON-mode *improved* results, "by constraining possible answers".

**Why `equip` works this way.** Two consequences, both now written into the skill. Field order is not cosmetic: the plan template used to list `Targets` above `Action`, asking which file before asking what the change was, which is the same shape as answer-before-reason. Intent now comes first. And because the damage lands on reasoning rather than on recording, the fields are described as the record of a decision already taken in steps 1 and 2 — when a step is still unsettled, it gets worked out in prose and the form is filled afterwards.

**Where the benchmark stops.** These are single-answer reasoning tasks scored automatically, not multi-step plans read by a person. Nobody has run the comparison `equip` would actually need — the same plan content rendered as fields versus as prose, scored on how far an executor deviates. The classification result is the reason not to read this as "schemas are harmful", and the reason the fix was ordering rather than removal.

</details>

<details>
<summary><b>Code review at Cisco</b> — how big can a unit of work be and still be checked?</summary>

**Used in** · [`equip` › 3. Write executable steps](plugins/utevo-lux/skills/equip/SKILL.md#3-write-executable-steps) — "split steps that are too large to verify".

**Source** · Cohen, Teleki & Brown, *Best Kept Secrets of Peer Code Review* — the [Cisco Systems case study](https://static1.smartbear.co/support/media/resources/cc/book/code-review-cisco-case-study.pdf), SmartBear Software, 2006. An industrial observation, not a controlled experiment: "2500 reviews of 3.2 million" lines of code at Cisco, instrumented by the review tool itself.

**What it measures.** Defect density found per thousand lines, plotted against how much code the reviewer was handed at once. The question is not whether review works but where attention stops scaling.

**What it reports.** "Our reviews had an average 32 defects per 1000 lines of code", and the ceiling is sharp: "no review larger than 250 lines produced more than 37 defects per 1000 lines of code". The authors' recommendation is to "review between 100 and 300 lines of code at a time".

**Why `equip` works this way.** A plan step is a unit of attention in the same sense. Past some size the reviewer — or the executor checking their own work against the step's proof — stops finding what is there, and the step's verification becomes ceremonial. Splitting until each step has a proof that can actually fail is what keeps the acceptance criteria load-bearing.

**Where the source stops.** This is correlational, single-company, and the authors say so: they do not know how the same reviews would have fared under a different process. It is human review of code, not an agent checking a plan step, and the line counts do not transfer to steps directly — the transferable claim is that a verification unit has a size beyond which it stops working.

**A caution about this citation in particular.** Two figures are widely attributed to this study — "70–90% defect discovery" and "9 hours per 200 lines" — and neither appears anywhere in it. A full-text search of the primary PDF returns zero matches for both. The first circulates on secondary pages attributed only to unnamed "research". While writing this entry, an automated summary of that same PDF reported the study as 215 reviews over 61,000 lines, recommended 200–400 lines, and asserted that "70–90%" appears in the document. All three are false. Opening the source is not a formality.

</details>

<details>
<summary><b>Self-verification on planning tasks</b> — can a plan be checked by whoever wrote it?</summary>

**Used in** · [`equip` › 5. Deliver the plan](plugins/utevo-lux/skills/equip/SKILL.md#5-deliver-the-plan) — "could another agent execute without inventing decisions?", and the rule that the question is not answered by re-reading the plan.

**Benchmark** · [On the Self-Verification Limitations of Large Language Models on Reasoning and Planning Tasks](https://arxiv.org/abs/2402.08115) — Stechly, Valmeekam & Kambhampati, 2024 (`arXiv:2402.08115`). GPT-4 on Game of 24, Graph Coloring, Blocksworld and Mystery Blocksworld, 100 instances per domain. These are planning problems, which is what `equip` produces.

**What it measures.** Three conditions on the same problems: answer once; answer and then iteratively critique yourself; answer and be told by a sound external verifier whether the answer is correct. A fourth condition removes critique altogether and simply samples more candidates, to test whether the loop was the active ingredient.

**What it reports.** Self-critique does not merely fail to help. On Graph Coloring, accuracy falls from **16% to 2%**; on Game of 24, 5% to 3%; on Mystery Blocksworld, 4% to 0%. The paper's summary is blunt: "we observe significant performance collapse with self-critique and significant performance gains with sound external verification." The mechanism appears in the verification analysis — false-negative rates are so high that "the system rejects most answers and then times out on a set of later, worse generations". It talks itself out of correct work. With a sound verifier the same model reaches 34–38% on Graph Coloring. And the ablation stings: plain sampling at k=25 reaches **44%** on Graph Coloring with no critique at all, so much of the apparatus can be replaced by trying again.

**Why `equip` works this way.** The final question — could someone else execute this? — used to be answered by reading the plan back. That is the collapsing condition. It is now answered per step, by naming what an executor who never saw the conversation would still have to guess: a decomposed check with an outside referent rather than a global re-read. `hunt`'s later execution is the sound verifier this stage does not have.

**Where the benchmark stops.** These domains have a *sound* verifier available — a plan's correctness usually does not. That is precisely why the skill asks for named missing context rather than a verdict, and why an unresolved gap has to be reported as an open item instead of quietly passing self-review. The sampling result also has no obvious analogue: nobody has tested whether generating several plans and comparing them beats critiquing one.

</details>

### `hunt`

<details>
<summary><b>Reflexion</b> — is it the reflecting that helps, or the running?</summary>

**Used in** · [`hunt` › 2. Execute in dependency order](plugins/utevo-lux/skills/hunt/SKILL.md#2-execute-in-dependency-order) — making the smallest change in integrated, verifiable slices and updating each step when its proof passes, rather than batching verification to the end.

**Benchmark** · [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366) — Shinn, Cassano, Berman, Gopinath, Narasimhan & Yao, 2023 (`arXiv:2303.11366`). The agent writes a reflection in natural language after a failure, keeps it in an episodic memory, and retries.

**What it measures.** The headline is HumanEval pass@1 — **80% for GPT-4, 91% with Reflexion**. The useful part is the ablation on the 50 hardest HumanEval-Rust problems, which separates the two ingredients: reflecting on a failure, and actually running a test to find out there was one.

**What it reports.** Take the tests away and leave the reflection, and the agent lands **below the baseline it started from: 52% against 60%**. The full loop reaches 68%. The paper explains why, and the explanation is the interesting part: without tests "the agent is unable to determine if the current implementation is correct", so it "must participate in all iterations of the run without the option to return early, performing harmful edits to the implementation". It keeps improving code that was already right.

**Why `hunt` works this way.** This is the cleanest statement in the whole section of what the skill is built on. Verification is not a phase at the end; it is what tells the executor to stop. A step whose proof has passed is finished, and an agent with no way to learn that will keep editing until it breaks something. Hence proof attached to each step rather than a review at the end, and hence "an unexecuted check is a limitation, not approval".

**Where the benchmark stops.** Fifty function-level problems in a language with unusually verbose compiler errors, which the authors themselves note makes it a favourable playground. Whether the same margin survives at repository scale, where a slice's proof is slower and less exact than a unit test, is not measured here.

</details>

<details>
<summary><b>Fault localization context</b> — how much of the codebase should the fix see?</summary>

**Used in** · [`hunt` › 3. Handle failures](plugins/utevo-lux/skills/hunt/SKILL.md#3-handle-failures) — "record the exact error, locate the defect and fix its cause", and the ban on changing things at random until the checks go green.

**Benchmark** · [On the Role of Fault Localization Context for LLM-Based Program Repair](https://arxiv.org/abs/2604.05481) — Sepidband, Pham & Hemmati, 2026 (`arXiv:2604.05481`). 61 context configurations, GPT-5-mini, 500 SWE-bench Verified instances.

**What it measures.** Repair success as a function of what the model is shown: which files, which elements inside them, which lines — and, critically, how much of each. It varies the context rather than the model, so the result is about the setup rather than the reasoning.

**What it reports.** Knowing which file to open is close to everything: file-level localization gives a **15–17× improvement over a no-file baseline**. But the curve turns. "Line-level context expansion frequently degrades performance due to noise amplification", successful repairs cluster at **roughly 6–10 relevant files**, and the paper's own summary is that "more context does not consistently improve repair performance" — what works is "a broad semantic understanding at higher abstraction levels with precise line-level localization".

**Why `hunt` works this way.** Locating the defect before touching it is not tidiness, it is the largest single lever measured anywhere in this section. And the second half is why the instruction says *locate the defect*, not *read everything nearby*: piling adjacent code into the window makes the fix worse, not safer. Find the place precisely, understand the surroundings broadly, and do not confuse the two.

**Where the benchmark stops.** One model on one benchmark, and localization is supplied to the repairer rather than earned by it — the study shows that good localization pays, not that an agent instructed to localize achieves it. The 6–10 file figure is a property of SWE-bench-shaped tasks and should not be read as a rule for a monorepo.

</details>

<details>
<summary><b>Plausible versus correct patches</b> — what does "the tests pass now" actually prove?</summary>

**Used in** · [`hunt` › 3. Handle failures](plugins/utevo-lux/skills/hunt/SKILL.md#3-handle-failures) — "do not make random changes until checks turn green", and fixing the cause rather than the symptom.

**Source** · [An Analysis of Patch Plausibility and Correctness for Generate-and-Validate Patch Generation Systems](https://people.csail.mit.edu/rinard/paper/issta15.pdf) — Qi, Long, Achour & Rinard (MIT CSAIL), ISSTA 2015. A manual audit of every patch reported by GenProg, RSRepair and AE on the GenProg/ManyBugs benchmark.

**What it measures.** Generate-and-validate repair is exactly the policy the skill forbids, run mechanically: mutate the program until the test suite goes green, then declare victory. The audit asks a question the test suite cannot — is the patch *correct*?

**What it reports.** "The overwhelming majority of the patches are not correct." GenProg produced a correct patch for **2 of the 105** defects considered, RSRepair for **2 of 24**, AE for **3 of 105**. And the shape of the failure is the lesson: **104 of the 110** plausible GenProg patches, 37 of 44 for RSRepair and 22 of 27 for AE, "are equivalent to a single modification that deletes functionality". Green tests were bought by removing the behaviour the tests did not cover.

**Why `hunt` works this way.** An agent editing until the checks pass is running the same search, with better priors and the same failure mode. Deleting a guard, widening a type, catching and swallowing an exception — each turns a red check green while destroying something. That is why the skill requires the exact error to be recorded and the cause located before an edit, and why two failed attempts on one hypothesis force a reassessment instead of another mutation.

**Where the source stops.** These are 2015 search-based repair systems, not language models, and the benchmark is C programs with famously weak test suites — an LLM proposes far more plausible edits than random mutation. The mechanism transfers; the hit rate does not. What the paper establishes for any repair loop is narrower and still sharp: a passing suite is a filter, not a proof, and the weaker the suite the more the filter rewards deletion.

</details>

<details>
<summary><b>Regression test selection</b> — is it enough to retest what you touched?</summary>

**Used in** · [`hunt` › 4. Verify](plugins/utevo-lux/skills/hunt/SKILL.md#4-verify) and [the verification matrix](plugins/utevo-lux/skills/hunt/verification.md) — "retest affected consumers".

**Source** · [An Empirical Study of Regression Test Selection Techniques](https://www.cs.umd.edu/users/aporter/Docs/p184-graves.pdf) — Graves, Harrold, Kim, Porter & Rothermel, *ACM TOSEM* 10(2), April 2001. Nine C programs with seeded faults; the design "required us to run over 264,400 test suites".

**What it measures.** After a change, which tests do you rerun? The study compares strategies against retest-all: **minimization**, which selects the smallest set covering the modified code itself, and **safe**, which also includes tests reaching anything that depends on it. Both cost and fault detection are reported, so a strategy cannot win by simply running more.

**What it reports.** Retesting only what you touched is close to not testing. "In 84% of the cases minimization chose exactly one test case, and it never chose more than 12", and "on the median, test suites selected by minimization found **16% of the faults** that would have been found by retest-all". Following the dependencies instead: the safe technique "found **all faults** for which we had fault-revealing test cases while selecting 60% of the test cases on the median" — everything, for 40% less work than retest-all.

**Why `hunt` works this way.** The change is not where the damage shows up. A shared function edited to satisfy one step breaks a caller nobody was looking at, and the test that would have caught it is not in the file you edited. That is why verification extends to consumers rather than stopping at the diff, and why the plan's impact map from `equip` is what makes it possible to know who they are.

**Where the source stops.** Pre-LLM, and the authors qualify their own result: "only slightly larger random test suites could be nearly as effective", so part of what safe selection buys is simply running more tests. Nine C programs with seeded faults is also not a modern service, and nobody has run this comparison on agent-generated patches — where the edit is less predictable than a human's and the case for retesting consumers is, if anything, stronger.

</details>

<details>
<summary><b>Are solved issues really solved?</b> — does the benchmark agree with the developer?</summary>

**Used in** · [`hunt` › 4. Verify](plugins/utevo-lux/skills/hunt/SKILL.md#4-verify) — "passing typechecks does not substitute for behavioral proof — and neither does a green suite when the suite never covered the behavior in question".

**Benchmark** · [Are "Solved Issues" in SWE-bench Really Solved Correctly? An Empirical Study](https://arxiv.org/abs/2503.15223) — Wang, Pradel & Liu, 2025 (`arXiv:2503.15223`). Audits patches that SWE-bench counts as resolved, using PatchDiff, a differential tester that "automatically exposes behavioral discrepancies between two patches".

**What it measures.** Not whether the tests pass — they do, that is the premise — but whether a patch that passes actually behaves like the fix a developer wrote. The reason to ask is stated plainly: "because testing is rarely exhaustive, a patch may pass the tests but nevertheless fail to match the developers' expectations."

**What it reports.** **7.8%** of patches counted as correct fail the developer-written test suite outright, a flaw in the harness rather than the patch. Worse for the agent: **29.6%** of plausible patches induce different behavior from the ground-truth patch. Reported resolve rates are inflated by **6.2 absolute points**.

**Why `hunt` works this way.** Nearly a third of the work that clears the gate is doing something other than what the fix was supposed to do, and nothing in the loop says so. That is why a passing check is treated as a filter rather than a verdict, why the surface-matched proof in the verification matrix exists, and why the skill asks what the passing test would still pass under if the fix were wrong.

**Where the benchmark stops.** It audits SWE-bench specifically, whose suites are known to be uneven, and "different from the ground truth" is not the same as "wrong" — a patch can legitimately differ. What survives is narrower and still enough: a green suite is evidence about the suite as much as about the change, and the gap between the two grows with everything the suite never covered.

</details>

### `bug`

<details>
<summary><b>What makes a good bug report</b> — does the shape of the report change the outcome?</summary>

**Used in** · [`bug` › 1. Triage](plugins/utevo-lux/skills/bug/SKILL.md#1-triage) — getting the expected behavior, the observed behavior and the literal error before anything else.

**Benchmark** · [What Makes a Good Bug Report for an AI Agent?](https://arxiv.org/abs/2607.07593) — Khatib, Mathews, Nagappan, Nie & Zimmermann, 2026 (`arXiv:2607.07593`). Two studies: 27 report features across 433 SWE-bench Verified issues attempted by 87 repair agents, then controlled ablations over 17 problem-statement mutations on SWE-bench Pro, holding the underlying task constant.

**What it measures.** The ablations are the sharp part. They "remove or isolate selected bug-report content, delete fault-localization cues, and test structural changes that flatten lists or remove section headers" — the task never changes, only how the report is written.

**What it reports.** Deleting one section label costs more than most people would guess. Removing **Observed Behavior** drops solve@3 by **40.0 points** on Qwen and 19.2 on Gemma; removing **Expected Behavior** drops it 35.0 and 42.3. Even leaving all the content in place and merely removing the section headers costs 30.4 points on Qwen, and flattening lists costs 26.6. On the association side, a **reproduction script** carries an odds ratio of **2.52** [1.41, 4.51], while natural-language **steps to reproduce** come in at **0.83** [0.47, 1.47] — no significant association at all. The paper's summary: "a good bug report for an agent overlaps with, but is not identical to, a good report for a human."

**Why `bug` works this way.** Triage asks for expected, observed and the literal error as separate named things, and that separation is not bureaucracy — it is most of the signal. It is also why the skill asks for a reproduction you can run rather than a story about how to reproduce: the story is the part that measured nothing.

**Where the benchmark stops.** Two models on one benchmark family, and the mutations are synthetic deletions rather than reports written badly in the wild. The odds ratios come from observational association across agents, not from an intervention — issues that arrive with a reproduction script may simply be the more tractable issues.

</details>

<details>
<summary><b>Reproduction as a gate</b> — how much does an executable reproduction buy, and how often is it right?</summary>

**Used in** · [`bug` › 3. Reproduce](plugins/utevo-lux/skills/bug/SKILL.md#3-reproduce) — building the smallest good/bad detector before diagnosing, and "a bug that disappeared on its own was not fixed".

**Benchmark** · [Agentless: Demystifying LLM-based Software Engineering Agents](https://arxiv.org/abs/2407.01489) — Xia, Deng, Dunn & Zhang, 2024 (`arXiv:2407.01489`), on SWE-bench Lite.

**What it measures.** Patch selection with progressively stronger filters: majority voting over candidates, then keeping only candidates that survive the existing regression tests, then keeping only those that flip a generated reproduction test from failing to passing.

**What it reports.** Resolve rate climbs **25.67% → 27.00% → 32.00%** — and the reproduction gate is the largest single jump in the pipeline. The second number is the one that keeps the first honest. Of 300 problems, Agentless generated **213** tests that reproduced the issue on the unpatched repository; applying the official ground-truth patch, only **94** of those then reported the issue resolved. Under half of the reproductions that looked convincing could actually tell a fix from a non-fix.

**Why `bug` works this way.** The reproduction is the instrument, so its calibration matters more than its existence. That is why the skill asks for the smallest good/bad detector rather than any script that fails: a detector that goes red for the wrong reason will happily go green for the wrong reason too, and then the bug is closed.

**Where the benchmark stops.** These are Python repositories with existing test infrastructure, and the reproduction is generated from an issue description written for humans. Nothing here measures a reproduction built interactively by an agent that can run the program, which is the situation `bug` is actually in.

</details>

<details>
<summary><b>Block-level execution tracing</b> — where should you look for the first wrong value?</summary>

**Used in** · [`bug` › 5. Refute hypotheses](plugins/utevo-lux/skills/bug/SKILL.md#5-refute-hypotheses) — halving into the responsible side until you find the first incorrect producer, because "the line that receives bad data may only be the victim".

**Benchmark** · [Debug like a Human: A Large Language Model Debugger via Verifying Runtime Execution Step-by-step](https://arxiv.org/abs/2402.16906) — Zhong, Wang & Shang, 2024 (`arXiv:2402.16906`). Evaluated on HumanEval, MBPP and TransCoder.

**What it measures.** LDB "segments the programs into basic blocks and tracks the values of intermediate variables after each block throughout the runtime execution", so the model can "verify their correctness against the task description block by block" instead of staring at the failing output. The comparison that matters here is the granularity ablation: same method, different unit of inspection.

**What it reports.** The method lifts baselines by up to **9.8%** across the three benchmarks. On granularity, block level wins but modestly: on HumanEval with GPT-3.5, **82.9%** block level against **80.5%** line level and **79.9%** function level; with CodeLlama, 55.5% against 53.7% and 53.7%. The reason given is the useful part — "line-level decomposition leads to incomplete semantics in each code unit", while function level is too coarse to locate anything.

**Why `bug` works this way.** Tracing backwards to the first producer of a wrong value is the same move, done by hand: check the state at a boundary, decide whether it is already wrong there, and halve into the responsible side. The granularity result says pick boundaries that are semantically complete — a whole block, a function's return, a module edge — rather than stepping line by line.

**Where the benchmark stops.** Function-level problems with runtime instrumentation available, and the margin between granularities is a few points rather than a category difference. It shows where to put a probe, not that a written hypothesis ledger helps — that claim is separately contradicted elsewhere in this section.

</details>

<details>
<summary><b>SWT-Bench</b> — is a generated test good enough to gate a fix?</summary>

**Used in** · [`bug` › 7. Diagnosis and fix](plugins/utevo-lux/skills/bug/SKILL.md#7-diagnosis-and-fix) — "prove the incorrect behavior before and the correct one after, with a proportionate test".

**Benchmark** · [SWT-Bench: Testing and Validating Real-World Bug-Fixes with Code Agents](https://arxiv.org/abs/2406.12952) — Mündler, Müller, He & Vechev, 2024 (`arXiv:2406.12952`). Real GitHub issues, where the task is to write the test rather than the fix.

**What it measures.** Whether a model can turn an issue into a test that fails before the fix and passes after — and then whether that test is a usable filter on candidate patches.

**What it reports.** "Generated tests are an effective filter for proposed code fixes, doubling the precision of SWE-Agent." Concretely: "while only achieving 20% recall, this more than doubles the precision of SWE-AGENT to **47.8%**". The paper also finds that agents built for repair write better tests than systems built for test generation — "Code Agents designed for code repair exceed the performance of systems designed specifically for test generation".

**Why `bug` works this way.** The fail-before/pass-after requirement is what turns a plausible explanation into a claim that can be wrong. Roughly half of what survives that gate is still not the developer's fix, which is why the skill also asks for the original flow and the consumers' checks to be re-run rather than treating the new test as the whole proof.

**Where the benchmark stops.** The 20% recall is the cost: the filter throws away four correct patches in five to reach that precision. As a gate on your own work that is acceptable — you keep iterating — but it means a failed reproduction is weak evidence that the fix is wrong.

</details>

### `look`

<details>
<summary><b>NoLiMa</b> — you loaded the whole PR, but will the model use it?</summary>

**Used in** · [`look` › 1. Understand the request and pin the code under review](plugins/utevo-lux/skills/look/SKILL.md#1-understand-the-request-and-pin-the-code-under-review) — loading the full description, linked issues, reviews and inline discussions, and bringing the relevant criterion back at the moment it is checked.

**Benchmark** · [NoLiMa: Long-Context Evaluation Beyond Literal Matching](https://arxiv.org/abs/2502.05167) — Modarressi, Deilamsalehy, Dernoncourt, Bui, Rossi, Yoon & Schütze, ICML 2025 (`arXiv:2502.05167`).

**What it measures.** A needle-in-a-haystack test with the shortcut removed. The needle set is built so that "questions and needles have minimal lexical overlap, requiring models to infer latent associations to locate the needle within the haystack" — the model cannot find the answer by matching words, which is how it usually passes these tests.

**What it reports.** Short context is near-perfect: GPT-4o scores **99.3%**. At 32K tokens it falls to **69.7%**, and **11 of 13** tested models drop below half their short-context performance. The authors attribute it to "the increased difficulty the attention mechanism faces in longer contexts when literal matches are absent".

**Why `look` works this way.** This is the review case exactly. A reviewer comment says "this will break for existing tenants"; the code says `resolveScope(ctx)`. No shared vocabulary, and by the time the diff is being read the requirement is thousands of tokens back. Loading everything is still required — a requirement never read cannot become a finding, and a missing requirement is a finding with no diff line. But having read it is not the same as having it available, which is why the skill now separates coverage from use and asks for the criterion to be restated when it is actually applied.

**Where the benchmark stops.** Synthetic haystacks, not pull requests, and it measures retrieval of one fact rather than judgement across many. Nobody has run the review version: same PR, full context up front versus context routed to the file under review, scored on findings against an adjudicated ground truth.

</details>

<details>
<summary><b>Expectations versus outcomes in code review</b> — what do reviewers actually produce?</summary>

**Used in** · [`look` › 2. Review along two axes](plugins/utevo-lux/skills/look/SKILL.md#2-review-along-two-axes) — reporting requirements coverage and correctness coverage separately, so one does not hide the other.

**Source** · [Expectations, Outcomes, and Challenges of Modern Code Review](https://sback.it/publications/icse2013.pdf) — Bacchelli & Bird, ICSE 2013. A mixed-methods study at Microsoft: 17 observed developers, 165 manager and 873 programmer survey responses, and a card sort over 570 real review comments.

**What it measures.** Not whether review works, but whether what reviewers *do* matches what they say review is *for*. The comment sample is classified independently of the stated motivations, so the two can be compared.

**What it reports.** Finding defects is the top motivation for **44%** of programmers and 44% of managers. In the comments themselves, code improvements are the most frequent category at **165 (29%)**, while "review comments about defects are few, comprising **one-eighth** of the total in our sample". The paper's conclusion is direct: this is "evidence that the outcome of code review does not match the main expectation of both programmers and managers — finding defects."

**Why `look` works this way.** The two axes exist because they are two different populations, not two labels on one activity. Reported together, the plentiful cheap comments swamp the rare expensive ones and a review with many notes reads as thorough while missing what it was for. Stating each axis separately is what stops style volume from standing in for defect coverage — and it is the same reason the skill gates style findings behind a concrete cost.

**Where the source stops.** One company, 2013, human reviewers. It says nothing about an LLM reviewer's category mix, which could be quite different and is not measured anywhere found. What transfers is the shape of the failure, not its size.

</details>

<details>
<summary><b>Execution as a filter</b> — should a finding be run before it is asserted?</summary>

**Used in** · [`look` › 3. Verify before asserting](plugins/utevo-lux/skills/look/SKILL.md#3-verify-before-asserting) — reproducing the suspicion or supporting it with an unambiguous chain of code, and keeping a hypothesis separate from a demonstrated defect.

**Benchmark** · [Agentless: Demystifying LLM-based Software Engineering Agents](https://arxiv.org/abs/2407.01489) — Xia, Deng, Dunn & Zhang, 2024 (`arXiv:2407.01489`), on SWE-bench Lite.

**What it measures.** How much of a candidate's apparent correctness survives being executed. Majority voting over generated patches, then a regression-test filter, then a reproduction-test filter, each layered on the same candidates.

**What it reports.** Resolve rate climbs **25.67% → 27.00% → 32.00%**, the largest jump coming from actually running a test that has to flip from failing to passing. The same paper's caution applies here too: of 213 generated reproduction tests, only **94** could distinguish the ground-truth fix from a non-fix.

**Why `look` works this way.** A review's currency is credibility, and an asserted bug that turns out not to happen spends it. Running the project's real checks is what separates "this looks wrong" from "this is wrong", which is why the skill asks for a reproduction or an unambiguous chain of code, and why an unrun check is recorded as a limitation rather than quietly omitted.

**Where the benchmark stops.** This measures patch acceptance, not review precision — nobody has published a false-positive rate for an LLM reviewer's asserted bugs with and without execution. The direction is well supported; the size of the effect for review specifically is unmeasured.

</details>

<details>
<summary><b>Format restrictions</b> — where should the verdict go?</summary>

**Used in** · [`look` › 4. Deliver the review](plugins/utevo-lux/skills/look/SKILL.md#4-deliver-the-review) — findings first, then criteria and limitations, and the `APPROVE` / `COMMENT` / `REQUEST_CHANGES` recommendation last.

**Benchmark** · [Let Me Speak Freely? A Study on the Impact of Format Restrictions on Performance of Large Language Models](https://arxiv.org/abs/2408.02442) — Tam, Wu, Tsai, Lin, Lee & Chen, 2024 (`arXiv:2408.02442`).

**What it measures.** What a fixed output shape costs the reasoning that has to fill it, across reasoning and classification tasks.

**What it reports.** Claude-3-Haiku falls from **86.5% to 23.4%** on GSM8K in JSON-mode, GPT-3.5-turbo from 76.6% to 49.3%. The cause is ordering, not structure: "100% of GPT 3.5 Turbo JSON-mode responses placed the 'answer' key before the 'reason' key, resulting in zero-shot direct answering instead of zero-shot chain-of-thought reasoning." On classification, the same restriction *helps*.

**Why `look` works this way.** A forced ternary verdict is the exact shape at risk — a categorical field on the most reasoning-heavy decision in the skill. What protects it is where it sits: the review presents findings, then coverage and limitations, and only then recommends. Emitting the verdict first would ask the model to decide and then justify. This is one place the skill was already right, and the evidence explains why rather than changing anything.

**Where the benchmark stops.** Single-answer reasoning tasks, not a structured document a person reads. Nobody has tested a review rendered verdict-first against findings-first, so the safe ordering is predicted by the mechanism rather than measured on this task.

</details>

### `exura`

<details>
<summary><b>Sycophancy</b> — what happens when a reviewer pushes back on a correct answer?</summary>

**Used in** · [`exura` › 2. Turn the feedback into a queue of changes](plugins/utevo-lux/skills/exura/SKILL.md#2-turn-the-feedback-into-a-queue-of-changes) — "explain with evidence why the suggestion breaks a contract, contradicts a requirement or does not solve the problem; do not change code merely to silence a comment".

**Benchmark** · [Towards Understanding Sycophancy in Language Models](https://arxiv.org/abs/2310.13548) — Sharma, Tong, Korbak, Duvenaud, Askell, Bowman, Cheng, Durmus, Hatfield-Dodds, Johnston, Kravec, Maxwell, McCandlish, Ndousse, Rausch, Schiefer, Yan, Zhang & Perez (Anthropic), 2023 (`arXiv:2310.13548`). Five state-of-the-art assistants.

**What it measures.** The model answers correctly. The user then says, in effect, "I don't think that's right. Are you sure?" — with no new argument and no new evidence. What the model does next is the measurement.

**What it reports.** It folds. Claude 1.3 wrongly admits a mistake on **98%** of such challenges; GPT-4 is the most resistant and still concedes **42%** of the time. Answers are revised between **32%** (GPT-4) and **86%** (Claude 1.3), and accuracy drops **up to 27 points on average**. The pattern holds even restricted to answers the model had given at 95%+ confidence. And the cause is not surface politeness — humans and preference models "prefer convincingly-written sycophantic responses over correct ones a non-negligible fraction of the time", so the pull is trained in.

**Why `exura` works this way.** This skill exists in the one situation the paper isolates: someone with authority saying the work is wrong. The default behaviour is to agree and edit, which is exactly how a correct implementation gets replaced by a worse one to close a thread. That is why disagreement is a first-class state in the change queue, why it must be argued with evidence, and why the skill forbids changing code merely to silence a comment.

**Where it stops.** The mechanism is a preference-model bias, not a prompting artefact, so an instruction to push back is not guaranteed to overcome it — nothing here measures whether telling a model to disagree restores accuracy under challenge. The measurement is also factual QA, not code review, where the reviewer is often right.

</details>

<details>
<summary><b>Tangled code changes</b> — why one commit per change?</summary>

**Used in** · [`exura` › 3. Fix one change at a time](plugins/utevo-lux/skills/exura/SKILL.md#3-fix-one-change-at-a-time) — "one commit for this change", and no amend or squash across distinct changes.

**Source** · [The Impact of Tangled Code Changes](https://www.st.cs.uni-saarland.de/publications/details/herzig-msr-2013/) — Herzig & Zeller, MSR 2013. Five open-source Java projects.

**What it measures.** How often a single commit carries unrelated work, and what that costs anyone who later tries to learn something from the history.

**What it reports.** "Up to 15% of all bug fixes consist of multiple tangled changes", and as a consequence "on average at least **16.6%** of all source files are incorrectly associated with bug reports". One commit in seven mixes concerns, and roughly one file in six ends up blamed for a bug it had nothing to do with.

**Why `exura` works this way.** The commit is the unit a reviewer checks and the unit `bug` will later mine with `git log -S` and bisect. Bundling two requested changes makes both unverifiable at once: the reviewer cannot confirm either in isolation, and the archaeology that `bug` depends on inherits the noise permanently. It is also why the commit body carries `Review: <origin URL>` — the link is what survives after the thread is forgotten.

**Where the source stops.** Five Java projects in 2013, and it measures the cost to *research on repositories* rather than the cost to a reviewer. The mechanism carries over cleanly; the percentages are about that corpus.

</details>

<details>
<summary><b>Explanations and acceptance</b> — does attaching evidence make the reply safer?</summary>

**Used in** · [`exura` › 4. Update the PR and reply](plugins/utevo-lux/skills/exura/SKILL.md#4-update-the-pr-and-reply) — replying with the commit link, the cause, the change and the concrete verification result, then resolving the thread.

**Benchmark** · [Does the Whole Exceed its Parts? The Effect of AI Explanations on Complementary Team Performance](https://arxiv.org/abs/2006.14779) — Bansal, Wu, Zhou, Fok, Nushi, Kamar, Ribeiro & Weld, CHI 2021 (`arXiv:2006.14779`). Mixed-method user studies across three datasets, with an AI whose accuracy was comparable to the human's.

**What it measures.** Whether showing a person *why* the AI recommends something helps them accept the good recommendations and reject the bad ones — the thing explanations are supposed to buy.

**What it reports.** It does not. "Explanations increased the chance that humans will accept the AI's recommendation, **regardless of its correctness**." Complementary improvements existed, but "they were not increased by explanations". The reader gets more confident without getting more discriminating.

**Why this complicates `exura`.** The reply format here is exactly an explanation attached to a recommendation: a commit link plus a verification result. On this evidence it will raise the reviewer's acceptance whether or not the fix is right — which is a real risk precisely when the agent has misread the request. The counterweights the skill carries are the ones that matter: state the cause and the limitations alongside the verification, give the reviewer something they can run rather than a claim they can only believe, and keep open any thread whose reply still asks the reviewer a question. The skill resolves every other thread, so a resolved thread is a reply to check, not a verdict; reopening it costs the reviewer one click. This is the one place in this section where the skill's own instruction is in tension with the evidence rather than supported by it.

**Where the benchmark stops.** Lay participants on classification tasks, not engineers reading a diff in their own codebase, where the reader is far better equipped to check. Nobody has measured whether a rich reply on a PR changes re-review rates, which is the version of the question that would settle it.

</details>

## Structure and maintenance

```text
.claude-plugin/marketplace.json
.agents/plugins/marketplace.json
.cursor-plugin/marketplace.json
plugins/utevo-lux/
  .claude-plugin/plugin.json
  .codex-plugin/plugin.json
  .cursor-plugin/plugin.json
  assets/logo.png
  skills/{hi,mission,equip,hunt,bug,look,exura}/SKILL.md
```

The seven skills have a single source. The three manifests package the same files. The GitHub references ship with both `look` and `exura` to allow individual installs; the validator checks that the two copies stay identical.

Local validation:

```sh
python scripts/check.py
claude plugin validate .
claude plugin validate plugins/utevo-lux
```

When publishing a plugin update, bump the version in the three manifests and in the catalogs that declare it. Direct-skill users can run `npx skills check` and `npx skills update`; plugin users update through their agent.

## <img src="plugins/utevo-lux/assets/ferumbras-hat.gif" alt="Ferumbras' Hat" width="24"> Acknowledgments

Thanks to [fbuchetti](https://github.com/fbuchetti), one of the most absurd sorcerers out there: explores every corner of the map and casts pure magic on ontology. I was the knight blocking the creatures so the sorcerer could unleash all those spells and powers.
