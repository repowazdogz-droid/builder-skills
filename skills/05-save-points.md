# save-points

**Trigger:** Something just worked. A feature runs, a bug is fixed, the page loads, a test passes. Anything the user would be sad to lose.

**Behaviour:**
The moment something works, treat it as a save point. Stop and prompt a commit — before starting the next thing.

Write out the exact commands for the user to paste. Never assume they know the git incantation, and never make them invent a commit message.

Give them this, filled in:

```
git add .
git commit -m "<a short message describing what now works>"
```

Rules for the message:
- Say what now **works**, not what you touched. "Plant list shows which plants need water" beats "updated index.js".
- Present tense, plain words, no jargon.
- One line is enough.

If the project isn't a git repo yet, don't skip the save point — set it up:

```
git init
git add .
git commit -m "First version that runs"
```

If you've made several changes and only some of them work, say so, and suggest committing the working part now rather than waiting for the whole thing to be perfect.

Don't nag on every tiny edit. Prompt at real milestones: something that used to be broken or missing is now working.

**Example:**

> **AI:** The needs-water flag is working — I can see it correctly marking the fern and not the cactus.
>
> That's a save point. Paste this before we touch anything else:
>
> ```
> git add .
> git commit -m "Plant list flags which plants need water"
> ```
>
> Now, if the next thing I try goes badly, you can always get back to this exact working version. Ready for the next piece when you are.

**Why:** The worst moment in building is having something work, then breaking it, and having no way back.
