# PS5 14.40 — userland primitive + kernel-stage research

ARW · return-to-JS (no gadgets) · GPU stale-PTE DMA · parked-thread kernel-call (`p1263`) · fd-table reclaim (`p1260`)

Independently derived on retail PS5 firmware **26.08-14.40.00** (WebKit
616.1.27.211.1, JIT off, XOM on). To our knowledge the **first 14.40 userland
primitive made public** — no public 14.40 dump, gadget table, or offsets existed
prior to this work.

## Status

| primitive | status |
|---|---|
| Heap leak + ARW + addrof (bug 267785 ported to 14.40) | ✅ console-verified |
| Forged native call (`rdi = m_scope`, `rsi = cfr`, `rdx = exe`, `rax = jf`) | ✅ |
| 14.40 GOT map (errno-anchored) | ✅ |
| SROP via `setcontext(422)` (full register control + raw syscalls) | ✅ |
| `longjmp → G1(setjmp+0x1b) → sleep` pivot | ✅ |
| `store_rax` (`mov [rdi],rax; ret`) — the last gadget | ✅ **retired** (return-to-JS avoids it) |
| CSSFontFace-callback **return-to-JS** (no `store_rax`) | ✅ console-verified (setjmp capture at `module+0x1ABF68D`) |
| GPU stale-PTE DMA (read/write, batched) | ✅ console-verified (`p1260`/`p1263`) |
| fd-table reclaim (mass-dup → fake-pipe) | ⏳ blocked: ~90-trigger ceiling + `rax` read |
| **parked-thread kernel-call** (`p1263`) | 🔄 **thread stacks land** (`hits=6`), trap frame verified; blocked: one-shot GPU submit + 14.40 `pcb` layout |
| ★Debug Settings | ❌ not reached |

## Key facts (all measured on-console)

- WebKit `.text` base `B = V − 0x3265B68` (`V` = CSSFontFace vtable, leaked live).
- `wk_ret = B + 0x1c20` (14.00/14.10/14.23 was `0x1750` — 14.40 is a recompile).
- `w18 = rd(NativeExecutable+0x18)` → RVA `0x2ad34e9`.
- errno GOT at `module + 0x33523c0` (`module = V − 0x324db68`). The 14.10/14.23
  slot `0x3352240` shifted `+0x180` on 14.40 (GOT moved with the recompile).
- GOT map: `getpid i1`, `sleep i379`, `longjmp i635`, `setjmp i640` (indexed from errno).

## Return-to-JS (verified — collaboration with albatrosify)

Full return-to-JS executor verified on-console: `setjmp` capture at `module+0x1ABF68D` →
`setcontext` raw `getpid` syscall (`syscall_entry = getpid+7`) → `ret` → back to JS (no OOM).
`store_rax` is fully retired.

`store_rax` may be avoidable entirely via a CSSFontFace-callback return-to-JS
(setjmp capture → longjmp). Addresses reconciled with **albatrosify** on GitHub
issue #421 and verified on-console:

| address | value (module-relative) |
|---|---|
| CallableWrapper vtable (K1) | `0x3142570` (slot0 = `wk_ret`, slot2 thunk `0x7D7D70`) |
| CSSFontFaceSet vtable | `0x324D948` |
| captured setjmp RIP | `0x1ABF68D` |
| CSSFontFace (`m_backing`) | `FontFace_wrapper + 0x30` (14.40 gained a secondary `CSSFontFaceClient` vtable at `+0x20`) |
| setjmp / longjmp pair | GOT `i658` / `i653` (delta `0x50`) |

Note: the ElNiño/14.20 offset family (`0x72xxxxxx`) is a `+0x4020000`-biased
convention; the values above are in the galberik/module-relative convention.

## Kernel stage (14.40) — where the wall is now

The userland primitive above is finished (no gadget needed). The kernel stage is
the live work; both live routes are stuck **short of a kernel call**:

- **`p1260` — fd-table reclaim** (port of PR #415, 14.20): GPU stale-PTE DMA,
  2048×dup fd-table growth and the `fde_file` scan are tap-verified; blocked by
  the ~90-trigger setcontext ceiling and the missing `rax` read
  (`fcntl(F_GETFL)` result).
- **`p1263` — parked-thread kernel-call** (primary; ports TLG fd18):
  - **works** — GPU stale-PTE readback with one batched DMA submit (N×28-byte
    PM4 packets, IBD count N×7); 128 Web Workers drain the 128-entry
    kernel-stack cache; 16 `thr_create` threads park in `select`; their kernel
    stacks **land in the freed victim pages** (`hits=6` in one run); hit test is
    KASLR-free (`page+0x3a18 == syscallEntryB+5`, `page+0x3a30` = the thread's
    user rsp → `wid`); full hit-page dumps through the stale GPU PTE.
  - **blocked** — the GPU submit runs **only once per process** (so the same run
    cannot both scan and arm the pcb), the 14.40 saved-context (`pcb`) is not at
    14.10's offsets (`0x7ff8…` poison), and waking the thread crashes the
    console.

Full detail: **[PARKED-THREAD-1440.md](PARKED-THREAD-1440.md)**.

`store_rax` (`mov [rdi],rax; ret`) — the gadget that used to be "the last
blocker" — is retired: the return-to-JS executor does the raw syscalls and
returns to JS without it.

## Credits

- 14.40 port + console verification: **Nerdykidtech** (Discord `silent2.2_`)
- Chain follow-up: **HandsomeHeise** (GitHub `HandsomeHeise`)
- Bug 267785 source check: **Vicdara**
- Return-to-JS reconciliation + 14.40 addresses: **albatrosify** (GitHub issue #421)
- Kernel-stage reference implementations: **TLG** fd18/fd16 (parked-thread
  kernel-call, 14.10), **mja00** (GPU stale-PTE / thread-stack reclaim, 14.22),
  **Unkown607** PR #415 (14.20 kernel stage), **Roshke** (PR #412 chain)

## Contact

Discord **`silent2.2_`** or GitHub `Nerdykidtech`.

## License

See `LICENSE`.
