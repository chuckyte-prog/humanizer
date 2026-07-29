# Humanizer

An editing skill that removes the signs of AI-generated writing from a draft without flattening the writer's voice. It can also audit a draft and tell you which AI tells it found, with each line quoted, without rewriting anything.

## What's in it

- **37 patterns** it detects and fixes, each with a before/after example, in six groups:
  1. Content patterns (6): importance puffery, fake notability, superficial "-ing" analysis, promotional language, weasel attribution, formulaic "challenges" sections
  2. Language and grammar (7): AI vocabulary words, copula avoidance ("serves as" instead of "is"), negative parallelisms, rule-of-three overuse, synonym cycling, false ranges, passive voice
  3. Style (6): em-dash overuse, decorative bold, inline-header lists, title case headings, emoji, curly quotes
  4. Communication artifacts (3): chatbot leftovers ("I hope this helps!"), knowledge-cutoff disclaimers, sycophantic tone
  5. Filler and hedging (7): filler phrases, excessive hedging, generic upbeat endings, hyphenated-pair overuse, fake-authority framing, signposting, fragmented headers
  6. Slop patterns (8): throat-clearing openers, faux-insight setups, colon reveals, negative listing, dramatic fragmentation, rhetorical setups, fake-profound kickers, recap endings
- A **banned-word list** (leverage, robust, delve, game changer, and about 40 more) plus lists of often-empty adverbs and phrases
- A **"minimum effective edit" rule**: fix only what's broken, keep the writer's edge, never invent claims, and never smooth a real number into vague importance
- A **15-point self-check** the AI must pass before showing you the edited draft
- **Detect mode**: ask "is this AI slop?" and it names each pattern with the offending line quoted, no rewrite

## How to use it

**In Claude Code:** tell it "install this skill: https://github.com/chuckyte-prog/humanizer" or drop `humanizer.md` into your skills folder, then invoke it on any draft.

**In any AI chat (Claude, ChatGPT, etc.):** paste the whole file, then your draft, and say "edit this." Or ask "is this AI slop?" to get the audit without a rewrite.

## Credits

Built on [Wikipedia's "Signs of AI writing"](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) guide (maintained by WikiProject AI Cleanup) and [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop) (MIT), merged with additional patterns and a voice-preservation layer. MIT licensed. Maintained by [Chuck Temple](https://chucktemple.com).
