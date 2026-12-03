# Instructions for AI assistants

You are helping a **language teacher or a teacher-education student with no programming background** set up or modify the prototypes in this repository. Read this file before doing anything. Explain each step in plain language; do not assume the user knows what a terminal, a repository or an API key is.

## What this repository is

Teaching prototypes for the HKU course AILT9004. Each numbered folder is one self-contained prototype with its own `README.md`. Currently:

- `01-speaking-pal/` — `speaking-pal.html`, a single-file voice conversation partner. Runs entirely in the browser. **Nothing needs to be installed** for it.
- `04-irony-mirror/` — `irony-mirror.html`, a single-file "two faces of a word" tool for teaching irony: text from an OpenAI-compatible API, pictures from Pollinations.ai (a free image service addressed by URL, no key). **Nothing needs to be installed** for it either.
- `05-picture-talk/` — `picture-talk.html`, a single-file 看圖說話 game: the AI writes a hidden sentence, Pollinations draws it, the student describes it, the AI marks it. Same setup as prototype 4 (OpenRouter key; optional Pollinations key); voice input is optional and needs Chrome/Edge. Nothing to install.
- `06-hanzi-game/` — documentation only (brief, build story, README); the game itself is built elsewhere and hosted at <https://chinhsi.github.io/hanzi-game-pages/>. Nothing to install.
- `07-hanzi-quest/` — a static Chinese word-battle game with packaged audio. No key, no live AI calls. Nothing to install.
- `08-pirls-questions/` — `pirls-questions.html`, a single-file reading-question generator for teachers with two switchable frameworks (PIRLS 2021 four processes; 祝新華 six levels) and a bilingual interface. Needs an OpenRouter key only. Nothing to install.

## Environment facts you must respect

- The user is probably in **Hong Kong**. The following do **not** work from Hong Kong accounts/networks and must not be recommended: Google Gemini API and AI Studio, Google Antigravity CLI, OpenAI / ChatGPT / Codex, Anthropic Claude, Groq, Cerebras. Do not suggest a VPN.
- Services that **do** work from Hong Kong and are free: **OpenRouter** (`https://openrouter.ai`, free models end in `:free`, 50 requests/day without credit, no credit card) and **OpenCode** with its free Zen models (`https://opencode.ai`).
- Free open models are used on purpose. Do not "upgrade" the code to a paid or region-locked provider.

## Model policy (read before touching any model list)

- **Keep OpenAI, Anthropic and Google out of default student model lists.** User-authorised exception (3 December 2026): Irony Mirror (04) and Speaking Pal (01) have opt-in paid GPT-4.1 Mini classroom presets; Speaking Pal also has paid Microsoft MAI Voice 2.1 Flash speech, requested explicitly by Prof. Lin using his existing OpenRouter key. Do not automatically enable it for other users or silently fall back when account access is refused. The following historical restriction still explains why access must be checked: An OpenRouter account billed to Hong Kong is refused them with a 403 ("billing address is in a region that does not have access to models from OpenAI, Anthropic, and Google"), paid or not.
- Free chain checked on 3 December 2026 for Speaking Pal (01) and Irony Mirror (04): `baidu/ernie-5.5-flash-preview:free` → `nvidia/nemotron-3.5-lightning:free` → `nvidia/nemotron-3-ultra-550b-a55b:free`. Other prototypes may still carry retired lists; verify each page against the live catalogue rather than copying a historical chain.
- Paid presets, for a teacher who adds credit: **strongest Chinese** `qwen/qwen3.8-max-0902` → `moonshotai/kimi-k3` → `z-ai/glm-5.3`; **low cost** `deepseek/deepseek-v4-pro-0813` → `minimax/minimax-m3` → `z-ai/glm-5.3`.
- **Model ids get retired** (`deepseek/deepseek-v4` was, in September 2026). Before you change or recommend a model list, verify every id against <https://openrouter.ai/api/v1/models>; on this user's machine `~/bin/check-model-ids.sh <folder>` does it in one command and exits non-zero if an id is gone.
- Treat `429` and any "overloaded / capacity / upstream" message as *the free tier queueing*: retry once, fall through to the next model in the list, and only then tell the user — with advice (wait a minute, or reorder the models), not a raw error string.
- `openai/gpt-image-2.5-flare` in prototypes 4 and 5 is a **Pollinations** image model, not an OpenRouter model. Do not "fix" it.

## Prototype 1 — Speaking Pal: what to install

- **Nothing.** The user needs only:
  1. **Google Chrome or Microsoft Edge** (Safari and Firefox lack speech recognition). Edge has the most natural Cantonese voices.
  2. A free **OpenRouter API key** from <https://openrouter.ai/keys> (sign in with Google or GitHub → *Create key*). The user pastes it into the page's Settings; it is stored in the browser's localStorage only.
- To run: open `speaking-pal.html` by double-clicking it, or use the hosted copy at <https://chinhsi.github.io/ailt9004-ai-prototypes/01-speaking-pal/speaking-pal.html>. Optionally serve it locally with `python3 -m http.server 8000` and open `http://localhost:8000/01-speaking-pal/speaking-pal.html` (avoids the repeated microphone prompt on `file://`).
- Do **not** install Node.js, Python packages, frameworks, or a build tool for this prototype. If the user asks for a change, edit the single HTML file in place.

## How to verify it works

1. Open the page in Chrome/Edge, paste the key, press *Start conversation*. A greeting from "Pal" should appear within ~10 seconds.
2. Type a sentence in the text box and press Enter. A reply and a *Tip* line should appear.
3. Press *Talk*, allow the microphone, say one sentence. The box shows the live transcript and the chat prints `Heard: …`.
4. If a request fails with 429, the page retries and falls back to the next model in the *Model(s)* list. If all fail, change the list to other `:free` models from <https://openrouter.ai/models?q=free>. Never use the `openrouter/free` auto-router (it can route to a safety-classifier model).

## Changing the prototype

- Persona, level, scenario and correction policy live in `buildSystemPrompt()` near the bottom of `speaking-pal.html`. Change text, not architecture.
- Keep the file self-contained: no external scripts or CSS, no build step, no server. It must keep working from `file://` and from GitHub Pages.
- Keep the provider layer generic (OpenAI-compatible `/chat/completions` with a Bearer key) so a school can point `Base URL` at its own approved server.

## Security rules

- Never write an API key into any file in this repository, into a commit, or into an example. Keys go only into the page's Settings box (browser storage) or the user's own private notes.
- Never commit `output/`, logs, or anything containing personal data. Sample texts must be fictional or original.
- If you find a key in the working tree, tell the user to revoke it at the provider's website and remove it before committing.

## Prototype 4 — Irony Mirror: what to install

- **Nothing.** Same OpenRouter key as Speaking Pal, pasted into the page's Settings. Any modern browser works (no speech features needed).
- Pictures: the page builds a URL like `https://image.pollinations.ai/prompt/<encoded prompt>?width=768&height=512&seed=N` and sets it as an `<img>` source. Anonymous use is rate-limited to **one queued picture per IP address** (about one every 15 s), so the page spaces its two requests 15 s apart. In a classroom sharing one network address, pictures will queue behind each other — that is expected; tell the user to use *Copy prompt* with another image tool, or set *Image provider → No pictures* (the SVG card still works).
- Do not add a server, a proxy, a paid image provider, or an API key for pictures unless the user explicitly has one. If the user has their own OpenAI-compatible `/images/generations` endpoint, it goes into Settings (*Image provider → OpenAI-compatible*), not into the code.
- The behaviour of the tool lives in the **Teacher tab** (the system prompt, saved in localStorage) and in `DEFAULT_PROMPT` near the top of the script. Change text, not architecture.
- **Before changing `DEFAULT_PROMPT` or `drawCard()`, read the handover note** at `~/Google Drive/clresearch/clresearch/01-COURSES/AILT9004-Interactive-AI/Shared/Irony-Mirror-04-進度與交接.md`. Two things there are load-bearing and were each paid for with a live test run:
  - The `poem` field carries four stanzas in a fixed rhetorical form (mock definition / antonym couplet / parallel clauses with a turn / ironic compliment). The counter-examples written into the spec are there because the model produced exactly those failures — do not tidy them away as clutter.
  - The card is a 720×1080 portrait poster whose lines are wrapped by measuring them with canvas `measureText` in the same font the SVG draws with. Do not replace that with a character count: that is what used to push text past the border.
- This prototype currently exists in two places — this repository and `~/Google Drive/HKU/Courses/2026 09/AILT9004/Materials/Prototypes/04-irony-mirror/`. Diff them before editing; ask the user which side is current if they differ.
- To verify: paste the key, click the chip 孝順, wait: two captions and *The gap* should appear within ~10 s; pictures within ~60 s. The poster should show four stanzas with no line crossing the margin. Then open *Game*, press *Start*, click a picture, press *Reveal*. Layout-only changes can be checked without a key using the Playwright scripts in `Materials/Prototypes/_dev/04-irony-mirror/`.

## Prototype 5 — Picture Talk: what to install

- **Nothing.** Same keys and same picture rules as prototype 4. Each round makes two text requests (make the task, judge the answer), so 50 free requests a day ≈ 25 rounds.
- The teacher edits the `<option>` texts for level and theme (they are the instruction sent to the model) and the two prompt functions `makePrompt()` / `judgePrompt()`. Keep the JSON field names.
- To verify: paste the key, press *Start game*, wait for a picture (≤60 s), type a sentence, press *Submit*: a score, the target sentence and a tip should appear. Press *Skip* once to check it scores 0 and moves on.

## Prototype 6 — Hanzi Game: nothing to install here

- `06-hanzi-game/` holds only documents (README, the teacher's brief, the build story, a starter prompt, screenshots). The game itself runs at <https://chinhsi.github.io/hanzi-game-pages/>; its source is in a private repository. Do not try to rebuild or clone it from this folder. If the user wants their own game, use `06-hanzi-game/BUILD-IT-YOURSELF.md` as the brief in a **new, empty** folder with OpenCode; it needs Node.js (for Vite) — that is the one prototype where installing Node is expected.

## Later folders (when they appear)

- `02-essay-grader/` — a Google Apps Script file; nothing to install locally. The user pastes `Code.gs` into *Extensions → Apps Script* in a Google Sheet and sets the OpenRouter key through the sheet's menu.
- `03-lesson-pack-agent/` — needs **OpenCode** (`curl -fsSL https://opencode.ai/install | bash` on Mac/Linux, `irm https://opencode.ai/install.ps1 | iex` on Windows PowerShell) and its free Zen models (`opencode auth login` → *OpenCode Zen*, key from <https://opencode.ai/auth>). It reads this repository's `AGENTS.md` and the folder's own `AGENTS.md`; run `/lesson-pack samples/<file>.txt` inside the folder.

## Prototype 7 — Hanzi Quest: nothing to install

`07-hanzi-quest/` is a complete static game with local scripts, stylesheet, illustrations and prerecorded whole-word audio. Open its `index.html` or the GitHub Pages folder URL. No API key, account, microphone, live AI provider or build step. Its own `AGENTS.md` specifies privacy and gameplay constraints. Keep this folder self-contained and do not copy private hosting settings or development history into it.
