# Does the transcription tool keep your audio on your device?

Most "private transcription" claims are marketing, and there are only two facts that matter:

1. **Where does the audio get processed** — on your machine, or on a server you never see?
2. **What leaves the device** — the file itself, or only text?

This page gives a three-minute test you can run yourself, and a short list of tools checked on the date below.

## The three-minute test (any browser, no account)

1. Open the tool and press F12 → **Network** tab → filter **Fetch/XHR** → clear the list.
2. Start a transcription on a short clip (30 seconds is enough).
3. Watch the requests:
   - A **POST** whose body is `multipart/form-data` or `audio/*`, with a size close to your file size → **the audio left your machine**. Whatever the page says about deletion afterwards, it was uploaded first.
   - Only small JSON going out while the CPU sits at 100% for a while → the model is **running locally** (WebAssembly, WebGPU or a native helper).

### Things that are not evidence

- "Files are deleted after processing" — deletion implies arrival.
- "Encrypted in transit" / a padlock — TLS protects the trip, not the destination.
- "GDPR compliant", "HIPAA ready" badges — policy claims, not architecture.
- A local "decoding" step — many web apps decode the audio in the browser and then upload the decoded audio for transcription. Decoding locally is not the same as transcribing locally.

## Verified list

Checked 2026-11-28, link re-checked 2026-11-30. Plans and free tiers change — re-check before relying on any row.

| Tool | Processes audio on | Account needed | Free tier at check | Notes |
|---|---|---|---|---|
| [Whisper Transcriber Suite](https://github.com/Milomilo777/whisper-transcriber-suite) | Your device (desktop app, Windows / macOS / Linux) | No | Free, open source (BSD-3-Clause) | Offline Whisper GUI with batch subtitles (SRT, VTT, DOCX, PDF) and speaker labels. Its "no cloud, your audio never leaves your computer" claim matches how it is built, and the project now documents its own checks in [docs/WORK_OFFLINE.md](https://raw.githubusercontent.com/Milomilo777/whisper-transcriber-suite/master/docs/WORK_OFFLINE.md) — a **Work offline** switch that lists any open connection, plus a network log. |
| [whisper.cpp](https://github.com/ggml-org/whisper.cpp) | Your device (CLI / library, any OS) | No | Free, open source (MIT) | Not a GUI — you supply the model files and run the command. |
| [Buzz](https://github.com/chidiwilliams/buzz) | Your device (desktop app, Windows / macOS / Linux) | No | Free, open source (MIT) | Offline transcription and translation, built on Whisper; exports TXT / SRT / VTT. Actively maintained (last commit 2026-11-28). |
| [whisper-web](https://github.com/xenova/whisper-web) | Your browser tab (WebAssembly + Web Workers, via Transformers.js) | No | Free, open source demo | The reference example of transcription that really does run in the page. Note: no licence file in the repo and no commits since 2024 — treat it as a reference, not a maintained product. |
| [DictJet](https://dictjet.com) | **The site's servers** (browser UI, audio uploaded for a transcription job) | No | First 30 minutes of each file free, 3 files a day | Browser-side decoding, but the job runs server-side, so the audio does reach the service. Listed for completeness — the maintainer of this repo works on DictJet. |

Ordering is by *where the audio goes*, not by preference. Nothing in the table is a ranking.

## The short version

If a web app returns a transcript of a long recording within a few seconds without pinning your CPU, it uploaded the audio. If "never leaves your device" is a hard requirement, use a desktop or CLI tool — that is an architectural guarantee, not a privacy policy.

Corrections and additions: open an issue. If a row is wrong, it gets fixed; if a tool is missing, it gets checked before it is added.
