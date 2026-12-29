# Improving AeonVoice voice quality

AeonVoice can improve its naturalness by adding an optional neural speech backend alongside its existing HTS engine. Kokoro is a useful quality reference and a candidate for an initial prototype, but quality and performance need to be measured on Aeon's own phrases and target hardware.

## Current state

AeonVoice uses an HTS synthesis engine in `src/core/str_hts_engine_impl.cpp`. Existing voices and character tuning can create useful personalities, but adjusting rate and pitch alone is unlikely to close the naturalness gap with a neural model.

The repository already has a neural voice-training track in `voices/custom/male-natural/neural/README.md`. That track prepares data for training; it does not integrate a neural model into the AeonVoice runtime. Its current corpus is described as a small pilot, so it is too early to promise Kokoro-level quality for a custom character voice.

## Proposed approach

1. **Establish a listening baseline.** Generate the same short greetings, reactions, and longer sentences with AeonVoice and Kokoro. Compare pronunciation, expressiveness, artifacts, and character fit. Measure startup time, memory, and latency on the target device as well.
2. **Prototype a neural backend.** Kokoro is a useful reference and candidate: its published model has 82 million parameters and Apache-licensed weights. An ONNX implementation is available, though its phonemization dependencies and packaging need evaluation. See the [official model card](https://huggingface.co/hexgrad/Kokoro-82M) and [kokoro-onnx](https://github.com/thewh1teagle/kokoro-onnx).
3. **Integrate the winning option into AeonVoice.** Preserve the existing HTS backend and expose neural voices through a consistent API, including PCM output, voice selection, cancellation, and clear behavior when a model is unavailable. Test Linux x64 and ARM64, the currently packaged .NET targets.
4. **Develop distinctive Aeon voices.** A ready-made neural voice could improve naturalness quickly. A recognizable Arthur or other custom character is a separate training and evaluation effort that requires suitable recordings and model support.

## Decision needed

Identify where AeonVoice must run: a desktop or server, a Raspberry Pi-class device, or directly on a toy. The target hardware determines whether Kokoro is practical locally and what latency and memory budget the prototype should meet.

This is an architectural assessment, not a measured quality comparison. No neural backend has been implemented as part of this analysis.
