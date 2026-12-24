# p1263 — parked-thread kernel-call on PS5 14.40

**Status (2026-12-24):** the reclaim works — a parked thread's kernel stack lands in the
freed victim pages and its trap frame is verified — but the chain stops before a kernel
call: the GPU submit is **one-shot per process** and the 14.40 saved-context (`pcb`)
layout is not where 14.10 had it. No kernel R/W, no Debug Settings yet.

Probe: [`document/en/ps5/probes/p1263.html`](document/en/ps5/probes/p1263.html) ·
notes: [`STATE-1440.md`](STATE-1440.md) §145–150.

This route ports the **TLG fd18 / fd16 "parked-thread kernel-call"** idea (14.10) to
14.40 as the alternative to the p1260 fd-table reclaim (blocked on the ~90-trigger
setcontext ceiling and the missing `rax` read).

---

## The idea

1. Free a shm victim; the **GPU PTEs stay stale** and still point at the freed pages.
2. Drain the FreeBSD **kernel-stack cache** and spray `thr_create` threads; a parked
   thread's **kernel stack page** lands on one of our freed pages.
3. Through the stale GPU PTE, **rewrite the parked thread's saved context (`pcb`)** so
   that waking it (SIGURG) makes it run a kernel function (`copyout`/`copyin`) with
   chosen arguments.
4. From that kernel R/W: `ucred` → root, `security_flags` → ★Debug Settings.

Steps 1–2 are done (below). Step 3 is blocked: the write is one-shot and the 14.40
pcb location is unknown.

---

## Pipeline (implemented in `p1263.html`)

```
ARW / CAP / LK  (p1250 userland: setcontext raw-syscall loop, no gadgets)
  -> GPU page     shm mmap 0x640000000 (0x4000, prot 0x33, MAP_FIXED|MAP_SHARED)
                  /dev/gc ioctl 0xC0108102 PM4 DMA_DATA
  -> victim       shm mmap 0x641000000 (0x40000 = 16 x 0x4000 pages), prot 0x11
                  (READ|0x10 GPU_READ), MAP_PRIVATE|MAP_FIXED (0x12)
                  pwrite 0x41 fill -> mlock -> mprotect 0x13 -> mprotect 0x33
  -> free         ftruncate(vFd,0) + close(vFd)          (GPU PTEs stay stale)
  -> drain        128 Web Workers (new Worker(blobURL)) before the free
                  + prefault ChainBase (touch each 0x1000 page)
  -> spray        16 x thr_create(430), select ucontext:
                  rip=syscall_entry, rax=93, rdi=1, rsp=user stack in ChainBase
  -> scan         ONE batched GPU DMA submit: 16 copies, window per page
                  hit test (KASLR-free):  page+0x3a18 == syscallEntryB+5
                  (page+0x3a30 = the thread's user rsp -> names the spray slot `wid`)
  -> (blocked)    pcB arm -> wake -> copyout/copyin
```

## Verified — with numbers

### GPU DMA (ioctl 0xC0108102)

- A submit runs **many DMA copies in one batch** (TLG fdlib `pm4`/`ibdb`): N × 28-byte
  packets `0xC0055002, 0x8C00C000, src(8), dst(8), len(4)` at GPUVA+0x200; the IBD
  dword count is **N*7** (not 7). 16 copies per submit tested.
- **Only the FIRST submit per process works.** A sentinel read right after a working
  16-copy batch is dead (`0xdeadbeef` untouched); re-submitting the same struct, a
  `close(gcFd)+open("/dev/gc")` reopen, and `pipe_id=1` all stay dead. So one submit
  = either SCAN or WRITE, never both. (This corrects earlier "~11 DMA budget" notes:
  that was an artifact of reading an **un-warmed GPU leaf** — DSTVA leftovers.)
- **GPU leaf granularity is 8 KiB**: warming only offset 0 left the `0x2000..0x3fff`
  leaf un-warmed (`VREAD @0x3a40` = 0). The scan range must be warmed (GPU-read)
  before the COW. With the leaf warmed, a 16-copy batch reads the victim after the
  COW and after the free.

### Reclaim — thread stacks land

- FreeBSD `vm_thread_new` first takes from `kstack_cache` (UMA cache, **128** units)
  before `vm_page_grab` can see our freed pages (PR#415: "128 live threads are needed
  to drain the global kernel-stack cache").
- 12–20 `thr_create` alone → nothing lands. With **128 live Web Workers before the
  free** + 16 `thr_create` after → thread stacks land: `hits` 1..6 per run
  (last run: `hits=6`; pages 1, 13, 14, 15 seen).
- Hit signature (KASLR-free): `page+0x3a18 == syscallEntryB+5` (the saved user rip
  after `mov r10,rcx; syscall`); `page+0x3a30` = the thread's user rsp
  → `wid = (rsp - STACK - 0xff8)/0x1000`, so the landed thread is named.
- Thread spray limits with the setcontext one-trigger-per-thread loop: 4/8/12/16 OK;
  **24 and 32 hang mid-spray** (≈ sp=21). A too-large global user-stack fill
  (>= 0x10000 bytes) also hangs the spray.
- Post-spray settle: 100 ms nanosleep before the scan.

### Hit page layout on 14.40 (0x3500..0x3FD8 dumps)

- `0x3930..0x3A40` — **trap frame** (same shape as 14.10): rdi=1, rax=0x5d (select),
  rbx/rbp/r12..r15 = user values; at 0x3a18 `rip=syscallEntryB+5`, 0x3a20 cs=0x43,
  0x3a28 rflags=0x202, 0x3a30 rsp, 0x3a38 ss=0x3b.
- `0x39c8..0x3A08`: `0x832…fa57` (syscallEntry), `0xbfffffffc862f990` etc.
  (0xbfffffff.. = 0xffffffff.. with the top nibble changed), `0x800000080248fa57`.
- `0x3A40..0x3A80`: **`0x7ff8000000000000` poison** (one field at 0x3a48 = 1..6) —
  NOT the TLG pcb.
- `0x3A80=0x8ff800080`, `0x3B40=0x37f00000001`, `0x3B88=0x7ff8…`.
- `0x3C00..0x3FD8`: **JSC heap leftovers** (JS strings "player.name",
  "Safari/605.1.15", heap ptrs 0x10035bb…) — not a kernel struct.
- `0x3500..0x3900`: poison + zeros + a few small fields.

TLG's 14.10 offsets (`pcb_rbp @0x3a60 = page+0x34b0`, `pcb_rsp @0x3a68 = page+0x3468`,
`pcb_rbx @0x3a70`, `pcb_rip @0x3a78 = RESUME`, `q[0x34b8] = return-into-switch`) read
**poison / zeros** on 14.40 → the saved context is elsewhere (or the struct-thread
layout changed). Not found yet.

### CPU mapping is the COW copy

After the COW the CPU mapping reads its own **private COW page** (`0x4141`), not the
reclaimed page: `CPUR page+0x3a40 = 0x4141`; `CPUW` write/readback works
(0x1122…) but on the COW copy. So the reclaimed page is only visible through the
stale GPU PTE — no CPU arm path.

### Wake

Attempted: `sigaction(16, wk_ret)`, `thr_kill(tids[wid], SIGURG)`, with the thread's
user stack pre-filled (TFILL) with syscall_entry. Still **crashes the console**
(dialog). Wake is disabled by default (`?wake=1` re-enables).

---

## What is left (to ★Debug Settings)

1. **Find the 14.40 saved context / pcb** (struct thread in a UMA allocation? shifted
   offsets?).
2. **Get a write to the kernel-stack page** — the 2nd GPU submit is dead and the CPU
   mapping is the COW copy.
3. arm pcb → wake → `copyout` (first kernel read) → kernel R/W.
4. KASLR slide → `ucred` root → `security_flags |= 0x14` → ★Debug Settings.
