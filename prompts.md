# Every prompt used

All prompts came from the assignment page, with my files added by its "Copy with my files" button. Every scored run was in a fresh temporary chat, so the only context was what I pasted.

## Rounds 1–3: which would I actually use?

```
Below is me.md, then 10 things I saved about a month ago. Based on my North Star and how I judge what I save, which of these would I actually end up using? me.md ends with how you did in earlier rounds: learn from it. Reply with the numbers only, separated by commas. If none, reply: none

me.md:
[full me.md as it stood that round]

[the 10 items for that round, numbered]
```

The items for each round are in rounds.md.

## Step 7: test all three files on a real request

```
Below are three files about me: me.md, now.md and told.md. Read them first. Follow told.md always. My ask comes after the files.

===== me.md =====
[full me.md]

===== now.md =====
[full now.md]

===== told.md =====
[full told.md]

My ask: here are things I saved today. Pick the one most worth my time today, given my North Star and the time in now.md. Say why in one line, and name the line in my files that decided it. If none is worth it, say none.

Things I saved today:
YouTube video: CodeWithHarry, DSA vs AI in 2027, career opinion (15 min)
YouTube video: Eric Tech, system design in 16 minutes, Designing Data-Intensive Applications
YouTube video: Krish Naik, what is harness engineering, 8 components of reliable AI agents (15 min)
LinkedIn post: 7 Claude agents workflow for writing and growing LinkedIn posts
LinkedIn post: TutorBin AI product intern opening, Gurugram, PPO, LangChain/RAG skills
```

**Result:** picked the Eric Tech system design video, quoting "I save things that build skills directly relevant to becoming a job-ready AI engineer, including foundational topics like system design (HLD/LLD)." (me.md). The quote was real. **Gap found:** I would have watched the harness engineering video first.

## Step 7: turn the miss into a gap line

```
You just answered using my files. It was not what I would have done.

What I would have done instead: Watch Krish Naik's "What is Harness Engineering? The 8 Components Behind Every Reliable AI Agent" video first, not the Eric Tech system design video.
Why: I only know system design as an overview, and it feels overwhelming as a big new topic, so I keep putting it off. Harness engineering matches this week's 100x lecture, so I will actually use it now.

Write this as one line for my gaps.md, in this shape: What it did · what I would have done · why. Then tell me which file the fix belongs in (me.md, now.md or told.md), and the exact line you would add. I decide whether it goes in.
```

**Result:** a gap line (now first in gaps.md) and a suggested me.md line, which I added: "I prioritize resources that connect to what I am currently learning and can apply immediately. When a big foundational topic feels overwhelming and I keep postponing it, prefer a smaller, relevant topic I can use this week."

## Step 10: pick, and quote the line that decided it

```
Below are three files about me: me.md, now.md and told.md. Read them first. Follow told.md always. My ask comes after the files.

[me.md / now.md / told.md]

My ask: here are things I saved. Which are worth my time, given my North Star and the time in now.md? One pick a line, in exactly this shape:
number | "the one line from my files that decided it, copied word for word" | two or three plain words I could search my course notes for
If none is worth it, reply: none

Things I saved:
[the 10 test items in checks.md]
```

**Result (before fix):** picked 7, 1 and 3. **Result (after fix):** picked 3, 7 and 9. Every quote was found in my files. Details in checks.md.

## Step 10: does each line support its pick? (second chat)

```
[me.md / now.md / told.md]

For each one: does that line, read with the rest of my files, support picking this thing? One line each, in this shape: number | yes or no | why, in under fifteen words.

[each pick with the line it named]
```

**Result (before fix):**
```
7 | yes | LangChain structured outputs fit your current stack and can be applied immediately.
1 | yes | LLM evaluation is an explicit priority topic, though Assignment 2 takes precedence this week.
3 | no | RAG is a priority, but nothing says you are currently learning RAG strategies.
```

## Step 12: pick for the week

Same prompt shape as step 10, on the 10 items from Nov 16–22 in digest.md.

**Result:**
```
1 | "I prioritize resources that connect to what I am currently learning and can apply immediately." (me.md) | Docker basics
2 | "I prioritize skills essential to becoming a job-ready AI engineer, even when they are unfamiliar or challenging; postponing something doesn't mean it's unimportant." (me.md) | Production AI agents
3 | "I save resources that build skills considered essential for AI engineering jobs, especially industry-relevant concepts, tools, system design and interview topics." (me.md) | SQL joins
```

The second pick had the wrong number and a changed quote ("they are" instead of "they're"), so the rule check failed it.

## Step 12: write my weekly digest

```
Below are three files about me: me.md, now.md and told.md. Read them first. Follow told.md always.

[your three files, added when you copy]

These are the things I saved that week, each with the line from my files that decided it:
[the three picks with their lines]

This is what my course notes (the 100x brain) returned when I searched:
[the 100x brain results in digest.md]

Write my weekly digest. For each thing: one line on what to do with it in the time I have, and the one lecture from the search results it builds on, by its name. If no result fits, write: nothing in my course notes. Use only what is above. End with one line: how many things I saved that week, and how many I can skip.
```

**Result:** the digest in digest.md, checked against what I really did.
