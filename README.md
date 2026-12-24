# VIDEO-EDITOR

## Setup

Needs Node 22.19 or newer, [uv](https://docs.astral.sh/uv/) and ffmpeg.

```sh
npm install                      # HyperFrames and Remotion
npx remotion browser ensure      # headless Chrome for Remotion
npx hyperframes browser ensure   # Chrome for HyperFrames

uv tool install "yt-dlp[default]"
uv tool install openai-whisper
uv tool install auto-editor                             # cuts silences
uv tool install scenedetect                             # finds scene changes
uv tool install ffmpeg-normalize                        # evens out loudness
uv tool install "rembg[cpu,cli]"                        # removes image backgrounds
uv tool install demucs --with torchcodec --with numpy   # separates voice from music
```

For commercial work, run rembg with `-m u2net`. Its default model (`bria-rmbg`) is licensed for non-commercial use only.

yt-dlp needs a JavaScript runtime for YouTube. To use Node, put this line in `~/.config/yt-dlp/config`:

```
--js-runtimes node
```
