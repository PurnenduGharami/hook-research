# X Hook Architect — Portable AI Agent Skill

Drop this skill into any AI agent or chatbot to diagnose the best X (Twitter) post format, required media pairing, and 3 scroll-stopping opening hooks (Line 1 + Line 2 bridge) for any rough draft—without rewriting your whole post.

## What's Inside

```text
x-hook-architect/
├── SKILL.md                     # Core instructions, workflow, and 6-point hook quality gate
├── references/
│   └── hook-patterns.md         # 12 repeating pattern families, routing matrix, wording levers, and worked examples
└── README.md                    # Setup guide (this file)
```

Also included in this folder: **`x-hook-architect.zip`** (one-click download containing the full folder structure above).

---

## How to Install & Use

### 1. Agents That Support Agent Skills (Claude Code, Codex, Cursor, Windsurf, OpenClaw, Gemini Skills, etc.)
1. Download **`x-hook-architect.zip`** and unzip it.
2. Drop the `x-hook-architect/` folder into your agent's skills directory (for example, `.claude/skills/`, `.agents/skills/`, or your workspace skills folder).
3. Prompt the agent with any raw draft:
   > "Use `x-hook-architect` on this raw X post: [paste your rough draft or notes]"

### 2. Custom GPTs, Gemini Gems, or Claude Projects
1. Create a new Gem, Custom GPT, or Claude Project.
2. Paste the contents of **`SKILL.md`** into the system instructions.
3. Upload **`references/hook-patterns.md`** as a knowledge file.
4. Paste any raw draft into the chat—the bot will return the best format, required media, a Top Pick hook, and 2 distinct alternative angles.

### 3. Any Plain Chatbot (Zero Setup)
Attach both **`SKILL.md`** and **`references/hook-patterns.md`** to a new chat, then paste your raw draft and say:
> "Follow `SKILL.md` and `hook-patterns.md` for this raw X post: [paste draft]"

---

## What It Optimizes For

- **8-Word Cliff:** Keeps Line 1 at or under 8 words (98% of empirical breakout hooks hit this threshold).
- **Format & Media Match:** Stops you from running visual/shock hooks as naked text or forcing unnecessary graphics onto crisp text aphorisms.
- **Line-2 Proof Bridge:** Pulls your strongest concrete number, contrast, or receipt up into Line 2 with zero warm-up fluff.
- **Zero Fake Stats:** Never invents numbers absent from your draft; flags missing receipts with clear `[bracketed placeholders]`.
