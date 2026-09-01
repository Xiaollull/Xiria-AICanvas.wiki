# Quantization support

The recommended-model catalog lists what publishers ship. That is not the same list as what this
runtime can load. This page is the difference between the two.

## The rule behind the table

There is no quantized linear operator in this runtime. Every weight is expanded to the compute
dtype while the model is being built, because the Diffusers modules it constructs take ordinary
dense tensors. So a format is supported exactly when the loader can **reconstruct the original
matrix** from what the file stores.

That splits every published quantization into two kinds:

- **Scalar-scaled** — the file stores one value per weight plus a scale. Multiply and you have the
  matrix back. `float8_e4m3fn`, `float8_e5m2` and every GGUF block layout are this kind.
- **Packed** — the file stores several weights per byte in a vendor layout, so the stored tensor is
  not the layer's matrix at all. `nvfp4`, `int4` (including ConvRot), `int8` and `mxfp8` are this
  kind, and the loader refuses them by name rather than loading something quietly wrong.

## Safetensors

| Format | Loads | Notes |
| --- | --- | --- |
| `bf16`, `fp16`, `fp32` | Yes | The plain case. |
| `float8_e4m3fn` | Yes | Scaled fp8. Expanded per tensor, so there is no float32 peak. |
| `float8_e5m2` | Yes | Same path. |
| `nvfp4` | **No** | Packed, two weights per byte. |
| `int4`, `int4-ConvRot` | **No** | Packed. |
| `int8` | **No** | Packed. |
| `mxfp8` | **No** | Packed. |

A mixed file counts as unsupported if *any* layer uses a packed format. The refusal names the
format:

```
… is quantised as 'nvfp4', which stores packed weights this loader cannot expand
```

### The FLUX.2 text encoder is the trap

The published `qwen_3_8b_fp8mixed.safetensors` is not uniformly fp8. Verified against the
byte-exact pinned file: **935 tensors, 141 layers `float8_e4m3fn` and 85 layers `nvfp4`**. Those 85
layers make the whole file unloadable here, so FLUX.2 needs `qwen_3_8b.safetensors` at BF16
(16.4 GB) instead. The catalog and both manuals now say so; earlier versions recommended the fp8
file.

## GGUF

GGUF is read for the **diffusion-model slot only**, on FLUX.1, FLUX.2 and Krea 2. Text encoders and
VAEs stay `.safetensors`: a GGUF text encoder is named in llama.cpp's key space rather than the
checkpoint's, and this program does not translate between the two.

| Family | Layouts |
| --- | --- |
| Plain | `F16`, `BF16`, `F32` |
| Legacy blocks | `Q4_0`, `Q4_1`, `Q5_0`, `Q5_1`, `Q8_0` |
| K-quants | `Q2_K`, `Q3_K`, `Q4_K`, `Q5_K`, `Q6_K` |
| IQ | `IQ4_NL`, `IQ4_XS` |

Container versions 2 and 3 are read. A file using any other block layout is left out of the picker
instead of being offered and then refused at load — the JavaScript side that builds the picker and
the Python side that loads the file pin the same supported-type set, so the two cannot drift.

The reader is hand-written on torch and numpy. It does not use the `gguf` PyPI package, so GGUF
support adds no dependency and does not trigger the updater's environment-repair path.

### What a quantized file actually buys

Disk and download, not VRAM. A Q4_K FLUX.2 build is 5.32 GiB on disk and **16.91 GiB once loaded**,
because it is expanded to the compute dtype like every other format. The budget is computed from
tensor shapes rather than file size, so the memory mode admits it correctly — sizing from the file
would have under-estimated that model by a factor of three.

VRAM is bought by the [memory mode](https://xiaollull.github.io/Xiria-AICanvas/runtime.html#memory)
and block-level offload.

## If you want a packed format supported

It is a second format implementation, not a configuration change: the unpacking, the scale layout
and the block geometry all have to be written and tested against a reference. Open an issue naming
the exact file and publisher rather than the format alone, since "int4" means different things in
different repositories.
