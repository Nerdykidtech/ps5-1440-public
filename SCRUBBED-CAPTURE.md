# 14.40 scrubbed capture — for V14.00-v14.23-Research [R] record

Author: Nerdykidtech (data behind issue #421). Console: retail PS5,
firmware 26.08-14.40.00, WebKit 616.1.27.211.1, JIT off, XOM on.

Evidence tags: **[B]** = beacon-confirmed on-console · **[C]** = crash-inferred
(OOM/return behavior) · **[D]** = derived (arithmetic, no live read needed).

---

## 0. Conventions (reconciled)

- `V` = CSSFontFace vtable, leaked live each boot via the JSC entry bug. Low-12 of
  `V` is `0xb68` across every boot.
- `module = V - 0x324db68`  (WebKit module base anchor)
- `.text` base `B = V - 0x3265B68`  (page-aligned; `B = module - 0x18000`)
- `wk_ret = V - 0x3263F48 = B + 0x1c20`  (low-14 `0x1c20`)

**GOT index-0 base (ours):** we index `i` from the errno-reference slot at
`module + 0x33523c0`, **measured valid on 14.40** (`value − 0xf890` = page-aligned
libkernel base, `aln=1`). ElNino/PR #412's `0x3352240` errno slot does **not** hold
errno on 14.40 (its value gives a non-page-aligned `lkb`, `aln=0`) — the 14.40
recompile shifted the GOT `+0x180` just as it shifted `.text`. Our `i` indices are
**empirically derived** (sweep + behavior), not from a symbol table.

## 1. Anchors (module-relative)

| name | value | low bits | evidence |
|---|---|---|---|
| `wk_ret` | `0x1c20` | `0xc20` | [B] read-back is a real `ret` (`surv=1`) |
| `w18` (NativeExecutable+0x18) | `0x2ad34e9` | `0x4e9` | [B] read across ≥4 boots, stable |
| errno ref (ours) | `0x33523c0` | `0x3c0` | [B] `val − 0xf890` = page-aligned lkb |
| errno ref (ElNino) | `0x3352240` | `0x240` | [B] same check (for cross-map) |

## 2. GOT map (both conventions)

| symbol | our `i` | our abs (module-rel) | ElNino `GOT[]` | ElNino abs | evidence |
|---|---|---|---|---|---|
| getpid | `1` | `0x33523c8` | `1` | `0x3352248` | [B] returns a pid |
| sleep | `379` | `0x3352f98` | `392` | `0x3352e80` | [B] hangs (p1178) |
| longjmp* | `635` | `0x3353798` | `663` | `0x33536f8` | [B] hang (p1178) + invalid-RIP crash (p1184) |
| setjmp* | `640` | `0x33537c0` | `668` | `0x3353720` | [B] `setjmp+0x1b` (G1) works |

\* Our `i=635`/`i=640` are **behavior-confirmed** longjmp/setjmp-family entries
(they restore a forged jmp_buf and jump), measured **different functions** than
ElNino's canonical `GOT[663]`/`GOT[668]` (`CMP ljSame=0 sjSame=0`) — likely a
different libc longjmp-family relocation (`__longjmp`/`_setjmp` vs
`longjmp`/`setjmp`), **not** a base error.

## 3. Primitives

| primitive | status | evidence |
|---|---|---|
| ARW + addrof (bug 267785) | ✅ | [B] `ARWREAD/WRITE/RETARGET/RAW true` (p1000) |
| forged native call (`rdi=m_scope`) | ✅ | [B] `cos0=1` (p1165) |
| SROP via `setcontext(422)` | ✅ | [B] `getpid → ret → setcontext(sleep)` hang (p1191/1192) |
| `longjmp → G1(setjmp+0x1b) → sleep` | ✅ | [B] hang (p1178) + invalid-RIP crash (p1184) |
| recompile verdict (14.40 vs 14.23) | ✅ | [D] low-12 arithmetic: `w18 0x4e9/0xcc9`, `wk_ret 0xc20/0x750` |
| **`store_rax` (`mov [rdi],rax; ret`)** | ❌ MISSING | — the single remaining blocker |

## 4. What we need

The 14.40 WebKit `.text` RVA of `store_rax` = `mov [rdi],rax; ret` (bytes
`48 89 07 c3`), relative to `wk_ret` (`0x1c20`) or `.text` base `B`. Everything
else in the userland→SROP chain is complete and the 14.00/14.10/14.23 reference
values we hold are: `store_rax 0x385af` (14.00/14.10), `0x40585af` (14.23),
`wk_ret 0x1750` (14.00/14.10/14.23) vs `0x1c20` (14.40).
