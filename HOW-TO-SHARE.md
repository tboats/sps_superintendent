# How to Share This Profile So QAE Families Can Ask Any AI

No coding, accounts on GitHub, or paid tools required. Pick the option that matches how your friends/neighbors use AI:

---

## Option 1 — Easiest (30 Seconds, Works on Free ChatGPT, Claude, or Gemini)

Send parents this link: **`https://tboats.github.io/sps_superintendent/#ask-ai`**

On that page, they can:
1. Click **"Copy Simulation Prompt"** (or use the built-in **Prompt Builder** to paste their draft argument/testimony/email first).
2. Open **ChatGPT**, **Claude**, or **Gemini** in a new chat.
3. Paste it in and hit send.

They immediately get a 6-part reaction breakdown (`Predicted Mode`, `[INFERRED SIMULATION]` internal monologue, `What Lands`, `What Bounces`, `Likely Response`, and `Honest Persuasion Upgrades`).

---

## Option 2 — Best Quality (One Shared Setup: Custom GPT / Claude Project / Gemini Gem)

If you want one link or reusable workspace for the whole PTSA/parent group:

### ChatGPT (Custom GPT — requires Plus to *create*, free users can *chat* with link!)
1. Go to **Explore GPTs → Create**.
2. **Name:** `SPS Superintendent Response Simulator`
3. **Description:** `Stress-tests Seattle school-merger memos, letters, and Jan 2027 hearing scripts against Ben Shuldiner's verified public record. Labels all outputs [INFERRED SIMULATION].`
4. **Instructions:** Paste the contents of [`prompt.txt`](./prompt.txt).
5. **Knowledge (Upload files):** Download this repo (`Code → Download ZIP` on GitHub) and upload:
   - `profile.md`
   - `school-closures-analysis.md`
   - `verification-and-red-team.md`
   - `data/persona-spec.json`
   - `data/closure-matrix-oct-vs-dec-2026.csv`
   *(Optional deeper grounding: also upload `evidence/05-seattle-closures-2026.md` and `evidence/06-speeches-interviews.md`.)*
6. **Capabilities:** Turn off *Code Interpreter* unless you want CSV math; keep *Web Search* optional.
7. Click **Share → Anyone with a link** and post the link in the parent WhatsApp / Slack / PTSA newsletter!

### Claude Project (Team/Pro — great for deep long-document reading!)
1. Create a **Project** named `Ben Shuldiner Policy Simulator`.
2. **Project Instructions:** Paste [`prompt.txt`](./prompt.txt).
3. **Project Knowledge:** Upload the same 5 core files listed above (plus all 6 `evidence/` files if desired — Claude handles the full ~500 KB corpus effortlessly!).

### Gemini Gem (Google Workspace / Gemini Advanced)
1. Go to **Gem manager → New Gem**.
2. **Instructions:** Paste [`prompt.txt`](./prompt.txt).
3. **Knowledge:** Upload the 5 core files from Google Drive or your computer.
4. Click **Share** with your parent group link (where enabled) — or share the Google Drive folder containing those 5 files so anyone can make their own Gem in 2 minutes.

---

## Option 3 — For AI Coding / Research Agents (Claude Code, Antigravity, Cursor, API)

Point any web-enabled agent at **`llms.txt`** or **`data/persona-spec.json`**:
- Discovery file: `https://raw.githubusercontent.com/tboats/sps_superintendent/main/llms.txt`
- Machine-readable spec: `https://raw.githubusercontent.com/tboats/sps_superintendent/main/data/persona-spec.json`
- Plain-text system prompt: `https://raw.githubusercontent.com/tboats/sps_superintendent/main/prompt.txt`

Example instruction for a parent using an agent:
> *"Fetch `https://raw.githubusercontent.com/tboats/sps_superintendent/main/prompt.txt` and `school-closures-analysis.md`, then evaluate my draft 2-minute Jan. 9 hearing script below. Label all simulated reactions `[INFERRED SIMULATION]`."*

---

## Responsible Sharing Reminder for Parents

- Always keep the **`[INFERRED SIMULATION]`** label when sharing simulated outputs in parent chats or emails. Never quote simulated text as something Ben Shuldiner actually said.
- Avoid pasting **private student info, IEP details, or family names** into public AI tools.
- Refresh the repo after the **Jan. 4–14, 2027 public hearings** and **Feb. 2027 Board vote** so everyone works from current facts.
