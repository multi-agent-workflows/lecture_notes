# Agent Orchestra Postmortem: Multi-Agent Brainstorming for Lecture Notes

**Date:** 2026-04-03
**Project:** Regression lecture notes improvement for ETH Zurich Informatik II
**Tool:** Claude Code CLI (`claude -p`) orchestrated via bash script

---

## 1. What We Built

A bash script (`brainstorm.sh`) that orchestrates four AI agents in a structured roundtable discussion. Each agent receives the same context documents but a different system prompt defining their persona and expertise. They speak in turn across multiple rounds, seeing the full (or summarized) transcript of previous contributions.

### The Agent Roster

| Agent | Role | What They Optimized For |
|---|---|---|
| **The Storyteller** | Narrative, humor, wow moments | Engagement, memorability, emotional arc |
| **The Pedagogue** | Learning science, knowledge space theory | Cognitive load, scaffolding, learning effectiveness |
| **The Professor** | Academic rigor, ETH standards | Mathematical correctness, engineering relevance, exam prep |
| **The Devil's Advocate** | Ruthless critic | Killing weak ideas, enforcing feasibility, forcing specificity |

### Architecture

```
┌─────────────────────────────────────────────┐
│  Startup: Summarize context docs (Sonnet)   │
└──────────────────┬──────────────────────────┘
                   ▼
┌─────────────────────────────────────────────┐
│  Round N (repeated MAX_ROUNDS times):       │
│    Storyteller speaks (Opus)                │
│    Pedagogue speaks (Opus)                  │
│    Professor speaks (Opus)                  │
│    Devil's Advocate speaks + rates (Opus)   │
│    ── Summarize transcript if >15KB ──      │
│    ── Adaptive moderator prompt ──          │
└──────────────────┬──────────────────────────┘
                   ▼
┌─────────────────────────────────────────────┐
│  Synthesis round: all 4 agents contribute   │
│  to a structured action plan (Opus)         │
└─────────────────────────────────────────────┘
```

Each agent call: `echo "$prompt" | claude -p --model opus --system-prompt "$persona"`

---

## 2. What Worked

### 2.1 The Devil's Advocate Was the Most Valuable Agent

The DA killed four ideas that sounded good but would have weakened the final product:

- **Courtroom metaphor for Ridge/Lasso** — vivid but structurally imprecise; replaced with spring-vs-friction physics mapping that is mathematically exact
- **Marble-in-honey analogy for gradient descent** — sets an inertia/momentum trap for future courses; replaced with fog-hiker
- **5 Engineering Spotlights** — page budget impossible; cut to 2
- **Generation-effect questions before every definition** — over-applied; cherry-picked to 3 high-value moments

**Lesson: A dedicated adversarial agent is not optional. Without it, the other agents reinforce each other's enthusiasm and produce bloated, uncritical output. The DA's page budget constraint (~6 pages of additions) forced real prioritization.**

### 2.2 Persona Differentiation Produced Genuine Diversity

Each agent contributed ideas the others wouldn't have:

- **Storyteller**: The "But Wait..." cliffhanger rhythm, cultural specificity (Zürich, Langstrasse, "Good luck lol"), the closing "You are not climbing a ladder. You are navigating a space."
- **Pedagogue**: "You Are Here" knowledge maps (outer fringe visualization), generation-effect pedagogy, the spring/friction physics analogy with learning-science justification
- **Professor**: Ku=f isomorphism (Ridge = static equilibrium — not analogy, identical equation), inline computational checkpoints, two-lane derivation system, engineering spotlights
- **DA**: Failure Mode Gallery (underfit/good/overfit plots), "Break This" adversarial exercises, quantitative state counts on the summary diagram, the hard question about whether the knowledge space framework actually proves anything

**Lesson: The agents must have genuinely different optimization targets. "Engagement" vs. "learning effectiveness" vs. "mathematical rigor" vs. "is this actually good?" creates productive tension.**

### 2.3 Coupling Constraints as Plot Twists

The most architecturally elegant insight: the mathematical prerequisites (surmise relations) in the knowledge space became narrative cliffhangers. Each chapter ends with a problem it *cannot* solve, and the missing piece comes from a different axis of the product space. The math was already telling a story — the agents just surfaced it.

### 2.4 LaTeX-Ready Output in Round 2

By Round 2, the Storyteller produced ~200 lines of near-final LaTeX: 5 chapter transitions, 3 generation-effect moments, the fog-hiker analogy, the Ridge/Lasso physics rewrite, and the closing knowledge-space box. This went far beyond "brainstorming" into actionable drafting.

**Lesson: After the first round of idea generation and critique, explicitly prompt agents to produce concrete deliverables (actual text, not suggestions). The shift from "what should we do?" to "here is the text" is where value is created.**

---

## 3. What Went Wrong

### 3.1 Context Size Killed Performance

The raw context (knowledge space doc + LaTeX lecture notes) was ~63KB. Every agent call sent this + the growing transcript. By Round 2, calls were taking 3-5 minutes each on Opus. The session that ran overnight only completed Round 1 (4 agents) + Round 2 (1 agent) before apparently timing out or erroring silently.

**Fix applied:** Summarize context docs at startup via a Sonnet call. Summarize the transcript between rounds when it exceeds 15KB.

**Lesson: Context grows quadratically (each agent sees all previous agents). You MUST compress between rounds or the system becomes unusable after 1-2 rounds.**

### 3.2 Silent Errors

The original script had `2>/dev/null` on every `claude -p` call. When calls failed (likely due to rate limits or context size), the error was swallowed and the script moved on with an empty response. This is why Round 2 appeared to complete with only the Storyteller speaking — the other 3 agents' calls probably failed silently.

**Fix applied:** Log stderr to a file, print last 5 error lines on failure, retry up to 3 times with 10s backoff.

**Lesson: Never swallow stderr in an orchestration script. You need to see failures to diagnose them.**

### 3.3 Early Convergence Exit Cut Discussion Short

The original script exited discussion rounds when the DA rated convergence >= 8/10. This is wrong for two reasons:
1. The DA might rate high early just because everyone agrees on obvious things
2. Later rounds produce qualitatively different output (concrete deliverables vs. abstract ideas)

**Fix applied:** Removed convergence threshold entirely. All rounds always run. Convergence score is informational only.

**Lesson: Don't let agents decide when to stop. A fixed number of rounds with adaptive prompting (based on convergence score) is more reliable.**

### 3.4 No Transcript Compression = Agents Repeat Themselves

Without summarization between rounds, later agents see the full verbatim transcript and tend to rehash or respond to every point. The transcript also contains a lot of rhetorical flourish that wastes context tokens without carrying information.

**Lesson: Compress the transcript between rounds, preserving decisions and concrete proposals but stripping rhetoric. Use a cheap/fast model (Sonnet) for this — it's mechanical summarization, not creative work.**

---

## 4. Design Principles for Future Orchestras

### 4.1 Agent Design

1. **4 agents is a sweet spot.** Fewer = insufficient perspective diversity. More = too slow, too much cross-talk, diminishing returns.

2. **Every agent needs a distinct optimization target**, not just a different "personality." The tension between targets is what produces good ideas. Design agents whose goals partially conflict:
   - Creator vs. Critic
   - Engagement vs. Rigor
   - Ambition vs. Feasibility

3. **One agent must be adversarial.** The DA was the highest-value agent. Their job: kill mediocre ideas, enforce constraints (page budget, time budget, feasibility), demand specificity ("don't tell me 'add humor' — write the joke").

4. **Give the adversarial agent a structural role.** In our case: rate convergence, enforce page budget. This prevents them from being contrarian for its own sake and gives them quantitative responsibilities.

### 4.2 Round Structure

1. **Round 1: Divergent.** Each agent proposes their top 3 ideas independently. Goal: maximize idea diversity.

2. **Rounds 2-3: Convergent.** Agents react to each other, kill weak ideas, build on strong ones. The adaptive moderator prompt should push for specificity based on convergence.

3. **Rounds 4+: Concrete.** Agents produce actual deliverables (text, code, diagrams), not suggestions. The prompt should explicitly say: "Write the actual text, not a description of what the text should be."

4. **Final round: Synthesis.** All agents contribute to a structured action plan. Give them a template (numbered sections they must fill in).

### 4.3 Context Management

1. **Summarize source documents before the discussion.** The agents don't need raw LaTeX boilerplate. A thorough briefing (preserving all structure, formulas, and specifics) at ~1/5 the size works just as well.

2. **Compress the transcript between rounds.** After each round, use a fast model to summarize the discussion so far, preserving:
   - All concrete proposals with attribution
   - All killed ideas and why
   - All points of agreement/disagreement
   - Any constraints agreed upon (page budget, etc.)

3. **The 15KB threshold was about right.** Below that, keep the full transcript (early rounds benefit from verbatim context). Above that, compress.

4. **Use Sonnet for all summarization/compression.** It's mechanical work — save Opus for the creative agent turns.

### 4.4 Technical Implementation

1. **Never `2>/dev/null`.** Log stderr. Print errors to terminal. You will debug for hours otherwise.

2. **Retry with backoff.** API calls fail. Rate limits hit. 3 attempts with 10s backoff is reasonable.

3. **Don't let agents use tools.** `--allowedTools ""` prevents the `claude` CLI from triggering tool use. You want pure text generation — agents reading files or running code creates unpredictable behavior.

4. **`--no-session-persistence`** prevents session files from accumulating on disk.

5. **Write output to both terminal (colored) and markdown file.** The terminal output is for monitoring; the file is for analysis.

6. **`caffeinate -s`** on macOS to prevent sleep during long runs.

### 4.5 Model Selection

| Task | Model | Reason |
|---|---|---|
| Context summarization | Sonnet | Mechanical, fast, cheap |
| Transcript compression | Sonnet | Mechanical, fast, cheap |
| Agent discussion turns | Opus | Creative, nuanced, high-quality |
| Synthesis round | Opus | Most important output — needs best quality |

In our final version we used Opus for all agent turns. The context/transcript compression via Sonnet was the main cost-saving lever. An alternative is to use Sonnet for discussion rounds and Opus only for synthesis — trades quality for speed/cost.

---

## 5. What We'd Do Differently Next Time

1. **Start with transcript compression from the beginning.** We added it as a fix after discovering the problem. It should be the default architecture.

2. **Add a 5th "Moderator" agent** that runs after each round (using Sonnet) to explicitly summarize the state of discussion, list open questions, and frame the next round's prompt. Our moderator was a static bash `if/elif/else` based on convergence score — a dynamic moderator would be smarter.

3. **Run a longer session.** 2 incomplete rounds wasn't enough. With compression in place, 5-6 full rounds would have let the agents develop ideas further. The jump from Round 1 (brainstorm) to Round 2 (concrete LaTeX) was dramatic — Round 3-4 would likely have resolved the remaining open questions (TikZ macro design, normal equations tone, proof-of-concept framing).

4. **Save the compressed transcript alongside the full output.** The full session markdown is great for reading, but a compressed "decisions so far" document would be useful for resuming a session or feeding into a follow-up task.

5. **Consider parallelizing independent agents.** The Storyteller and Professor don't depend on each other's Round 1 output — they could speak in parallel, with only the DA needing to see all prior responses. This would cut wall-clock time nearly in half for the first round.

---

## 6. Results Summary

From ~1,341 lines of output across 1.5 rounds (incomplete), the agents produced:

- **~200 lines of production-ready LaTeX** (chapter transitions, generation moments, analogies, rewrites)
- **A prioritized page budget** (~6 pages of additions within a 5-7 page constraint)
- **4 killed ideas** with specific justifications
- **12+ concrete proposals** with owner attribution
- **A coherent vision**: "The notes should feel like a story that happens to be rigorous, not a textbook that happens to have jokes"

The output quality was high enough that the LaTeX could be inserted into the lecture notes with minimal editing. The Devil's Advocate's contributions alone — killing weak ideas and enforcing constraints — justified the entire system.

---

## 7. The Script

The final script is `brainstorm.sh` in this repository. It requires only the `claude` CLI (Claude Code subscription) — no API key needed. Run with:

```bash
./brainstorm.sh [max_rounds]    # default: 8
```

Output goes to `brainstorm_output/session_<timestamp>.md`.
