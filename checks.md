# Part 2: the check and the gap, tested

10 saved items the harness hadn't seen: 5 old LinkedIn saves and 5 videos from my YouTube watch history. 5 used, 5 not used.

| # | What I saved | Did I use it | Picked (before fix) | Picked (after fix) | Rule check | Judgment check (before fix) |
|---|---|---|---|---|---|---|
| 1 | Aish Reganti, AI evals explained in 18 minutes | used | yes | — | found | yes |
| 2 | LinkedIn post: 50+ agentic AI interview questions for AI engineers | not used | — | — | — | — |
| 3 | Cole Medin, every RAG strategy explained in 13 minutes | used | yes | yes | found | **no**: "nothing says you are currently learning RAG" |
| 4 | LinkedIn post: handwritten notes on LangChain libraries and their usage | not used | — | — | — | — |
| 5 | CodeWithHarry MongoDB full course in 1 hour, Hindi | used | — | — | — | — |
| 6 | LinkedIn post: Jev explainer video, AI model returning fixed options with probabilities | not used | — | — | — | — |
| 7 | CampusX structured output in LangChain, video 5 | used | yes | yes | found | yes |
| 8 | LinkedIn post: DeepSeek dsh-superagent, a team coding agent framework | not used | — | — | — | — |
| 9 | CodeWithHarry decorators in Python, day 59 | used | — | yes | found | — |
| 10 | LinkedIn post: handwritten RAG (Retrieval-Augmented Generation) cheat sheet | not used | — | — | — | — |

**Score before fix: 30 of 50 (60%). Score after fix: 30 of 50 (60%).**

## Quoted lines

Before the fix:
- 7: "I prioritize resources that connect to what I am currently learning and can apply immediately."
- 1: "My priority topics: LLM fundamentals, RAG and vector databases, LangChain and LangGraph, AI agents and tool calling, LLM evaluation, and backend APIs with FastAPI."
- 3: "I prioritize resources that connect to what I am currently learning and can apply immediately."

After the fix:
- 3: "I prioritize resources that connect to what I am currently learning and can apply immediately."
- 7: "What I actually use: short, focused explainers and code-along videos in my current stack (Python, LangChain, FastAPI, Docker)."
- 9: "I also use short Python and backend basics (like decorators or databases or codign basics) to build strong foundation in AI."

## The fix (step 11)

The miss that bothered me most: it never picked MongoDB or Python decorators, which I used. They are CS fundamentals, not only AI engineering topics. I added one line to me.md:

> I also use short Python and backend basics (like decorators or databases or codign basics) to build strong foundation in AI.

After the fix, it picked Python decorators, which it had missed before, and quoted the new line. The fix changed its judgment, so I kept the line.

## What this shows

- **Rule check (mechanical):** every quoted line, in both runs, was word for word in my files. No fabrication.
- **Judgment check (second chat):** it said no to the RAG strategies video, which I did use. Its reason was that nothing in my files says I'm currently learning RAG. So a no is a flag for me to look at, not a stop.
- **The score cap hides improvement.** My told.md says "Pick at most 3". With 5 used items, 3 picks can score at most 30 of 50 (60%). The AI hit that maximum both times with zero wrong picks. The fix showed in *which* items it picked, not in the score. I kept the cap because it stops the AI from scoring well by picking everything.
