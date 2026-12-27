# AERA models

Files that [AERA](https://aerastudios.de) uses to recognise and understand radio messages offline. They are in the [releases](https://github.com/desuee/aera-models/releases) of this repository.

None of these models and programs was made by AERA. Each one stays under the licence of its authors. The folder [`LICENSES`](LICENSES) has one file for each release with the authors, the sources, all changes and the full licence texts. The people and projects named here are not connected with AERA and do not endorse it.

## Release [`atc-v1`](https://github.com/desuee/aera-models/releases/tag/atc-v1): speech recognition

| File | Comes from | Authors | Licence | Changed by AERA |
|---|---|---|---|---|
| `ggml-atc-medium.en-q5_0.bin` | [Whisper Medium EN Fine-Tuned for ATC](https://huggingface.co/jacktol/whisper-medium.en-fine-tuned-for-ATC) | Jack (jacktol); the model it was trained from: OpenAI | MIT | converted to the ggml format with whisper.cpp 1.7.6 and made smaller (q5_0) |
| `ggml-base.en.bin`<br>`ggml-small.en.bin`<br>`ggml-medium.en-q5_0.bin` | [Whisper](https://github.com/openai/whisper), files of [ggerganov/whisper.cpp](https://huggingface.co/ggerganov/whisper.cpp) | OpenAI; converted by the authors of whisper.cpp | MIT | nothing |

Licence texts: [`LICENSES-atc-v1.txt`](LICENSES/LICENSES-atc-v1.txt)

## Release [`llm-v1`](https://github.com/desuee/aera-models/releases/tag/llm-v1): language models

| File | Comes from | Authors | Licence | Changed by AERA |
|---|---|---|---|---|
| `qwen3-4b-instruct-2507-q4_k_m-00001-of-00002.gguf`<br>`qwen3-4b-instruct-2507-q4_k_m-00002-of-00002.gguf` | [Qwen3-4B-Instruct-2507](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507), file of [Unsloth](https://huggingface.co/unsloth/Qwen3-4B-Instruct-2507-GGUF) | Qwen (Alibaba Cloud); converted by Unsloth | Apache-2.0 | cut into two files |
| `qwen3-1.7b-q4_k_m.gguf` | [Qwen3-1.7B](https://huggingface.co/Qwen/Qwen3-1.7B), file of [Unsloth](https://huggingface.co/unsloth/Qwen3-1.7B-GGUF) | Qwen (Alibaba Cloud); converted by Unsloth | Apache-2.0 | only the file name |
| `qwen2.5-1.5b-instruct-q4_k_m.gguf` | [Qwen2.5-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct), file of [Qwen](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct-GGUF) | Qwen (Alibaba Cloud) | Apache-2.0 | nothing |

Licence texts: [`LICENSES-llm-v1.txt`](LICENSES/LICENSES-llm-v1.txt)

## Release [`llama-win-v1`](https://github.com/desuee/aera-models/releases/tag/llama-win-v1): programs that run the language models

| File | Comes from | Authors | Licence | Changed by AERA |
|---|---|---|---|---|
| `llama-win-cpu-x64.zip`<br>`llama-win-vulkan-x64.zip` | [llama.cpp, build 12588](https://github.com/ggml-org/llama.cpp/releases/tag/b12588) | the ggml authors | MIT | only the file names |
| `libomp.dll` in both archives | [LLVM OpenMP](https://github.com/llvm/llvm-project/tree/main/openmp) | the LLVM project | Apache-2.0 with LLVM exceptions | nothing |
| `llama-connect.exe` in both archives | [llama-connect, build 14](https://github.com/ggml-org/llama-connect/releases/tag/b14) | the ggml authors | MIT | nothing |

Licence texts, also of the libraries inside these programs: [`LICENSES-llama-win-v1.txt`](LICENSES/LICENSES-llama-win-v1.txt)

## For developers

- Never rename or replace a file of a release. The game loads the files from fixed addresses and checks their SHA-256.
- A new or changed file needs its row here and its section in `LICENSES`.
- How the files were made: [`convert.yml`](.github/workflows/convert.yml) (`atc-v1`), [`llm.yml` of 20 November 2026](https://github.com/desuee/aera-models/blob/09b1ab95a40d66f658e062e51a2d4bbcc910c98a/.github/workflows/llm.yml) (`llm-v1`), [`llm.yml`](.github/workflows/llm.yml) (`llama-win-v1`).
