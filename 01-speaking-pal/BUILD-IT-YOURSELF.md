# Build Speaking Pal yourself — prompt for OpenCode

Open a terminal in an empty folder, run `opencode`, and paste:

```
Create a single self-contained file speaking-pal.html: a voice conversation partner for language learners in Hong Kong.

Requirements:
- Settings panel: API key (password field, saved in localStorage), base URL (default https://openrouter.ai/api/v1), practice language (English en-US, Putonghua zh-CN, Cantonese zh-HK), learner level (3 options), free-text scenario, model name (default "baidu/ernie-5.5-flash-preview:free, nvidia/nemotron-3.5-lightning:free, nvidia/nemotron-3-ultra-550b-a55b:free").
- A "Talk" button using the browser's SpeechRecognition (webkitSpeechRecognition fallback) in the chosen language; also a text box for typing.
- Send the conversation history to {baseUrl}/chat/completions (OpenAI-compatible, Bearer key) with a system message that keeps the AI in character, in the target language, 1–3 short sentences, always ending with a question.
- Ask for a JSON object {"reply": string, "tip": string} and parse it leniently (strip code fences). The reply is the in-character message; the tip is ONE short encouraging language tip (or praise) shown in small text under the reply. Tell the model the learner's words come from speech recognition, so it must ignore punctuation, capitalisation and likely mis-hearings and only comment on grammar, wording and naturalness.
- Read replies aloud with speechSynthesis in the chosen language (checkbox to turn off).
- If the API returns 429 or 503, wait 1.5 s and retry once, then try the next model in a comma-separated list. Skip retired models (404/410 or a no-provider error) immediately. Upgrade recognised old built-in lists saved in localStorage without changing the API key or a custom endpoint. Verify model IDs at https://openrouter.ai/api/v1/models before using them.
- Plain CSS, no external libraries, works from file://. Show errors in the chat area.
Keep it under 250 lines and comment the main functions.
```

Then test it. Ask the agent to fix anything that does not work ("the Talk button does nothing in Safari — show a message instead"). Finally ask: "Explain to me, line by line, what buildSystemPrompt does."

Optional teacher demo: add an explicit paid GPT-4.1 Mini chat preset and Microsoft MAI Voice 2.1 Flash speech output using the existing OpenRouter key. Keep free browser speech as the default. The TTS request goes to https://openrouter.ai/api/v1/audio/speech with model, input (reply only), a supported full voice ID, and response_format mp3. Read binary audio rather than JSON on success; verify its format and play it through an audio element with controls. Preserve text on speech failure; do not silently fall back. Cancel old speech requests and audio on a new turn or microphone start, and prevent stale clips from playing. Cache a few clips in memory for replay. Show model identity, generation times and AI-voice disclosure. Verify current model/voice IDs at https://openrouter.ai/api/v1/audio/speech/models before implementation. Never put keys in source files.
