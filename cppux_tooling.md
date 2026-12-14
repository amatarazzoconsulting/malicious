# CPPUX 1.0 — Complete Manual

**Version 1.0** · A cross-platform desktop/application framework: a pure C++20 runtime (`libcppux`) plus a Python compiler (`cppux-build`) that turns declarative definitions and scripts into native, portable components.

---

## Table of Contents

1. [Introduction & Architecture](#1)
2. [The Application Header & Compile Flags](#2)
3. [Backends](#3)
4. [The Font System](#4)
5. [The Desktop Definition (YAML)](#5)
6. [CXM Markup](#6)
7. [CXScript — Complete Language Reference](#7)
8. [The Import System](#8)
9. [Default Import Libraries (`lib::`)](#9)
10. [UI Objects, Widgets & Launcher](#10)
11. [Applications (`.ps`) & the Task System](#11)
12. [The Installation Framework](#12)
13. [The Build Tool — `cppux-build`](#13)
14. [Error & Warning Reference](#14)
15. [Worked Examples](#15)
16. [Appendices](#16)

---

<a name="1"></a>
## 1. Introduction & Architecture

CPPUX separates **declaration** from **execution**:

```
 desktop.yaml + *.cx (desktop script) + *.ps (applications) + *.cxm (markup)
        │
        ▼
 cppux-build  (Python ≥ 3.11 — the compiler)
   load → merge overlays → resolve tokens → validate
   → parse scripts → semantic pass → emit C++20
   → acquire imports (local / URL) → materialize assets
   → emit CMake → compile / link
        │
        ▼
 out/  =  native component + self-contained asset tree
        │  links
        ▼
 libcppux  (pure C++20 — no Python, no VM, no interpreter at runtime)
```

**Three rules define the system:**

1. **One header, flags only.** A single `cppux_app.hpp` and a single generated `app.cpp` compile on Linux, Windows, and macOS. Only compile flags and the OS's own link libraries change.
2. **The cppux UI library is the only interface.** Qt, GTK, Win32, Cocoa are *hosts* beneath the layout/UI objects — never the application API.
3. **Scripts are compiled, not interpreted.** CXScript is ahead-of-time translated to C++20. There is no VM; handlers become native lambdas and coroutines.

### Roles

| Role | Linux | Windows / macOS |
|---|---|---|
| `application` | normal client window | native window + desktop services (tray, notifications) |
| `shell` | **real desktop** (WM / layer-shell / DRM compositor) | rejected at build time |
| `appliance` | locked fullscreen (kiosk, signage, embedded, e-ink) | locked fullscreen window |

---

<a name="2"></a>
## 2. The Application Header & Compile Flags

### 2.1 `cppux_app.hpp`

```cpp
#pragma once
#include <cppux.h>          // DOM, widgets, layout, fonts, icons, services
#include <cppux/markup.h>   // CXM loader
#include <cppux/script.h>   // generated handler bindings
#include <cppux/plugin.h>   // ABI + generated import classes

namespace cppux {
inline constexpr build_config cfg =
    make_build_config(CPPUX_TARGET, CPPUX_RENDER, CPPUX_ROLE, CPPUX_CONTROLS, CPPUX_GPU);

class application : public client_app {
public:
  explicit application(const std::filesystem::path& definition);
  application();                          // hand-written mode
  int  run();                             // role dispatch + host loop
  void* native_host_handle();             // QWidget*/GtkWidget*/HWND/NSWindow*
protected:
  virtual void build() {}
};
}
#define CPPUX_APP_MAIN(Definition) \
  int main(int argc, char** argv) { cppux::application app{Definition}; return app.run(); }
```

### 2.2 Flag matrix

| Flag | Values | Default | Meaning |
|---|---|---|---|
| `CPPUX_TARGET` | `AUTO, LINUX, WINDOWS, MACOS` | `AUTO` | target OS |
| `CPPUX_ROLE` | `APPLICATION(0), SHELL(1), APPLIANCE(2)` | `APPLICATION` | desktop vs app vs locked |
| `CPPUX_RENDER` | `AUTO, X11, WAYLAND, WIN32, COCOA, QT, GTK, DRM, HEADLESS, REMOTE, EINK` | `AUTO` | device backend |
| `CPPUX_CONTROLS` | `PAINTED, NATIVE, HYBRID` | `HYBRID` (Win/mac), `PAINTED` (Linux) | native peer policy |
| `CPPUX_GPU` | `NONE, GL, VULKAN` | `NONE` | effects pipeline |
| `CPPUX_FONTS` | `AUTO, TTF, BITMAP, BUILTIN` | `AUTO` | font chain preference |

### 2.3 Same source, many builds

```bash
# Linux desktop shell on Wayland
g++ -std=c++20 app.cpp -DCPPUX_ROLE=1 -DCPPUX_RENDER=2 -lcppux -lwayland-client -lfreetype -lfontconfig
# Linux appliance, direct KMS + Vulkan, no display server
g++ -std=c++20 app.cpp -DCPPUX_ROLE=2 -DCPPUX_RENDER=10 -DCPPUX_GPU=2 -lcppux -ldrm -lgbm -linput -lvulkan
# Linux application hosted in Qt
g++ -std=c++20 app.cpp -DCPPUX_RENDER=8 -lcppux -lcppux-qt $(pkg-config --libs Qt6Widgets)
# Windows — native controls + services
cl /std:c++20 app.cpp /DCPPUX_CONTROLS=2 cppux.lib user32.lib gdi32.lib dwrite.lib shell32.lib
# macOS — Cocoa controls + notifications
clang++ -std=c++20 app.cpp -DCPPUX_CONTROLS=2 -lcppux -framework Cocoa -framework CoreText -framework UserNotifications
```

---

<a name="3"></a>
## 3. Backends

Everything pluggable uses one **priority-ordered registry** (`backend_registry<Interface>`): entries carry `name`, `priority`, a `probe()` availability test, and a factory. Adding a backend = one class + one registration line.

### 3.1 Device backends

| Backend | Platform | Notes |
|---|---|---|
| `x11` | Linux/BSD | Xlib client; in `shell` role, a reparenting EWMH window manager |
| `wayland` | Linux | `wl_seat` client; in `shell`, layer-shell panels over any compositor |
| `win32` | Windows | HWND host, GDI/DirectWrite presentation |
| `cocoa` | macOS | NSWindow host, CoreText/CoreGraphics |
| `qt` | Linux (cross) | QWidget host + `qt_peers`; QPA selects xcb/wayland/eglfs/linuxfb |
| `gtk` | Linux (cross) | GtkDrawingArea host + `gtk_peers`; `GDK_BACKEND=wayland/x11/broadway` |
| `drm` | Linux | direct KMS/GBM, no display server; libinput HID; atomic plane commits |
| `headless` | all | CPU framebuffer, PPM export — used by `preview` and CI |
| `remote` | all | ships DOM over shared memory to a running desktop manager |
| `eink` | Linux | partial refresh via damage rects; forces 1-bit, no animation |

The device contract:

```cpp
class device_backend { virtual std::unique_ptr<device_window> create_window(const window_desc&) = 0; };
class device_window {
  virtual surface* get_surface() = 0;
  virtual void present(const rect* dirty = nullptr) = 0;   // damage-driven
  virtual bool pump(std::deque<serialized_event>& out) = 0;
};
```

### 3.2 Native peer bridge (`CPPUX_CONTROLS`)

`HYBRID` uses a real OS control when a peer factory provides one, else falls back to painted. Factories: `win32_peers` (BUTTON, EDIT, trackbar, COMBOBOX, SysListView32, SysTabControl32), `cocoa_peers` (NSButton, NSTextField, NSSlider, NSPopUpButton, NSTableView, NSTabView), `qt_peers`, `gtk_peers`. Gauges, trends, OSK, tiles, seven-segment always stay painted. Native and painted events merge into one `serialized_event` stream.

### 3.3 GPU backends (`CPPUX_GPU`)

The `painter` becomes a display-list recorder; glyph/icon A8 caches become atlases; effects run as shader passes:

| Effect | Implementation | CPU fallback |
|---|---|---|
| `blur(px)` | dual-Kawase, 2 passes | box blur (W120) |
| `shadow(dx,dy,px,color)` | SDF rounded-rect | 9-slice |
| `transform(scale,rot,skew)` | per-quad matrix | painter matrix |
| `opacity`, `rounded_clip` | scissor + SDF | existing |
| `saturate/temperature` | color matrix | LUT |

GL path = 3.3 core; Vulkan = one render pass, atlas descriptor set. `damage_tracker` rects become scissor regions and DRM plane damage.

### 3.4 Linux OS substrate (shell/appliance)

| Layer | DRM mode | Hosted modes |
|---|---|---|
| HID input | libinput/evdev seats, xkbcommon keymaps, touch (10 pts), gestures | XI2 / wl_seat / QPA / GdkEvent → same `serialized_event` |
| Hotplug | udev → `on device.add/remove` | same |
| Blit | GBM → DRM/KMS atomic commits, per-plane damage | `wl_surface.damage_buffer` / XPresent |
| Blend | KMS overlay planes (video/cursor/panels), GPU compositing | compositor plane promotion |

### 3.5 Boot modes

| Mode | Mechanism | Environment |
|---|---|---|
| `autostart` | `.desktop` in `~/.config/autostart/` | normal session |
| `systemd` (hosted) | unit after `graphical.target`, `Restart=on-failure` | session |
| `systemd` (appliance) | unit on bare TTY | `QT_QPA_PLATFORM=eglfs` or `linuxfb` |
| `kiosk` (GTK) | under `cage` wlroots compositor | `GDK_BACKEND=wayland` |
| `boot2qt` | Boot-to-Qt image: systemd + eglfs, app is the UI | `QT_QPA_EGLFS_INTEGRATION=eglfs_kms` |

---

<a name="4"></a>
## 4. The Font System

### 4.1 The adapter

`font_manager` multiplexes N font backends behind one façade. A **resolved font** = a primary face + an ordered fallback chain, possibly from *different* backends (e.g. DirectWrite Latin + FreeType CJK + builtin symbols). Coverage-driven fallback picks any installed face containing a codepoint; results are cached per codepoint.

| OS | Backends |
|---|---|
| Windows | DirectWrite, GDI |
| Linux/BSD | FreeType + fontconfig (+ optional HarfBuzz shaping) |
| macOS | CoreText (+ FreeType) |
| all | **builtin** — dependency-free, guarantees a working font path on CI with no fonts installed |

### 4.2 Font request & metrics

```cpp
struct font_request { std::vector<std::string> families; weight w; slant s;
                      double size_px, dpi; std::string language, file; };
struct font_metrics { double units_per_em, ascender, descender, line_gap,
                      x_height, cap_height, underline_pos, space_advance, avg_advance;
                      bool fixed_pitch; double line_height() const; };
```

### 4.3 `render_options` — the positioning engine

Every knob that affects rasterization **and** placement:

| Group | Fields |
|---|---|
| Size/device | `font_size_px, dpi, device_scale` |
| Rasterization | `hinting{none,slight,normal,full}`, `antialias{none,gray,lcd_rgb,lcd_bgr}`, `gamma, contrast, embolden, stem_darkening` |
| Shaping | `shaping, kerning{none,pair_table,shaped}`, `ligatures{none,standard,discretionary,all}`, `direction{ltr,rtl,auto}`, `features[]` |
| Positioning | `advance_rounding{fractional,cluster_snap,glyph_snap,integer}`, `baseline_policy{fractional,pixel_snap,half_pixel}`, `subpixel_grid{off,quarter,third,eighth}`, `letter_spacing, word_spacing, tab_size, hanging_punctuation, optical_margin, snap_glyph_origin` |
| Lines | `line_height_mode, line_height, paragraph_spacing, align{left,center,right,justify}, valign, wrap{none,word,character,word_or_char}, overflow{clip,ellipsis_end/middle/start}, max_lines` |

The layout pipeline: **itemize → shape → space → break → align → pen accumulation → baseline snap**. Justification stretches only spaces; the last line is never stretched. Bidi/RTL (UAX#9 subset) reorders runs; complex shaping uses HarfBuzz/CoreText when present.

### 4.4 Caching & bitmap fonts

Glyphs are cached by a quantized `raster_spec` key (size, hint, AA, gamma, subpixel phase) in an LRU (default 8192). `fontgen` pre-rasterizes bitmap families at fixed point sizes for embedded/e-ink; `bitmap_filter` = `lanczos3 | bilinear | nearest`. The Material icon pipeline shares the same A8 atlas/cache machinery (§8.4).

---

<a name="5"></a>
## 5. The Desktop Definition (YAML)

`apiVersion: cppux/v1` is required; unknown keys are errors (`x-` namespace passes through). Unit-typed scalars (`48px, 300ms, 12pt, 50%`), `$token.path` references, overlay chains, and profiles.

### 5.1 Top-level sections

| Section | Required | Purpose |
|---|---|---|
| `apiVersion` | yes | `cppux/v1` |
| `metadata` | yes | `name, version, description` |
| `kind` | yes | component kind (§5.2) |
| `extends` | no | overlay file chain (deep-merge) |
| `profiles` | no | named overrides (dev/prod), list strategies `replace/append/by_name` |
| `tokens` | no | design tokens: `color, space, font` |
| `target` | no | `platform, render, role, controls, gpu, font_system` |
| `paths` | no | search + runtime path control (§13.5) |
| `build` | no | `compiler, linker, standard, optimization, include, lib, link` |
| `shell` | shell | taskbar, launcher, workspaces, keybindings, protocol |
| `windows` | no | window behavior defaults + rules (§5.3) |
| `state` | no | typed observables |
| `sources` | no | data feeds (plugin/method/interval/watch/detail) |
| `widgets` | no | widget instances with `bind`/`on_*` |
| `applications` | no | bundled `.ps` apps + storage/launcher/menu config |
| `icons` | no | icon set/style/extra |
| `repositories` | no | app package sources |
| `policy` | no | installation limits |
| `capabilities` | no | capability allow-lists |
| `installer` | no | auto_update, channel |
| kind sections | per kind | `kiosk, grid, embedded, signage, hmi, greeter, dashboard, eink` |

### 5.2 Kinds

`full_desktop, kiosk, touch_grid, embedded, signage, industrial_hmi, greeter, dashboard, eink_panel`.

### 5.3 `windows:` — window behavior

```yaml
windows:
  focus_policy: click_to_focus      # shell policy
  workspaces: 4
  defaults:
    decorated: true
    resizable: true
    placement: center               # center|mouse|cascade|{x,y,monitor}
    close_action: quit              # quit|hide|minimize
    start: normal                   # normal|minimized|maximized|hidden
    animations: { open: fade_scale_150ms, close: fade_120ms }
  rules:
    - match: { class: "cppux-panel" }
      set: { decorated: false, always_on_top: true, skip_taskbar: true,
             sticky: true, blur_behind: 12px, opacity: 0.95 }
    - match: { app_id: "org.mozilla.firefox" }
      set: { workspace: 2 }
```

Behavior keys: `decorated, resizable, size/min/max, always_on_top, fullscreen, placement, opacity, blur_behind, skip_taskbar, sticky, modal, close_action, start, click_through, dpi, workspace, tiling/snap, animations`. Shell-only keys (`focus_policy, workspaces, workspace, tiling`) produce **W211** in application role; the rest map to native window styles on Win/mac.

### 5.4 Kind-section highlights

| Kind | Key fields |
|---|---|
| `kiosk` | `primary_app, home_url, hide_taskbar, hide_cursor, idle_return_seconds, pin_exit` |
| `grid` | `columns, rows, tile_gap_px, paging, swipe, tile_shape` |
| `embedded` | `device_model, min/max/step, sensors[], relays[], refresh_ms, has_touch` |
| `signage` | `zones[], playlist(schedule), watchdog` |
| `hmi` | `protocol, endpoint, tags[], trends[], alarms[]` |
| `eink` | `controller, resolution, refresh, full_refresh_every, dither` |

---

<a name="6"></a>
## 6. CXM Markup

Data-driven, elastic layout compiling 1:1 to cppux layout objects.

- **Containers:** `dock, row, column, stack, flow, grid, split, overlay, scroll, spacer, repeater, panel, menu, popover`.
- **Sizing:** `fit` (content), `fill` (remaining), `weight=n`, `min/max`, `aspect`.
- **Sources & expansion:** `<repeat source="wifi" as="net">` expands to source cardinality; `virtual="true"` windows large lists; add/update/remove flow through the visitor engine.
- **Detail views:** a source declares `detail="menu:id"` or `"panel:id"`; clicking a bound item opens it with `item` in scope.
- **Bindings/events:** `{expr}` and `on:click="…"` use CXScript expressions.

```xml
<desktop theme="atrium">
  <sources>
    <source id="wifi" plugin="netinfo" method="networks" watch="true" detail="menu:net_detail"/>
  </sources>
  <dock edge="bottom" size="48px">
    <button icon="material/apps" on:click="launcher.toggle()"/>
    <flow><repeat source="wifi" as="net">
      <button label="{net.ssid}" icon="{signal_icon(net.signal)}"/>
    </repeat></flow>
    <spacer/>
    <label text="{clock.now('HH:mm')}"/>
  </dock>
  <menu id="net_detail" style="flyout">
    <row label="Network" value="{item.ssid}"/>
    <button label="Connect" on:click="wifi_connect(item)"/>
  </menu>
</desktop>
```

---

<a name="7"></a>
## 7. CXScript — Complete Language Reference

**Stance:** Python-like surface, AOT-compiled to C++20, one dynamic type (`cppux::value`), no VM. The language is glue: route imported data into tailored UI responses. Heavy work lives in C++ plugins.

### 7.1 Lexical structure

- **Indentation:** 4 spaces; **tabs are an error**. Blocks = `:` + indented suite.
- **Comments:** `#` to end of line.
- **Literals:** `42`, `3.14`, `"text"`, `'text'`, `f"hello {name}"`, `True`, `False`, `None`, `[1, 2]`, `{"key": value}`.
- **Keywords:** `def, on, visit, if, elif, else, while, for, in, match, case, return, pass, break, continue, global, await, from, import, and, or, not, True, False, None, lambda`.

### 7.2 Values & operators

Value kinds: `null, bool, number, string, list, record, handle`. Records support attribute access (`r.ssid ≡ r["ssid"]`). Truthiness: `False, None, 0, "", [], {}` are false.

| Class | Operators |
|---|---|
| Arithmetic | `+ - * / %` (`+` concatenates strings) |
| Comparison | `== != < <= > >=` |
| Logical | `and or not` |
| Membership | `in`, `not in` |
| Conditional | `a if cond else b` |
| Access | `.` attribute, `[]` index, `()` call |
| Assignment | `=`, tuple unpack `a, b = …`, augmented `+= -= *= /=` |

### 7.3 Statements (with examples)

**`def` — functions** (become coroutines if they `await`):
```python
def add(a, b):
    return a + b
```

**`on` — event handlers:**
```python
on boot:
    session.start("guest")
on key(k):
    handle(k.text)
```

**`visit` — live visitor** (initial iteration + change events):
```python
visit wifi.networks() as net:
    menu.item(net.ssid)
    on update:
        menu.refresh(net.ssid)
    on remove:
        menu.remove(net.ssid)
```

**`if / elif / else`:**
```python
if pct > 66:
    return icons.wifi
elif pct > 33:
    return icons.wifi_2_bar
else:
    return icons.wifi_1_bar
```

**`while`** (with `break`/`continue`):
```python
i = 2; r = 1
while i <= n:
    r = r * i
    i = i + 1
```

**`for`** (with `break`/`continue`):
```python
for vol in sys.volumes():
    panel.add_row(vol.mount, f"{vol.free_gb} GB free")
```

**`match / case` — switch with patterns:**
```python
match op:
    case "+":
        return a + b
    case "0" | "1" | "2":      # alternation
        digit(op)
    case [x, y]:               # structural list binding
        pair(x, y)
    case n if n > 100:         # identifier bind + guard
        big(n)
    case _:                    # wildcard / default
        pass
```

**Assignment, `global`, `return`, `pass`:**
```python
display = "0"
ok, err = await wifi.connect(ssid, key)
global display
return True
pass
```

**`await`** — C++20 coroutines, no exceptions; errors arrive as tuple values:
```python
result = await system.run("git", ["status"], cwd="/repo", timeout=5000)
if result.code != 0:
    ui.toast(result.stderr)
```

**`lambda`** — anonymous closures for handlers:
```python
btn.on_click = lambda: press("7")
```

### 7.4 f-strings

`f"Connected to {item.ssid} ({net.signal}%)"` — expressions in `{}` compile to `cppux::fmt`.

### 7.5 Builtins

`len(x), range(n)/range(a,b), keys(record), str(x), num(x), int(x), print(x)` (print → log/console). Everything else is an imported capability.

### 7.6 Events

| Desktop (`.cx`) | Availability | Application (`.ps`) |
|---|---|---|
| `boot, shutdown, restart, login(user), logout, lock, unlock` | **Linux shell only** (E300) | `create` |
| `idle, resume, device.add/remove, net.change, tick(interval)` | all | `close -> bool, resize(w,h), activate, deactivate, suspend, resume, key, drop` |
| UI events via markup / `ui.on` | all | UI events via objects |

### 7.7 Capabilities & sandbox

The sandbox **is the import set**: no I/O constructs exist, so codegen never emits any. Capabilities come only from imports and are bounded by the definition's `capabilities:` section (compile-time E310/E311 + runtime allow-list).

### 7.8 Compilation mapping

| CXScript | C++20 |
|---|---|
| `def f(a):` | `value f(value a)` (native types when provable) |
| `on boot:` | `app.on_boot([]() -> task<void> { … })` |
| `visit src as x:` | `src.visit(add_fn, update_fn, remove_fn)` |
| `await call` | `co_await` plugin awaiter |
| `match` | hash-switch / if-chain |
| `while / for` | `while / range-for` |
| `net.ssid` | `net["ssid"]` |
| `f"…{x}"` | `cppux::fmt("…{}", x)` |
| `math.sqrt` | `std::sqrt` |

### 7.9 Grammar (complete)

```ebnf
program = { import | def | on | visit | stmt } NEWLINE ;
import  = "from" STRING "import" IDENT [ ":" suite ] ;
def     = "def" IDENT "(" [params] ")" ":" suite ;
on      = "on" EVENT [ "(" [params] ")" ] ":" suite ;
visit   = "visit" expr "as" IDENT ":" suite ;
stmt    = assign | if | while | for | match | return | global
        | "pass" | "break" | "continue" | expr ;
if      = "if" expr ":" suite { "elif" expr ":" suite } [ "else:" suite ] ;
while   = "while" expr ":" suite ;
for     = "for" IDENT "in" expr ":" suite ;
match   = "match" expr ":" NEWLINE INDENT { "case" pattern [ "if" expr ] ":" suite } DEDENT ;
pattern = literal { "|" literal } | IDENT | "_" | "[" pattern { "," pattern } "]" ;
assign  = target [ "," target ] ( "=" | "+=" | "-=" | "*=" | "/=" ) expr ;
expr    = ternary | or_expr | and_expr | not_expr | comparison | arith | unary | atom ;
ternary = or_expr "if" or_expr "else" expr ;
atom    = NUMBER | STRING | FSTRING | "True" | "False" | "None" | "lambda" [params] ":" expr
        | IDENT | list | record | call | "await" call | "(" expr ")" ;
suite   = NEWLINE INDENT { stmt } DEDENT | simple_stmt ;
```

---

<a name="8"></a>
## 8. The Import System

`import` is the single acquisition command. The scheme discriminates provenance and generated code.

### 8.1 Schemes

| Scheme | Kind | Loading |
|---|---|---|
| `lib::name` | built-in standard module | static, compiled into libcppux |
| `lib:name` / `*.so/.dll/.dylib` | external C ABI plugin | error-checked dynamic load |
| `https://…` | URL acquisition | download → verify → materialize |
| `material:style` | icon library | fetch → style → rasterize → atlas |
| `image:path` | picture | decode → BGRA |
| `wav:path` | sound | validate PCM |
| `application:path.ps` | application program | **compile** `.ps` → C++ → link |

```python
from "lib::system" import system
from "lib:cppux-netinfo" import netinfo:
    def networks() -> array
    def connect(ssid: str, key: str) -> bool callback done(ok, err)
from "https://cdn.example.com/packs/restaurant.cxpkg" import brand:
    sha256 = "77aa…"
from "material:rounded" import icons:
    fill = "#FFFFFF"; sizes = [16, 24, 32]; names = ["wifi", "apps"]
from "application:./apps/calculator.ps" import calculator
```

### 8.2 URL acquisition

Pipeline: resolve → check `cppux.lock.json` → cache hit? → download (HTTPS, timeout, retry, size cap) → sha256 verify → extract (traversal-guarded) → classify → operate → materialize → update lock.

| Rule | Code |
|---|---|
| HTTPS required (`http` needs `--allow-insecure`) | E431 |
| `lib` URL imports must declare `sha256` | E430 |
| offline cache miss | E432 |
| archive traversal | E433 |
| size cap (`--max-download`, default 64 MB) | E434 |

### 8.3 `.cxpkg` bundles

A zip with `cxmanifest.json` declaring contents (`image, wav, icons, lib, application`). One URL can supply many objects (`brand.logo`, `brand.chime`, `brand.icons`, `brand.menu_api`).

### 8.4 Material icon pipeline

Resolve referenced names (tree-shaken) → fetch pinned Google `material-design-icons` (Apache-2.0, NOTICE emitted, cached) → apply `style` (`filled/outlined/rounded/sharp`) + `fill`/stroke → rasterize sizes → **A8 coverage** (tintable at runtime) or **BGRA** (fixed color) → atlas + full name→id map. Scriptable and CLI-equivalent (`--icon-style/--icon-fill/--icon-sizes`).

### 8.5 C ABI & generated classes

```c
typedef struct cx_pod { cx_tag tag; union { bool b; double n;
  struct { const char* p; size_t len; } s; /* arr, obj, handle */ }; } cx_pod;
typedef void (*cx_callback)(void* ctx, cx_pod result, const char* error);
cx_plugin_info cppux_plugin_abi(void);   // every plugin exports this
```

Each import emits a distinct C++ class: `plugin_base` (loader: E401 not found, E402 symbol, E403 ABI, E404 signature), `icon_pack`, `image_asset`, `sound_asset`, `builtin_module` (static), `application_registration`. Producer scaffolds: `cppux-build imports --scaffold lib:foo` emits the dev header, stubs, manifest, and CMake.

---

<a name="9"></a>
## 9. Default Import Libraries (`lib::`)

Built-in, cross-platform, compiled into libcppux; same import syntax, static binding.

| Module | API |
|---|---|
| **`lib::system`** | `spawn(exe, args=[], cwd, env, track) -> handle{pid,wait,kill,on_exit}`; `run(exe, args, cwd, env, timeout) -> {code,stdout,stderr,timed_out}` (await); `detach(exe,args)`; `os_info()`, `computer()`, `hostname()`, `uptime()`, `env(name)`; `tasks` (observable) |
| **`lib::time`** | `now(fmt)`, `date()`, `monotonic()`, `timezone()`, `sleep(ms)` (await), `timer(interval, fn)` |
| **`lib::fs`** | `volumes()`, `usage(path)`, `list(path)`, `watch(path)`, `read_text(path)`, `write_text(path,data)` (gated) |
| **`lib::net`** | `wireless_state()`, `networks()`, `connect(ssid,key)` (await), `status()`, `on change` |
| **`lib::ui`** | `window, column, row, grid, stack, scroll, label, button, textfield, toggle, slider, image, panel`; `set(id, …)`, `toast(msg, icon)`, `menu`, `panel`, `launcher`, `prompt`, `dialog`, `on(id,event,fn)`, `toggle(id)` |
| **`lib::session`** | `start(user)`, `lock()`, `logout()`, `tray(icon,on_click)`, `autostart(bool)`, `single_instance(id)` |
| **`lib::apps`** | `list()`, `launch(id)`, `recent()`, `categories()`, `storage` |
| **`lib::audio`** | `play(sound, volume, loop)`, `stop()`, `volume()`, `devices()` |
| **`lib::math`** | `sqrt, pow, abs, floor, ceil, round, sin, cos, tan, atan2, log, exp, min, max, pi, e` |
| **`lib::installer`** | `search(q)`, `install(name)`, `remove(name)`, `update(name)`, `download(name)`, `list()` (all await) |
| **`lib::auth`** | `pam(service) -> (user,err)` (await, shell), `verify_pin(pin)` |

Process control uses argv arrays (no shell by default); `shell=True` is gated (E312). Implementation: `posix_spawn`/pidfd (Linux), `posix_spawn` (macOS), `CreateProcessW` (Windows).

---

<a name="10"></a>
## 10. UI Objects, Widgets & Launcher

### 10.1 Script-side objects

Constructors compile to C++ builder calls; property writes compile to setters:
```python
win = ui.window(title="Calculator", size=(320, 460), resizable=False)
col = ui.column(spacing=8, padding=12)
label = ui.label(id="display", text="0", font_size=34, align="right")
btn = ui.button(text="7", on_click=lambda: press("7"))
col.add(label); col.add(btn); win.add(col)
label.text = "42"; btn.enabled = False
```

### 10.2 Widget catalog

| Group | Widgets |
|---|---|
| Input | `on_screen_keyboard, slider, toggle, checkbox, radio_group, scroll_view, pin_pad` |
| HMI | `gauge, trend_chart, sparkline, alarm_banner, status_led, seven_segment` |
| Desktop | `title_bar, context_menu, modal_dialog, toast, image, table, tree_view, tabs, command_palette, quick_settings` |
| Base | `button, textbox, heading, paragraph, grid_tile, reading, relay_toggle` |

### 10.3 Launcher styles

`classic, flyout, grid, tiles, search, rail` — one provider framework (`search_provider` SPI: apps/files/settings/calculator + plugins), async streaming results, hover-delay flyouts, `timeline` animations, `reduce_motion` honored.

### 10.4 Core services

`focus_manager` (tab order, modal scopes), `timeline` (easing tweens), `observable<T>` (push updates), `damage_tracker` (dirty rects → `present(dirty)`), bidi/RTL. OS services: `notify, tray, file_dialog, open_url, autostart, single_instance, idle`.

---

<a name="11"></a>
## 11. Applications (`.ps`) & the Task System

`.ps` files are CXScript with **application events**, compiled to C++ and linked into the component (default in-process; `--app-mode module` for separate modules). Bundled apps auto-register in app storage + task list.

**Task manager** (`observable`): tasks carry `id, name, icon, app_id, kind(application|process|plugin), window, focused, minimized, closable`. Sources: bundled apps, `system.spawn(track=True)`, native windows. The `taskbar_buttons` widget binds `tasks.list()`; click focuses, middle-click closes, long-press minimizes — identical on every OS.

---

<a name="12"></a>
## 12. The Installation Framework

```yaml
repositories:
  - { name: corp, url: "https://apps.example.com/repo", pinned: true, signing_key: "./keys/corp.pub" }
policy:
  source_lock: single          # only 'corp' may supply applications
  max_programs: 50
  allow_kinds: [productivity, utilities]
  require_signature: true
  allow_external_script: false
installer: { auto_update: false, update_channel: stable }
```

Operations (`lib::installer` + CLI): install/remove/update/download. Pipeline: download from locked repo → signature + sha256 verify → policy gate → compile `.ps` or place prebuilt → register in app storage + task list → update manifest. Enforcement: E501 source lock, E502 max programs, E503 kinds, E504 signature, E505 script origin.

---

<a name="13"></a>
## 13. The Build Tool — `cppux-build`

### 13.1 Installation & commands

```bash
pip install cppux-build          # Python ≥ 3.11; deps: ruamel.yaml, jsonschema, jinja2
cppux-build --help / --version
```

| Command | Purpose |
|---|---|
| `build` | full pipeline → native component |
| `fetch` | prefetch URL imports for offline builds |
| `lint` | validate only (`--strict`, `--report json`) |
| `schema` | emit JSON Schema for editor integration |
| `migrate` | upgrade older definitions to `cppux/v1` |
| `preview` | headless render → PNG/PPM |
| `imports --scaffold lib:foo` | producer-side dev headers from signatures |
| `plugin new foo` | scaffold a C ABI plugin project |
| `package app.ps --kind … --sign … --repo …` | publish a `.cxpkg` |
| `repo add/verify/list` | manage repositories |
| `icons list/add` | manage icon assets |
| `doctor` | probe toolchain/fontgen |

### 13.2 Build options — complete reference

**Input & validation**

| Option | Value | Default | Meaning |
|---|---|---|---|
| `--input` | path | — | definition file (required unless `--pipeline`) |
| `--pipeline` | text | — | inline definition |
| `--app` | path | — | CXM markup file |
| `--profile` | name | — | apply a named profile |
| `--strict` | flag | off | warnings → errors |

**Target & backend**

| Option | Value | Default | Meaning |
|---|---|---|---|
| `--target` | `linux/windows/macos/auto` | host | target OS |
| `--role` | `application/shell/appliance` | application | component role |
| `--render` | `auto/x11/wayland/win32/cocoa/qt/gtk/drm/headless/remote/eink` | auto | device backend |
| `--controls` | `painted/native/hybrid` | per-OS | native peer policy |
| `--gpu` | `none/gl/vulkan` | none | effects pipeline |
| `--host` | `qt/gtk/native` | native | host toolkit for boot |
| `--qpa` | `xcb/wayland/eglfs/linuxfb/offscreen` | — | Qt platform plugin |
| `--server-mode` | flag | off | remote DOM client |

**Compiler & toolchain**

| Option | Value | Default | Meaning |
|---|---|---|---|
| `--compiler` | binary | `g++` | `g++/clang++/cl` |
| `--linker` | binary | compiler | override linker |
| `--std` | string | `c++20` | C++ standard |
| `--opt` | `O0/O1/O2/O3/Os` | `O2` | optimization |
| `--toolchain` | path | — | CMake toolchain file (cross) |
| `--sysroot` | path | — | cross sysroot |
| `--include-path` | dir (repeat) | — | header search |
| `--lib-path` | dir (repeat) | — | library search |
| `--jobs` | N | cores | parallel compile |

**Output**

| Option | Value | Default | Meaning |
|---|---|---|---|
| `--out` | dir | `./build` | output root |
| `--bin-dir` | dir | `<out>/bin` | binary directory |
| `--resources-dir` | dir | `<out>/resources` | assets directory |
| `--plugins-dir` | dir | `<out>/bin/plugins` | plugin directory |
| `--runtime-root` | path | `@exe/resources` | baked runtime resource root |
| `--asset-mode` | `copy/move` | copy | materialization behavior |
| `--single-header` | flag | off | one combined header |
| `--emit-import-headers` | flag | on | generate import bridge classes |
| `--app-mode` | `inprocess/module` | inprocess | application linking |

**Paths & downloads**

| Option | Value | Default | Meaning |
|---|---|---|---|
| `--plugin-path` | dir (repeat) | — | binary import search |
| `--asset-path` | dir (repeat) | — | image/wav search |
| `--cache-dir` | dir | `~/.cache/cppux` | download/material cache |
| `--material-cache` | dir | `<cache>/material` | icon cache |
| `--offline` | flag | off | no network; cache only |
| `--allow-insecure` | flag | off | permit `http://` |
| `--download-timeout` | sec | 30 | per-request timeout |
| `--max-download` | size | `64M` | size cap |
| `--lockfile` | path | `cppux.lock.json` | reproducibility lock |
| `--no-verify` | flag | off | skip checksums (warn) |

**Icons & fonts**

| Option | Value | Default | Meaning |
|---|---|---|---|
| `--icon-style` | `filled/outlined/rounded/sharp` | filled | Material style |
| `--icon-fill` | color | tintable | baked fill color |
| `--icon-sizes` | list | `16,24,32` | raster sizes |
| `--material-offline` | flag | off | cache/vendored only |
| `--material-tag` | tag | pinned | icon set release |
| `--font-system` | `ttf/bitmap/native/builtin` | auto | font source |
| `--fontgen` | binary | `fontgen` | bitmap font generator |
| `--font-sizes` | list | `8,10,12,14,16` | fontgen sizes |

**Boot & deployment**

| Option | Value | Default | Meaning |
|---|---|---|---|
| `--boot` | `autostart/systemd/kiosk/boot2qt/none` | none | deployment artifact |
| `--restart` | `on-failure/always/no` | on-failure | systemd restart policy |
| `--install` | flag | off | install artifacts (privileged) |

**Diagnostics**

| Option | Value | Default | Meaning |
|---|---|---|---|
| `--verbose` | flag | off | echo child output |
| `--report` | `text/json` | text | diagnostic format |
| `--log` | path | `<out>/cppux.log` | log file |
| `--keep-going` | flag | off | continue past non-fatal errors |

### 13.3 Pipeline & exit codes

Stages: **load → merge → tokens → validate → parse scripts → semantic → emit C++ → acquire/materialize → CMake → compile**.

| Code | Meaning |
|---|---|
| 0 | success |
| 1 | parse / validation error |
| 2 | command-line error |
| 4 | compiler / linker failure |
| 5 | fontgen failure |
| 6 | icons / asset processing failure |
| 7 | download / materialization failure |
| 8 | installer / policy failure |

### 13.4 Output tree

```
out/
  gen/  app.cpp  handlers.cpp  apps/*.cpp  imports/*.hpp  imports.inc
  resources/  icons/  images/  sounds/  manifest.json   (origin + sha256 per asset)
  bin/  component(.exe)  plugins/*.so|dll|dylib
  deploy/  cppux.service  component.desktop  launch.sh
  CMakeLists.txt   (rebuildable without Python, offline)
```

### 13.5 Path control

Precedence **CLI > configuration > defaults**. `paths:` declares compile-time search (`plugins, assets, cache`) and baked runtime locations (`runtime.resource_root, runtime.plugin_dirs`, `@exe`-relative or explicit absolute). **E420** import outside declared paths; **E421** uncontrolled runtime path. Runtime reads only baked paths.

### 13.6 Cross-compilation & reproducibility

`--target` selects a toolchain; `--toolchain`/`--sysroot` for embedded. `cppux.lock.json` pins every URL → sha256; `fetch` + `--offline` gives network-free reproducible builds. Generated sources + CMake rebuild without Python.

---

<a name="14"></a>
## 14. Error & Warning Reference

| Range | Domain |
|---|---|
| E001–E099 | schema, units, tokens, duplicates, tabs |
| E200–E299 | target/role/render (E210 shell on Win/mac); W211 shell-only window key |
| E300–E329 | CXScript semantics (E300 lifecycle gate, E310/E311 capabilities, E312 shell, E320 app errors); W320 match exhaustiveness |
| E401–E419 | plugin load (not found/symbol/ABI/signature/asset) |
| E420–E429 | path control |
| E430–E439 | URL acquisition (checksum/insecure/offline/traversal/size) |
| E501–E505 | installer policy |
| W101/W110/W120 | grid paging / bitmap-without-fontgen / GPU-effect CPU fallback |

---

<a name="15"></a>
## 15. Worked Examples

### 15.1 Linux desktop shell (Wi-Fi flyout, PAM boot)

```yaml
apiVersion: cppux/v1
kind: full_desktop
metadata: { name: atrium, version: 1.0.0 }
target: { platform: linux, render: wayland, role: shell }
shell:
  launcher: { style: flyout, hover_delay: 150ms }
  taskbar: { items: [{type: app_launcher}, {type: taskbar_buttons}, {type: clock}] }
sources:
  - { id: wifi, plugin: netinfo, method: networks, watch: true, detail: "menu:net_detail" }
```
```python
from "lib::net" import net
from "lib::ui" import ui
from "material:rounded" import icons:
    sizes = [16, 24, 32]
def signal_icon(p):
    return icons.wifi if p > 66 else icons.wifi_2_bar if p > 33 else icons.wifi_1_bar
visit net.networks() as n:
    ui.menu.item(n.ssid, icon=signal_icon(n.signal))
    on update: ui.menu.refresh(n.ssid, icon=signal_icon(n.signal))
    on remove: ui.menu.remove(n.ssid)
on boot:
    user, err = await auth.pam("cppux-greeter")
    if user: session.start(user)
    else: greeter.show()
```
```bash
cppux-build build atrium.yaml --boot systemd --out build
```

### 15.2 Cross-platform monitor (one source, three OSes)

```yaml
apiVersion: cppux/v1
kind: dashboard
metadata: { name: pulse, version: 1.0.0 }
target: { platform: auto, role: application, controls: hybrid }
windows: { defaults: { decorated: false, always_on_top: true, skip_taskbar: true, close_action: hide } }
```
```python
from "lib::system" import system
from "lib::ui" import ui
on create:
    info = system.os_info()
    ui.set("#title", text=f"{info.name} {info.version}")
on tick(1000ms):
    state.cpu = system.cpu_percent()
```
```bash
cppux-build build pulse.yaml --target linux --render qt --boot autostart
cppux-build build pulse.yaml --target windows --controls native
cppux-build build pulse.yaml --target macos --controls native
```

### 15.3 Calculator application (bundled `.ps`)

```yaml
applications:
  - { name: calculator, source: ./apps/calculator.ps, category: productivity }
```
```python
# apps/calculator.ps
from "lib::math" import math
from "lib::ui" import ui
display = "0"; acc = 0; pending = ""; fresh = True
def show(): ui.set("#display", text=display)
def press(d):
    global display, fresh
    if fresh: display = d; fresh = False
    elif len(display) < 16: display = display + d
    show()
def evaluate(a, b, op):
    match op:
        case "+": return a + b
        case "-": return a - b
        case "×": return a * b
        case "÷": return a / b if b != 0 else None
        case _: return b
def operator(op):
    global acc, pending, fresh
    acc = evaluate(acc, num(display), pending) if pending != "" else num(display)
    pending = op; fresh = True
def equals():
    global acc, pending, fresh, display
    r = evaluate(acc, num(display), pending)
    display = "error" if r is None else str(round(r, 10))
    acc = r if r is not None else 0; pending = ""; fresh = True; show()
def factorial():
    global display, fresh
    n = int(num(display)); r = 1; i = 2
    while i <= n: r = r * i; i = i + 1
    display = str(r); fresh = True; show()
def on_key_label(k):
    match k:
        case "0"|"1"|"2"|"3"|"4"|"5"|"6"|"7"|"8"|"9": press(k)
        case "+"|"-"|"×"|"÷": operator(k)
        case "=": equals()
        case "C": global display, acc, pending, fresh; display="0"; acc=0; pending=""; fresh=True; show()
        case "√": global display; display = str(math.sqrt(num(display))); show()
        case "n!": factorial()
        case _: pass
on create:
    win = ui.window(title="Calculator", size=(320, 460), resizable=False)
    win.add(ui.label(id="display", text="0", font_size=34, align="right", padding=16))
    grid = ui.grid(columns=4, spacing=6, padding=10)
    for k in ["C","⌫","%","÷","7","8","9","×","4","5","6","-","1","2","3","+","±","0",".","=","√","x²","1/x","n!"]:
        grid.add(ui.button(text=k, height=56, on_click=lambda: on_key_label(k)))
    win.add(grid)
on key(k): on_key_label(k.text)
on close: return True
```
```bash
cppux-build build desktop.yaml --target linux --render wayland --role shell
```

### 15.4 Embedded thermostat (DRM + GL, offline)

```yaml
apiVersion: cppux/v1
kind: embedded
target: { platform: linux, render: drm, role: appliance, gpu: gl }
paths: { plugins: [./vendor/plugins], runtime: { resource_root: /opt/cppux/share } }
embedded: { min_temp_c: 5, max_temp_c: 30, step_c: 0.5, refresh_ms: 500 }
build: { optimization: Os }
```
```python
from "lib:cppux-thermo" import thermo:
    def read(sensor: str) -> number
    def set_relay(name: str, on: bool) -> bool callback done(ok, err)
on tick(500ms):
    state.room = thermo.read("room")
    ui.set("#gauge", value=state.room)
    if state.room > 28: alarm.show("High temperature")
```
```bash
cppux-build fetch thermostat.yaml
cppux-build build thermostat.yaml --offline --render drm --gpu gl --opt Os
```

---

<a name="16"></a>
## 16. Appendices

### A. C ABI quick reference
`cx_pod` tagged union (`CX_NULL/BOOL/NUM/STR/ARR/OBJ/HANDLE`), `cx_callback(ctx, result, error)`, `cppux_plugin_abi()` returning `{abi=1, name, version, describe_json}`. Marshalling is automatic; callbacks post to the UI loop and resume C++20 coroutines.

### B. Schema quick reference
Required: `apiVersion, metadata, kind`. Enums: `kind` (9 values), `role` (3), `render` (11), `controls` (3), `gpu` (3), launcher styles (6), icon styles (4).

### C. Portability invariant
`app.cpp` and `cppux_app.hpp` never change per-OS. All platform logic lives in libcppux, selected by compile flags. This is the contract every subsystem exists to keep.

---

*This is the complete CPPUX 1.0 surface. The natural first implementation artifacts are the Python `.cx`/`.ps` front end (INDENT/DEDENT lexer → AST → semantic pass → C++ emitter), the URL acquisition/cache/lockfile module, and the `lib::` standard-library bindings — the pieces every other subsystem hangs from.*
