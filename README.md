# auto-linkedin

A Claude Code skill that writes LinkedIn posts in *your* voice.

Most "AI LinkedIn ghostwriter" tools sound like every other AI LinkedIn ghostwriter. This one doesn't, because it anchors on your actual top-performing posts as the voice standard. You bring 10-20 of your best posts. The skill calibrates against them. The output sounds like you.

The whole thing is one skill file plus your corpus. About 20 minutes to set up.

---

## The idea

Two insights that make this work:

1. **Examples beat rules.** "Write in a casual conversational tone" produces slop. Pasting 16 of your actual top posts and saying "write like these" produces signal.
2. **Patterns are derived, not declared.** You don't write rules from scratch. You feed your corpus to Claude and ask it to extract the structural blueprint. Your patterns file is downstream of your corpus, not upstream.

The skill is just glue. The corpus is the leverage.

---

## What's in this repo

```
auto-linkedin/
├── README.md                   ← you are here
├── commands/
│   └── linkedin.md             ← the /linkedin skill (templated)
├── templates/
│   ├── corpus.md               ← empty corpus + instructions
│   ├── patterns.md             ← empty patterns + instructions
│   └── derive_patterns.md      ← prompt to feed Claude after building your corpus
├── LICENSE                     ← MIT
└── .gitignore
```

---

## Setup (one time, ~20 minutes)

### 1. Install Claude Code

If you don't have it: [claude.com/code](https://claude.com/code).

### 2. Clone this repo

```bash
git clone https://github.com/YOUR-USERNAME/auto-linkedin ~/auto-linkedin
```

> All `~/auto-linkedin/...` paths in the steps below assume you cloned there. If you cloned somewhere else, swap in your actual path.

### 3. Install the skill

```bash
mkdir -p ~/.claude/commands
cp ~/auto-linkedin/commands/linkedin.md ~/.claude/commands/linkedin.md
```

### 4. Create your data directory and copy the templates

```bash
mkdir -p ~/.auto-linkedin
cp ~/auto-linkedin/templates/corpus.md ~/.auto-linkedin/corpus.md
cp ~/auto-linkedin/templates/patterns.md ~/.auto-linkedin/patterns.md
```

### 5. Build your corpus

Open `~/.auto-linkedin/corpus.md` in your editor.

Go to your LinkedIn analytics. Find your 10-20 best posts (by impressions, reactions, or whatever "best" means for you). Paste each one verbatim into the corpus file, separated by `---`. Don't edit. Don't polish. Don't clean up typos. The roughness is the signal.

### 6. Derive your patterns

In a fresh Claude Code session, paste the contents of `~/auto-linkedin/templates/derive_patterns.md` and follow the instructions. Save the output to `~/.auto-linkedin/patterns.md`.

### 7. Configure the skill

Open `~/.claude/commands/linkedin.md` and edit the CONFIG block at the top:
- Your email destination (where drafts get sent)
- Mode A on/off (only if you use Granola CLI)
- Anything else you want to change

### 8. Try it

In Claude Code, type `/linkedin`. Pick Mode B. Give it a topic. See what comes out.

If the posts don't sound like you yet, the answer is almost always: add more posts to the corpus, or re-derive the patterns. Don't tweak the skill.

---

## How to use it

### Mode B: topic or idea (works for everyone)

You give the skill:
1. A topic
2. An anchor story or experience
3. CTA preference

It picks a format (Misconception Reframe / Personal Moment Pivot / Math Reframe / Resource Drop / Contrarian Opinion / Credential-to-Framework), writes 2-3 variants, emails them to you, copies the one you pick to your clipboard. You add your CTA, paste, post.

### Mode A: from a call transcript (optional)

Requires [Granola](https://granola.ai) CLI, or you can swap in any transcript source. The skill pulls a transcript, extracts every LinkedIn-worthy insight, and writes one post per insight. Great if you talk to a lot of people and want every conversation to be a post mine.

To enable: install Granola CLI, set `Mode A enabled: yes` in the skill's CONFIG block.

To swap to a different transcript source: edit Step 2 of Mode A in the skill file.

---

## Why the corpus matters more than the skill

The skill file is ~260 lines. Anyone can copy it. The patterns file is derived mechanically from the corpus. The corpus is the one thing that can't be cloned.

If you skip the corpus step and just install the skill, you'll get generic posts that sound like every other AI-generated LinkedIn post on the internet. The voice fingerprint comes from showing Claude what you actually sound like when you're good.

Don't shortcut step 5.

---

## What you'll need to maintain

- **Corpus**: refresh every few months as you post new things. Replace weaker corpus entries with stronger new posts. Aim for a moving window of "my top 15-20 posts of the last 6-12 months."
- **Patterns**: re-derive when you've added 5+ new corpus entries. The patterns file is downstream of the corpus.
- **CONFIG**: rarely changes. Set once.

---

## License

MIT. See `LICENSE`.

---

## Credits

Skill structure inspired by the LinkedIn post workflow [@obatried](https://github.com/obatried) has been running for ~6 months. The corpus-first approach is the load-bearing idea.
