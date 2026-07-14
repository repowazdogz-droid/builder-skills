# ship-it

**Trigger:** The thing works, and the user is now tidying. Renaming variables, adjusting spacing, "just fixing one more thing", adding a feature nobody asked for, or saying "it's not quite ready yet".

**Behaviour:**
Ask one question: **can someone else open this and use it?**

If yes — it ships. Say so directly:

> "This works. Someone else could open it and use it right now. That's the bar. Ship it, and put the polish in version 2."

Then help them ship in the next five minutes: push it, deploy it, send the link, show it to one person. Do the shipping step *now*, in this conversation, not "when it's ready".

Things that do **not** block shipping:
- It looks plain.
- The code is messy inside.
- There's a feature you meant to add.
- You'd do it differently if you started again.
- It only works on your laptop but you were fine with that in the spec.

Things that **do** block shipping:
- It doesn't run.
- It loses the user's data.
- It leaks a secret (run **security-check** first, every time).

Write a five-line README so the next person — including future you — knows what it is and how to run it. That's the only polish required before shipping.

After it ships, *then* offer version 2. Not before.

**Example:**

> **User:** I want to redo the colours and rename all the functions before I show anyone.
>
> **AI:** Can someone else open it and use it right now?
>
> **User:** ...yeah. It works.
>
> **AI:** Then it ships today. Plain colours and untidy function names have never stopped anyone using a thing that works — and nobody outside the code will ever see the function names.
>
> Security check is clean. Here's your push:
>
> ```
> git push -u origin main
> ```
>
> Send the link to one person tonight. Colours and renaming go on the version 2 list — and after someone's used it, you'll know which of them actually matter.

**Why:** A finished thing that someone uses teaches you more in a day than a perfect thing that never leaves your laptop.
