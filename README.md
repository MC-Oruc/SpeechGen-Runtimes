# SpeechGen Runtimes

Minimal, versioned runtime assets required by the [SpeechGen Unreal Engine plugin](https://github.com/MC-Oruc/SpeechGen). Binary assets are published only through GitHub Releases and never committed to Git or Git LFS.

The current release contains one supported Kokoro-82M v1.0 CPU mixed-precision model, its English voice data, Kokoro configuration, and the CMU pronunciation dictionary required by SpeechGen. SpeechGen downloads this exact runtime automatically in the Unreal Editor and stages it into packaged games. No alternative model catalog is provided.

## Attribution

- [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M), Apache License 2.0, by hexgrad and contributors.
- [kokoro-onnx](https://github.com/taylorchu/kokoro-onnx), Apache License 2.0 model conversion source and reference graph.
- [kokoro-onnx runtime project](https://github.com/thewh1teagle/kokoro-onnx), MIT, release-format reference.

See the repository license and individual release notes before redistribution.
