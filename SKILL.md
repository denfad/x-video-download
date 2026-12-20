---
name: x-video-download
description: Download a video from a public X or Twitter post URL and return the local video file.
---

Use yt-dlp with the original post URL. Prefer an MP4 containing both video and audio so the download also works without FFmpeg:

```sh
yt-dlp --no-playlist -f 'b[ext=mp4]/b' -o 'OUTPUT_DIR/x-%(id)s.%(ext)s' -- 'POST_URL'
```

Replace the placeholders with the requested output directory and post URL. Create the directory first. If yt-dlp is missing or its X extractor is outdated, install the current release from PyPI into a task-local virtual environment and run its executable there. If the terminal cannot reach X or PyPI, use the environment's normal network approval flow. Retry once after resolving the specific failure.

If no combined format exists, use FFmpeg with yt-dlp to merge separate video and audio streams. Check that FFmpeg actually runs before relying on it. If the post requires authentication or is unavailable, report the blocker.

Use the path reported by yt-dlp. Check that the file exists and inspect its streams with ffprobe or an equivalent local media tool. If native playback fails, try remuxing with a working FFmpeg and check the result before claiming compatibility. Return the local file link and report any material limitation.
