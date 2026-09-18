# Troubleshooting

Every failure below is one the program reports deliberately. When something goes wrong, look in
`logs/` first: setup and startup write a diagnostic record there — including the Node version,
platform and architecture — before they exit.

## Setup

### Setup cannot find Python

Setup looks for Python 3.10–3.13 using native platform conventions. When it finds none, it installs
a pinned `uv` release under `.cache/tools/uv/` against a mandatory per-platform SHA-256, then
installs managed Python 3.12 under the same cache. It never installs into system Python and never
modifies a global pip configuration, so an unusable system Python is not a blocker.

### A download stalls or the route is unreachable

Setup benchmarks the official, Aliyun and Tsinghua routes before each download item and fails over
automatically. To pin one route, use `--source=official`, `--source=aliyun` or `--source=tsinghua`;
an explicit source keeps that route first and falls back to official only on failure.

If your network needs a proxy, setup will **not** find it on its own — it is direct-by-default and
clears inherited proxy variables in its own process. Pass `--use-proxy` or set
`XIRAI_USE_PROXY=1`. An opted-in proxy that is unavailable is reported as an error; setup never
silently retries the request directly, because a silent fallback would hide a misconfigured proxy
until something worse depended on it.

### Setup was interrupted

Choose **Continue setup from checkpoint**. It reuses the cached driver, PyTorch and CUDA-runtime
selection, resumes each incomplete HTTP Range segment in `.cache/downloads` from its saved byte
offset, and skips verified steps. Do not pass `--refresh-selection` unless you actually want CUDA
and PyTorch chosen again — it throws away that cached selection.

### The CUDA check fails after install

Manual mode's **auto-repair** retries the next-best compatible PyTorch/CUDA combination without
reopening the wizard. Without auto-repair, rerun the wizard and pick a lower CUDA runtime.

### It picked an older CUDA than my GPU supports

That is deliberate. Selection is bounded by the **driver's** reported compatibility ceiling, not by
what the silicon can run: a GPU capable of a CUDA 12.8 build still receives `cu126` when its current
driver reports 12.6. Update the NVIDIA driver if you want a newer runtime. Setup never installs or
modifies a driver, and never installs a CUDA Toolkit.

### xformers disappeared after setup

It is installed without dependencies so it cannot replace the exact selected PyTorch version, and it
is removed automatically when the import compatibility check fails. This is the safe outcome —
PyTorch SDPA is used instead. `--without-xformers` skips the attempt entirely.

## Startup

### Startup fails and points back at Setup-XirAI

The start launcher never installs or changes anything. If the setup marker, Python environment,
Python dependencies, Node dependencies or build tools are missing, it prints the reason, writes a
startup-failure record to `logs/`, and tells you to run `Setup-XirAI` or `npm run setup`. Read the
printed reason: it names which of those five is missing.

### The browser opens `/config` instead of the app

The main application and its APIs stay locked until setup and build verification have both passed.
This is the normal first-run state, not a fault. Finish the wizard and use **Restart and enter the
main page**.

### The service restarted itself, or stopped after several crashes

Since 1.1.0 the launcher brings the service back after a crash, because whoever is using it is often
on another device. Five crashes inside one minute mean a fault that restarting will not fix — a
broken install, a port that never frees — so the launcher stops there and leaves the error on screen.
Read the last error above the stop message rather than restarting again. Ctrl-C and a service
manager's `SIGTERM` are stops you asked for, and are never undone.

### Port 7709 is already in use

`Start-XirAI` cleans existing XiriaCanvas AI processes first and stops if it cannot. Another
program holding 7709 is a different case — change `WEB_PORT` in `.env`. The inference backend on
`127.0.0.1:8718` is loopback-only and is reached through the web proxy.

## Models

### A model I downloaded does not appear in the picker

Files are classified by the tensors they contain, not by filename, so renaming will not help and is
not needed. Check that the file is under the right root (`diffusion_models`, `text_encoders`, `vae`,
`checkpoints/...`) and that its format is one the runtime reads — see
[Quantization support](Quantization-support). A GGUF using an unsupported block layout is hidden on
purpose rather than offered and then refused.

Moving or renaming a *selected* model changes its root-relative ID. Refresh and reselect it.

### "is quantised as '…', which stores packed weights this loader cannot expand"

The file uses a packed format. The most common case by far is the FLUX.2 fp8 text encoder, 85 of
whose layers are `nvfp4`; take the BF16 encoder instead. Full table in
[Quantization support](Quantization-support).

### "is not a readable GGUF file"

The container header failed validation: a bad magic, an unsupported container version, a malformed
metadata or tensor record, or a truncated file. A related message, *ends inside tensor …*, means the
tensor data section is shorter than the header claims — almost always an incomplete download. Redo
the download; the downloader resumes from `.part` files.

### Generation runs out of VRAM

Auto mode budgets from tensor shapes and reserves OS headroom before the first load, and Anima
replays a chunk with one-block group offload if it hits a real CUDA OOM. SD and Illustrious choose
where the UNet lives at the start of every sampling stage from the memory free at that moment, and
step one placement down and replay from the same noise if a stage still runs out — the console's
`Residency ·` lines show each move. If a model still does not fit, force
`XIRAI_MEMORY_MODE=low_vram`, or raise `XIRAI_RESERVE_VRAM_GB` if something else on the machine is
competing for the card.

### Generation is far slower than expected on Windows, but never fails

Windows does not report a full card: it lends the process shared system memory and carries on over
PCIe, several times slower. Since 1.1.0 SD and Illustrious cap their allocation while sampling so
this cannot happen to them. On other engines, or with another program holding VRAM, check the
dedicated and shared GPU memory graphs in Task Manager while a job runs; shared memory climbing
during sampling is the sign. Close the other program or raise `XIRAI_RESERVE_VRAM_GB`.

### The same seed draws a slightly different picture after updating to 1.1.0

Expected for SD and Illustrious jobs with LoRAs. 1.1.0 folds LoRAs into the model's weights once, as
ComfyUI does, instead of applying them at every step; the arithmetic differs slightly, so a fixed
seed lands on a slightly different picture. It is not a quality change, and from then on the same
seed reproduces exactly — across restarts too.

A quantized file will not help here. Every format is expanded to the compute dtype at load, so a
Q4_K download is a smaller file and the same model in memory.

## Updates

### The update check says "already up to date" when a release exists

The check fails closed. It enables an archive route only after the release publishes both the exact
`XirAI-<version>.7z` and its exact uploaded `XirAI-<version>.7z.sha256`, with the sidecar validated
first and the API digest cross-checked when present. A draft, prerelease, ambiguous or
incorrectly-named release is deliberately not offered. A repository with no published release at all
also reads as up to date rather than as an error.

### An update archive was refused

An update must carry the same Node dependencies as the installed environment. Replacing
`node_modules` under a running process is not safe on Windows, so a version that changes them is
delivered as a full package to install fresh rather than as an update. A changed
`backend/requirements.txt` is fine — the files are replaced and the Python environment is repaired
automatically afterwards.

### An update failed halfway

It rolled back. Managed files are backed up outside the project before replacement, and copy
failures, Python validation failures and production build failures all restore the previous state.
`models`, `outputs`, `logs`, `.env`, `.venv`, `node_modules`, `state-cache`, `.cache`, installed
`plugins` and your own `models/model-paths.json` are never touched by an update in the first place.

## Plugins

A plugin listed in **Settings → 插件扩展** does nothing. That is the contract: this version
discovers and validates `plugin.json`, records an enable/disable preference, and executes nothing.
The switch is not an execution grant. `/plugins/*` returns `404` on both the dev and preview
servers.
