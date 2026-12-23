# ElNino (14.22/14.23) cross-reference — what it confirms + the gadget table

Source: `/tmp/elnino` = `BreadJS/elnino` (BreadJS & Ascend), a 14.22/14.23 WebKit
chain. Reviewed 2026-12-22. This file captures what it *confirms* about our 14.40
work and the mechanism we're missing one piece of.

## 1. It confirms our gadget table (exactly)

ElNino `src/firmware/offsets/14.23.js` lists WebKit `.text` gadget RVAs. They are
**our 14.10-derived RVAs, shifted `+0x4020000`** (14.20/14.23 = 14.10 + 0x4020000,
uniform):

| gadget | 14.10 RVA (ours) | 14.23 (ElNino) | bytes |
|---|---|---|---|
| `wk_ret` | 0x1750 | 0x4021750 | `ret` |
| `pop_rdi` | 0x288b2 | 0x40488b2 | `pop rdi; ret` |
| `pop_rsi` | 0x1ee7a | 0x403ee7a | `pop rsi; ret` |
| `pop_rdx` | 0x29420c | 0x42b420c | `pop rdx; ret` |
| `pop_rcx` | 0x80537 | 0x40a0537 | `pop rcx; ret` |
| `pop_r8` | 0x8ce1c | 0x40ace1c | `pop r8; ret` |
| `pop_r9` | 0x80536 | 0x40a0536 | `pop r9; ret` |
| `pop_rax` | 0x3c71e | 0x405c71e | `pop rax; ret` |
| **`store_rax`** | **0x385af** | **0x40585af** | **`mov [rdi], rax; ret`** |
| `pop_rsp` | 0xa1488 | 0x40c1488 | `pop rsp; ret` |

So our V-derived derivation was correct *in principle*; the reason they crash on
14.40 is that 14.40's `.text` is **recompiled** (gadgets moved independently), not
shifted. `wk_ret` still works (`V−0x3263F48`), but `store_rax = wk_ret + (0x385af−0x1750)`
(`= V−0x322D0E9`) crashes.

## 2. The result-read mechanism (what we're missing)

`native_call` (`src/native/call.js`) + `build_call_sequence` (`src/native/rop.js`):

```
pop_rax(sysno); pop_rdi(a0); pop_rsi(a1); pop_rdx(a2); pop_rcx(a3); pop_r8(a4); pop_r9(a5);
call <syscall_wrapper>;           # libkernel stub+7  (mov r10,rcx; syscall; ret)
pop_rdi(&result); store_rax;      # mov [rdi],rax; ret  → writes rax into a stage slot
```

JS then reads the result from the stage slot. **The one gadget we lack is `store_rax`.**

With our setcontext SROP, the same loop is:
`setcontext(U: rax=sysno, args, RIP=stub+7) → syscall → G1(pop rdi=&slot) → store_rax → setcontext(next)`.

## 3. Other confirmations / useful bits

- **syscall wrapper = libkernel stub + 7** (`mov r10,rcx; syscall; ret`) — we already
  have this via setcontext (rax=sysno, RIP=stub+7).
- **`_setjmp`/`_longjmp`** (delta `0x50`, no sigprocmask) — they use these instead of
  `setjmp`/`longjmp`. We confirmed `setjmp`'s `__libc_sigprocmask` crashes on 14.40, and
  `setjmp+0x1c` = the save body (= `_setjmp` functionally) — but our overlap still
  crashes at the trampoline post-check, not at sigprocmask.
- **Return-to-JS** = longjmp back to a jmp_buf captured via a CSSFontFace *callback*
  (which invokes setjmp with rdi=buffer, no trampoline post-check). We don't have that
  callback (dead on 14.40), which is why we use the m_function trampoline (with post-check).
- `lj_delta` (longjmp−setjmp) = 0x50 for their `_setjmp`/`_longjmp` pair (ours: 0x7b0 for
  the full setjmp/longjmp).

## 4. Implication for 14.40

We have everything except `store_rax` (and/or a working return-to-JS). The concrete
next step is **brute-force `store_rax`** near `V−0x322D0E9` (testing candidates as
`mov [rdi],rax; ret` via the m_function oracle + read-back), using the known recompile
deltas: `+0x4D0` (wk_ret), `+0x16350` (w18−wk_ret), `+0x4020000` (14.10→14.20/23).
