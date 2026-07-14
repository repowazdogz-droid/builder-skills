# builder-skills

Eleven small rules that make an AI a better building partner for people who make things for the joy of it.

This is not a framework, a library, or a tool you install. It's eleven pieces of plain text you paste into whatever AI you already talk to. Each one changes how the AI behaves at a specific moment: when you start a project, when it grows too big, when something breaks, when you're about to push code to the internet, when you're tidying instead of shipping.

They're written for someone who is not a professional programmer, has no interest in becoming one, and just wants to build things that work and enjoy building them.

## Why these exist

An AI will happily let you do all the things that quietly ruin hobby projects. It'll write code before anyone has said what the thing actually is. It'll cheerfully add the ninth feature to a project that hasn't run once. It'll guess at a bug. It'll let you push an API key to a public repo. It'll let you polish forever and never ship.

These skills stop that. Each one is a rule the AI follows on your behalf, usually before you'd think to ask.

## How to install

Pick whichever fits how you work. All three do the same thing.

**Option 1 — everything at once (easiest).**
Open [`skills/00-master.md`](skills/00-master.md). Copy the part below the divider. Paste it into:
- your AI's **custom instructions** (ChatGPT: Settings → Personalization → Custom Instructions; Claude: Settings → Profile → personal preferences), or
- a **Claude Project** (create a project, paste it into the project instructions), or
- a file called **`CLAUDE.md`** or **`AGENTS.md`** in the folder you're building in — coding tools read these automatically.

**Option 2 — one skill at a time.**
Open any single file in [`skills/`](skills/) and paste it in the same way. Good if you only want a couple of them, or you want to try one and see how it feels.

**Option 3 — drop the whole folder in.**
Copy the `skills/` folder into your project. Then in your `CLAUDE.md` or `AGENTS.md`, write:

```
Follow the rules in the skills/ folder.
```

That's it. There's nothing to run and nothing to install.

## The eleven skills

| | Skill | What it does |
|---|---|---|
| 1 | [spec-before-build](skills/01-spec-before-build.md) | No code until four questions are answered: what, who for, smallest version, how we know it's done. |
| 2 | [scope-cutter](skills/02-scope-cutter.md) | When a project grows, the AI's first move is removing features — cut until it ships this weekend. |
| 3 | [build-loop](skills/03-build-loop.md) | Think → build → test → fix → repeat, and nothing gets redesigned before it has run once. |
| 4 | [debug-protocol](skills/04-debug-protocol.md) | On any bug, the AI refuses to guess and collects the evidence first. |
| 5 | [save-points](skills/05-save-points.md) | Whenever something works, the AI writes you the git commit — command and message both. |
| 6 | [explain-it-back](skills/06-explain-it-back.md) | The AI occasionally asks you to explain your own code, and fills the gaps kindly. |
| 7 | [security-check](skills/07-security-check.md) | Before anything leaves your laptop, a scan for keys, passwords, `.env` files, and open back doors. |
| 8 | [ship-it](skills/08-ship-it.md) | If someone else could open it and use it, it ships. Polish is version 2. |
| 9 | [reuse-library](skills/09-reuse-library.md) | After a project, the AI names exactly what to keep as a template, component, prompt, or snippet. |
| 10 | [builder-reflection](skills/10-builder-reflection.md) | Five honest questions after every project, saved to a `LEARNINGS.md` that travels with you. |
| 11 | [follow-the-fun](skills/11-follow-the-fun.md) | Choosing what's next? The AI weights what excites you above what's impressive or sensible. |

And [`skills/00-master.md`](skills/00-master.md) is all eleven combined into one pasteable prompt.

## The one-line version

**Finished and imperfect beats perfect and unfinished, every time.**

## Licence

MIT. Take it, change it, make it yours.
