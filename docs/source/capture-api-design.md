---
orphan: true
---

# MSS Modernization Design

Status: design proposal for issue [#544](https://github.com/BoboTiG/python-mss/issues/544) (building on the `Monitor`
and `Region` models landed in PR [#566](https://github.com/BoboTiG/python-mss/pull/566)).

## Guiding principles

`python-mss` succeeds because of three tenets:

- **Pure Python with `ctypes`** — zero runtime dependencies, universal pure-Python wheel.
- **Minimal, obvious API** — common tasks stay 2–5 lines with a single `with MSS() as sct:` context manager.
- **CPU-resident `ScreenShot` results** — fast local pixel buffers with ergonomic helpers (`to_numpy()`, `to_pil()`,
  `to_torch()`, `to_tensorflow()`).

Every change below improves correctness, DPI behavior, and single-window capture **without** introducing a second
capture API or breaking existing usage patterns.

## 1. `ScreenShot.bounds` and `Monitor.scale`

Today, `ScreenShot` stores `pos` in capture coordinates and `size` in physical buffer pixels, discarding the capture
width and height whenever the two differ (such as macOS Retina captures when `kCGWindowImageNominalResolution` is
disabled).

Add a read-only `bounds: Region` attribute to `ScreenShot`:

```python
image.bounds  # Captured Region in monitor/capture coordinates
image.pos     # Top-left origin of image.bounds (unchanged)
image.size    # Width and height of the returned pixel buffer in physical pixels (unchanged)
```

- This reflects each OS's native desktop coordinate space rather than an MSS convention: Windows (under Per-Monitor DPI
  Aware V2) and Linux/X11 lay out the global desktop directly in physical pixels, whereas macOS CoreGraphics always
  uses logical points for global desktop/window coordinates while backing buffers can be physical Retina pixels.
- On Windows and Linux/X11, `image.bounds.width == image.size.width` and `image.bounds.height == image.size.height`.
- On macOS, `image.bounds` preserves logical display points while `image.size` reports physical buffer pixels, giving
  callers the exact scale factor directly from the result:

```python
scale_x = image.size.width / image.bounds.width
scale_y = image.size.height / image.bounds.height
```

- `image.width`, `image.height`, `image.bgra`, `image.rgb`, `__array_interface__`, and `to_*()` methods remain
  unchanged and always describe the physical pixel buffer.
- Optionally add `scale: float | None = None` to the existing `Monitor` dataclass for platforms that report per-monitor
  display scaling cleanly (e.g., Windows `GetDpiForMonitor` / macOS backing scale factor).

## 2. Windows DPI handling via `SetThreadDpiAwarenessContext`

Currently, `MSSImplGdi.__init__()` calls `ctypes.windll.shcore.SetProcessDpiAwareness(2)` unconditionally and ignores
its return value. This causes two problems:

1. **Host-app side effects:** Mutating process-wide DPI awareness can break scaling in GUI applications (Tkinter, Qt,
   wxPython) that embed `mss`.
2. **Import-order bugs:** If an application manifest or another library (such as `pyautogui` or `mouseinfo`) has
   already set `PROCESS_DPI_UNAWARE` or `PROCESS_SYSTEM_DPI_AWARE`, `SetProcessDpiAwareness(2)` silently fails with
   `E_ACCESSDENIED`, producing virtualized/cropped captures.

### Design

Stop mutating process-wide DPI awareness in `MSSImplGdi.__init__()` on Windows 10+. Instead, wrap Win32 enumeration and
capture calls (`monitors()`, `list_windows()`, and `grab()`) in a small internal context manager that temporarily
switches **only the calling thread** to Per-Monitor DPI Aware V2 and restores the previous context on exit:

```python
DPI_AWARENESS_CONTEXT_PER_MONITOR_AWARE = ctypes.c_void_p(-3)
DPI_AWARENESS_CONTEXT_PER_MONITOR_AWARE_V2 = ctypes.c_void_p(-4)
```

OS fallback ladder:

1. **Windows 10 1703+:** Call `user32.SetThreadDpiAwarenessContext(DPI_AWARENESS_CONTEXT_PER_MONITOR_AWARE_V2)`.
2. **Windows 10 1607:** If `-4` returns `NULL`, call
   `user32.SetThreadDpiAwarenessContext(DPI_AWARENESS_CONTEXT_PER_MONITOR_AWARE)` (`-3`).
3. **Windows 8.1 and older** (where `SetThreadDpiAwarenessContext` is not exported): fall back to the existing
   `SetProcessDpiAwareness(2)` / `SetProcessDPIAware()` initialization.

Restore behavior:

- Always restore the previous `DPI_AWARENESS_CONTEXT` in a `finally:` block so exceptions (e.g., locked desktop or UAC
  prompt during `GetWindowDC` / `BitBlt`) never leak a modified thread context back to the caller.

Properties:

- **Zero public API complexity:** Plain `python.exe` scripts (which are DPI-unaware by default) continue receiving
  exact physical-pixel captures automatically with no Windows-specific setup.
- **No process-wide side effects:** Host GUI frameworks keep their process DPI configuration intact.
- **Import-order independent:** Works consistently even when `pyautogui` / `mouseinfo` or an app manifest locked the
  process to `DPI_UNAWARE` or `SYSTEM_DPI_AWARE`.
- **Negligible overhead:** Measured on Windows 11 at ~1.2 µs per set+restore pair versus ~13.8 ms for a 100×100
  `BitBlt` grab (~0.009%).

Documented note: coordinates accepted by `MSS.grab()` on Windows are always physical desktop pixels (matching
`MSS.monitors`). Callers embedding `mss` inside a DPI-unaware GUI framework should convert logical UI coordinates or
query `MSS.monitors` before passing custom rectangles.

## 3. Simple single-window capture (#544)

Support single-window capture directly on `MSS` without introducing a second context manager or capture lifecycle:

```python
with MSS() as sct:
    window = sct.find_window(title="Calculator")
    if window is not None:
        img = sct.grab(window)
        crop = sct.grab(window, region=Region(left=10, top=10, width=300, height=200))
```

### Public surface

```python
@dataclass(frozen=True, slots=True)
class Window:
    id: int
    title: str
    pid: int | None
    exe: str | None
    class_name: str | None
    bounds: Region
    visible: bool
    minimized: bool
```

- `Window` is a frozen snapshot representing a native top-level window (`HWND` on Windows, XID on Linux/X11,
  `CGWindowID` on macOS). Properties that cannot be queried (e.g., `exe` on permission denial or exited process) return
  `None`.
- `sct.list_windows(*, include_hidden: bool = False) -> tuple[Window, ...]`:
  enumerates top-level application windows (excluding child controls, tooltips, and transient shell surfaces where the
  platform can identify them).
- `sct.find_window(...) -> Window | None`:

```python
def find_window(
    self,
    *,
    id: int | None = None,
    title: str | re.Pattern[str] | None = None,
    pid: int | None = None,
    exe: str | re.Pattern[str] | None = None,
    class_name: str | re.Pattern[str] | None = None,
    selector: Callable[[Sequence[Window]], Window | None] | None = None,
    include_hidden: bool = False,
) -> Window | None: ...
```

  - Built-in keyword filters match exact strings (case-sensitive), `re.Pattern.search()` for regexes, and exact equality
    for `id`/`pid`; multiple keywords combine with logical AND.
  - Returns `None` if no window matches, raises `ScreenShotError` if multiple windows match keyword filters, and raises
    `ValueError` if neither a keyword filter nor `selector` is provided (or if both are passed together).
  - A custom `selector` receives the tuple of enumerated windows and returns the chosen `Window` or `None`; its
    exceptions propagate unchanged.
- `sct.grab(target, /, *, region: Region | None = None, client_area: bool = False) -> ScreenShot`:
  - `target` may be a `Monitor`, `Region`, `Window`, legacy `dict`, or PIL `(left, top, right, bottom)` tuple.
  - When `target` is a `Window`, `mss` uses the platform's native per-window capture API (never cropping a full-screen
    composited screenshot, so overlapping windows do not leak into the capture):
    - **Windows:** `PrintWindow(hwnd, memdc, PW_RENDERFULLCONTENT)` (supports occluded and hardware-accelerated windows
      without foregrounding), with `GetWindowDC`/`BitBlt` fallback where appropriate.
    - **Linux (X11):** `XGetImage` / `XShmGetImage` targeting the window XID.
    - **macOS:** `CGWindowListCreateImage` with `kCGWindowListOptionIncludingWindow` and the window ID.
  - `client_area=False` (default) captures the full native window frame; `client_area=True` requests the window's
    client/content area on platforms that support it and raises `ScreenShotError` otherwise (`client_area=True` is only
    valid when `target` is a `Window`).
  - When `region` is provided with a `Window` (or `Monitor`), coordinates are offsets from the target's top-left origin.

### Window state behavior

- **Resized:** Subsequent `grab(window)` calls capture the window's current dimensions (`image.size` reflects the new
  size).
- **Occluded:** Native per-window capture returns the window's own pixels without bringing it to the foreground.
- **Minimized, destroyed, or inaccessible:** `grab(window)` raises `ScreenShotError`. `MSS` does not silently retarget
  to another window; callers that want to follow an application across window recreation simply catch `ScreenShotError`
  and call `sct.find_window(...)` again on the same `MSS` instance.

## Implementation task list

Each task is independently reviewable with focused tests and documentation updates:

### Task 1: `ScreenShot.bounds` and optional `Monitor.scale`

- Store `bounds: Region` on `ScreenShot` alongside `pos` and physical `size`.
- Ensure macOS Retina captures preserve logical capture dimensions in `bounds` while keeping physical pixel dimensions
  in `size`.
- Optionally populate `Monitor.scale` where platforms expose per-monitor scale cleanly.
- Add unit tests covering equal and scaled (`size != bounds`) screenshots.

### Task 2: Windows thread-scoped DPI awareness

- Replace `SetProcessDpiAwareness(2)` in `MSSImplGdi.__init__()` with per-call `SetThreadDpiAwarenessContext`
  (`PER_MONITOR_AWARE_V2` with `PER_MONITOR_AWARE` and Win8.1 fallbacks) around Win32 calls.
- Ensure context restoration in `finally:` on error paths.
- Add Windows tests verifying that process DPI awareness is not mutated and that captures remain in physical pixels
  even when the process is locked to `DPI_UNAWARE` or `SYSTEM_DPI_AWARE`.
- Update Windows DPI documentation in `README.md` and `docs/source/usage.rst`.

### Task 3: Simple single-window capture (#544)

- Add `Window`, `MSS.list_windows()`, `MSS.find_window()`, and `MSS.grab(window, region=..., client_area=...)`.
- Implement native `ctypes` window capture for Windows, Linux/X11, and macOS.
- Add cross-platform tests and concise examples demonstrating monitor, region, and window capture.
