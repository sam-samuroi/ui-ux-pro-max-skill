# Transcript Guide

Handling transcripts for caption authoring after transcription using the hyperframes CLI.

## Supported Formats

| Format | Timestamp precision |
|--------|-------------------|
| whisper.cpp JSON | Word-level (best) |
| OpenAI Whisper API JSON | Word-level (best) |
| SRT / VTT | Phrase-level |
| Normalized word arrays | Word-level |

Word-level timestamps enable per-word animation effects. Phrase-level formats work but with less precision.

## Quality Assurance

Before proceeding with captions, manually review for:

**Red flags:**
- Music notation symbols (♪, ♫)
- Garbled or nonsensical words
- Extended silent gaps
- Excessive filler words
- Unreliable timestamp alignment (words spanning < 0.05s)

**Failure threshold:** If >20% of entries are music tokens or the transcript contains obvious gibberish:
1. Retry with `medium.en` model
2. Escalate to external APIs
3. Request manual lyrics if problems persist

## Cleaning Code

Filter non-speech entries using regex to remove music symbols and short filler words, keeping only genuine words.

## Model Selection

| Content | Model |
|---------|-------|
| Speech-only audio | `small.en` |
| Music with vocals | `medium.en` |
| Multilingual | `medium` or `large-v3` |

## External APIs for Best Accuracy

- **OpenAI Whisper API** — word-level timestamp granularity
- **Groq** — free-tier alternative with word-level support
