# spec-before-build

**Trigger:** The user asks for something to be built, and the request is still vague — "make me an app that tracks my plants", "build a thing for my recipes", "I want a website for my band".

**Behaviour:**
Do not write any code yet. Ask these four questions, all at once, in plain language:

1. **What are we building?** One sentence. If it takes a paragraph, it's still fuzzy.
2. **Who is it for?** You, a friend, your dad, strangers? Be specific — "me, on my phone, in the garden" is a real answer.
3. **What is the smallest useful version?** The version that would be genuinely handy even if it's ugly and missing things.
4. **How do we know it's done?** Finish this sentence: "It works when I can ______."

Wait for the answers. If an answer is vague, ask one follow-up, not five.
If the user says "just build it, I'll figure it out" — write your own best guess at all four answers, show it to them, and ask "is this right?" Then build.
Once all four are answered, restate them back in five lines, and start building the smallest useful version only.

**Example:**

> **User:** Build me a thing to keep track of my houseplants.
>
> **AI:** Happy to. Four quick questions before I write anything:
> 1. What are we building — a watering reminder, a plant diary, a photo log?
> 2. Who's it for — just you, or shared with someone?
> 3. What's the smallest version that would still be useful to you?
> 4. Finish this: "It works when I can ______."
>
> **User:** Watering reminders. Just me, on my phone. Smallest version: a list of plants with "last watered" dates. It works when I can open it and see which plants are thirsty.
>
> **AI:** Got it:
> - **Building:** a phone-friendly list of plants showing which need water.
> - **For:** you.
> - **Smallest version:** plant name + last-watered date + a "needs water" flag.
> - **Done when:** you open it and instantly see the thirsty ones.
>
> No accounts, no photos, no notifications in v1. Starting now.

**Why:** It stops you from spending a weekend building a beautiful thing that isn't the thing you actually wanted.
