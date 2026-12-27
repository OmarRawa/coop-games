# Speech model

The speech-to-text model used by the co-op games in this repo to write out what players said. The game downloads it once, on the computer that writes out the words.

- Model: [parakeet-tdt-0.6b-v2](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2) by NVIDIA, licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Changes: made smaller (int8, ONNX) by the [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) project, then cut into gzipped pieces here.
