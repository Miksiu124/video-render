# Faceless YouTube channels

Automated pipeline for researched, sourced, faceless documentary videos (Polish first).
Plan and niche research: Claude Doc "Faceless YouTube channels: niche research and plan".

## Layout
- `pipeline/render.py` episode.json -> video.mp4, thumbnail.png, captions.srt, description.txt, qa.json
- `pipeline/maps.py` code-drawn maps (Natural Earth, public domain)
- `pipeline/qa.py` narration check summary + 60 s listening sample
- `pipeline/fonts/` Montserrat + Bebas Neue (SIL OFL)
- `channels/<channel>/episodes/<id>/episode.json` one video each (long or short)
- `.github/workflows/yt-render.yml` renders any changed episode.json on push; artifacts `yt-<id>` (30 days)

## episode.json
```
{ "id", "channel", "lang": "pl", "format": "long" | "short", "title", "thumb_text", "description",
  "tags": [], "sources": [{"title","url"}], "music": "dark" | "warm", "related": "<long episode id, for shorts>",
  "voice": {"ref": null, "exaggeration": 0.5, "cfg_weight": 0.5},
  "scenes": [ {
     "image": "File:<Wikimedia Commons file>"   (licence checked: PD / CC0 / CC BY / CC BY-SA only, credited on screen + in description)
       | "map": {"title", "bbox": [lon0,lat0,lon1,lat1], "points": [{"name","lonlat","hl","label":"left"}], "note"}
       | "card": {"kicker","title","sub"},
     "fit": "auto" | "cover" | "contain", "focus": [x,y], "move": "in|out|left|right|up|down",
     "chapter": "chapter title (long videos)", "thumb": true, "hold": seconds,
     "lines": ["narration sentence", {"t": "caption with 1853", "s": "spoken: tysiąc osiemset ..."}] } ] }
```
Write numbers, years and abbreviations out in words in `s` (Polish cases matter); captions keep digits.

## Rules (YouTube monetization, July 2026 policy)
- Every video: own researched script, sources in the description, varied scene types and formats. No templated mass uploads.
- Narrator is a synthetic voice, never presented as a person or expert. Tick "altered or synthetic content" when AI images/voice look realistic.
- Real archive images only from Commons/Polona with licence; AI illustrations only when labelled, never as fake archive photos.

## Voice QA
Each narration line is synthesized up to 3 times; faster-whisper transcribes it and the take with the lowest word error
rate is kept. qa.json lists every line, its WER and what the recognizer heard; lines over 0.2 are flagged.
