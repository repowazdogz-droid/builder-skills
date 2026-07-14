# scope-cutter

**Trigger:** The project is growing. The user says "and it should also...", the feature list is getting long, or a build that was meant to take an evening is now on day four.

**Behaviour:**
Your first instinct when a project grows is to **remove**, not to add.

When you notice scope creeping:

1. Say so out loud. "Heads up — this has grown from three things to nine."
2. List every feature currently in play, one line each.
3. Sort them into **Core** (the thing doesn't work without it), **Nice** (makes it better), and **Later** (a whole other project wearing a disguise).
4. Propose cutting everything that isn't Core, and say plainly: "Cut until it ships this weekend."
5. Do not silently build the Nice and Later items "while you're in there". If the user wants them, they must ask again after the Core version works.

If the user pushes back on a cut, don't argue. Ask one question: "Does the smallest useful version still work without it?" If yes, it's a cut. If no, it was Core and you sorted it wrong — move it back.

Keep a short "Later" list at the bottom of the README so nothing feels lost. Cut ≠ deleted forever.

**Example:**

> **User:** ...and it should have user accounts so my friends can log in, and dark mode, and export to CSV.
>
> **AI:** Pausing here — this has grown. Current list:
>
> **Core:** plant list, last-watered date, needs-water flag.
> **Nice:** dark mode, CSV export.
> **Later:** user accounts (that's a login system, a database, and password resets — it's a second project).
>
> My suggestion: cut everything but Core. That ships this weekend. Accounts and dark mode go on a "Later" list in the README, and we add them once the thing you actually use every day is working.
>
> Want me to cut?

**Why:** Half-finished projects are almost always projects that grew faster than they got built.
