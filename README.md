# ytbdown

A simple command-line YouTube downloader. Downloads videos at up to 1080p
(falling back to the best available quality) and can grab just a section of a
video without downloading the whole thing.

## Requirements

- [yt-dlp](https://github.com/yt-dlp/yt-dlp)
- [ffmpeg](https://ffmpeg.org/)
- [deno](https://deno.land/) — used by yt-dlp to solve YouTube's JS challenges
  (without it, many formats are missing or downloads fail with 403)

On Fedora:

```bash
sudo dnf install yt-dlp ffmpeg
# deno can live in ~/.local/bin:
curl -sL -o /tmp/deno.zip \
  https://github.com/denoland/deno/releases/latest/download/deno-x86_64-unknown-linux-gnu.zip \
  && unzip -o /tmp/deno.zip -d ~/.local/bin
```

## Usage

```bash
# Full video
./ytbdown "https://www.youtube.com/watch?v=VIDEO_ID"

# Only the section from 4:00 to 5:00
./ytbdown "https://www.youtube.com/watch?v=VIDEO_ID" "4:00" "5:00"

# Labels are ignored, so this also works
./ytbdown "https://www.youtube.com/watch?v=VIDEO_ID" "start 4:00" "end 5:00"

# From 4:00 to the end of the video
./ytbdown "https://www.youtube.com/watch?v=VIDEO_ID" "4:00"
```

Time arguments accept `SS`, `MM:SS` or `HH:MM:SS` formats.

## Details

- Prefers 1080p; falls back to the best available quality
- Merges video + audio into a single `.mp4`
- When a time range is given, only that range is downloaded
  (`--download-sections` with `--force-keyframes-at-cuts` for accurate cuts)
- Shows a live progress bar; files are saved to `vidoes/`
