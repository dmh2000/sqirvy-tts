# PowerPoint Example Scripts

This directory contains two Python scripts designed to assist with creating and enhancing PowerPoint presentations, particularly when working with markdown-formatted content and integrating audio.

## `convert-notes.py`

This script facilitates the conversion of markdown-formatted slide notes into individual MP3 audio files. Each section of the markdown file, separated by `---`, is treated as a distinct slide note and converted into a separate audio file using Google Gemini TTS.

### Usage

```bash
python convert-notes.py <notes_file.md> [-v VOICE_NAME] [-o OUTPUT_DIR]
```

- `<notes_file.md>`: Path to the markdown notes file to convert.
- `-v`, `--voice`: (Optional) Specify the voice name to use for Text-to-Speech (default: "Sadaltager").
- `-o`, `--output-dir`: (Optional) Specify the directory to save the output MP3 files (default: current directory).

**Example:**
```bash
python convert-notes.py llm/llm-simple-notes.md -o audio_output
```

## `md_to_pptx.py`

This script converts a markdown file into a PowerPoint presentation (`.pptx`). It parses the markdown content, interpreting `#` and `##` for slide titles, and converts other content into bullet points, numbered lists, or bold text on the slides. It also supports integrating speaker notes from an optional, separate markdown notes file.

### Usage

```bash
python md_to_pptx.py <input.md> [notes.md]
```

- `<input.md>`: Path to the markdown file containing the presentation content.
- `[notes.md]`: (Optional) Path to a separate markdown file containing speaker notes for each slide. If provided, notes will be added to the respective slides in the PowerPoint presentation.

**Example:**
```bash
python md_to_pptx.py llm/llm-simple.md llm/llm-simple-notes.md
```
