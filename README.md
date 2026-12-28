# Kaizen-Five-Claude-Code-Skill
A collection of five Claude code skills yo improve your coding and tasks.

--
# Kaizen Five

So I watched one of those "five prompts that'll change your codebase" videos expecting the usual 400 lines of "you are a world-class 10x developer". It actually wasn't that. The prompts are short and they're actually decent. My gripe is that each one ends at the fix, and a fix with nothing guarding it is just another software bug waiting.

So this skill puts them inside a 'Kaizen loop'. Look, measure, change, check, standardise, reflect.

## Using it

Ask for it by name, or just say one of the five things:

- find all implicit state machines
- knowing everything you know now, scrap this and implement the elegant solution
- respond in ISO 24495-1:2023 plain language
- make this 100x faster
- audit the agent-facing text in this repo

You get a six-line report back. The line to watch is "Left behind". If it says none, you've got a tidier codebase for about a week. Don't at me, you all know I'm right.

## What I changed about the Kaizen side

- A number or failing case comes first. "Better" without a before is just a mood.
- Small steps are the default, but rebuilds are allowed. They get prototyped off to the side and landed in pieces, so the two ideas stop fighting.
- Standardised work means something that runs. Another paragraph in CLAUDE.md doesn't count.
- Cutting is an improvement too. Lines of context that change nothing are waste.

## What testing showed

I gave two agents a small form store with a few planted bugs and no skill. Both reproduced the bugs before fixing them, which I didn't expect. Neither left a test behind. That's why the report now has a slot for it. Run again with the skill, both left a test file, and those tests pass. so tea works well.

It's a small trial, one run per prompt, so don't read it as science.

## Where the prompts come from

- State machines: Steve Ruiz of tldraw. [Write-up](https://eraofminds.com/blog/implicit-state-machines-prompt/). The video credits Trevin Chow with the "prove it's reachable" follow-up; I couldn't confirm that one.
- Scrap and rebuild: [Boris Cherny's thread](https://x.com/bcherny/status/2017742752566632544).
- Plain language: the video credits Scott Tolinski. The standard is [ISO 24495-1:2023](https://www.iso.org/standard/78907.html). I haven't read the paid full text.
- Impossible targets and the audit: Lauren Tan. [Audit prompt](https://poteto.fyi/en/prompts/audit-all-unstructured-agent-facing-text-four-step-prompt/).

It'll keep changing. What works gets kept, what misleads gets fixed and given a test.

Author: TABARC-Code
