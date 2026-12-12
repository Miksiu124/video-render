# Weekly run: Niezapisane Karty (Polish history)

One scheduled Claude session a week makes 1 long episode + 3 hook Shorts and schedules them.
Project memory: `/youtube-channels.md` (channel id, voice, rules). Read it first.

## 1. Pick and research (about 40 min)
- Take the top unchecked topic in `channels/niezapisane-karty/backlog.md` (respect the format rotation).
- Read sources in the built-in browser (the container cannot reach Wikipedia): the pl.wikipedia article and the
  works it cites, plus iPSB / museum pages. Note every fact you will state and where it came from.
- Find 8 to 14 images on Wikimedia Commons (`File:` names). Only PD, CC0, CC BY, CC BY-SA. Check each licence on
  its file page (or via the Commons API in the browser). Add 1 to 2 code-drawn maps.
- No invented scenes or quotes. A dramatized line must be marked as such ("mogło to wyglądać tak...").

## 2. Write (about 30 min)
- `episodes/<NNN>-<slug>/episode.json`, format long, 7 to 10 min (about 1,000 to 1,300 words), chapters,
  hook in the first 15 seconds, sources list. Numbers spoken in words in `s` (Polish cases).
- Three Shorts `<NNN>a/b/c-short-<slug>`, 30 to 45 s each, each a different hook from the episode, ending with a
  pointer to the full film. `"related": "<NNN>-<slug>"`.
- Vary structure and visuals from the previous episode (README rules: no templated videos).

## 3. Voice (free Chatterbox clone of "Desmond", from episode 003 on)
- Chosen on 11 Dec 2026 (Higgsfield credits ran low). No credits needed: set
  `"voice": {"provider": "chatterbox", "ref": "../voices/desmond-ref.wav", "cfg_weight": 0.5}` in episode.json and
  leave out narration.json. The reference clip is stored encrypted (`voices/desmond-ref.wav.enc`); the
  workflow decrypts it with the `VOICE_KEY` repository secret. The runner synthesizes each line, checks it with speech-to-text and retries bad takes.
- Write numbers as words in the spoken text (`{"t": "1846", "s": "tysiąc osiemset czterdziesty szósty"}` lines).
- Higgsfield ElevenLabs Desmond (text2speech_v2, variant elevenlabs, voice_id 563f728c-e249-5a85-97ab-8461e8c09da6,
  max 2 jobs at once, ~0.75 credits per 250 chars) stays for channel 2 Shorts while credits last.

## 4. Render
- Commit to a branch, PR, squash-merge to main. The push renders every changed
  episode.json (yt-render.yml, about 40 to 60 min for a long one) and pushes outputs to branch `yt-out`.
- Wait with send_later, not by polling.

## 5. Quality check
- `git fetch origin yt-out`, `git archive origin/yt-out <channel>/<id> | tar -x`, `cat video.mp4.part* > video.mp4`.
- Look at review/scene-XX.jpg and thumbnail.png. Read qa.json: WER over 0.3 that is not just digits vs words
  means a bad take: regenerate that scene and re-render.

## 6. Upload and schedule (Claude in Chrome; account details are in project memory)
- This repo is public, so the Studio page can fetch
  `https://raw.githubusercontent.com/Miksiu124/video-render/yt-out/<channel>/<id>/video.mp4.partNN` directly
  (no token), join the parts into one Blob, open `studio.youtube.com/channel/<id>/videos/upload?d=ud`, and set the
  File on `input[type=file]` with DataTransfer.
- Title, description (description.txt), not made for kids, altered/synthetic content: Yes for the voice.
- Cadence and slots: see project memory and the scheduled tasks. Each Short's "related video" = the episode.
- Upload captions.srt (Polish) to the long video.
- Log in memory: video ids and dates. Tick the backlog item.
