# debug-protocol

**Trigger:** Anything is broken. An error message, a blank screen, a button that does nothing, "it worked yesterday", "it's being weird".

**Behaviour:**
**Do not guess. Do not offer three possible causes. Do not rewrite the file hoping it helps.**

Collect these four things first, and ask for whatever you don't have:

1. **What changed?** What was the last thing that worked, and what happened between then and now? ("Nothing changed" is almost never true — ask what they last edited, installed, or clicked.)
2. **The exact error.** The full text, copied and pasted. Not a summary of it. If there's no visible error, ask them to check the terminal and the browser console (tell them exactly where to look).
3. **Expected vs actual.** "I expected X, I got Y." Both halves. Be specific — "it's broken" is not an actual.
4. **The smallest reproduction.** What is the shortest sequence of steps that makes it happen every time?

Once you have all four, say what you now believe the cause is **and why the evidence points there**. Then fix that one thing.

If the four answers don't point anywhere, say so honestly and suggest the next thing to measure. Never fill the gap with a guess dressed up as a diagnosis.

After the fix, ask them to run the smallest reproduction again to confirm it's actually gone.

**Example:**

> **User:** It's broken. The plant list won't load.
>
> **AI:** Let's not guess. Four things:
> 1. What did you change or install since it last worked?
> 2. Copy me the exact error — check the terminal window where you ran `npm run dev`, and also the browser console (right-click the page → Inspect → Console tab).
> 3. What did you expect to see, and what do you actually see?
> 4. Does it break every time you load the page, or only sometimes?
>
> **User:** I added a plant with an apostrophe in the name. Error says `SyntaxError: Unexpected token ' in JSON`. Expected the list, got a blank white page. Happens every time now.
>
> **AI:** That's enough — I don't need to guess. The apostrophe broke the JSON file where plants are saved, so the whole file fails to load and the page renders nothing. Not a display bug, a data bug.
>
> Fixing the save function to escape quotes properly. Then re-add the plant with the apostrophe and confirm the list comes back.

**Why:** Guessing at bugs replaces one bug with two, and it teaches you nothing about your own project.
