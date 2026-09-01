# XiriaCanvas AI wiki

This wiki holds the material that is **not** part of the user manual: what to do when something
fails, what the runtime actually accepts, and how the project is built and released.

The manual itself lives on GitHub Pages:

- **[Documentation site](https://xiaollull.github.io/Xiria-AICanvas/)** — [中文](https://xiaollull.github.io/Xiria-AICanvas/zh/)
- [Installation](https://xiaollull.github.io/Xiria-AICanvas/setup.html)
- [Models](https://xiaollull.github.io/Xiria-AICanvas/models.html)
- [Generating images](https://xiaollull.github.io/Xiria-AICanvas/usage.html)
- [Runtime & updates](https://xiaollull.github.io/Xiria-AICanvas/runtime.html)

## Pages here

| Page | What it answers |
| --- | --- |
| [Troubleshooting](Troubleshooting) | Setup, startup, model-loading and update failures, and what each one means. |
| [Quantization support](Quantization-support) | Which weight formats load, which are refused, and why. |
| [Development and CI](Development-and-CI) | Local commands, the test suites, and what the GitHub workflows do and do not cover. |
| [Release process](Release-process) | How a version is tagged, verified, packaged and published. |

## Reporting a problem

Open an [issue](https://github.com/Xiaollull/Xiria-AICanvas/issues) with the operating system,
the GPU and driver version, the XirAI version from **Settings → About**, and the relevant part of
`logs/`. Setup and startup failures write a diagnostic record there before exiting, and that record
is usually the fastest route to the cause.

Never attach model weights, `.env`, or a provider token to an issue.
