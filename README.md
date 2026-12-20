# X Video Download

A Codex skill for saving videos from public X (Twitter) posts. It uses yt-dlp and prefers a single MP4 with video and audio. If X only provides separate streams, the skill can merge them with FFmpeg.

## Install

Clone the repository into your personal Codex skills directory:

```sh
mkdir -p ~/.agents/skills
git clone https://github.com/denfad/x-video-download.git ~/.agents/skills/x-video-download
```

## Use

In Codex, invoke the skill and paste the URL of a public X post that contains a video:

```text
$x-video-download Download the video from <X post URL>.
```

Codex returns a link to the saved file. You can also ask for a specific output folder.

## Requirements

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) downloads the video. The skill can install it from PyPI into a task-local environment if needed.
- [FFmpeg](https://ffmpeg.org/) is useful when the audio and video need to be merged.
- Network access to X and its media servers is required. The skill is designed for public posts.

See [SKILL.md](SKILL.md) for the complete workflow.
