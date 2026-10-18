# XiriaCanvas AI Wiki

> The operations companion to the XiriaCanvas AI manual: failure recovery, runtime support
> boundaries, development checks, and the release process.

**[Open the manual](https://xiaollull.github.io/Xiria-AICanvas/)** ·
**[中文手册](https://xiaollull.github.io/Xiria-AICanvas/zh/)** ·
[Download a release](https://github.com/Xiaollull/Xiria-AICanvas/releases) ·
[Report an issue](https://github.com/Xiaollull/Xiria-AICanvas/issues)

---

## Choose a route

| I need to... | Start here |
| --- | --- |
| Install, add models, or generate an image | **[User manual](https://xiaollull.github.io/Xiria-AICanvas/)** |
| Understand a setup, startup, model-loading, or update failure | **[Troubleshooting](Troubleshooting)** |
| Check whether a weight format can load | **[Quantization support](Quantization-support)** |
| Build, test, or contribute to the project | **[Development and CI](Development-and-CI)** |
| Tag, package, or publish a version | **[Release process](Release-process)** |

The Pages site is the user manual. This Wiki begins where the normal workflow stops: a failure
needs diagnosis, a model format needs an exact support answer, or a maintainer needs the project's
verification and release contract.

## Manual map

| Area | Covers |
| --- | --- |
| **[Installation](https://xiaollull.github.io/Xiria-AICanvas/setup.html)** | Requirements, automatic PyTorch selection, networking, and the visual setup wizard |
| **[Models](https://xiaollull.github.io/Xiria-AICanvas/models.html)** | Project directories, recommended downloads, the seven engines' files (SD, iL, Anima, FLUX.1, FLUX.2, Krea 2, MOSS), formats, and quantization |
| **[Generating images](https://xiaollull.github.io/Xiria-AICanvas/usage.html)** | Prompts, MOSS coordinate layouts, guidance, samplers, batches, XYZ comparison, the post-processing chain, and the image workspace |
| **[Runtime and updates](https://xiaollull.github.io/Xiria-AICanvas/runtime.html)** | VRAM modes, configuration, update safety, and rollback |

## Report a problem

Before opening an [issue](https://github.com/Xiaollull/Xiria-AICanvas/issues), collect:

1. Operating system and architecture.
2. GPU model and NVIDIA driver version.
3. XirAI version from **Settings → About**.
4. The relevant diagnostic file from `logs/`.
5. The exact action that failed and whether it fails again after a clean restart.

Setup and startup failures write a diagnostic record before exiting. That file is usually the
fastest route to the cause.

> **Keep secrets out of reports.** Never attach model weights, `.env`, provider tokens, private
> download URLs, or unrelated files from the project directory. Review every log before uploading
> it to a public issue.
