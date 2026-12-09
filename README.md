# YouTube Tools

A Streamlit application that turns YouTube captions into summaries and configurable multiple-choice quizzes. It also provides a separate page for inspecting and downloading available YouTube video or audio formats.

## Features

### Quiz generator

- Accepts a YouTube URL or video ID.
- Finds available manual and automatic caption languages with `yt-dlp` and `youtube-transcript-api`.
- Fetches a selected transcript, with optional HTTP(S) proxy URLs and fallback retrieval methods.
- Summarizes the transcript with an OpenAI-compatible chat completion endpoint.
- Generates a multiple-choice quiz for a selected language, grade level, and question count.
- Accepts follow-up instructions to modify a generated quiz.

The current interface is intended for YouTube videos that contain captions.

### Video downloader

- Lists available video formats and an audio-only option through `yt-dlp`.
- Supports multiple quality levels and file extensions when YouTube exposes them.
- Can use cookies from a supported local browser or an uploaded Netscape-format cookie file.
- Includes timeout, retry, filename sanitization, temporary-file cleanup, and fallback handling for some download errors.
- Warns about long or large downloads and displays an alternative `yt-dlp` command for files that are too large for the browser download flow.

## Technology stack

- Python
- Streamlit
- OpenAI Python client
- `yt-dlp`
- `youtube-transcript-api`
- `pytube`
- `requests`

The application is defined in `streamlit_app.py`. `Procfile` contains a web command for hosts that provide a `PORT` environment variable. A development-container configuration is also included.

## Run locally

1. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

2. Provide the Streamlit secrets required by the application:

   - `OPENAI_API_KEY` is required.
   - `OPENAI_BASE_URL` is optional and can point to a compatible endpoint.

3. Start the application:

   ```bash
   streamlit run streamlit_app.py
   ```

4. Use the sidebar to choose **Quiz Generator** or **Video Downloader**.

The repository already includes `.streamlit/config.toml` with `fileWatcherType = "none"`.

## Tests

The repository includes local validation scripts for the download and UI logic. Run them individually:

```bash
python test_download_fixes.py
python test_enhanced_download.py
python test_ui_simulation.py
```

`test_real_world.py` performs network-based `yt-dlp` checks against hard-coded YouTube video IDs and cookie-handling simulations. Its result depends on network access and the current availability or restrictions of those videos.

## Current limitations

- Quiz generation requires a usable transcript. Videos without captions, unavailable captions, blocked requests, or unsupported access conditions cannot complete the quiz flow.
- Summary, quiz generation, and quiz modification require a working OpenAI-compatible API configuration and incur the provider's normal usage costs.
- YouTube availability, regional restrictions, bot detection, age restrictions, authentication, and format availability can prevent transcript retrieval or downloads.
- Browser-cookie extraction depends on the selected browser being available and signed in on the machine running the app. Uploaded cookie files must be accepted by `yt-dlp`.
- Downloads are written to `/tmp` by the Streamlit flow and are removed after the download response is prepared. Files over 500 MB are not offered through the browser download path.
- The repository does not pin dependency versions, so behavior may change as third-party packages or YouTube endpoints change.

## Security and legal reminders

- Never commit Streamlit secrets, API keys, browser cookies, or exported cookie files. The application reads `OPENAI_API_KEY` and can process authenticated YouTube cookies.
- Treat uploaded cookie files as sensitive credentials. Use only cookies that you are authorized to use, and remove them after use.
- Do not expose an OpenAI-compatible API key or private proxy credentials in client-visible configuration.
- Download only content that you have permission to access and download, and follow YouTube's terms and applicable law.
