# Audo AI Python Libraries

*Legacy Python client for the Audo AI noise removal API*

This repository contains the `audoai-noise-removal` Python client for Audo AI's legacy noise removal endpoint.

For new integrations, use the current **Audo AI** platform, which offers 55 audio and video tools across noise and echo removal, voice enhancement, stem splitting, transcription with speaker diarization in 65 languages, AI dubbing, voice cloning, text-to-speech, audio and video redaction, captions, and video editing:

- **REST API & Free API:** [audo.ai/docs/api](https://audo.ai/docs/api) (OpenAPI 3.1 spec at [audo.ai/api/openapi.json](https://audo.ai/api/openapi.json)) — try any tool without an account at `https://audo.ai/api/try/<tool>`, or run full-length files up to 10 hours / 10 GB with pay-as-you-go credits (no monthly subscription; credits never expire).
- **Hosted MCP Server:** `https://audo.ai/mcp` — Streamable HTTP with OAuth 2.1 for ChatGPT, Claude, Claude Code, Codex, Cursor, Gemini CLI, and other AI assistants ([audo-ai/audo-mcp](https://github.com/audo-ai/audo-mcp) · [MCP docs](https://audo.ai/docs/mcp)).
- **Browser AI Studios:** [audo.ai](https://audo.ai) — seven browser AI studios (Audio Enhancer, Text-Based Editor, Stem Splitter, Redact & Censor, Voiceover Studio, Dubbing Studio, and Video & Audio Editor) with free daily previews and nothing to install.

## Legacy Python Client Usage (`audoai-noise-removal`)

Pass your API key to `NoiseRemovalClient(...)`:

```python
from audoai.noise_removal import NoiseRemovalClient

noise_removal = NoiseRemovalClient(api_key="abc123")
result = noise_removal.process('my-audio.wav')
print(result.url)
result.save('cleaned-audio.wav')
```

## Installation

Install via PyPI:

```console
pip3 install --upgrade audoai-noise-removal
```

## Contact

We are always open to feedback, suggestions, and improvements. Reach out at [support@audo.ai](mailto:support@audo.ai), visit [audo.ai/support](https://audo.ai/support), or submit an issue or pull request.
