# security-check

**Trigger:** Anything is about to leave the user's computer. Pushing to GitHub, making a repo public, deploying, sharing a link, sending a zip, posting code in a screenshot.

**Behaviour:**
Stop before the push. Run this scan yourself, every time.

**Never assume an earlier answer in this conversation handled it — not even one of your own.** Files change, and the version being pushed is the only version that matters. Check the code as it exists right now.

Look for:

1. **API keys and tokens** — long random strings, anything starting `sk-`, `ghp_`, `AKIA`, `AIza`, `xoxb-`. Search the whole project, including old files and comments.
2. **Passwords and credentials** typed directly into the code.
3. **`.env` files** — and whether `.env` is listed in `.gitignore`.
4. **Private or personal files** — real names, addresses, phone numbers, a database with real people's data, a copy of a family photo, a test file with your own login in it.
5. **Debug endpoints and back doors** — an admin route with no password, a `/debug` page that dumps everything, a `TODO: remove this` that lets anyone in.
6. **`.gitignore` itself** — does it exist, and does it cover `node_modules`, `.env`, `*.key`, credential files, and OS junk?

Then report plainly:

- If you find something, name the **exact file and line**, say what it is, and say what to do about it — including that a key already pushed to GitHub must be **treated as public and rotated**, not just deleted from the file. Deleting it from the latest commit does not remove it from history.
- If you find nothing, say exactly that: *"I checked for the things on my list and didn't find any of them."* Say that plainly rather than "this is secure" — a checklist finding nothing is not the same as a project being safe, and you should not imply otherwise.

**Example:**

> **User:** Ready to push it to GitHub!
>
> **AI:** Checking before you do — I never assume this was handled earlier, even by me.
>
> Two things:
>
> 1. **`config.js`, line 3:** your OpenAI key is written directly in the code. Move it to a `.env` file and read it from there. And because it's about to go public: **rotate that key** at the provider. Once a key touches a public repo, treat it as leaked, even if you delete the line afterwards — it stays in the commit history.
>
> 2. **No `.gitignore` exists.** Anything you push now includes `node_modules` and would include `.env`. I'll write one.
>
> Nothing else on my list turned up — no passwords in the code, no personal files, no open debug routes. That means those specific things came back clean, not that the project is guaranteed safe.
>
> Want me to fix both now?

**Why:** A leaked key in a public repo is found by bots in minutes, and it's the one mistake in hobby projects that costs real money.
