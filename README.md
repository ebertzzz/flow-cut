# FlowCut

*Painel para Adobe Premiere Pro que cuida da parte repetitiva da edição de vídeos falados. O código-fonte é privado.*

**FlowCut is a panel for Adobe Premiere Pro that takes care of the repetitive work in spoken-to-camera edits:** it transcribes the footage, picks the good takes, cuts silences and flubs, applies J-cuts, generates captions in Portuguese and English in each client's style, finds the highlights, and tracks how long each edit took.

Built by a working video editor in Brazil, and used daily on real client work.

## The problem

Talking-head videos (Reels, Shorts, testimonials, courses) all share the same grind: transcribe, throw out retakes and long pauses, keep the end of each word intact, add J-cuts, caption in the client's look, pull out highlight lines, and still finish on time. Generic auto-transcripts and auto-cuts often misspeak the line or chop the last syllable. FlowCut exists because an editor knows what a good result actually looks like.

## What it does today

A CEP panel inside Premiere Pro (`Window > Extensions`). A sidebar with the tabs below. You review everything before it is applied. By default FlowCut edits the open sequence and saves a backup first; you can also work on a copy.

### Cut
- Transcribe with ElevenLabs Scribe v2. Multi-track camera files (for example a camera with several mono audio tracks) are mixed first, so the voice is found on any track. Sony XAVC files are supported.
- Each file is transcribed once. The transcript is reused, so you are not charged again.
- AI take selection: every sentence is classified as a **good take**, a **flub/retake**, **behind-the-scenes** (for example someone reading the script off-mic), or **silence**. Whispers stay out. Hesitation at the start of a line is trimmed. The model can keep only part of a sentence.
- Review before applying: include/exclude each line, click a line to park the playhead, and inspect a cut map plus waveform (red = removed) with the spoken text on each cut.
- Cut without a transcript, using pauses measured in the audio, with ready rhythms (Natural, Tight, Fast) or a manual threshold.
- A native Mac audio analyzer finds the exact point where the voice ends and starts again, so cuts do not clip the last syllable or leave a breath behind.

### J-cut
- At each edit, the next clip's sound starts a few frames before the picture (default: 4 frames), alternating audio tracks. The result is a more natural, punchy cut.
- If a music bed or B-roll would be shifted, FlowCut warns you and does not apply the change.

### Captions
- Transcribe the selected clips in sequence time and export `.srt`, `.txt`, or Premiere `.json`.
- Works on a sequence that is already edited (J-cuts, graphics, adjustment layers, B-roll): it reads only what you hear.
- Caption splitting (lines, characters, pauses) is configurable and saved as a per-client preset.
- Bilingual PT/EN: AI translation plus two caption tracks on the timeline.

### Highlights
- AI finds 4 to 6 strong moments, with timecode on the sequence.
- Jump to them, copy the line, mark them on the timeline, or insert them as animated Motion Graphics templates (MOGRT) in each client's look (type, color, size, position, emphasized keyword).
- Built-in templates, plus custom templates per client.

### Music bed
- Places the client's color grade and a track from that client's library from the start to the end of the open sequence.
- Suggests tracks from a curated library and from how often each track has already been used for that client, so the same song is not repeated.
- A new user points FlowCut at their own music folder; the curation starts empty.

### Checklist
- The 10 steps of an edit, with saved progress. Steps that FlowCut handles jump straight to the right tab.
- An extra path for a first video with a new client (color, caption style, highlights, closing, folders).

### Time
- Tracks editing time per video and per client, without a manual timer. Only active time counts (pauses after 5 minutes idle).
- Each sequence is one video. After the delivery step in the checklist, later time is counted as rework.
- Per client: number of videos, delivered count, total time, and the slowest step. Export as CSV.
- Data stays on the user's Mac. Nothing is sent to a server.

### Clients
- Each client stores caption style, highlight style, color (Lumetri/LUT adjustment layer), and music.
- Choosing a client at the top of the panel applies their caption and highlight styles. Color and music are applied with a button.
- Deleting something offers Undo for 30 seconds.

### Settings
- Panel theme and accent color.
- AI services and API keys (each user pastes their own; keys stay on their Mac).
- Updates from inside the panel: FlowCut checks a public version file, downloads the package, verifies integrity, keeps a backup of the current version, and installs without quitting Premiere.
- Diagnostics and feedback buttons copy a report (version, step, error code — no file paths, no keys) so it can be pasted into a support chat. Nothing is sent automatically.

## Status

**Version 0.8.9 · In development · Private beta starting.**

As of early December 2026: about two and a half months of development, 17 released versions, and daily use by the creator on paid client work. A small closed beta with other editors is getting underway.

FlowCut is not a public product yet. There is no public download, store listing, or waitlist on this page.

### Planned (not available yet)
- Automatic zooms
- Sound design on highlights
- Safe-area guides for Reels, TikTok, and Shorts
- Ready-made in and out animations
- Usage and API-cost reports per client
- One-button cut
- Music that fits the edit on its own
- **Grok as an AI option** for take selection, highlights, and caption translation (see below)

## How AI is used

FlowCut does not sell AI usage. Each person creates accounts with the providers and pastes their own keys in Settings. Keys never leave their Mac.

| Service | Used for | Status |
| --- | --- | --- |
| ElevenLabs (Scribe v2) | Transcription | In use |
| OpenAI | Take selection, highlights, caption translation | In use (primary) |
| Google Gemini | Fallback when the primary model is unavailable | In use (backup) |
| Grok | Take selection, highlights, and translation | **Planned** — not in the current version |

Internet is required for transcription and AI. Silence-only cutting works offline.

## Requirements

- **Computer:** Mac with Apple silicon (M1 or newer). It does not run on Intel Macs or Windows.
- **App:** Adobe Premiere Pro 25 or newer (tested on 26.x).
- **Format:** Adobe CEP extension (legacy Extensions menu).

## Screenshots

Screenshots coming soon.

1. Cut tab — review (waveform with cuts marked, sentence list).
2. Highlights tab — suggested lines and a MOGRT on the timeline.
3. Captions tab — bilingual PT/EN tracks.
4. Time tab — time per video and per client.
5. Clients tab — per-client presets.

## Source code is private

The plugin source, tests, and installer live in a private repository. This public page is a product overview only. It does not include source code, API keys, or client work.

## Contact

- GitHub: [ebertzzz](https://github.com/ebertzzz)
- X: [ebertzZzZ](https://x.com/ebertzZzZ)

Built by [Gabriela Ebertz](https://www.behance.net/gabrielaebertz), UX/UI designer and video editor.
