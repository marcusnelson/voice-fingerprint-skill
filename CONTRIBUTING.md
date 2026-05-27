# Contributing to Voice Fingerprint

## The Short Version

Found a gap in the interview? A cliché family the skill should check for? A voice dimension it misses entirely? Open an issue or a PR.

## What's Worth Contributing

**New cliché families.** The skill checks five pools (business, marketing, tech, general filler, hedge/softener). If you work in a domain with its own cliché ecosystem — legal, academic, medical, nonprofit, journalism — and can map out the family, that's a high-value addition.

**Interview questions.** The interview is the part humans interact with directly. If a question consistently produces vague answers, it needs sharpening. If a dimension of voice keeps getting missed, a new question might fix it.

**Edge cases.** The skill handles multilingual users, brand voices, inconsistent samples, and spec updates. If you hit an edge case it doesn't handle well, document it.

**Spec format improvements.** The compact serialization format (for memory storage) is a tradeoff between completeness and character count. If you find a way to encode more signal in fewer characters, that's worth a PR.

## What's Probably Not Worth Contributing

**Cosmetic changes to the SKILL.md.** The skill instructions are written for Claude, not for humans. Readability for you is less important than clarity for the model.

**Adding features that belong in a different skill.** Voice Fingerprint captures and applies voice. It doesn't do content strategy, SEO optimization, or audience research. Those are separate tools.

## How to Test

The best test is to run the skill on your own writing and see if the spec it produces actually makes Claude sound like you. If it doesn't, that's a bug worth reporting — include the spec it generated and an example of output that missed the mark.

## Process

1. Open an issue describing the problem or gap
2. Fork and branch
3. Make the change in `SKILL.md`
4. Test by installing the modified `.skill` file and running the interview
5. PR with a description of what changed and why

## Code of Conduct

Be direct. Be specific. Skip the preamble.
