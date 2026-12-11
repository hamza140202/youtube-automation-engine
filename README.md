# youtube-automation-engine

A GitHub Actions pipeline that turns a topic into a finished video file: script, narration, visuals, burned-in subtitles, an FFmpeg render, and a GitHub Release with the `.mp4` attached. It runs on GitHub's runners, so nothing needs to be installed on your machine.

## What it does

Give it a topic, a format (`shorts`, `landscape` or `documentary`) and an edge-tts voice name, and `orchestrator.py` runs the chain:

| Step | File | What happens |
| --- | --- | --- |
| Script | `script_generator.py`, `documentary_script_generator.py` | Gemini writes the script when `GEMINI_API_KEY` is set; otherwise a built-in narrative engine writes it. The documentary format uses its own longer generator. |
| Voice | `voice_synthesizer.py` | edge-tts renders the narration with the chosen neural voice. |
| Visuals | `asset_fetcher.py` | Stock clips from Pexels or Pixabay when those keys are set, otherwise rendered atmospheric motion backgrounds. |
| Assembly | `video_assembler.py` | FFmpeg puts the scenes together with motion and burns in the word-timed subtitles. |
| Notify | `telegram_notifier.py` | Optional Telegram ping when a run finishes. |
| Publish | `.github/workflows/generate_video.yml` | Uploads the `.mp4` and its JSON sidecar as a build artifact and publishes them to a release tagged `video-run-<n>`. |

## Run it

1. Open the **Actions** tab, pick **Autonomous YouTube Video Generation Engine**, then **Run workflow**.
2. Fill in `topic`, `format` (`shorts`, `landscape` or `documentary`) and `voice` (default `en-US-ChristopherNeural`).
3. The run installs FFmpeg and `requirements.txt`, calls `python orchestrator.py --topic ... --format ... --voice ...`, and finishes with a release holding the rendered file.

The workflow also runs on a daily cron, `0 12 * * *`, which renders whatever the default topic is that day.

## Keys

All three are optional and read from the environment by `config.py`:

- `GEMINI_API_KEY` - Gemini scripts instead of the fallback narrative engine.
- `PEXELS_API_KEY`, `PIXABAY_API_KEY` - real stock footage instead of generated backgrounds.
- `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` - the notifier. **The notifier currently ships with a fallback bot token and chat ID hardcoded in `telegram_notifier.py`.** Set both as repository secrets, and treat the committed token as compromised.

## Two copies of other projects live here

`avd/` is a vendored copy of [agent-video-downloader](https://github.com/hamza140202/agent-video-downloader) (v1.2.0), and `harvesters/` wraps the author's `igagent` and `ttagent` harvesters. `requirements.txt` also pulls `agent-video-downloader` and `ytagent-cli` from PyPI, so the vendored copy is redundant. Neither copy is kept in sync with its upstream repo.

## What it does not do

- It does not upload to YouTube. A run ends at a GitHub Release and a workflow artifact; posting the video is a manual step.
- There are no tests and no CI beyond the render workflow itself.
- The whole history is one commit, so there is no record of how it got here.
- A render costs a full Actions run and downloads FFmpeg and the Python dependencies each time.
- No license file, so the default is all rights reserved.
