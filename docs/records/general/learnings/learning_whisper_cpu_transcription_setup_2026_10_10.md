type: learning
topic: general
created: 1791626314.0
---

# Transkription: yt-dlp + whisper-ctranslate2 auf CPU

**Setup (2026-10-10, Arch Linux, ohne sudo):** `uv tool install yt-dlp` und `uv tool install whisper-ctranslate2`. Beide liegen in `~/.local/bin`. `ffmpeg` war schon vorhanden.

**Messung:** Ein Talk von 40:53 Min brauchte mit `large-v3-turbo`, int8, 8 Threads und VAD-Filter **32 Min Wall-Clock** (108 Min User-CPU). Der Modell-Download beim ersten Lauf ist darin enthalten.

**GPU:** Die Quadro M600M (Maxwell, 2 GB) wurde nicht genutzt, weil sie als zu schwach eingeschätzt wurde. Ungetestet.

**Chromium-Cache:** Ein im Browser geöffnetes YouTube-Video ist keine brauchbare Quelle, weil YouTube in fragmentierten DASH-Segmenten streamt.

**Befehle:** siehe CLAUDE.md, Abschnitt „Transkription“.
