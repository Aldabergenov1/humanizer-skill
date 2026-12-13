# humanizer

A Claude Code skill that rewrites AI-sounding prose in Russian and English so it reads like the
writer. Facts, numbers and the degree of certainty stay as they were.

Install it, then paste a text and say "humanize this", "очеловечь" or "what gives this away as AI?".
The skill triggers on its own.

## How it differs from other humanizers

It started as a fork of [blader/humanizer](https://github.com/blader/humanizer) 3.0.0 and was
rewritten around three rules:

- Every pattern has an evidence grade: strong (peer-reviewed corpus studies), medium (preprints,
  the Wikipedia catalogue, editors' practice) or weak (a single tell proves nothing).
  `references/evidence.md` lists what each grade rests on and what nobody has measured yet.
- Russian is a first-class language, not a translation. Patterns come from Nora Gal and Ilyakhov,
  and the evidence file has a separate section on the Russian corpus studies found so far (four,
  three of them with a human baseline), with their limits. English multipliers (participle tails ×5.3 in GPT-4o) are not carried over to
  Russian, where nobody has measured them.
- The edit is checked against anchors before it is returned: numbers, names, negations, hedges on
  facts. "May" stays "may". The skill invents no details and does not try to beat AI detectors:
  no typos, homoglyphs or synonym spinning.

It also knows when to leave a text alone: legal and academic registers, chat messages, an author's
own voice sample, and anything written before November 2022.

## Install

As a plugin:

```
/plugin marketplace add Aldabergenov1/humanizer-skill
/plugin install humanizer@humanizer-skill
```

Or copy `skills/humanizer/` into `~/.claude/skills/`.

## Use

| Request | What you get |
|---|---|
| "humanize this", "очеловечь", a pasted text with no comment | the rewritten text, then up to three notes and questions |
| "what gives this away", "проверь", "разбери" | up to ten findings, strongest first, text untouched |
| "only remove the dashes / bold / канцелярит" | only that edit |
| a file path | the prose in the file edited in place |

It answers in the language of the request. Give it a sample of your own writing and the sample
outranks the pattern list.

## Layout

```
skills/humanizer/
  SKILL.md                  workflow (register, anchors, content, patterns, check) and 31 patterns
  references/evidence.md    evidence grade per pattern, the Russian studies, open questions
  references/ai-words.md    dated lists of overused words, English and Russian
evals/                      three cases with LLM graders
```

## Evals

Three cases: rewriting a Russian course announcement without losing facts, reviewing an English
paragraph without rewriting it, and leaving a Russian thesis methods section almost untouched.
Each run starts a full Claude Code session on your account, so they cost usage limits.

```
claude plugin eval . --runs 1 --no-publish
```

## Credits

Built on [blader/humanizer](https://github.com/blader/humanizer) by Siqi Chen (MIT) and the
Wikipedia guide [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing).
Russian patterns follow Nora Gal's «Слово живое и мёртвое» and Ilyakhov and Sarycheva's «Пиши,
сокращай»; the skill paraphrases them and does not replace the books.

MIT license.
