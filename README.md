# Sid Meier's Railroads! (v1.100) — Bridge & TrackRenderer Memory Crash Fix

A minimal binary patch for **Sid Meier's Railroads!** (Official Patch **v1.100**, Steam build `61333`) that fixes the DirectX 9 `TrackRenderer` memory retention and reaper lockout bugs, stops duplicate `FX_BRIDGE_WATER_RIPPLE` accumulation when bridge tracks are split or rebuilt, and enables Large Address Awareness (4 GB virtual address space on 64-bit Windows).

---

## Background & Root Cause

Players have long noticed that *Sid Meier's Railroads!* v1.100 crashes to desktop once it hits its 32-bit virtual memory ceiling, and that maps with many **train bridges** exhaust memory dramatically faster.

Reverse-engineering `RailRoads.exe` (v1.100) identified the exact causes:

### 1. `D3DPOOL_MANAGED` Vertex/Index Buffer Hoarding (`TrackRenderer::Reap`)
- Every track and bridge segment allocates a `D3DPOOL_MANAGED` VertexBuffer (rounded to 64 KB multiples in `TR::AllocVB`, `0x006ae430`) and IndexBuffer (rounded to 16 KB multiples in `TR::AllocIB`, `0x006ae5b0`). In Direct3D 9, `D3DPOOL_MANAGED` keeps full system-RAM backing copies inside the 32-bit process address space.
- `TR::AllocVB` (`0x006ae481`) and `TR::AllocIB` (`0x006ae5f1`) **only reuse freed buffers with an exact rounded byte-size match**.
  - Plain ground track pieces are mostly uniform 64 KB buckets and recycle frequently.
  - **Bridges** extrude multi-mesh NIF spans (`Bridge_Masonry01`, `Bridge_DeckGirder01`, `Bridge_pratt01`, `WoodenTrestle`, `Bridge_cantilever01`) across arbitrary water/valley lengths, creating larger, variable-sized VBs (128 KB–1 MB+) that rarely match exact buckets during building, dragging, splitting, or v1.100 depot-connected track visual rebuilds.
- `TrackRenderer::Reap` (`0x006aec30`, called every 200 frames at `0x008c21b3`) **never calls `Release()`** on unreferenced VBs or IBs until the free-stack top drops from `0x1fff` all the way to `0x1000`—hoarding up to **4,095 unreleased VBs and 4,095 unreleased IBs** (hundreds of MB to >1 GB of 32-bit virtual memory).

### 2. Permanent Reaper Lockout & Free-Stack Underflow (`TrackRenderer::Reap`)
- `TrackRenderer::Reap` triggers compaction and `Release()` using an **exact equality check**:
  - `0x006aee98`: `cmp dword [esi+0x20], 0x1000; jne` (VertexBuffers)
  - `0x006aef87`: `cmp dword [esi+0x28], 0x1000; jne` (IndexBuffers)
  - `0x006af046`: `cmp dword [esi+0x68934], 0x5555; jne` (Shader ConstSets)
- When `vb_free_top` hits `0x1000`, the release loop calls `Release()` on the top half (`state = 9`) **without popping those entries or raising `vb_free_top`**.
- If compaction finds no `0xffff` holes (common when variable-sized bridge VBs never got exact-size reused), `vb_free_top` stays at `0x1000`. On the very next freed buffer, `vb_free_top` decrements to **`0x0fff`**, failing `== 0x1000` permanently.
- From that point on, **`Release()` and compaction are permanently disabled** for the remainder of the session—every subsequent VB/IB leaks its full `D3DPOOL_MANAGED` RAM copy until the process crashes or underflows into adjacent tables.

### 3. Duplicate Bridge Water-Ripple Effects on Split/Rebuild (`Track::BuildVisuals`)
- When `Track::BuildVisuals` (`0x00896e20`) runs with `bCreateEffects != 0` (such as splitting or modifying an existing bridge track), it spawns fresh `FX_BRIDGE_WATER_RIPPLE` effects for `m_ripples_pos` (`Track+0x17c`) and appends them onto `m_ripples_fx` (`Track+0x18c`) without stopping or clearing any pre-existing ripple effects already attached to that track segment.

### 4. 2 GB 32-Bit Address Space Cap
- The stock v1.100 `RailRoads.exe` is compiled without `IMAGE_FILE_LARGE_ADDRESS_AWARE` (`Characteristics = 0x010f`), capping process virtual memory at 2 GB even on 64-bit Windows.

---

## What This Patch Changes

All changes keep the exact same PE file size and section layout (using existing `.text` trailing zero slack for the 146-byte ripple cleanup helper):

| Component | Address / File Offset | Summary of Fix |
| :--- | :--- | :--- |
| **VB Sweep** (`TR::Reap`) | `0x006aee57..0x006aef43` | Immediately calls `IDirect3DVertexBuffer9::Release()` on every unreferenced (`state == 2`) VB, nulls `vb_ptrs[i]`, sets `state = 9`, and rebuilds `vb_free_stack` (`0x00a9c158`) hole-free from `vb_free_top = 0x1fff` downward. |
| **IB Sweep** (`TR::Reap`) | `0x006aef44..0x006af027` | Same immediate `IDirect3DIndexBuffer9::Release()` and hole-free `ib_free_stack` (`0x00a80158`) rebuild for IndexBuffers. |
| **ConstSet Sweep** (`TR::Reap`) | `0x006af028..0x006af0b4` | Rebuilds the shader ConstSet free stack (`[esi+0x58930]`) hole-free from `0x7fff` downward each reap, eliminating the `== 0x5555` lockout/underflow bug. |
| **Bridge Ripple Cleanup** (`Track::BuildVisuals`) | `0x00896ee0..0x00896ee5`<br>`0x009de720..0x009de7b1` | Stops and clears all existing `FX_BRIDGE_WATER_RIPPLE` effects in `Track+0x18c` (marking `m_bKill = 1` and traversing via `0x0049e160` with visitor `0x00a1e16c`, matching `Track::Delete`) before spawning replacement ripples. |
| **PE Header (LAA, `.text`, CheckSum)** | `0x14e`, `0x190..0x191`, `0x238..0x239` | Enables `IMAGE_FILE_LARGE_ADDRESS_AWARE` (`0x010f` → `0x012f`, lifting the 32-bit VA cap from 2 GB to 4 GB on 64-bit Windows), updates `.text` `VirtualSize` (`0x5dd71d` → `0x5dd800`), and recalculates PE `CheckSum` (`0x00754e1f` → `0x0075c6cc`, verified via `imagehlp!CheckSumMappedFile`). |

---

## Supported Version & Checksums

This patch targets **only** the official **v1.100 (Steam build `61333`)** `RailRoads.exe`.

| File | SHA-256 |
| :--- | :--- |
| Original `RailRoads.exe` (v1.100) | `f487ecea6ede2f5bb42639b70c8aee32da9e8f6b9c3ab4e3ef8f8946efbc414f` |
| Patched `RailRoads.exe` | `6b0b839f0082c59eb4e49907e852b191d8d579776bb4a35309947a2e156a953a` |

*(Do not distribute the game executable itself—use the patch script against your own legal copy of `RailRoads.exe`.)*

---

## Installation

1. Locate your *Sid Meier's Railroads!* installation folder (for Steam, typically):
   ```text
   C:\Program Files (x86)\Steam\steamapps\common\Sid Meier's Railroads\
   ```
2. **Back up** `RailRoads.exe` to `RailRoads.exe.bak` and verify its SHA-256 matches the original hash above:
   ```powershell
   Copy-Item "RailRoads.exe" "RailRoads.exe.bak"
   Get-FileHash "RailRoads.exe" -Algorithm SHA256
   ```
3. Run the patch script (Python 3 on Windows) against your game directory. The script verifies original instruction bytes before writing and validates the patched PE checksum via `imagehlp.dll`.

### Notes
- **Steam File Verification**: Running Steam's *"Verify integrity of game files"* will overwrite the patched `RailRoads.exe` with the unpatched original; re-apply the patch afterward if needed.
- **Reverting**: Delete `RailRoads.exe` and rename `RailRoads.exe.bak` back to `RailRoads.exe`.

---

## Disclaimer

This is an unofficial community patch provided as-is. *Sid Meier's Railroads!* is a trademark of Firaxis Games / 2K Games / Take-Two Interactive. No copyrighted game binaries or assets are included in this repository.
