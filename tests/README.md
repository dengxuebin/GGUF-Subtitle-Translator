# Tests

Run from the project root with Python 3.10+:

```cmd
py -3 translate_srt.py --self-test
for %F in (tests\test_*.py) do py -3 "%F"
```

V1.0.8 contains nine standalone test scripts covering SRT/ASS parsing and output, language-aware Chinese/source line coloring, font and size overrides, checkpoint-based style regeneration, and simulated API regressions for Generic Direct, Index Direct, and PLaMo PFML3.

The API end-to-end tests use a local mock HTTP server. They do not prove real GGUF inference or Windows / Intel Arc playback rendering.
