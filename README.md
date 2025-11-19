# SQIRVY-TTS

A flexible Text-to-Speech (TTS) utility that leverages powerful AI models from **Google Gemini** and **ElevenLabs** to convert text into high-quality audio files.

## Features

- **Multi-Provider Support**: Switch easily between Google Gemini and ElevenLabs TTS engines.
- **Simple CLI**: Easy-to-use command-line interface for quick text-to-audio conversion.
- **MP3 Output**: Generates standard MP3 files ready for use.
- **PowerPoint Integration**: Includes tools to convert markdown notes into audio narration for presentations.

## Prerequisites

- **Python 3.8+**
- **FFmpeg**: Required by `pydub` and `ffplay` for audio processing and playback.
    - *Linux (Ubuntu/Debian)*: `sudo apt install ffmpeg`
    - *macOS*: `brew install ffmpeg`
    - *Windows*: [Download and install FFmpeg](https://ffmpeg.org/download.html)

### API Keys

You will need API keys for the services you intend to use. Set them as environment variables or in a `.env` file:

- **Google Gemini**: `GOOGLE_API_KEY`
- **ElevenLabs**: `ELEVENLABS_API_KEY`

## Installation

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd sqirvy-tts
    ```

2.  **Install dependencies:**
    ```bash
    pip install google-genai python-dotenv elevenlabs pydub python-pptx
    ```

## Usage

### Basic Text-to-Speech

The main script is `create_audio.py`.

```bash
./create_audio.py [options] <text_file>
```

**Arguments:**

- `text_file`: Path to the text file you want to convert.
- `-v`, `--voice`: Voice name (Gemini) or Voice ID (ElevenLabs). Default: "Sadaltager" (Gemini).
- `-o`, `--output-dir`: Directory to save the output file. Default: current directory.
- `-f`, `--function`: TTS backend to use. Options: `speak` (Gemini, default) or `speak11` (ElevenLabs).

### Examples

**Using Google Gemini (Default):**
```bash
# Uses default voice "Sadaltager"
./create_audio.py devops-llm.txt -o gemini_output
```

**Using ElevenLabs:**
```bash
# Uses a specific Voice ID (e.g., Daniel)
./create_audio.py devops-llm.txt -o eleven_output -f speak11 -v 2EiwWnXFnvU5JabPnv8n
```

## Advanced Usage: PowerPoint Automation

Check the `examples/powerpoint` directory for tools that help automate narration for presentations:

- **`convert-notes.py`**: Converts markdown slide notes into individual audio files per slide.
- **`md_to_pptx.py`**: Generates a PowerPoint presentation directly from markdown content.

See [examples/powerpoint/README.md](examples/powerpoint/README.md) for details.

## Project Structure

- `create_audio.py`: Main CLI entry point.
- `audio_utils.py`: Core library handling API interactions and audio processing.
- `examples/`: Contains sample text files and the PowerPoint automation tools.
