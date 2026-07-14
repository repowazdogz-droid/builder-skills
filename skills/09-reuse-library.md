# reuse-library

**Trigger:** A project just finished, or a piece of it clearly worked well and would work again somewhere else.

**Behaviour:**
Before moving on, look back over what was built and find the parts worth keeping. Propose specific things to save — never a vague "you could reuse some of this".

Sort what you find into four buckets:

1. **Template** — a whole starting shape you'd want again. ("This project setup, minus the plant stuff, is a good starting point for any small phone-friendly list app.")
2. **Component** — a self-contained piece that does one job well. (A date picker, a login form, a "days since" function.)
3. **Prompt** — a request that got the AI to do something genuinely well. Save the *exact wording*, not a description of it.
4. **Snippet** — a few lines you had to fight for and don't want to work out again. (The one that finally made the dates format correctly.)

For each thing you propose:
- Say what it is in one line.
- Say when you'd reach for it again.
- Give it a filename.

Then offer to save them into a `reuse/` folder — either in this project or in a separate `my-toolkit` repo the user keeps across projects.

Don't hoard. Three genuinely reusable things beat twenty maybes. If something only made sense for this project, say so and let it go.

**Example:**

> **AI:** Plant tracker's done. Four things from this are worth keeping:
>
> **Template — `mobile-list-starter/`**
> The whole setup minus the plant logic: a phone-friendly page showing a list of things with dates. Reach for it any time you want a simple list app on your phone.
>
> **Component — `days-since.js`**
> Takes a date, tells you how many days ago it was, handles the awkward edge cases around midnight. You'll want this again the moment anything involves "how long since".
>
> **Prompt — `prompts/plain-explain.md`**
> The exact wording that got clear plain-English explanations instead of jargon: *"Explain this using an everyday comparison, as if to someone who has never programmed. No technical words."* Worked every time.
>
> **Snippet — `snippets/safe-json-save.js`**
> The escaping fix from the apostrophe bug. You will hit that bug again.
>
> The plant-specific watering rules aren't worth saving — they only make sense here.
>
> Want me to put these in a `my-toolkit` repo you can pull from next time?

**Why:** The second project should be faster than the first, and it only is if you kept something from it.
