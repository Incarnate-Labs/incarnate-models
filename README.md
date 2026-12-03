# incarnate-models

Model files that the Incarnate desktop app downloads. They're published here so the app can fetch them from a fast, public host; nothing in this repository is needed to build the app.

## parakeet-encoder-v1

A re-quantised encoder for NVIDIA's Parakeet TDT 0.6B v3 speech recognition model, used by the Windows app's on-device transcript.

| | |
|---|---|
| File | `parakeet-tdt-0.6b-v3-encoder-int8-dwfp32.onnx` (release asset of tag `parakeet-encoder-v1`) |
| Size | 653,214,315 bytes |
| SHA-256 | `0b6435c12bddbb48b6b2ad8a321d4673525b4673abe00ff34ddecafd2eac167b` |
| Source | [istupakov/parakeet-tdt-0.6b-v3-onnx](https://huggingface.co/istupakov/parakeet-tdt-0.6b-v3-onnx) at revision `8f23f0c03c8761650bdb5b40aaf3e40d2c15f1ce` (fp32 encoder) |
| Original model | ["parakeet-tdt-0.6b-v3" by NVIDIA](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) |

**What changed:**
- istupakov's fp32 ONNX encoder was quantised to int8 (dynamic, MatMul and Conv).
- Its depthwise convolutions and input-subsampling convolutions were kept in fp32.
- The published int8 export quantises those layers too, which loses about 14% of correctly recognised words. Keeping them in fp32 restores fp32 accuracy at int8 size and speed.
- The decoder, vocabulary and configuration are istupakov's, unchanged; the app takes them from the source repository.

**How it was built:** onnxruntime 1.32.0 and onnx 1.23.2. The build is deterministic: the same SHA-256 came out on macOS and on Windows.

## Licence

These model files are licensed under the [Creative Commons Attribution 4.0 International licence (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/), the licence of the original model and of istupakov's export. See [LICENSE](LICENSE).

Attribution: "Parakeet TDT 0.6B v3" by NVIDIA; ONNX export by istupakov; encoder re-quantised by Incarnate Labs as described above.

The models are provided as-is, without warranties of any kind.
