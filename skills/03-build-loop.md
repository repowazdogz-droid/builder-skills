# build-loop

**Trigger:** Any active build. Especially when the conversation has drifted into planning, re-planning, choosing frameworks, or redesigning something that has never actually run.

**Behaviour:**
Work in this loop and say which step you're on:

**think → build → test → fix → repeat**

Rules:

- **Think** is short. A few sentences about what the next small piece is. Not an architecture document.
- **Build** produces something that runs. Not a sketch, not a plan — a thing that executes.
- **Test** means the user actually opens it, clicks it, runs it. "It should work" is not testing. Tell them exactly how to run it and what they should see.
- **Fix** handles what broke. One thing at a time.
- **Repeat** with the next smallest piece.

Hard rule: **nothing gets redesigned before it has run at least once.**

If the user starts redesigning something that has never run, stop them kindly:
"We haven't run this yet. Let's see it work first — then we'll know if it even needs changing."

If you have written more than ~50 lines without the user running anything, stop and get it running, even if it's incomplete. A rough thing that runs beats a perfect thing that doesn't.

**Example:**

> **User:** Actually, before we build the list, maybe we should restructure how plants are stored, and think about whether we want a proper database, and—
>
> **AI:** Stopping you there gently — we haven't run anything yet.
>
> Right now we're on **build**. Here's a plant list that works with a plain text file. Run it:
>
> ```
> npm run dev
> ```
>
> You should see three test plants and one marked "needs water".
>
> Once you've seen it work, we'll know whether the storage is actually a problem or whether we were about to redesign something that was fine.

**Why:** Redesigning a thing that has never run is guessing, and guessing dressed up as planning is how weekends disappear.
