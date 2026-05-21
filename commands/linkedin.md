# /linkedin

Voice-driven LinkedIn post generator. Reads YOUR corpus of top posts, calibrates to YOUR voice, generates posts in your tone.

---

## CONFIG (edit before first use)

```
Corpus file:        ~/.auto-linkedin/corpus.md
Patterns file:      ~/.auto-linkedin/patterns.md
Email destination:  you@example.com
Mode A enabled:     no              ← set to yes if you have Granola CLI
CTA placeholder:    [CALL TO ACTION]
Temp dir:           ~/.auto-linkedin/temp
```

Read CONFIG before doing anything. If a path is wrong, the file read will fail — surface the error to the user with the path that broke, don't silently fall back.

---

## Mode selection

Ask the user: "Mode A (from a recent call transcript) or Mode B (from a topic or idea)?"

If Mode A is disabled in CONFIG, say so and fall through to Mode B.

Wait for the answer, then jump to the matching section.

---

## MODE A: From a call transcript

Generate posts from a recent call transcript and email them to the user.

### Step 1: List recent calls

If the user specifies a number of calls (e.g. "last 20"), use a wide enough window to capture them. Default to `--since "Jan 1"` when unsure.

```
granola meeting list --since "Jan 1" --no-pager
```

Display ALL calls in a numbered list. Do not pre-filter by title. A call titled "check-in" or "chat" might be the one they want. Show everything and let the user pick.

```
Recent calls:

1. [date] — [title or attendees]
2. [date] — [title or attendees]
...

Which call(s)? (number, range like 1-10, or "all")
```

Wait for the user to reply.

### Step 2: Pull transcripts

Ensure the temp folder exists:
```bash
mkdir -p "<TEMP_DIR_FROM_CONFIG>"
```

**Single call:** Pull the transcript, save to a temp file, read in full (chunked). Then jump to Step 3.

**Multiple calls (2+):** Launch one independent agent per call, all in parallel in a single message. Each agent:
1. Pulls its transcript: `granola meeting transcript <id> --no-pager > "<TEMP_DIR>/transcript_<id>.txt"`
2. Reads the full file in 15,000-char Python chunks until every character is covered
3. Extracts every LinkedIn-worthy insight
4. Returns:
```
CALL: <id> — <title>
TOTAL CHARS: [N]
INSIGHTS:
- Insight 1: [one-line + verbatim quote or key detail]
- Insight 2: ...
```
If a transcript is empty or has nothing usable, the agent returns: `NO USABLE INSIGHTS — [reason]`

Wait for ALL agents to complete before Step 3.

**Chunk-reading reference:**
```python
python -c "
import sys
sys.stdout.reconfigure(encoding='utf-8')
with open('<TEMP_DIR>/transcript_<id>.txt', 'r', encoding='utf-8', errors='replace') as f:
    content = f.read()
print(f'{len(content)} chars total')
print(content[:15000])
"
```
Continue with `content[15000:30000]`, etc., until done.

### Step 3: Extract insights

Read the full transcript. List every standalone-worthy insight. An insight qualifies if:
- It's specific enough to be a post on its own (not "you should network more")
- It has a clear, concrete takeaway
- It comes directly from what was said — mirror the exact words and energy
- It would matter to the user's actual audience

Label each insight:
```
Insight 1: [one-line description]
Insight 2: [one-line description]
...
```

Do NOT:
- Fabricate examples or details not in the transcript
- Smooth out what was said
- Include generic points that could apply to anyone

### Step 4: Write posts

For each insight, write one complete post.

```
=== POST [N] of [TOTAL] ===

[full post body]

[CALL TO ACTION]
```

### Voice rules (CRITICAL):

**Before writing anything, read the corpus and patterns files in full.**

```
Read: <CORPUS_FILE>
Read: <PATTERNS_FILE>
```

The corpus IS the voice standard. Match its tone, rhythm, energy, lowercase/sentence-case mix directly. The patterns file describes the structural rules.

Key reminders pulled from any voice-calibrated corpus:
- Mirror the exact words and energy from the source — do not clean up or formalize
- Hook: single declarative, ~8-21 words, no question mark, creates an information gap
- Opinions stated as facts — no hedging
- White space is structural: short paragraphs, single-sentence paragraphs for emphasis
- End every post with the CTA placeholder from CONFIG — the user fills it in manually

### Step 5: Email

Send one email to the address in CONFIG. Use HTML with `<p>` tags. Separate each post with `<hr>`. Number each post.

Subject: `LinkedIn Posts — [call title or date]`

### Step 6: Copy to clipboard

After the user picks a post:
```bash
cat <<'EOF' | pbcopy
[post text]
EOF
```
(Use `pbcopy` on Mac, `xclip -selection clipboard` on Linux, `clip` on Windows.)

### Step 7: Final summary

```
SUMMARY
-------
Posts generated: [N]
Email sent: yes / no
Copied to clipboard: yes / no
```

---

## MODE B: From a topic or idea

### Step 1: Get the topic

Ask the user:
1. What's the topic or insight you want to post about?
2. Is there a specific story, experience, or conversation that anchors it?
3. Any CTA in mind? (event RSVP, resource drop, pure value post with no CTA)

Wait for all three before proceeding.

### Step 2: Load voice + pick format

```
Read: <CORPUS_FILE>
Read: <PATTERNS_FILE>
```

Pick the best format based on the topic and anchor:

| Format | Use when |
|--------|---------|
| Misconception Reframe | Audience holds a false belief the data contradicts |
| Personal Moment Pivot | There's a specific scene or personal experience to open with |
| Credential-to-Framework | Sharing a system, how-to, or framework |
| Math Reframe | Someone is self-selecting out due to stats, background, or perceived disadvantage |
| Resource Drop | Sharing a specific named asset (spreadsheet, doc, template, tool) |
| Contrarian Opinion | Challenging conventional wisdom |

State the format before writing variants.

### Step 3: Write 2-3 variants

Each variant uses a different hook type: credential / contrarian / number / scene / implied question.

**Exception — Resource Drop:** the hook is always "I found [specific thing]." Do not vary the hook. Variants can differ in body structure, which features are highlighted, or CTA framing, but the opening is always "I found..."

```
=== VARIANT [N] — [hook type] ===

[full post]

[CALL TO ACTION]
```

### Step 4: Email

Same as Mode A Step 5, but subject is `LinkedIn Posts — [topic]`.

### Step 5: Copy to clipboard

Same as Mode A Step 6.

### Step 6: Final summary

```
SUMMARY
-------
Mode: B (topic/idea)
Topic: [topic]
Format used: [format name]
Variants written: [N]
Email sent: yes / no
Copied to clipboard: yes / no
```

---

## Hard rules (both modes)

These come from the patterns file but are repeated here so the skill enforces them even if the patterns file is incomplete:

- **Never** use em dashes (—). Replace with commas, periods, or restructure.
- **Never** use hashtags, bold, italic, or exclamation points.
- **Never** hedge ("I think," "in my opinion," "it seems like").
- **Never** use AI vocabulary: delve, landscape, navigate, crucial, leverage, robust, comprehensive, game-changing, transformative, foster, empower, ecosystem, tapestry, "it's worth noting," "let's dive in," "I'm excited to share."
- **Never** put links mid-post. End-only.
- **Never** add warmth after the CTA. The ask is the last word.
- **Always** state opinions as facts.
- **Always** read the corpus + patterns files BEFORE writing, not after.
