# PS5 14.40 — userland primitive (ARW + forged native call + SROP + GOT map)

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

## The one blocker

`store_rax` = `mov [rdi],rax; ret` (`48 89 07 c3`), the gadget that writes a
syscall result (`rax`) back to a buffer. Known on 14.00/14.10 at `0x385af` and
14.23 at `0x40585af`; on 14.40 the `.text` is recompiled and XOM, so the RVA is
unknown and cannot be read from userland. We are brute-forcing it by execution
at `B + 0x38A7F + D`. A 14.40 `libSceNKWebKit.sprx` `.text` dump would end this
in one byte-scan.

## Credits

- 14.40 port + console verification: **Nerdykidtech** (Discord `silent2.2_`)
- Chain follow-up: **HandsomeHeise** (GitHub `HandsomeHeise`)
- Bug 267785 source check: **Vicdara**
- Return-to-JS reconciliation + 14.40 addresses: **albatrosify** (GitHub issue #421)

## Contact

Discord **`silent2.2_`** or GitHub `Nerdykidtech`.

## License

See `LICENSE`.
