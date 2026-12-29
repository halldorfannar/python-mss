---
orphan: true
---

# Proposal: GPU-Resident Cross-Platform Screen Capture Library (Rust + Python)

## 1. Motivation

Deep learning researchers, real-time computer vision developers, and vision-agent builders commonly capture live
displays or application windows in Python and feed frames straight into GPU models (PyTorch, CuPy, JAX, MLX, TensorRT,
ONNX Runtime).

Traditional screenshot libraries copy every frame over a costly round-trip:

```text
Compositor / GPU VRAM ──(GPU→CPU readback)──▶ System RAM ──(CPU→GPU upload)──▶ ML Tensor in VRAM
```

At 1440p–4K and 60–240 Hz, this burns PCIe bandwidth, stalls CPU/GPU synchronization, and leaves significant latency
("pixel age") on the table.

Attempting to bolt GPU-resident streaming capture onto a pure-Python `ctypes` screenshot library breaks both worlds:
- The simple screenshot library loses its zero-dependency, 3-line ergonomics.
- Pure-Python `ctypes` is a fragile substrate for WinRT/COM callbacks, Direct3D 11/12 compute passes, PipeWire DMA-BUF
  modifier negotiation, Vulkan/EGL interop, Metal command buffers, and GPU fence synchronization.

This proposal outlines a **separate, purpose-built Rust crate with Python bindings (`PyO3`)** designed from day one
around **GPU-resident capture, fused GPU preprocessing, and zero-copy tensor export via DLPack**.

Equally important: more desktop, media, systems, and ML inference software (`candle`, `burn`, `ort`, native recorders,
computer-use runtimes) is moving directly to **Rust**. Designing the core as a clean, standalone crate on `crates.io`
(with zero Python dependency) serves that growing Rust ecosystem natively while the thin `PyO3` layer serves Python ML
researchers from the exact same engine.

---

## 2. Ecosystem Landscape (Late 2026)

Several projects tackle parts of this problem, mostly using Rust + `PyO3`, yet **no library currently provides
cross-platform, GPU-resident, framework-agnostic DLPack screen capture for Python**:

| Project | Stack | Platforms | GPU-Resident Tensor Output | Key Limitations |
|---|---|---|---|---|
| **RapidShot** (`rapidshot` + `rapidshot-native`) | Python + Rust (`abi3`) | Windows | **Yes** — D3D12 compute → CUDA (`to_torch`, `to_cupy`, `to_dlpack`) + Optimus cross-adapter transfer | Windows-only; very young project. Best architectural reference for the Windows GPU pipeline. |
| **wc-cuda** / **WindowsCaptureGPU** | Rust (`PyO3`) over `windows-capture` | Windows | **Yes** — WGC → PyTorch CUDA / ROCm / XPU tensors | Windows-only; tightly coupled to PyTorch instead of generic DLPack; experimental. |
| **windows-capture** | Rust + `PyO3` | Windows | Rust crate exposes `ID3D11Texture2D`; Python bindings return CPU buffers | Windows-only; callback-driven Python API; no GPU tensor export in Python. |
| **DXcam** / **BetterCam** / **DXCam-CPP** | Python + Cython / C++ | Windows | Mostly CPU NumPy; forks lack general D3D12→CUDA zero-copy & Optimus support | Windows-only. |
| **pixelflux** (Selkies) | Rust + `PyO3` | Linux (X11 + Wayland) | **Yes** — Wayland DMA-BUF, X11 DRI3+GBM & NvFBC → NVENC/VA-API | Linux-only; built for video encoding, not ML tensor export. |
| **macss** | Native ScreenCaptureKit | macOS (Apple Silicon) | Unified-memory zero-copy NumPy | macOS-only; no Metal DLPack export. |
| **streamlib** | Rust + Python | Linux + macOS | **Yes** — `torch.from_dlpack(frame)` on CUDA & Metal (`IOSurface`) | General streaming runtime with custom shaders; not a focused screen-capture library; no Windows GPU capture focus. |
| **scap** / **xcap** / **pinray** / **maa-capture** | Rust / C ABI | Win / Linux / macOS | **No** — CPU buffers only | Hide underlying GPU handles (`ID3D11Texture2D`, DMA-BUF, `IOSurface`). |

**The gap:** A focused, MIT/Apache-licensed **Rust crate (`crates.io`) + Python package (`PyPI`, prebuilt `abi3`
wheels)** that captures monitors and windows natively on **Windows, Linux, and macOS**, keeps frames in VRAM, and hands
them zero-copy to both Rust (`candle`, `cudarc`, `burn`, `ort`) and Python (`PyTorch`, `CuPy`, `JAX`, `MLX`) via
**DLPack**.

### Existing Rust Building-Block Crates (Reuse vs. Build)

While no single Rust crate solves cross-platform GPU-resident ML capture end-to-end (`xcap` 4.0M downloads, `scap` 100K,
and `pinray` 3.3K are CPU-buffer libraries; `media-pp` is an FFmpeg media pipeline; `istmo-screen-capture` is an early
framework plugin), **mature, battle-tested building-block crates already cover the hardest OS and ABI layers**:

| Layer | Existing Crates (Late 2026) | Reuse Value |
|---|---|---|
| **Windows capture** | `windows-capture` (4.4M downloads, WGC + DXGI, exposes raw `ID3D11Texture2D`), `windows` (`windows-rs`) | High — reuse `windows-rs` directly (and evaluate `windows-capture` for WGC/DXGI boilerplate). |
| **macOS capture** | `screencapturekit` (`doom-fish/screencapturekit-rs`, 4.7M downloads, MIT/Apache-2.0) | Very high — safe, leak-tested bindings with zero-copy `IOSurface` → Metal (`MTLTexture`) and system picker built in. |
| **Linux capture** | `pipewire`, `ashpd` (xdg-desktop-portal), `ash` (Vulkan `VK_EXT_external_memory_dma_buf`), `libwayshot` (458K, wlroots DMA-BUF) | High — standard Rust Linux desktop & Vulkan stack. |
| **CUDA Driver API** | `cudarc` (14.8M downloads, MIT/Apache-2.0) | Very high — supports dynamic `nvcuda.dll` / `libcuda.so.1` loading with no compile-time CUDA Toolkit requirement. |
| **DLPack + PyO3 glue** | `dlpark` (2.2M downloads, Apache-2.0 — supports `cudarc`, `candle-core`, `ndarray`, `pyo3`, DLPack 1.x), `dlpack-rs` (Kornia, Apache-2.0) | Very high — eliminates hand-rolling DLPack C-ABI structs and capsule deleters, and plugs directly into Rust's `candle` + Python's `PyO3`. |
| **Cross-API GPU import reference** | `wgpu-external-frame` | Useful reference/option for importing Windows shared handles, Linux DMA-BUF, and macOS `IOSurface` into `wgpu`. |

---

## 3. Architectural Principles

1. **First-class Rust crate + thin `PyO3` Python bindings (`maturin`, `abi3` wheels):**
   - `capture-core` is a standalone, idiomatic Rust crate published to `crates.io` with **zero Python dependency**,
     exposing GPU frames directly to Rust consumers (`cudarc`, `candle`, `burn`, `ort`, `wgpu`, or raw platform handles).
   - Python users run `pip install <pkg>` with **no Rust compiler, no C++ toolchain, and no CUDA Toolkit** required.
   - One `abi3` wheel per OS/arch covers Python 3.10+.
   - All capture threads, COM/WinRT callbacks, PipeWire loops, and GPU fences run outside the Python GIL.
2. **Zero mandatory ML framework dependencies:**
   - Do **not** depend on PyTorch, CuPy, JAX, OpenCV, or NumPy at install time.
   - Dynamically load the GPU compute driver at runtime (`nvcuda.dll` / `libcuda.so.1`, plus Metal framework on macOS).
   - Export standard protocols:
     - **DLPack (`__dlpack__` / `__dlpack_device__`)** — zero-copy into PyTorch, CuPy, JAX, MLX, TensorRT, ONNX Runtime.
     - **`__cuda_array_interface__`** — zero-copy into Numba and older CUDA consumers.
     - **Python Buffer Protocol (`__array_interface__`)** — explicit CPU readback via `frame.cpu()` for NumPy/PIL/OpenCV.
3. **Turn the mandatory GPU de-tile pass into fused ML preprocessing:**
   - Captured surfaces (DXGI/WGC textures, Linux PipeWire DMA-BUFs) are stored in **tiled/swizzled** GPU memory,
     whereas DLPack and ML frameworks require **linear strided** memory.
   - Rather than doing a plain GPU blit followed by separate PyTorch crop/resize/transpose/cast kernels, execute a
     **single lightweight GPU compute shader** (D3D12 / Vulkan / Metal) that performs:
     - Region crop
     - Bilinear/area resize (optional, e.g., `(640, 640)` or `(224, 224)`)
     - Color conversion (`BGRA` → `RGB` / `BGR` / `RGBA` / `NV12`)
     - Layout conversion (`HWC` → `CHW` / `NCHW`)
     - Dtype conversion + normalization (`uint8` → `float16` / `bfloat16` / `float32`, optional mean/std)
   - Result: model-ready tensor in VRAM in **one GPU dispatch**, never touching CPU RAM.
4. **Safe frame lifetimes by construction:**
   - A ring buffer that silently overwrites a GPU buffer while PyTorch's CUDA stream is still executing inference on it
     is the #1 source of subtle bugs in GPU capture code.
   - Each exported DLPack capsule holds a reference to its pooled GPU slot; the slot is only returned to the capture
     pool once the consumer releases the tensor (and GPU synchronization fences/events complete).

---

## 4. Python API Design (Two Layers)

Offer a **high-level ML-friendly API** that handles lifetimes, synchronization, and preprocessing safely by default,
backed by an **explicit low-level API** for custom pipelines.

### Layer 1: High-level ML stream (~5 lines)

```python
import torch
import <pkg>  # working name, e.g. gpuscreen / framecap

with <pkg>.open_stream(
    source=<pkg>.primary_monitor(),
    size=(640, 640),
    channels="RGB",
    layout="CHW",
    dtype="float16",
    normalize=True,
    device="auto",  # CUDA on Win/Linux, Metal on Apple Silicon, CPU fallback
) as stream:
    for frame in stream:
        x = torch.from_dlpack(frame)  # zero-copy GPU tensor, model-ready
        pred = model(x.unsqueeze(0))
```

Key ergonomics:
- `frame` stays pinned in the GPU pool for the lifetime of both `frame` and any DLPack tensor created from it.
- Explicit CPU opt-in makes readbacks intentional and visible: `arr = frame.cpu()` (returns a NumPy-compatible buffer).
- Built-in diagnostics: `<pkg>.diagnose()` reports active capture backend, capture GPU vs compute GPU (detecting hybrid
  Optimus setups), and whether zero-copy interop is active.

### Layer 2: Explicit control (sources, pickers, single grabs, low-level frames)

```python
# Source discovery
monitors = <pkg>.list_monitors()
windows = <pkg>.list_windows()
win = <pkg>.find_window(title="Simulator")

# System picker (required on Wayland portals; also supported on WGC & ScreenCaptureKit)
source = <pkg>.pick_source(target="window")  # returns None if user cancels

# Explicit capture session
with <pkg>.Capture(
    source=win,
    backend="auto",        # "dxgi", "wgc", "pipewire", "x11-dri3", "nvfbc", "sck"
    cursor=False,
    border=False,          # disable WGC yellow border where supported
    window_area="client",  # "client" or "full"
    buffer_count=3,
) as cap:
    frame = cap.grab(timeout=1.0)  # waits for a frame or raises CaptureTimeoutError
    print(frame.timestamp_ns, frame.shape, frame.dirty_rects)
    tensor = torch.from_dlpack(frame)
```

---

## 5. Platform Backend Architecture

Build and ship in **three vertical slices** rather than blocking v0.1 on all platforms simultaneously.

### Slice 1: Windows (Priority 1 — covers the majority of desktop DL/RL/agent workloads)

- **Capture backends (via `windows-rs`):**
  - **DXGI Desktop Duplication** (`IDXGIOutputDuplication`): lowest latency for full monitors and exclusive-fullscreen
    Direct3D apps; exposes dirty/move rects.
  - **Windows.Graphics.Capture (WGC)** (`Direct3D11CaptureFramePool`): captures individual windows (including occluded
    and hardware-accelerated windows), supports border suppression and cursor toggle, and serves as monitor fallback.
- **GPU pipeline & CUDA interop:**
  1. Capture lands as an `ID3D11Texture2D` (or shared D3D12 resource).
  2. Single D3D12 compute dispatch crops/resizes/converts to linear tensor in a shared `ID3D12Resource` exported via a
     Win32 shared NT handle (`ID3D12Device::CreateSharedHandle`), paired with a shared `ID3D12Fence`.
  3. Import into CUDA via `cuImportExternalMemory` (`CU_EXTERNAL_MEMORY_HANDLE_TYPE_D3D12_RESOURCE`) and
     `cuImportExternalSemaphore` (`CU_EXTERNAL_SEMAPHORE_HANDLE_TYPE_D3D12_FENCE`) using dynamically loaded
     `nvcuda.dll`.
  4. Export mapped `CUdeviceptr` as a DLPack `kDLCUDA` tensor (and `__cuda_array_interface__`).
- **Hybrid GPU (Optimus) laptops:**
  - Compare the capture adapter LUID against the CUDA device LUID.
  - When they differ (e.g., Intel/AMD iGPU drives the laptop panel while an NVIDIA dGPU runs CUDA), **run the compute
    shader on the capture GPU first** to shrink a 16–32 MB raw BGRA frame down to a ~1–3 MB FP16 model tensor, then
    transfer only the compact tensor across adapters with explicit fence handshaking.
  - Expose this behavior clearly via `diagnose()` and optional policy (`cross_adapter="auto" | "error"`).

### Slice 2: Linux

- **Capture backends:**
  - **Wayland:** `xdg-desktop-portal` (`ashpd`) + PipeWire (`pipewire-rs`) negotiating `SPA_DATA_DmaBuf` with explicit
    DRM format modifiers (falling back to PipeWire MemFd/SHM when DMA-BUF is unavailable).
  - **X11:**
    - **DRI3 + GBM** (server blits root/window pixmap into a GBM-allocated DMA-BUF on the render node), or
    - **NVIDIA NvFBC** where supported on NVIDIA X11 sessions,
    - **XShm** fallback for headless/software sessions.
- **GPU pipeline & CUDA interop:**
  1. Import DMA-BUF fd(s) + DRM modifiers into Vulkan (`ash`, `VK_EXT_external_memory_dma_buf`).
  2. Run a Vulkan compute pass to de-tile and preprocess into an exportable linear `VkBuffer`
     (`VK_EXTERNAL_MEMORY_HANDLE_TYPE_OPAQUE_FD_BIT` or `DMA_BUF_BIT_EXT`), synchronized via an exportable Vulkan
     semaphore (`VK_EXTERNAL_SEMAPHORE_HANDLE_TYPE_OPAQUE_FD_BIT`).
  3. Import into CUDA via `cuImportExternalMemory` + `cuImportExternalSemaphore` (`libcuda.so.1`) and export as DLPack
     `kDLCUDA`.

### Slice 3: macOS (Apple Silicon)

- **Capture backend:**
  - **ScreenCaptureKit** (via `objc2` / `screencapturekit` bindings), delivering `CMSampleBuffer` backed by an
    `IOSurface`.
- **GPU pipeline & Metal interop:**
  1. Bind the `IOSurface` directly as a Metal texture (`MTLDevice.newTextureWithDescriptor:iosurface:plane:`) over
     Unified Memory (zero copy).
  2. Run a Metal compute kernel to crop/resize/convert into a linear `MTLBuffer`.
  3. Export via **Metal DLPack (`kDLMetal`)**, consumed zero-copy by PyTorch MPS (2.9+/2.10+) and MLX (0.32+), and via
     direct CPU pointer mapping for NumPy on Unified Memory.

---

## 6. Key Engineering Risks and Mitigations

| Risk | Mitigation |
|---|---|
| **GPU buffer overwrite races** (capture overwrites slot while model is still reading) | Reference-count pooled slots through the DLPack deleter capsule; wait on CUDA/Vulkan/Metal fence or stream event before reusing a slot; support `drop_oldest` vs `block` backpressure policies. |
| **Display/source topology changes** (resize, monitor unplug, UAC/lock screen, exclusive fullscreen alt-tab, window close) | Distinguish recoverable provider resets (DXGI `DXGI_ERROR_ACCESS_LOST`, window resize → recreate pool transparently) from terminal source removal (window destroyed, monitor unplugged → clear `SourceClosedError`). |
| **Hybrid GPU LUID mismatch on Windows** | Detect at session creation by comparing DXGI adapter LUID vs CUDA device LUID; never silently fall back to full-frame CPU readback without logging/configuration; transfer post-preprocess compact tensors. |
| **DMA-BUF modifier fragmentation on Linux** | Always offer `SPA_FORMAT_VIDEO_modifier` queried from Vulkan (`vkGetPhysicalDeviceFormatProperties2`) with `DONT_FIXATE`, plus an SHM fallback offer; verify actual buffer type received instead of assuming zero-copy succeeded. |
| **Build & wheel complexity** | Keep the Rust workspace pure (`core` crate + `py` PyO3 crate), avoid linking LibTorch or CUDA Toolkit at compile time, embed precompiled/SPIR-V/DXIL/MSL shaders, and publish `abi3` wheels via GitHub Actions + `maturin`. |

---

## 7. Repository Structure & Phased Roadmap

### Workspace layout

```text
<repo>/
├── Cargo.toml
├── crates/
│   ├── capture-core/          # Pure Rust library (reusable without Python)
│   │   ├── src/
│   │   │   ├── lib.rs         # Public Source, Stream, Frame, PreprocessConfig traits
│   │   │   ├── dlpack.rs      # C-ABI DLPack v1.0 producer & capsule lifetime manager
│   │   │   ├── cuda.rs        # Dynamic nvcuda.dll / libcuda.so.1 loader & extmem interop
│   │   │   ├── preprocess/    # D3D12 (HLSL/DXIL), Vulkan (WGSL/SPIR-V), Metal (MSL) kernels
│   │   │   └── backend/
│   │   │       ├── windows/   # DXGI Desktop Duplication + WGC + Optimus transfer
│   │   │       ├── linux/     # PipeWire DMA-BUF + X11 DRI3 / NvFBC / XShm
│   │   │       └── macos/     # ScreenCaptureKit + IOSurface + Metal
│   └── capture-py/            # PyO3 bindings + maturin abi3 wheel config
├── python/<pkg>/              # Thin typed Python wrapper (.pyi stubs, high-level helpers)
├── benchmarks/                # Pixel-age, throughput, CPU %, and VRAM benchmarks
└── tests/                     # Correctness tests (byte-exact CPU reference vs GPU shader)
```

### Milestones

- **M0 — Spike & Build vs. Adopt Check:**
  - Evaluate existing MIT-licensed components (notably `windows-capture` as a Rust Windows backend crate and `RapidShot`
    if Windows-only proves sufficient short-term).
  - Stand up the Cargo workspace, `maturin` `abi3` wheel CI, dynamic `nvcuda` loader, and a minimal synthetic GPU buffer
    exported to `torch.from_dlpack()` with verified deleter cleanup.
- **M1 — Windows End-to-End (MVP):**
  - DXGI Desktop Duplication + WGC window/monitor capture.
  - D3D12 fused preprocessing compute shader + CUDA external memory/semaphore interop + DLPack.
  - Hybrid Optimus cross-adapter path + byte-exact numerical tests against a CPU reference + pixel-age benchmark.
- **M2 — Linux End-to-End:**
  - Wayland portal + PipeWire DMA-BUF → Vulkan compute → CUDA DLPack.
  - X11 DRI3/GBM (and optional NvFBC) + XShm fallback.
- **M3 — macOS End-to-End:**
  - ScreenCaptureKit `IOSurface` → Metal compute → Metal DLPack (PyTorch MPS + MLX).
- **M4 — Hardening & Release:**
  - Soak tests (device reset, lock screen, resize, high-FPS ring-buffer stress, multi-hour leak checks).
  - Publish `capture-core` to `crates.io` for native Rust consumers and prebuilt `abi3` wheels to PyPI for Windows x64,
    Linux x64/arm64, and macOS arm64.

### Why Rust + AI-assisted development is a strong fit here

The hardest bugs in GPU capture interop are **lifetime bugs, FFI struct/ABI mismatches, COM reference leaks, and thread
synchronization races**. Rust's type system and ownership model catch a large class of these at compile time, making
AI-assisted implementation and refactoring of platform backends far faster and safer than hand-maintaining complex
`ctypes` wrappers in Python.
