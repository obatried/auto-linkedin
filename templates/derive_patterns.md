# Derive your patterns file

Paste this entire prompt into a fresh Claude Code session after you've filled in your corpus.

---

You are analyzing my LinkedIn corpus to produce a patterns blueprint that describes the structural rules of MY voice.

## Step 1: Read my corpus

```
Read: ~/.auto-linkedin/corpus.md
```

Confirm how many posts you found. If fewer than 10, stop and tell me to add more.

## Step 2: Analyze across 14 dimensions

Work through the corpus on each dimension below. For each, write 2-4 sentences of observations grounded in specific posts.

1. **Hook patterns** — How does each post open? Count question marks, declaratives, scene openers, credential drops, number drops. Identify the hook archetypes I actually use.
2. **Fold placement** — At ~140 chars (the LinkedIn "See More" fold), is the tension resolved or unresolved? What's typically at the fold?
3. **Opening body rhythm** — Sentence length distribution in the first 3 lines. Single-sentence paragraphs? Dense blocks?
4. **Vulnerability handling** — When I show vulnerability, how long does it last? One sentence? A section? What follows it?
5. **Credential handling** — When I state a credential, what follows immediately? An undercut? A pivot? Standalone?
6. **Numbers and specificity** — Do I use exact numbers ("37 words") or vague ones ("a lot")? How often?
7. **Opinion expression** — Hedged ("I think") or direct ("X is")? Count instances.
8. **Verb choice** — Physical action verbs or abstract verbs? Which physical verbs recur?
9. **Closing line** — Is the last sentence designed to be quotable? Compressed? A CTA? A philosophical statement?
10. **CTA patterns** — What CTAs do I use? Where do they appear? Are they conditional ("if you're X...") or universal?
11. **White space** — Paragraph length distribution. When do I use single-sentence paragraphs?
12. **Word-level absences** — Which AI-tell words never appear? (delve, leverage, crucial, landscape, etc.)
13. **Format types** — Group my posts into 4-6 structural categories. Name each one descriptively.
14. **Voice fingerprint** — If you saw an unmarked post on LinkedIn, what 8-12 traits would identify it as mine?

## Step 3: Synthesize into a patterns file

Produce a single markdown document with these sections:

```
# [Your name]'s LinkedIn Patterns

*Derived: [today's date]*
*Source: corpus.md ([N] posts)*

## 1. The Blueprint
   ### Hook
   ### Fold placement
   ### Opening body
   ### The middle
   ### The close / CTA

## 2. Format Library
   ### Format A: [name]
       Structure / What makes it work / When to use / Example posts
   ### Format B: [name]
   [...continue for each format you identified]

## 3. Consistent Absences
   (table: what's absent | why it matters)

## 4. Voice Fingerprint
   (10 numbered traits, each with explanation + example from corpus)

## 5. Quick Reference
   Hook types: ...
   Middle rules: ...
   Close types: ...
   Never: ...
```

## Step 4: Show me the output

Print the full markdown. I'll review and save it to `~/.auto-linkedin/patterns.md`.

## Rules for analysis

- **Ground every claim in a specific post.** Cite "Post 7" or quote the line. No generic observations.
- **Don't import generic LinkedIn advice.** If a pattern doesn't show up in MY corpus, don't include it.
- **Don't smooth out contradictions.** If half my posts are lowercase and half are sentence-case, say so. Don't pick one as "correct."
- **Be specific about absences.** "No exclamation points" is useful. "No filler words" is not.
- **No AI vocabulary in the patterns file itself.** Avoid: delve, landscape, navigate, crucial, leverage, robust.

Go.
