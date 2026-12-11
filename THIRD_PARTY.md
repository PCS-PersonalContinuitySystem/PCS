# Bundled and optional third-party components

The complete Windows package includes unmodified official CPython 3.13.12 for Windows x64
from the Python Software Foundation NuGet package and pinned PyPI binary wheels.
These components retain their own copyrights and licenses. First-party PCS code is
licensed under GNU GPL version 3 only; see LICENSE and COPYRIGHT. This inventory
does not relicense third-party code, models, or runtime libraries. No SQLCipher or
custom CPython build is used.

Python source distribution: https://www.python.org/downloads/release/python-31312/
Runtime package: https://www.nuget.org/packages/python/3.13.12
Original package URL: https://api.nuget.org/v3-flatcontainer/python/3.13.12/python.3.13.12.nupkg
The ZIP is that original package with a .zip extension. Its SHA256 is
389c0228afbb3530f6cd079f5cec44139b1441dd51c85ec704f7a63f1c9f3802.

third-party/components.json records every bundled wheel, hash, declared license,
upstream metadata links, and version. Full bundled license/notice files are copied
under third-party/ and also retained inside the unmodified wheels/runtime archive.
cryptography uses its standard wheel with the upstream bundled cryptographic
libraries and their notices. This inventory is not a security audit.

## Native vector search

NumPy 2.5.3 is a pinned core dependency for bounded, batched vector scoring.
Its unmodified CPython 3.13 Windows x64 wheel is recorded in
`third-party/components.json`. All 20 license/notice files from that wheel are
copied under `third-party/numpy/` with their wheel paths preserved. Its combined
`numpy-2.5.3.dist-info/licenses/LICENSE.txt` also retains the wheel's OpenBLAS,
LAPACK and GCC runtime notices, including the GCC runtime exception.
Upstream: https://pypi.org/project/numpy/2.5.3/ .

## Optional local semantic search

The optional Nomic `nomic-embed-text-v1.5.Q4_K_M.gguf` is an unmodified official
Nomic quantization, pinned to repository revision
`0188c9bf409793f810680a5a431e7b899c46104c`. The model card declares Apache 2.0;
the complete license and model attribution are bundled in
`third-party/nomic-embed-text-v1.5/`. The model is a separate 84,106,624-byte
download. Upstream: https://huggingface.co/nomic-ai/nomic-embed-text-v1.5-GGUF .

The separate CPU runtime is the official llama.cpp b10964 Windows x64 CPU
archive, source commit `b29c606e28a01b1bc8c1351026a0fa6e616bf6c4`.
`third-party/llama-cpp-embedding/` contains the complete upstream MIT license,
vendored notices, and the archive's LLVM OpenMP license. That OpenMP license
also installs with the optional runtime. Upstream:
https://github.com/ggml-org/llama.cpp/releases/tag/b10964 .
The download URLs and hashes are in `pcs/local_asset_catalog.json`; runtime
file hashes are also pinned in `pcs/local_embedding_manifest.json`. These two
optional packs are not included in the core archive or installed Python wheels.


## Offline speech recognition

Whisper.cpp b5130 (1.9.4), Windows x64 CPU build, and the Whisper base.en model are optional downloads into a folder selected in Settings. Both use the MIT license; full notices are installed with the pack as whisper-LICENSE and model-LICENSE. Runtime source: https://github.com/ggml-org/whisper.cpp/tree/b5130 . Model conversion: https://huggingface.co/ggerganov/whisper.cpp/tree/5359861c739e955e79d9a303bcbc70fb988958b1 . The pinned per-file hashes are in pcs/local_voice_manifest.json and pcs/local_asset_catalog.json. Recognition is CPU-only and offline; no audio is written to a recording file.

Microsoft Visual C++ Runtime 14.44.35211 x64: msvcp140.dll, vcomp140.dll, vcruntime140.dll and vcruntime140_1.dll are retained in the small core support bundle at pcs/local_voice_support and copied beside the downloaded speech executable. Copyright Microsoft Corporation. The Microsoft license is retained at pcs/local_voice_support/microsoft-runtime-LICENSE.rtf and copied with the pack. Source: https://aka.ms/vs/17/release/vc_redist.x64.exe . These app-local libraries do not install or replace the Windows runtime.

## Offline speech synthesis

The optional Kokoro 1.0 CPU voice uses sherpa-onnx and sherpa-onnx-core 1.13.8 from pinned Windows x64 CPython 3.13 wheels. The exact wheel URLs, SHA-256 hashes, and installed runtime files are pinned in `pcs/local_asset_catalog.json`. These wheels are not installed into the PCS Python environment; their checked files are placed in the selected Kokoro pack under `runtime/`. Their Apache 2.0 license text is retained in `third-party/sherpa-onnx/` and `third-party/sherpa-onnx-core/`. No speech request is sent to those projects.

The sherpa-onnx-core wheel embeds `sherpa_onnx/lib/onnxruntime.dll` (also repeated in the wheel's Scripts data). Its installed Windows version information identifies Microsoft ONNX Runtime 1.28.2. The embedded DLL SHA-256 is `7f66f939a881baf4f46a2216496798edf4a1429878b646d12674aa62f27d8a25`; its upstream MIT `LICENSE` and `ThirdPartyNotices.txt` from the [v1.28.2 source](https://github.com/microsoft/onnxruntime/tree/v1.28.2) are redistributed in `third-party/onnxruntime/`. This is a component of that wheel, not an independently selected PCS wheel.

The optional Kokoro model, voices, lexicons, tokens, and eSpeak data come from the official `kokoro-multi-lang-v1_0.tar.bz2` sherpa-onnx release asset at https://github.com/k2-fsa/sherpa-onnx/releases/download/tts-models/kokoro-multi-lang-v1_0.tar.bz2 . Its 349,906,910-byte archive matched the release API SHA-256 `c5f7e2d2caf082bc1d20fb70334a61d99d20b484500aad32e7cf84c128ea3298`; the 377 installed asset files have individual hashes in `pcs/local_tts_manifest.json` and `pcs/local_asset_catalog.json`. The archive's `LICENSE` and `README.md` install with the selected pack under `model/`. The source Kokoro-82M model card states Apache 2.0: https://huggingface.co/hexgrad/Kokoro-82M . The included `espeak-ng-data` has upstream license context at https://github.com/espeak-ng/espeak-ng/blob/master/COPYING ; that GNU GPL version 3 text is retained at `third-party/espeak-ng/COPYING`. These notices identify upstream components; they do not change the licenses of the optional files.


### Optional KittenTTS 2 CPU and NVIDIA GPU packs

**Powered by KittenML.** PCS offers explicit managed downloads for separate
Kitten CPU/GPU runtimes and model packs, used for local spoken replies with
Meta, Claude, ChatGPT and OpenRouter. These optional files are downloaded to user-selected
folders, not included in the ordinary PCS archives. Manual local environments
remain supported. The fixed catalog records exact versions, file sizes, hashes
and upstream download URLs; downloaded licenses and notices stay with the packs.

The [KittenTTS Python code](https://github.com/KittenML/KittenTTS) identifies
Apache License 2.0. The CPU pack uses the separate
[KittenTTS C++ project](https://github.com/KittenML/kitten-tts-2-cpp), built on
llama.cpp/GGML and CPU LibTorch. Runtime dependencies retain their own license
files. The managed model revision is
`1f00fee525c7b2e30bbe9ca9ba67529734fce9c9`; review its separate
[Stellon Labs Community License](https://huggingface.co/KittenML/kitten-tts-2/blob/1f00fee525c7b2e30bbe9ca9ba67529734fce9c9/LICENSE.md)
before downloading or using it. The GPU model pack also downloads the separate
[Chatterbox decoder](https://huggingface.co/ResembleAI/chatterbox-turbo).
Its pinned upstream model card and license metadata accompany PCS in
[Chatterbox-Turbo-README.md](docs/third-party/Chatterbox-Turbo-README.md), copied
from [revision 749d1c1a46eb10492095d68fbcf55691ccf137cd](https://huggingface.co/ResembleAI/chatterbox-turbo/resolve/749d1c1a46eb10492095d68fbcf55691ccf137cd/README.md).
That exact 9,544-byte notice has SHA-256
`d007d8c2ed2093530d95eee9d623f8977c321f6f361c19dafa07c000375808d7`.
PCS's GPL-3.0-only license does not replace these upstream terms, and
the code's license does not imply an Apache license for the model weights.

The archive's `dict/README.md` identifies its Chinese dictionary files as CppJieba dictionaries. The upstream CppJieba MIT license is copied at `third-party/cppjieba/LICENSE` from https://github.com/yanyiwu/cppjieba/blob/master/LICENSE . The bundle does not identify an exact CppJieba source revision, so this provenance is qualified to the README's identification rather than an asserted commit match.

## Other optional downloads

PCS downloads the files below only when you choose them in Settings; they are not
included in the PCS archives. The exact download URLs, sizes and SHA-256 hashes are
pinned in `pcs/local_asset_catalog.json`. Each is provided under its own publisher's
terms. PCS's GPL-3.0-only license does not apply to them or replace those terms.
The local search pack (Nomic model and llama.cpp CPU runtime), the CPU speech
recognition pack, the Kokoro CPU voice and the KittenTTS 2 packs are described above.

- **Gemma 4 12B local model and its vision projector**
  (`gemma-4-12b-it-qat-q4_0.gguf` and `mmproj-gemma-4-12b-it-qat-q4_0.gguf`): Google's
  GGUF files at repository revision `29d097773436b69ff9feafd636ab4cf873786537`, downloaded
  from https://huggingface.co/google/gemma-4-12B-it-qat-q4_0-gguf . The pack installs no
  license file. See the publisher's terms at
  https://huggingface.co/google/gemma-4-12B-it-qat-q4_0-gguf before downloading or using it.
- **llama.cpp b10964 CUDA 13.3 and Vulkan runtimes** (`llama-b10964-bin-win-cuda-13.3-x64.zip`
  and `llama-b10964-bin-win-vulkan-x64.zip`): official llama.cpp release archives from
  https://github.com/ggml-org/llama.cpp/releases/tag/b10964 , the same project and release
  as the CPU search runtime above, whose MIT license is in
  `third-party/llama-cpp-embedding/LICENSE`. These packs install the archive's
  `LICENSE-LLVM-OpenMP` only.
- **NVIDIA CUDA runtime files for llama.cpp** (`cudart-llama-bin-win-cuda-13.3-x64.zip`,
  providing `cudart64_13.dll`, `cublas64_13.dll` and `cublasLt64_13.dll`): downloaded from
  the same llama.cpp release page and installed with the CUDA runtime above. The pack
  installs no NVIDIA license file. See the publisher's terms at
  https://github.com/ggml-org/llama.cpp/releases/tag/b10964 .
- **Kokoro NVIDIA GPU voice**: the Kokoro model archive described above; the sherpa-onnx
  1.13.8 CUDA 12 / cuDNN 9 wheel from https://huggingface.co/csukuangfj2/sherpa-onnx-wheels
  (revision `4de10716b1043c13380c79f3f12127a6c6429650`); and NVIDIA's
  `nvidia-cuda-runtime-cu12` 12.8.90, `nvidia-cublas-cu12` 12.8.5.5, `nvidia-cufft-cu12`
  11.3.3.83 and `nvidia-cudnn-cu12` 9.16.0.29 wheels from PyPI (files.pythonhosted.org).
  Each wheel's own license file installs with the pack (the NVIDIA ones as
  `runtime/nvidia/<library>/LICENSE.txt`); those files carry the publishers' terms.
- **NVIDIA GPU speech recognition**: whisper.cpp b5130 `whisper-cublas-12.4.0-bin-x64.zip`
  from https://github.com/ggml-org/whisper.cpp/releases/tag/b5130 with the same base.en
  model as the CPU pack. The archive includes NVIDIA CUDA 12.4 libraries (`cudart64_12.dll`,
  `cublas64_12.dll`, `cublasLt64_12.dll`). The whisper.cpp and model notices install as for
  the CPU pack, and NVIDIA's "License Agreement for NVIDIA Software Development Kits" is
  retained at `pcs/local_voice_support/CUDA-12.4-LICENSE.html` and installed with the pack.
