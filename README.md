# video-render

Render pipeline for two faceless Polish YouTube channels: history stories (Niezapisane Karty) and
data maps (Polska w Pikselach). Episodes are described in `youtube/channels/<channel>/episodes/<id>/episode.json`;
a push that changes one renders it on GitHub Actions and publishes the result to the `yt-out` branch.

Images come from Wikimedia Commons (credited in each description); maps are drawn in code.
Narration is synthetic (disclosed on every video). See `youtube/README.md` and `youtube/RUNBOOK.md`.
