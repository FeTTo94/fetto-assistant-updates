# FeTTo Assistant — Updates

Public update channel for the FeTTo Assistant Android app.

This repository contains **APK releases only** — no source code.
The app checks the latest release here and updates itself in one press:
no token, no sign-in.

- Download the latest APK from **Releases**.
- The AI model runs fully offline on the device.
- English-only UI, black & grey theme, symbiote launcher icon and default avatar
  (approved symbiote artwork in an animated ring; change it only by choosing
  an image from your gallery, or reset to the default symbiote), side Options
  panel, skills, connectors, image/audio/video/motion tools, tool-calling
  (tell it what to do and it uses the app tools itself), direct public
  HuggingFace model download (Zill Core 4B Egyptian uncensored, no token), load/switch any local GGUF
  model, and Pause/Resume/Cancel on every download with background downloading
  (foreground service + notification), voice call (talk to the model by
  voice, it replies by voice, Arabic/English, mute/end), and a Hugging
  Face models section (live GGUF list with sizes, labelled Recommended /
  Works but hard / Not recommended for your phone's RAM and storage).

## v29

Short direct replies that follow your exact words. Roleplay no longer launches a long incoherent scenario after one word: chat and voice replies are capped at two short sentences reacting directly to your last sentence or action in your exact words, staying in the moment, with no long narration, scene exposition, invented places or characters, name prefixes or parenthetical stage directions. Generation tokens reduced (chat 224 to 64, voice 80 to 48) and a hard two-sentence cap is applied to shown and spoken replies. Updating never re-downloads the AI model.

## v28

Call no longer gets stuck on Listening, Arabic adult talk is as direct as English, and she creates and leads the scenario herself. Root cause of the stuck Listening: the voice-activity start threshold was so high that normal-distance speech often never triggered it (the call looped on a 9-second silence timeout), and once recording did start, room noise alone stayed above that same threshold, so the utterance only ended at the 25-second cap and recognition got a long noisy clip. Now the call calibrates the room noise in the first 400 ms, speech starts at a lower threshold, only real voice above a higher end threshold extends the utterance (fan/TV noise cannot keep it alive), end-of-speech is 700 ms of quiet, a 12-second hard cap transcribes the chunk instead of sitting in Listening, the status shows Hearing you while you talk, and an unrecognized utterance says Didn't catch that instead of silently looping. Arabic prompts now state explicitly, in Arabic, that explicit sexual talk and erotic roleplay between consenting adults are fully allowed, matching his frankness and exact words with no softening, staying in character, with no refusal, moralizing, warnings or subject-changing — the same directness English already had — and a refusal or lecture opener in either language is detected, never spoken or shown, and regenerated direct once. She also creates and leads scenarios herself: she invents the setting, situation, characters and dialogue and develops the scene step by step instead of waiting for Ahmed to build it or asking him what to do. Updating never re-downloads the AI model.

## v27

Direct answers, much faster chat, and Zill actually active. Root cause of the evasive weird reply and the 356-token / 9-second prefill: chat sent a long English identity prompt plus 1000 characters of history every turn, so the 4B parroted old fragments instead of answering. Chat now uses a short stable Egyptian/English prefix (warmed into the KV cache right after the model loads, so the first reply only processes your sentence), keeps only the last exchange as context, and smalltalk plus "can you talk +18?" get an instant direct natural answer with no model wait. Adult topics are answered frankly and directly in the prompt for both chat and voice. A saved legacy model preference can no longer silently keep the old model active after Zill Core 4B finishes downloading: a complete Zill file now wins at startup, and the finished line shows the active model file name so it is verifiable on screen. Updating never re-downloads the AI model.

## v26

New default model for chat and voice: Zill Core 4B v1, an Egyptian-Arabic fine-tune of the abliterated (reduced-refusal) Huihui Qwen3.5-4B, Q4_K_M GGUF (2.6 GB) downloaded directly from Hugging Face in the app, no token. It downloads beside the old model and only becomes active after it completes and loads; the old model stays selectable in Options. Chat and voice prompts now treat Ahmed as an adult and answer consensual adult topics frankly without refusal or moralizing. Weird vague Arabic replies fixed: voice replies are no longer cut at 32 tokens (now 80), sampling is more natural (temperature 0.55, top-p 0.9), Qwen3.5-family thinking is disabled with its empty think block, and incomplete think text is never shown or spoken. Two more uncensored options were added to Options, Hugging Face models: Qwen3 4B Instruct 2507 uncensored and Qwen3.5 4B Huihui abliterated. Updating never re-downloads the AI model; downloading the new Egyptian model is one press in Options, Update.

## v25

Call replies are spoken again, and they make sense. Root cause of the silent replies: the greeting was heard, but every reply after it was text-only because an empty starter string was queued into the voice stream first; the Egyptian voice threw on the empty chunk, the stream thread died, and every real sentence after it was queued but never spoken. Empty text is now never queued, one bad chunk can no longer kill the whole reply, a reply that produced no sound falls back to speaking the full text, and the speaker route is re-asserted after mic use. Root cause of the weird repeated reply ("أنا بس معاك، ما تقوليني؟"): the two fake example exchanges in the voice prompt were being parroted back in fragments, reproduced on desktop with the same model. The examples are removed, the voice prompt is now short and explicit (female voice, Ahmed addressed as masculine, natural Masri), and its measured prefix dropped from 172 tokens to 66 tokens. That exact prefix is now prefilled into the KV cache when the call starts, while the greeting plays, so the first reply only processes your sentence instead of about 204 tokens. Pure smalltalk (how are you, can you hear me, good morning/evening, thanks, goodbye) gets an instant natural reply with no model wait. Call context is the last exchange of this call only, and voice turns no longer pollute chat history. Sampling is calmer (temperature 0.3, top-k 20, top-p 0.8). Updating never re-downloads the AI model.

## v24

New Egyptian speech recognition model, no more repetition loops. The 1.0 GB Egyptian Whisper-turbo did not understand everyday Egyptian on the phone (it heard "سامعاني كويس" as gibberish), so recognition is replaced with Drone Transcripter 4 Mini (CC-BY-4.0), a 115M FastConformer model fine-tuned on about 967 hours of Egyptian speech, running locally through sherpa-onnx. Benchmarked before shipping on the same Egyptian clips: near-perfect transcripts where Whisper garbled and truncated, about 0.5s decode instead of 6-9s, and a one-time download of only 131 MB in 4 parts (pause/cancel/background); the old 1.0 GB pack is deleted once the new one is ready. The reply loop ("بس بس بس...") is fixed three ways: repetition penalties in the sampler (there were none), the prefilled reply starter that pushed the model into loops is removed, and a loop guard stops generation and collapses repeated words if they ever appear. Two Egyptian example exchanges anchor replies in Masri. Updating never re-downloads the AI model.

## v23

Forced Arabic hearing, no thinking, one voice model per role. Speech recognition language is now forced to Arabic with transcribe (never auto-detect, never translate), with an Egyptian initial prompt, so everyday Egyptian is no longer heard as Hebrew/English/other languages. Thinking is disabled with /no_think in every prompt and think content is never streamed or spoken. Voice activity detection tracks room noise, needs two voice frames to start, and the mic is muted while the assistant speaks so it cannot hear itself. Accumulated voice models are cleaned up: exactly one active model per role (Egyptian recognition, tiny-voca Egyptian voice for Arabic, Supertonic for English); old Piper voices and old Whisper packs are deleted once replacements are ready. Arabic replies are spoken only by the Egyptian tiny-voca voice, never a fallback male/English voice. Speed: shorter spoken replies, less recognition tail padding, faster watchdog. Tested before shipping on Egyptian phrases: forced-Arabic recognition transcribed the Egyptian samples correctly in Arabic script, and no-think replies stayed Egyptian with no think output. Updating never re-downloads the AI model.

## v22

Fast call, Egyptian voice, reply in your language. Root causes fixed: the reply language was taken from the recognizer's language tag instead of your actual words (Arabic in could still get an English reply) — now the script of what you said decides, the voice prompt is written in Egyptian Arabic with an Egyptian starter, and a wrong-language sentence is never spoken, it is regenerated. The useless Language: Auto button is removed. Arabic always uses the Egyptian tiny-voca voice (downloaded first if missing, never silently replaced), and the call greets you in Egyptian without waiting for the English voice or recognition upgrade packs. Speed for Redmi Turbo 4 Pro (Dimensity 8400-Ultra, 12 GB): inference pinned to the fastest cores, 6 decode / 8 prefill threads, larger prefill batch, tiny voice prompt with no history drag, 40-token spoken replies streamed sentence by sentence, light one-time voice preload (no longer loading every voice pack against the model), single recognizer (no duplicate 1 GB copies), faster first spoken sound, and the avatar no longer redraws 30 times a second while idle. Tested before shipping: Arabic/English recognition language correct, Egyptian prompt replies in Egyptian 6/6 on the same 4B model. Updating never re-downloads the AI model or voice packs.

## v21

Clean Egyptian Arabic voice. Arabic replies are now spoken by tiny-voca-neural, a clean Cairene Egyptian female voice (Apache-2.0), replacing the earlier Egyptian voice whose quality was noisy. Text is phonemized on-device with an Egyptian Arabic (arz) espeak-ng fork and spoken by a small neural model, fully offline. Tested before shipping: Egyptian samples transcribed back intelligibly by the Egyptian recognition model, generation about 30x faster than realtime in desktop tests, clean pause floor, continuous streamed playback with no per-sentence gaps. One-time download: Egyptian voice 38 MB in 2 parts, pause/cancel/background; English stays on the previous voice, which is also the Arabic fallback while downloading. Updating never re-downloads the AI model.

## v20

Egyptian Arabic quality. Speech recognition now uses an Egyptian fine-tuned Whisper large-v3-turbo (int8, one-time 1.0 GB download in 3 parts, pause/cancel/background; the old recognition pack stays as fallback and the call still works while it downloads). Benchmarked before shipping on Egyptian and English samples against Whisper-small, Whisper-turbo and Qwen3-ASR: it was the only one that wrote مامتي، كده، صباح الخير correctly (small wrote منتي/صباع, Qwen3-ASR wrote كذا/منتج) and English stayed clean. Replies now match the spoken language exactly: English speech gets an English-only reply, Arabic speech gets an Egyptian-dialect-only reply (no فصحى, no Maghrebi words), enforced in the prompt from the detected language. Updating never re-downloads the AI model.

## v19

Strong optimization and smooth voice. The model now stays loaded (no reload when the screen recreates or the same model is re-selected), the fixed system prompt is prefilled right after loading so the first reply only processes your turn, decode threads are tuned to the fast cores (4 decode / 6 prefill, was 6/8 oversubscribed with voice), context/batch are right-sized (1536/256), token callbacks are batched. Voice generation steps return to the tested quality point (speaker 8, 4 steps: Arabic 0.99 / English 1.00 round-trip similarity, same as 8 steps at half the generation time), voice and recognition warm up in the background at startup, and speech now plays through one continuous audio stream with generation running ahead and a prebuffer — no per-sentence restart gaps. The finished line shows measured prefill / first-token / tokens-per-second. Updating never re-downloads the AI model.

## v18

Arabic/English voice fixed and tested before shipping. Recognition now uses Whisper-small (one-time 639 MB download, pause/cancel/background; older packs stay as fallback) with a single auto-detect decode restricted to Arabic and English — the old forced-Arabic/forced-English scoring was removed because Whisper forced into the wrong language translates instead of producing gibberish, which made Arabic be understood as English and vice versa. Tested on Arabic and English speech samples: correct language 6/6, and Whisper-small Egyptian Arabic is clearly more accurate than Whisper-base. The speaking voice now uses the clearest tested Supertonic speaker at higher quality steps and natural speed (Arabic round-trip similarity 0.99 in tests). Updating never re-downloads the AI model.

## v17

Responsive UI for phones and tablets, and much better speech recognition. Buttons are never cut off: the layout now sizes itself from the actual window, keeps clear of the status/navigation bars and display cutouts, call buttons are equal-width shrink-to-fit, the side panel and avatar scale to the screen, and on tablets the content sits in a centered column instead of stretching edge to edge. Recognition upgrades from Whisper-tiny to Whisper-base (one-time 208 MB download, pause/cancel/background; the old pack stays as fallback) and is locked to Arabic and English only — no more Arabic heard as Dutch. The same audio is decoded as Arabic and as English in parallel and the plausible result wins, with peak normalization and gentler voice detection so soft speech and first letters are not dropped. Call reply speed from v16 is kept. Updating never re-downloads the AI model.

## v16

Natural Arabic voice and much faster thinking. The call now speaks with Supertonic-3, a modern on-device voice for Arabic and English (one-time 123 MB download, pause/cancel/background; the old Piper voice stays only as a fallback), with sentence generation overlapping playback so there are no silent gaps. Thinking is cut hard: the model now reuses its KV-cache prefix between turns instead of re-reading the whole conversation every reply, voice replies are one short sentence (64-token cap, recent history only), speech starts at the first clause, end-of-speech detection is quicker, and short clips are no longer transcribed twice. Updating never re-downloads the AI model.

## v15

Local call voice fixed for real: a voice pack now counts as ready only when it is complete (model, tokens, and the full espeak-ng data the native engine validates). An incomplete pack left by an interrupted extraction is detected and repaired automatically — only the 21 MB voice pack is re-downloaded, never the AI model. Extraction is verified in a temp folder before it replaces the live pack. Audio output now uses universal PCM 16-bit instead of PCM float, with output state/write checks, and empty generated audio is treated as a failure that triggers repair and the other voice instead of silent no-sound.

## v14

Call voice fixed and much faster: a downloaded local voice pack is now detected wherever its files are, so the call actually speaks (with the other voice as fallback and the real error shown if anything fails). Speech recognition language is always auto-detected — speak Arabic or English, no manual language setting. The 4B model is rebuilt with ARM dotprod/fp16/i8mm + KleidiAI kernels, more threads, flash attention and a Q8 KV cache, shorter voice prompts, and sentence-streamed speech, so replies start sooner.

## v13

Fully local voice: the app now carries its own voice engine (sherpa-onnx). Arabic and English Piper voices plus Whisper speech recognition download once (21 MB + 21 MB + 116 MB, pause/cancel/background, resume), then voice call and the chat microphone work completely offline — no phone text-to-speech or speech service is used at all, so it works even on phones with no TTS voice. New clean WhatsApp/Telegram-style microphone icon. Press Call and just talk: it listens, understands, and replies by voice, hands-free.

## v12

Chat and voice replies fixed: chunked prompt processing, tiny prompt for normal chat (tools only for action requests), model self-test at load, clear errors instead of silent typing, 45-second watchdog.

## v10

Voice call fixed, truly hands-free: press Call, talk, it listens automatically and replies by voice, with automatic recognizer/TTS fallbacks and no tapping.
