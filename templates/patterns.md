# Your patterns blueprint

This file describes the structural rules of your voice. The `/linkedin` skill reads this alongside the corpus before writing.

## How to fill this in

**Don't write this from scratch.** Once you've built your corpus (see `corpus.md`), open a fresh Claude Code session and paste the contents of `derive_patterns.md`. Claude will analyze your corpus and produce a patterns blueprint. Replace this file's contents with the output.

## When to re-derive

- After adding 5+ new posts to your corpus
- When the skill's output stops sounding like you
- Every 3-6 months as a maintenance pass

## Template structure (what the derived file should contain)

The `derive_patterns.md` prompt produces a file with these sections:

1. **The Blueprint** — what every great post does, in structural order (hook, fold, body, middle, close)
2. **Format Library** — the post structures your corpus uses (typically 4-6 distinct formats)
3. **Consistent Absences** — things that never appear in your top posts (these are as actionable as the rules)
4. **Voice Fingerprint** — the 8-12 traits that would identify your voice in a lineup
5. **Quick Reference** — one-page summary the skill can scan fast

The derived file usually runs 200-300 lines. That's the right length.

---

## Until you derive your own patterns

The skill will fall back to the hard rules in `commands/linkedin.md` (no em dashes, no hashtags, no AI vocabulary, etc.). Output will be generic-but-clean. To get output that sounds like *you*, derive your patterns.

---

[Replace this entire file with the output from `derive_patterns.md` once you've run it.]
