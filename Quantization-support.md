# Quantization support

The recommended-model catalog lists what publishers ship. That is not the same list as what this
runtime can load, and "loads" is not the same as "stays small in memory". This page answers both,
per engine, for 1.4.0. The manual's [quantization section](https://xiaollull.github.io/Xiria-AICanvas/models.html#quantization)
is the longer explanation.

## How a quantized file is read

Each of ComfyUI's quantized layouts is read the way ComfyUI reads it: the per-layer `comfy_quant`
marker or the `_quantization_metadata` header table, the scales stored beside the weight, and
whether the weight was rotated (ConvRot) before it was quantized. The arithmetic is ported from
ComfyUI and the comfy-kitchen version it pins rather than re-derived. **comfy-kitchen itself is never
installed by this program**; an installed copy is used, otherwise built-in Triton kernels (SM 8.0+)
or a PyTorch port run. `XIRAI_QUANT_TRITON=0` turns the Triton kernels off.

What happens next depends on the engine, because it depends on whether the engine has a linear op
that can take the stored weight:

- **Kept** — the weight stays in its stored type and the scale is applied inside the linear (an
  integer matmul for INT8). The file's size is its size in memory.
- **Expanded** — the scale is folded in at load and the layer becomes an ordinary compute-dtype
  matrix. The file is a smaller download, not a smaller model.

## Safetensors

| Layout | Krea 2 | FLUX.1 / FLUX.2 / Anima | MOSS |
| --- | --- | --- | --- |
| `bf16`, `fp16`, `fp32` | Yes | Yes | Yes |
| FP8 (`float8_e4m3fn`, `float8_e5m2`) | Kept | Expanded | Kept (scaled, or unscaled and cast per use) |
| ConvRot INT8 (`int8_tensorwise` + `convrot`) | Kept, W8A8 | Rotation undone, expanded | Kept, W8A8; the text encoder's INT8 embedding table is dequantized only for the rows a prompt uses |
| INT8 (`int8_tensorwise`, per tensor or per row) | Kept, W8A8 | Expanded | Kept, W8A8 |
| ConvRot W4A4 INT4 (`convrot_w4a4`) | Kept packed | Rotation undone, expanded | **Refused** |
| MXFP8 | Kept | Expanded | **Refused** |
| NVFP4 | Kept packed | Expanded | **Refused** |
| ConvRot W4A8 (`asym_w4a8_int8`), SVDQuant, ComfyUI-INT8-Fast's format-less marker | **Refused** | **Refused** | **Refused** |

Native kernels: the INT8 paths use INT8 tensor cores (SM 7.5+); MXFP8 and NVFP4 need SM 10.0+
(MXFP8 also PyTorch 2.10+), and below that they are dequantized per layer, as ComfyUI does.

A layer marked `full_precision_matrix_mult`, or one a LoRA patches, is dequantized and multiplied at
full precision instead — ComfyUI's own rule. The adapter rides beside the stored weight rather than
being fused into it, so a kept layer keeps its storage, but its matmul costs the full-precision
price: on MOSS INT8 a LoRA roughly doubles the time of a step.

MOSS reads fewer layouts than the other engines on purpose: support elsewhere is not MOSS
validation. Its INT8 files carry an INT8-attention marker; without comfy-kitchen, attention runs on
PyTorch SDPA, which is what ComfyUI does when that kernel is missing.

A refusal names the layout and the layer rather than loading something quietly wrong.

### Real numbers

- Krea 2: an fp8 diffusion model occupies about 12 GB instead of the 24 GB it expands to, and an
  NVFP4 one about 7 GB. On an RTX 4060 a ConvRot INT8 block takes 17 ms against 40 ms at BF16.
- MOSS: the SFT ConvRot INT8 diffusion model stays about 5 GB; on a 24 GB RTX 3090 1024×1024 at
  50 steps takes 66 s once loaded.
- FLUX.2's published `qwen_3_8b_fp8mixed.safetensors` stores 141 layers as fp8 and 85 as `nvfp4`.
  Since 1.2.2 it loads (both kinds are decoded as ComfyUI decodes them and expanded), so it is a
  real choice; the BF16 file stays the full-precision reference.

## GGUF

GGUF is read for **every component of FLUX.1, FLUX.2 and Krea 2** — diffusion model, text encoder
and VAE. Anima and MOSS read `.safetensors` only.

A GGUF diffusion model or VAE keeps the checkpoint's own tensor names, as ComfyUI-GGUF writes them.
Text encoders are mostly published by llama.cpp, which renames every tensor; these architectures
are renamed back and must match what the file declares:

| llama.cpp architecture | Read as | Engine |
| --- | --- | --- |
| `t5encoder` | T5-XXL | FLUX.1 |
| `qwen3` | Qwen3 4B / 8B | FLUX.2 [klein] |
| `qwen3vl` | Qwen3-VL-4B's language half (no `mmproj` needed) | Krea 2 |
| `llama` (Mistral) | **Refused**: llama.cpp permutes its query/key rows and the file has no Tekken tokenizer | — |

| Family | Layouts |
| --- | --- |
| Plain | `F16`, `BF16`, `F32` |
| Legacy blocks | `Q4_0`, `Q4_1`, `Q5_0`, `Q5_1`, `Q8_0` |
| K-quants | `Q2_K`, `Q3_K`, `Q4_K`, `Q5_K`, `Q6_K` |
| IQ | `IQ4_NL`, `IQ4_XS` |

Container versions 2 and 3 are read. A file using any other block layout is left out of the picker
instead of being offered and then refused at load — the JavaScript side that builds the picker and
the Python side that loads the file pin the same supported set, so the two cannot drift.

**GGUF is always expanded.** A block format has no compute-time form to keep, so a Q4_K FLUX.2
build is 5.32 GiB on disk and 16.91 GiB once loaded. The budget is computed from tensor shapes and
stored types rather than file size, so the memory mode admits it correctly. VRAM there is bought by
the [memory mode](https://xiaollull.github.io/Xiria-AICanvas/runtime.html#memory) and block-level
offload, not by the file format.

The GGUF reader is hand-written on torch and numpy. It does not use the `gguf` PyPI package, so it
adds no dependency.

## If you want another format supported

It is a second format implementation, not a configuration change: the unpacking, the scale layout
and the block geometry all have to be written and tested against a reference. Open an issue naming
the exact file and publisher rather than the format alone, since "int4" means different things in
different repositories.
