# Flycap — An Agent's Manual (Public Edition)

**The template.** This is the public edition of a working agent's manual — the same structure one operator uses to run a team of AI agents, with his facts stripped out and the blanks left in. What remains is the shape: a framework protocol, a who-I-am brief, a how-you-work brief, and a projects brief. Fill in the blanks and your agents stop asking you to onboard them — they read the manual instead.

The original stays private. It is a working dossier, not a portfolio. This edition is the instrument: yours to fill in, keep private in your own copy, and run your team from.

## How to fill it in

Two ways:

1. **The quiz (recommended).** Open [QUIZ-PROMPT.md](QUIZ-PROMPT.md), paste the prompt to your own agent, and let the agent interview you. It asks the questions section by section, writes your answers into the right files, and shows you the finished manual before anything is final. The manual builds itself through the agent — which is the whole idea.
2. **By hand.** Every blank is marked `[like this]`. Each field carries a one-line note on what belongs there. Work top to bottom; the files are numbered in reading order.

## Where the manual lives

The manual is a folder of Markdown files. Where you work on it and where you host it are two different choices, and the original makes both deliberately.

The working home is Obsidian — the author's source of truth, where he and his team work from — because he loves Markdown: he can read his documents easily and edit them easily, and swap into raw Markdown when he wants to work in it directly, which his nerdy ass does on occasion. You do not need Obsidian for your working home. Google Drive, Microsoft OneDrive, or a plain folder on your own computer all work.

But the manual itself is **hosted on GitHub, in a private repo** — deliberately away from the place where changes are being made constantly. The vault is where the work churns; the repo is the issued copy, stable, the one agents are pointed at. Hold that line in your own setup, wherever you choose to host: **a private repo, and the same level of security, no matter where you choose to host yours.**

There is exactly one hard gate: **your agent has to be able to connect to it** — get in, read it, write to it, make changes, and function in it. If your agent can do that where your manual is hosted, that place can be used.

Why Markdown, from a man whose first preference was HTML: HTML is dynamic and can convey a great deal, and for files that need that, it still wins. Most files don't need to convey that much. Markdown is HTML's text-formatting essence with the machinery stripped off — readable as plain text, editable anywhere, near-universal — and when the thinking in a Markdown file is done properly, it becomes a web page without you ever touching HTML.

This works with any agent. And if you don't use agents at all — if you're a good old chatbox-type AI user — do it anyway. One folder that says who you are, how you work, and what you're building, handed to the chat when you start, will make your life easier. Recommended regardless.

## Files

Read in order. 00 is the protocol every job runs under; 01–03 are the brief it runs on.

- [00-FRAMEWORK-PROTOCOL.md](00-FRAMEWORK-PROTOCOL.md) — **The Fly Framework Protocol (FFP).** How work is briefed (BLAST), governed while it runs, and closed. Read first.
- [01-WHO-I-AM.md](01-WHO-I-AM.md) — who you are, what to call you, where you stand.
- [02-HOW-YOU-WORK.md](02-HOW-YOU-WORK.md) — how you work, how agents work with you, who does what.
- [03-PROJECTS.md](03-PROJECTS.md) — your projects, their current state, and what's off-limits.

## Rules for your copy

- **Yours is private.** Your filled-in manual is a working dossier on you — keep your copy in a private repo, the way the original is kept.
- **Canonical.** Other systems link to or pull from these files. Never paste-copy them into a vault, filesystem, or prompt — copies drift, and drift is how wrong facts get built on.
- **No secrets, ever.** No credentials, account numbers, or private details go in the manual, even in a private repo. Operating facts only.
- **Changes run through you.** Updates land as commits you can read. If an agent learns something that belongs in the manual, it proposes the change — it never silently rewrites you.
