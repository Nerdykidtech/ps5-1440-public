# From ARW to module info and control-flow hijack (14.40, console-verified)

Follow-up to [LEAK-TO-ARW.md](LEAK-TO-ARW.md). Everything below ran on the retail
PS5 on firmware **26.08-14.40.00** through the User's Guide WebView. Probe names
refer to `document/en/ps5/probes/pNNNN.html`.

## TL;DR

| Step | Result | Probe |
|---|---|---|
| 1 | `addrof(document.body)` wrapper → wrapped C++ object `h` at **wrapper+0x18** → `h[0]` is a vtable pointer in module `.data.rel.ro` | p1001, p1002 |
| 2 | Vtable slots are module code pointers; **`.text` is execute-only (XOM)** — reading a code page kills the page | p1004 (`XOMTEST`) |
| 3 | JSFunction cell → executable at **cell+0x18** → `NativeExecutable`; **`m_function` (JSNative) is at exe+0x28** | p1004 |
| 4 | **m_function confirmed by swap**: write JSON.parse's m_function into parseInt's executable → `parseInt('{"x":42}')` returns `{x:42}` | p1005 |
| 5 | **RIP control**: write an arbitrary leaked code pointer into `exe+0x28`, call `parseInt` → page dies at the target | p1006 |
| 6 | **Controlled `rdi`**: fake DOM wrapper + fake C++ object + fake vtable (all slots poisoned); `document.body.tagName` → virtual `Node::nodeName()` → page dies at our slot with `rdi` = fake object | p1007 |
| 7 | Readable data around the vtable is WebKit/JSC function-pointer tables; **no libc/GOT cluster within ±1 MB** | p1010–p1014 |
| 8 | ±8 MB data scan is not possible — the window starts below the mapped data segment | p1015 |

## 1. Wrapper → C++ object → vtable

`victim[0] = document.body;` then read the victim butterfly (`B`) through the
fake Float64Array gives the JS wrapper cell (`wB`). The wrapper's 16 words:

- `+0x00` JSCell header
- `+0x08` heap pointer
- `+0x10` heap pointer
- **`+0x18` = wrapped C++ `Node*`** (`h`)
- `h[0]` = vtable pointer in module data (e.g. `0x82fbb9808`)
- `h[1..]` = DOM node fields

`vptr` points into `.data.rel.ro`; the slots are module code pointers. The vtable
has no RTTI: `[vptr-0x10]` (typeinfo) is **0** (p1008), so the class name cannot
be read from typeinfo.

A blind ELF page-walk from a code pointer dies: the mapping ends at a gap 4 MB
below the pointer (p1001/p1002: `SCAN pp=1024` then WebContent death). Do not
page-walk to an ELF header.

## 2. `.text` is XOM (execute-only)

p1004's last step reads one qword at a real code pointer (`vtable slot0`):
the page dies immediately after `XOMTEST reading code at 0x…` and `XOMOK`
never appears. Code bytes cannot be read with ARW, so no gadget scanning and no
"read ELF header then compute base" tricks. Only data/rodata (vtable pages, atom
strings, heap) is readable.

## 3. JSFunction / NativeExecutable layout

`parseInt` and `JSON.parse` are `JSFunction` cells:

```
cell+0x00  JSCell header
cell+0x08  heap ptr (differs per function)
cell+0x10  heap ptr (same for both)
cell+0x18  NativeExecutable*        <- executable pointer
```

`NativeExecutable` words (`exe+0x00 … +0x38`, p1004/p1005):

```
+0x00 header
+0x08 heap
+0x10 heap
+0x18 shared code ptr   (same for parseInt / JSON.parse)
+0x20 shared code ptr   (same)
+0x28 JSNative m_function  <- differs: parseInt 0x8194aec08 / JSON.parse 0x8194aef30
+0x30 shared ptr
+0x38 heap
```

### Confirmation (p1005)

```
CELLS  pi=0x10008d2c40 jp=0x10007604a0
EXES   pi=0x10007105e0 jp=0x10007118a0
W5     pi=0x8194aec08 jp=0x8194aef30
BEFORE parseInt(42)=42
AFTER  parseInt(json)=[object Object]
AFTER2 typeof=object x=42
RESTORED w5pi back
GCOK survived churn=10
```

## 4. RIP control (p1006)

Overwrite `parseInt`'s `exe+0x28` with `document.body`'s vtable slot0 (a C++
virtual function, not a JSNative) and call `parseInt('x')`:

```
MFN      cell=0x1010d74180 exe=0x1010d3e160 mfn=0x8205cac08
SLOT0    wB=0x10003313c8 h=0x10001dd340 vptr=0x823795808 slot0=0x8222d8670
HIJACKED mfn 0x8205cac08 -> 0x8222d8670; calling parseInt now
```

No `AFTER` — the page died on the call. That is arbitrary code-target control
with the JSNative calling convention `(JSGlobalObject*, CallFrame*)`.

## 5. Controlled `rdi` via a fake DOM object (p1007)

The wrapper's wrapped-object field (`wB+0x18`) can be pointed at a fake C++
object in controlled heap memory (a double array's butterfly):

1. allocate `VT = new Array(128)` (fake vtable), find its butterfly `bfVT`
   via `addrof(VT)` → cell+0x08;
2. allocate `FO = [1.1,1.1,1.1,1.1]`, find `bfFO`;
3. write `slot0` (a leaked code pointer) into every one of the 128 slots of
   `bfVT`;
4. write `bfVT` into `FO[0]` (fake object's vptr) and `bfFO` into `wB+0x18`.

Trigger: `document.body.tagName` (not `nodeType` — JSC encodes NodeType in the
JSCell JSType bits, so `nodeType` never touches the wrapped object). `tagName`
calls `Element::tagName()` → virtual `Node::nodeName()` → our fake vtable:

```
BODY     wB=0x10104fc2e8 h=0x10001dd340 vptr=0x82fbb9808 slot0=0x82e6fc670
TAGNAME-BEFORE BODY
FAKED    bfFO.vptr=0x10104f0b18 wrapper.h=0x10008ac140 all slots->0x82e6fc670
```

No `TAGNAME-AFTER` — the virtual dispatch called our chosen pointer with
`rdi = fake object`. This is the "call any leaked code pointer with a
controlled first argument" primitive.

## 6. Searching for a foreign (libc/GOT) code pointer

Because `.text` is XOM and the offsets of the WebKit image are unknown, the
only way to name a target (e.g. `system`) would be to find a libc pointer in
readable data (GOT / dynamic tables). Probes p1010–p1014 histogram pointer
qwords in a window around `vptr`:

- ±64 KB (p1010): 14,845 pointer-like qwords, buckets `0x833…` (6,877),
  `0x831…` (6,251), `0x832…` (1,255), `0x834…` (282), `0x81b…` (180).
- ±1 MB (p1011): 143,023 pointer-like qwords, buckets `0x833…` (72,137),
  `0x835…` (45,523), `0x836…` (13,125), `0x834…` (9,277), `0x80c…` (1,914).
- p1013 labels the JSC bucket from `parseInt` executable word3 and excludes
  the WebKit range; the remaining bucket was `0x82d…` — p1014 showed all 1,914
  entries are the **same value** (`0x83fd8d230`), a WebKit data table, not GOT.
- p1015 (±8 MB) dies on the first read: the scan starts below the mapped data
  segment.

So: no libc/GOT pointers in ±1 MB around the vtable; the data segment edge is
close. Finding libc by scanning needs a boundary map first.

## 7. Reusing the 14.00/14.10 chain

The public 14.00/14.10 research
([ZigZagBoi1/V14.00-v14.23-Research](https://github.com/ZigZagBoi1/V14.00-v14.23-Research),
[MotoSquid/PS5-14.00-Debug-Menu](https://github.com/MotoSquid/PS5-14.00-Debug-Menu))
splits into reusable pieces and firmware-specific pieces:

**Reusable on 14.40**

- **Structure of the userland→kernel bridge**: in-process arbitrary read/write
  → fake client vtable → ROP pivot → native calls (`shm_open`, `mmap`, `socket`,
  `sendto`, `nanosleep`) → kernel payload → Debug Settings flag writes +
  MarHEN ucred patch.
- **Per-firmware offsets file format** (`src/firmware/offsets/14.10.js`):
  `wk_pivot`, `wk_pop_rdi_ret`, `wk_pop_rsi_ret`, `wk_pop_rdx_ret`,
  `wk_pop_rsp_ret`, `wk_errno_got`, `wk_strerror_got`, `lk_errno`, `lk_close`,
  `lk_notify`, etc. — a template for a 14.40 file.
- **Kernel path**: the proven 14.00 kernel exploit (`probe730`, GPU
  stale-PTE technique from mja00) plus the Debug Settings writes and the
  ucred/filesystem patch.

**Not reusable as-is**

- The WebKit foothold (FontFace UAF / CSSFontFaceSet vtable) is patched on
  14.40 — we already replaced it with the JSC bug 267785 chain in this repo.
- The 14.00/14.10 WebKit gadget offsets are build-specific. 14.40 is WebKit
  616.1.27.211.1; it needs its own offsets file and heap calibration.
- The kernel flaw used by the 14.00/14.10 chain is listed by the project as
  closed from 14.20 onward (14.20+ is "analysis only"), so a 14.40 kernel
  primitive still has to be found.

**Bottom line**: 14.40 has the front half (userland ARW + RIP + controlled-rdi)
but not the back half (module base/offsets, kernel bug). The 14.00/14.10 repo
is the blueprint for the back half, not a drop-in.

---

## GOT hunt and the 14.40 offset problem (p1016–p1048, 2026-12-21)

**Readable data window**: `vptr−0x6ed000 … vptr+0x1b0000` (≈8.6 MB). Bounded
above (`vptr+0x1e0000` is unmapped, p1034) and below (hole at `vptr−0x6ee000`).

**Full-window scan technique** (p1031+): allocation-free loop, 16-byte steps,
`setTimeout` chunks, and the fake `Float64Array` injected only inside a chunk and
restored to the real `MK` before anything allocates. Without the restore a GC
during the scan kills WebContent (that is what killed p1027–p1030, not a page
fault).

**Results**

- No GOT with libkernel/libc entries in the window: 77,240 pointers to other
  modules, **runs of ≥8 = 0** (p1032).
- A pointer cluster at `vptr+0x188fd8`: 1,534 pointers into ~10 module buckets
  in per-module runs (131 / 128 / 85 / 48) — an import table, but not the
  libkernel/libc GOT (p1035, p1039, p1042).
- Smallest module in the cluster: 43 pointers spanning 0x34F0. Its `.text` is
  execute-only too (reading a pointer into it kills, p1042).
- **Public 14.00/14.10/14.23 offsets do not match 14.40.** No pointer at
  `M+0x3352240` (14.00 `wk_errno_got`), and `vptr−0x324db28` is not 0x4000-aligned
  (p1044–p1045).
- libkernel base candidate `0x8fd870000` (three GOT slots point at
  `base+0x49a0` = 14.00 `lk_notify`, p1045–p1046), but calling `base+0x1c500`
  (`lk_close`) or `base+0x49a0` kills WebContent (p1046, p1048) — the offset
  table differs, or JSC rejects the non-JSValue return.

**Where it stops**: `.text` is execute-only in every module, so no code read and
no gadget derivation on the console. What is needed is a 14.40 WebKit/libkernel
offset table or module dump.
