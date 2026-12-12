# GGUF Subtitle Translator V1.0.8

Release date: 2026-12-12

## Highlights

- Fixes language-aware line coloring in `--no-trans` mode. Under `science`, Chinese lines use cyan `#55D7E8` and English/source-language lines use white `#FFFFFF`.
- SRT style-only conversion creates ASS output with separate Chinese and source-language styles.
- ASS style-only processing adds line-level style overrides while preserving dialogue timing and event metadata, positioning, outline, shadow, and effects.
- Chinese and source-language colors, fonts, and sizes can be customized independently using `--zh-color`, `--en-color`, `--zh-font`, `--en-font`, `--zh-size`, and `--en-size`.
- Translation mode supports SRT and ASS input, with translated-only and bilingual outputs.
- Translation is saved per subtitle with checkpoint/resume support.

## Requirements

- Windows 10/11
- Python 3.10+
- For translation: llama.cpp server-capable build and a text-generation GGUF.
- For `--no-trans`: Python only; no model or llama.cpp process is required.

## Example commands

Translation:

```cmd
GGUF_Subtitle_Translator.bat "D:\\Videos\\movie.srt" --BS science
GGUF_Subtitle_Translator.bat "D:\\Videos\\movie.ass" --BS science
```

Style-only, no translation:

```cmd
GGUF_Subtitle_Translator.bat "D:\\Videos\\movie.srt" --no-trans --BS science
GGUF_Subtitle_Translator.bat "D:\\Videos\\movie.ass" --no-trans --BS science
```

Custom bilingual styles:

```cmd
GGUF_Subtitle_Translator.bat "D:\\Videos\\movie.srt" --BS science --zh-color "#55D7E8" --en-color "#FFFFFF" --zh-font "Microsoft YaHei" --en-font "Arial" --zh-size 46 --en-size 38
```

## Verification

The package includes nine standalone regression scripts and an internal self-test. Tests cover SRT/ASS parsing and outputs, language-aware style assignment, custom style overrides, checkpoint style regeneration, and mock-API regression for Generic Direct, Index Direct, and PLaMo PFML3.

Mock API tests do not equal real GGUF inference or Windows/Intel Arc playback validation.

## SHA256

```text
3dca71c6753623287dcf5ff5417ba766b2d110043dfb7b17b575a2ef22029472  GGUF_Subtitle_Translator_V1.0.8.zip
```
