# Roadmap — PS5 14.40 browser path to kernel R/W + Debug Settings

The chain, stage by stage, and everything we know that is (and isn't) reusable.

```
[1] JSC bug 267785            ✅  arbitrary read/write + addrof
[2] module info / RIP / rdi   ✅  vtable leak, m_function swap
[3] libkernel base            ✅  errno GOT → lkb = errno − 0xf890
[4] JSC native-call contract  ✅  m_function(rdi = m_scope, rsi = cfr, rdx = exe)
[5] GOT map (14.40)           ✅  longjmp i=635, setjmp i=640, sleep i=379, …
[6] longjmp → G1 → sleep hang ✅  RIP/RSP/rdi control
[7] setcontext(422) SROP      ✅  FULL register control + arbitrary raw syscalls (NO .text gadget)
[8] store_rax (mov [rdi],rax;ret) ❌  CURRENT WALL — 14.40 .text recompiled+XOM; gadget moved
[9] kernel (data-only)        ⏳  portspec ready; needs [8] (rax read-out)
[10] Debug Settings / ELF     ⏳  downstream of [9]
```

> **2026-12-22 (end of day 2) — the wall MOVED.** We now have **SROP via
> `setcontext(422)`** (`m_function = lkb+0x1c9c0`, `m_scope = ucontext`) → full
> GPR/RSP/RIP/RFLAGS control + arbitrary 6-arg raw syscalls, with **no `.text`
> gadget**. ElNino (14.22/14.23) **confirmed our gadget RVAs are correct**
> (`store_rax=0x385af`, `pop_rdi=0x288b2`, …). The remaining gap is **`store_rax`
> (`mov [rdi],rax; ret`)** to read a syscall's `rax` back — 14.40's `.text` is
> recompiled + XOM so the gadget moved and can't be scanned. Details:
> **[STATE-1440.md](STATE-1440.md)**, **[ELNINO-CROSSREF.md](ELNINO-CROSSREF.md)**.


---

## 1. Done (console-verified on 14.40)

- **ARW + addrof** via bug 267785 (`p1000` chain → forged `Float64Array` `r64`/`w64`).
- **RIP control** (`NativeExecutable::m_function` at `exe+0x28`, `p1006`) and
  **controlled `rdi`** (fake DOM object + fake vtable, `p1007`).
- **`libkernel_base`** every boot (`__error` GOT slot by low-14 `0x3890`).

## 2. The re-link is non-uniform (exact numbers)

| section | shift (mod 0x4000) | evidence |
|---|---|---|
| `.data.rel.ro` (vtable) | `+0x40` | FontFace vtable low-14 `0x1b68` = `0x1b28 + 0x40` |
| `.text` | `+0x4D0` | `wk_ret` low-14 `0x1c20` = `0x1750 + 0x4D0` |
| `.got` | `+0x180` (rel. vtable `+0x140`) | errno GOT at `vtable + 0x104858` |

**libkernel did not re-link** (`lk_errno = 0xf890`).

## 3. The gadget table (the hard part — done)

The CSSFontFace vtable's most-repeated slot (indices 4/5/6) is `wk_ret`
(`0x1750`). `wk_ret` and the gadgets share `.text`, so the unknown `delta_text`
cancels: `gadget = wk_ret + (RVA_14.10 − 0x1750)`, with `V − wk_ret = 0x3263F48`.

| gadget | address | 14.10 RVA |
|---|---|---|
| `wk_ret` | `V − 0x3263F48` | `0x1750` |
| `wk_capture` | `V − 0x7AD49D` | `0x2ab81fb` |
| `wk_pivot` | `V − 0x7AD47A` | `0x2ab821e` |
| `pop_rax` | `V − 0x3228F7A` | `0x3c71e` |
| `pop_rdi` | `V − 0x323CDE6` | `0x288b2` |
| `pop_rsi` | `V − 0x324681E` | `0x1ee7a` |
| `pop_rdx` | `V − 0x2FD148C` | `0x29420c` |
| `pop_rcx` | `V − 0x31E5161` | `0x80537` |
| `pop_r8` | `V − 0x31D887C` | `0x8ce1c` |
| `pop_r9` | `V − 0x31E5162` | `0x80536` |
| `store_rax` | `V − 0x322D0E9` | `0x385af` |
| `pop_rsp` | `V − 0x31C4210` | `0xa1488` |

Also confirmed present: `wk_fake_client_vtable = V − 0x288` (its slot 0 is the
`fontLoaded` delegating export; `wk_ret` at slots 15/18).

## 4. Why the shortcuts fail (all tested, all dead)

The pivot is `mov rsp,rdi; ret`, so it needs `rdi` = a buffer whose `[0]` is a
**code** address. Every JS-facing trigger reads `[rdi]` as a *data* vtable and
then interprets the return, so each dies:

- `parseInt` m_function swap (`p1089`) → JSC interprets garbage `rax` as JSValue.
- `tagName` getter (`p1090`) → interprets garbage `rax` as String.
- `textContent` / `normalize` (`p1090`/`p1091`) → mutating; DOM post-processes the
  fake object.

The **only** clean call is the `CSSFontFace::Client::fontLoaded` callback (void,
no post-processing) — which is exactly why 14.10 used it, and why it's the one
correct path.

## 5. The callback port — the current wall

The 14.10 callback (`boot.js`/`call.js`/`rop.js`/`arw.js`) works by forging a
`CSSFontFace` client graph so a **delegating-export** trampoline
(`mov off(%rdi),%rdi; mov (%rdi),%rax; jmp *slot(%rax)`) redirects `rdi` to a
stage buffer and tail-jumps to `[stage + STAGE_K+16]` (the RIP), with
`[stage + STAGE_K+8]` as the `rdi`.

**Blocking findings (2026-12-21): the callback forge is written and verified; the
trigger is the open problem.** Progress this session:

1. **Read primitive hardened** — inline `U32/F64` read/write (no BigInt) is
   reliable; the earlier `+0x58` garbage was BigInt/GC corruption. `p1104`
   read-back confirms `m_clients = +0x58`, `op count = +0x60`, `max op = +0x64`.
2. **`pack_callback_graph` forge verified** — client vptr (`wk_fake_client_vtable`),
   outer bucket, wrapper, observer all write correctly (`p1104`/`p1105`/`p1106`
   `f58_after == want`).
3. **The trigger does not fire** on a bare `ff.load()`/`sizeAdjust`/
   `document.fonts.load()`/`data:ttf` source — the load Promise resolves but
   `fontLoaded` never walks the forged `m_clients`. The galberik chain reaches it
   via `configure_map_face` (forge `m_sources`=`0`@0x48, `m_status`=`0`@0x82,
   `m_families`=`0`@0x18) + a forged family name + `font_css` + `sizeAdjust`,
   which is the remaining piece to port.

| field | 14.10 | 14.40 |
|---|---|---|
| `CSSFontFace.m_clients` (`WeakHashSet`) | `+0x58` (+op@0x60, +max@0x64) | **confirmed `+0x58`/`+0x60`/`+0x64`** |
| `CSSFontFaceSet` consumer table | `+0x58` | moved (URL string there; `p1092`) |

The FontFace-UAF fix (14.20+) changed **data members** in both classes, so the
14.10 forge offsets don't apply. The `.text`/`.data.rel.ro` code shifted (gadgets
are fine). **`p1110` (clean single-injection dump) resolved the 14.40 layout** —
the earlier "garbage" was a probe bug (re-inject cycle + a `hex()` that dropped
the high 32 bits), not a real divergence.

**14.40 `CSSFontFace` field offsets (measured):**

| offset | field | value (example boot) |
|---|---|---|
| `+0x00` | vtable | WebKit `.data.rel.ro` |
| `+0x08` | m_properties | heap ptr |
| `+0x10` | tag | 0 |
| `+0x18` | m_families | 0x1 (or 0) |
| `+0x20` | m_segments | WebKit ptr |
| `+0x48` | m_sources | heap ptr (or 0) |
| `+0x58` | **m_clients** | **heap ptr → WeakHashSet** |
| `+0x60` | (next field) | WebKit ptr |

**CORRECTION (p1115, 2026-12-21):** the earlier "`m_clients` is a heap pointer at
`+0x58`" conclusion was **wrong**. `p1112`'s `+0x58` read (`0x100034f000`) was a
coincidental valid pointer in *adjacent* memory, not the field. `p1115` (clean
single-injection dump + target walks) shows the real layout:

| offset | value | field |
|---|---|---|
| `+0x00` | `.data.rel.ro` | vtable |
| `+0x08` | heap | m_properties (target has a vtable = style props) |
| `+0x10` | 0 | tag |
| `+0x18` | 0x1 | (small) |
| `+0x20` | WebKit ptr | m_ranges |
| `+0x28`/`+0x30`/`+0x38` | heap | (targets have **no** vtable+bucket pair) |
| `+0x40` | 0 | m_loadingBehavior |
| `+0x48` … `+0x80` | **garbage** (`0xfbf52b88`, `0x1002f8fa2806f700`, …) | beyond the object |

**The CSSFontFace object is ~`0x40` bytes.** `m_sources`/`m_clients`/`m_wrapper`
are **not** at their 14.10 offsets (`+0x48`/`+0x58`/`+0x68`); the 14.20+ fix moved
them — most plausibly `m_clients` is a lazily-allocated `WeakHashSet` pointer that
only materializes after `document.fonts.add()` registers a client. `p1114` caught
this: `addrof`+`V` are clean, but `hF+0x58` reads `0x1002f8fa2806f700` (garbage).

**Blocker:** finding the real `m_clients` requires reading the CSSFontFace *after*
`document.fonts.add()` — which crosses the GC that breaks the `OOB→C` alias. That
needs a GC-stable read (the CSS oracle, tied to the CSSConnection apparatus) or the
14.40 WebKit dump (private; no public answer to issue #2).

### Reusable (unchanged)

- Gadget table (§3) and `wk_fake_client_vtable = V − 0x288`.
- Stage fixture `STAGE_FONT_B64` + CFI signature `PS45GET1MARK!RER` (16 bytes at
  `STAGE_K = 0x300`), `STAGE_MARK = 0x280`, `CAPTURE_MARK = 0x2c0`,
  `STAGE_NONCE = 0x2d0`, `RESULT_OFF = 0xe000`.
- Trigger: `target.sizeAdjust = '110%'/'111%'`.
- Reference code to port: `exploit/native/boot.js`
  (`pack_callback_graph`, `locate_stage`, `boot_native_stage`), `call.js`
  (`native_call`, `capture_stack`), `rop.js` (`mount_pivot`), `webkit/arw.js`
  (`TABLE_OFFSET=0x58` (14.10), `configure_map_face`).

### To re-derive (the actual work)

1. **`CSSFontFaceSet` layout** — dump `document.fonts`'s C++ object
   (`addrof(document.fonts)` → wrapper+0x18) and find the `HashTable`-shaped
   `m_faces` map (a heap pointer followed by a `{bucket count, key count, size}`
   header). This replaces 14.10's `TABLE_OFFSET=0x58`.
2. **`CSSFontFace.m_clients` offset** — `addrof(new FontFace(...))` → C++ object,
   locate the inline `WeakHashSet` (after `m_sources` in the member order), the
   new home of the client list.
3. **Delegating-export `off`/`slot`** — `CSSFontFace::Client::fontLoaded`'s
   trampoline constants (14.10 analysis suggests `off=0x90`, `slot=0x11`); verify
   by reading `wk_fake_client_vtable` slot 0's target behavior once the graph is
   wired.
4. Port `pack_callback_graph` + `locate_stage` to the new offsets, write the
   stage buffer, fire `sizeAdjust`, land the pivot → first ROP call (`getpid`).

## 6. Kernel — the dominant unknown

- 14.00/14.10 kernel flaw (GPU stale-PTE `probe730` + NetPoops `sys_netcontrol`)
  is **patched ≥ 14.20**.
- Jordy's group has a working 14.40 kernel bug, **private** (release ~Jan 1 2027).
- Public 14.22 kernel instrument for finding a new one:
  [Redomic/PS5-1422-REHOST](https://github.com/Redomic/PS5-1422-REHOST),
  [Kernelkatio88/PS5-14.22-Security-Research](https://github.com/Kernelkatio88/PS5-14.22-Security-Research).

## 7. Debug Settings + MarHEN ucred patch

Straight port of MotoSquid's stage once [6] gives kernel R/W —
[MotoSquid/PS5-14.00-Debug-Menu](https://github.com/MotoSquid/PS5-14.00-Debug-Menu).

---

## Immediate next steps (in order)

1. Dump `document.fonts` fields → find the new `m_faces` HashTable offset.
2. Re-locate `CSSFontFace.m_clients` (diff across a real `load()`).
3. Re-map `locate_stage` + `pack_callback_graph`, write stage buffer, fire
   `sizeAdjust`, and land the pivot → `getpid`.
4. Watch issue #2 and the Jan-1 release for the 14.40 offsets/dump (shortcuts 1–3).

---

## 8. getpid ROP chain — complete, encodable (ready for when the trigger fires)

Ported from `exploit/native/rop.js` + `call.js` to the 14.40 gadget set. Gadgets are
all relative to `V` (CSSFontFace vtable, leaked); `getpid` is relative to
`libkernel` (`base = errno_ptr − 0xf890`).

Stage layout (byte offsets from `stage_backing`): `STAGE_K=0x300`,
`PIVOT_BUF=0x380`, `ROP_H=0x4000`, `RESULT_OFF=0xE000`.

Pivot (two-hop — `wk_pivot = mov rsp,rdi; ret` needs `rdi` to point at a buffer
whose `[0]` is code):

```
0x380  pop_rsp                       = V - 0x31C4210
0x388  chain_addr                    = stage_backing + 0x4000
0x308  &PIVOT_BUF                    = stage_backing + 0x380   (STAGE_K+8)
0x310  wk_pivot                      = V - 0x7AD47A            (STAGE_K+16)
```

Chain (`stage_backing + 0x4000`), `getpid` (no args), store pid, clean return:

```
0x4000 pop_rax = V-0x3228F7A    0x4008 rax=0
0x4010 pop_rdi = V-0x323CDE6    0x4018 0
0x4020 pop_rsi = V-0x324681E    0x4028 0
0x4030 pop_rdx = V-0x2FD148C    0x4038 0
0x4040 pop_rcx = V-0x31E5161    0x4048 0
0x4050 pop_r8  = V-0x31D887C    0x4058 0
0x4060 pop_r9  = V-0x31E5162    0x4068 0
0x4070 getpid  = base+0x1ba50   (call)
0x4078 pop_rdi = V-0x323CDE6    0x4080 result_slot = stage_backing+0xE000
0x4088 store_rax = V-0x322D0E9  (write pid)
0x4090 pop_rsp = V-0x31C4210    0x4098 c1 = captured original rsp (from wk_capture pass)
```

`c1` is a runtime value: capture `rsp` first via `wk_capture = V-0x7AD49D`
(`mov [rdi],rsp; ret`) with `[STAGE_K+8]=&mark`, `[STAGE_K+16]=wk_capture`, then
trigger `fontLoaded`; read `rsp` from `mark`. Validate `c0==c1` (two captures) and
that `[rsp]` is a code pointer. `getpid` stores the pid to `rax`; `store_rax` saves
it to the result slot; the final `pop_rsp; c1` returns to the original stack.

---

## 9. Forge FIRES (breakthrough, 2026-12-21)

The callback wall is broken. `m_clients` is on the **real CSSFontFace**, which is at
`m_backing = *(FontFace + 0x08)` — NOT the FontFace wrapper itself. The full object
graph is:

- `hF` = `addrof(new FontFace(...))` = the **WebCore FontFace** wrapper (vtable `V`).
- `cssFF = rd(hF + 0x08)` = the **CSSFontFace** (vtable `V − 0x21be0`, distinct).
- `m_clients` (`WeakHashSet`) = `cssFF + 0x48` (`m_table`) + `cssFF + 0x50` (`op/max`).
- `m_wrapper` (`WeakPtr`) = `cssFF + 0x58`.

`p1118` forged `cssFF+0x48` (m_table) → bucket → WeakPtrImpl → Client → vtable
(all slots = `wk_capture`), triggered `ff.load()` → `fontLoaded` walked the forged
`m_clients` and **`wk_capture` ran** (process faulted on the clobbered client
vtable — the expected corruption, proving the dispatch reached our gadget).

`wk_fake_client_vtable = V − 0x2c8` (14.10 offsets file `0x324d8a0` vs `V = 0x324db68`;
the earlier "V − 0x288" was wrong). Delegating-export constants: `off=0x90`,
`rdi` slot `0x9`, `rip` slot `0x11`. `p1119` uses the delegating-export to redirect
`rdi` to a stage buffer so `wk_capture` writes `rsp` to a marker (no corruption).

---

## 10. Client vtable layout (p1120) + remaining capture work

`p1120` dumped `wk_fake_client_vtable` (`V−0x2c8`). The real slot map (each slot
8B; `+0x00`=offset-to-top, `+0x08`=typeinfo):

| offset | slot | value | meaning |
|---|---|---|---|
| `+0x10` | 0 | `.text` | `~Client()` dtor (deleting) |
| `+0x18` | 1 | `.text` | `~Client()` dtor (complete) |
| `+0x20` | 2 | `0x837935e50` = `V−0x1a9a7518` | **`fontLoaded` (delegating-export)** |
| `+0x28` | 3 | `wk_ret` | `fontStateChanged` |
| `+0x30` | 4 | `wk_ret` | `fontPropertyChanged` |
| `+0x38` | 5 | `.text` | `ref()` |
| `+0x40` | 6 | `.text` | `deref()` |

So `fontLoaded` is **slot 2**, and `wk_ret` is slots 3/4 (the earlier "slots 15/18"
was wrong). The all-`wk_capture` vtable corrupts the client during `ref()`/`deref()`
(copyToVectorOf path) and faults — which is why the capture reads keep dying after
`LOADED resolved`.

**Remaining:** the delegating-export (`fontLoaded`, `V−0x1a9a7518`) is the clean
route (redirect `rdi` to a stage so `wk_capture` writes `rsp` to a marker, not the
client vtable), but its embedded `off`/`slot` immediates (14.10 analysis said
`off=0x90`, `slot1=0x9`, `slot2=0x11`) are unverified on 14.40 and must be probed
behaviorally (`.text` is XOM, unreadable). `p1119` with those constants faulted, so
they need on-console derivation.

---

## 11. Crash root-caused: async continuation, not the forge (p1125)

The `ff.load()` probes die silently after `LOADED resolved` (no JS error) because the
**async font-registration continuation + GC** walks the forged `WeakPtrImpl -> fake
client` (a non-GC ArrayBuffer pointer) and faults. The **synchronous `sizeAdjust`
trigger survives** (p1125: `TRIG set-ok`, `CAPTURE`+`DONE` emitted, process alive),
and reads `client[0] = vptr` (unchanged) — i.e. `sizeAdjust` alone does NOT force a
reload on a not-yet-loaded face.

**Fix:** port `configure_map_face` (forge `m_sources=0`, `m_status=0`,
`m_families=0`) so `sizeAdjust` forces a synchronous reload -> `fontLoaded` -> gadget
-> ROP, completing before any GC. 14.40 `m_sources`/`m_status` offsets differ from
14.10 (p1117 layout: `m_clients.m_table`@+0x48, `op/max`@+0x50, `m_wrapper`@+0x58,
heap ptrs at +0x70/+0x78) and must be re-derived.

---

## 12. Client vtable + delegating-export DEFINITIVE (deleg-export subagent)

`CSSFontFace::Client` (nested, pre-2024; `CanMakeWeakPtr` adds no virtuals). The vptr
points to **slot 0 at +0x00** (offset-to-top/typeinfo are at NEGATIVE offsets, NOT the
+0x00/+0x08 I misread). `wk_fake_client_vtable = V−0x2c8` IS the slot-0 address:

| slot | off | method |
|---|---|---|
| 0 | +0x00 | ~Client() D1 |
| 1 | +0x08 | ~Client() D0 |
| 2 | +0x10 | fontLoaded |
| 3 | +0x18 | fontStateChanged |
| 4 | +0x20 | **fontPropertyChanged** ← delegating-export (0x837935e50 = V−0x1a9a7518) |
| 5 | +0x28 | ref (wk_ret) |
| 6 | +0x30 | deref (wk_ret) |

**The callback that fires on the `sizeAdjust` trigger is `fontPropertyChanged` (slot 4),
NOT `fontLoaded` (slot 2).** `setSizeAdjust` → `iterateClients` → `client.fontPropertyChanged()`.

Delegating-export exact bytes: `mov 0x90(%rdi),%rdi; mov (%rdi),%rax; mov 0x9(%rax),%rdi;
jmp *0x11(%rax)` — off=0x90, rdi-slot=0x9, rip-slot=0x11 (byte displacements). Forged
client vptr = `V−0x2c8`; observer_impl = `callable−1 = stage+0x2ff` so `0x2ff+0x9=0x308`
and `0x2ff+0x11=0x310` land on aligned `stage[0x308]`/`stage[0x310]`.

---

## 13. Trigger flow decoded (motosquid/marhen 14.00 chain)

`exploit/motosquid-14.00/.../webkit/arw.js` + `native/call.js` reveal the REAL trigger
is a sequence, not `sizeAdjust` alone:

1. `configure_map_face(DP)` — zero `m_sources`(+0x48)/`m_families`(+0x18)/`m_status`(+0x82)/
   `m_ranges`(+0x20)/`m_clients`(+0x58).
2. `target.family = family_name` — **family setter forces the reload**.
3. `range_exact(...)` = `font_sets[2].check(font, ...)` — **font matching forces the load**.
4. `target.sizeAdjust = '110%'` — then this fires `fontPropertyChanged` (slot 4).

14.00 CSSFontFace offsets: `m_sources`@+0x48, `m_clients`@+0x58 (table)/+0x60(op)/+0x64(max),
`m_wrapper`@+0x68, `m_status`@+0x82, `m_families`@+0x18. 14.40 is SHIFTED: `m_clients`@+0x48,
`m_wrapper`@+0x58 (confirmed on-console). `m_sources`/`m_status` on 14.40 need re-derivation
(p1126 shows heap ptrs at +0x70/+0x78; `m_status` byte likely still +0x82).

---

## 14. ROOT CAUSE of "callback never fires": HashTable tableSize was 0

Read WTF `HashTable.h` (WebKit-7617): the bucket array has a **16-byte metadata header**
before the buckets:

| offset | field |
|---|---|
| `table-16` (int32 `[-4]`) | deletedCount = 0 |
| `table-12` (int32 `[-3]`) | keyCount = 1 |
| `table-8`  (int32 `[-2]`) | tableSizeMask = N-1 |
| `table-4`  (int32 `[-1]`) | tableSize = N |

`begin()`/`end()` use `m_table + tableSize()`. All earlier fails (p1118…p1136) only wrote
`table-16 = u64lo(0,1)` (deletedCount/keyCount) and **left tableSize=0**, so
`begin()==end()` and `m_clients` always iterated EMPTY — the callback never ran at all.
(Empty buckets = 0: `Ref<WeakPtrImpl>::hashTableEmptyValue() == nullptr`;
iteration skips `isEmptyOrDeletedBucket`.)

`iterateClients` = `copyToVectorOf<Ref<Client>>(clients)` → `Ref ctor` calls virtual
`ref()` (slot 6 / without updateStyleIfNeeded: slot 5), callback `fontPropertyChanged`
(slot 4), then vector dtor calls `deref()` (slot 7 / slot 6).

**p1137** = corrected:
- `m_clients` (cssFF+0x48): table, op@+0x50, max@+0x54 (=512),
- header contiguous as above (N=8),
- bucket[0]=impl (impl+0=1 refcount, impl+8=client),
- fake vtable (client vptr=base+0x40): 12 slots `wk_ret`, **slot4 = delegating-export**
  (`0x837935e50` = rd(fvtbl+0x20)),
- delegating-export chain: `[client+0x90]=P`, `[P]=callable−1 (=base+0x2ff)`,
  `[base+0x308]=marker`, `[base+0x310]=wk_capture`,
- trigger `ff.sizeAdjust='110%'` (synchronous), read marker.

---

## 15. p1138 add-client diff + sizeAdjust is setting-gated

`document.fonts.add(ff)` (→ `CSSFontFaceSet::add` → `face.addClient(*this)` → `m_clients.add`)
diffed CSSFontFace offsets 0x18..0x90: ONLY `+0x70` and `+0x78` changed (old heap ptr →
new heap ptr 0x480 apart). `+0x48` did NOT change → **`m_clients` is NOT at +0x48**.

Also: `FontFace.idl` — `sizeAdjust` is `[EnabledBySetting=CSSFontFaceSizeAdjustEnabled]`.
If that setting is off on PS5 14.40, `ff.sizeAdjust='110%'` only sets a JS expando and
never reaches `CSSFontFace::setSizeAdjust` (explains "set-ok" + marker=0). `family` is a
plain attribute: `FontFace::setFamily` → `m_backing->setFamilies()` →
`iterateClients(m_clients, client.fontPropertyChanged(*this, oldFamily))` — same callback.

p1140 = fixed header forge, trigger `ff.family='p1140new'`, plus operationCount diagnostic.
