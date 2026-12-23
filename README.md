# VIDEO-EDITOR

## Setup

Needs Node 22.19 or newer, [uv](https://docs.astral.sh/uv/) and ffmpeg.

```sh
npm install                      # HyperFrames and Remotion
npx remotion browser ensure      # headless Chrome for Remotion
npx hyperframes browser ensure   # Chrome for HyperFrames

uv tool install "yt-dlp[default]"
uv tool install openai-whisper
```

yt-dlp needs a JavaScript runtime for YouTube. To use Node, put this line in `~/.config/yt-dlp/config`:

```
--js-runtimes node
```
