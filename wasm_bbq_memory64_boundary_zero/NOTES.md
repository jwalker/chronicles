Date: 2026-04-19
Commit: d8a913bd3fe
File: Source/JavaScriptCore/wasm/WasmBBQJIT64.h:116
Score: 5/10
Bug tier: JSC (Wasm BBQ JIT)

PATCHED: 2026-04-22 by commit 7a12263d0ac (Cole Carley, "Memory64 atomic operations",
bugs.webkit.org/312826 / rdar://175201149). Fixed as a side effect of adding Memory64
atomic support. WasmBBQJIT64.h:113 restructured: outer `if (isMemory64())`, inner
`if (boundary)` for branchAddPtr, else branch now calls `move(pointerLocation.asGPR(),
wasmScratchGPR)` preserving full i64 pointer instead of falling through to
zeroExtend32ToWord(). PoC dead on ASan build dated 2026-04-22 17:56 or later.

What fix does:
The patch adds a bounds-overflow check (branchAddPtr) before the final bounds-check comparison
for Memory64 pointers. For 1-byte ops at uoffset=0, `boundary = sizeOfOperation + uoffset - 1 = 0`,
so the guard condition `isMemory64() && boundary` evaluates false, skipping branchAddPtr entirely
and falling through to `zeroExtend32ToWord()`, which silently truncates the upper 32 bits of the
i64 pointer.

What fix misses:
The fix's own guard is the bug: it protects the branchAddPtr path with `&& boundary`, but boundary
is zero for all 1-byte loads/stores with uoffset=0. The fix correctly handles 2-byte and wider ops
(boundary ≥ 1) but leaves all single-byte ops unguarded.

Confirmed affected ops (validated 2026-04-19):
- i32.load8_s (0x2c): BYPASS — returns mem[0] value instead of throwing
- i32.load8_u (0x2d): BYPASS — returns mem[0] value instead of throwing
- i32.store8 (0x3a): ASan BUS crash — x0=0x100000000, wild write to unmapped address
- i64.load8_s (0x30): SAFE — takes separate JIT code path, branchAddPtr fires correctly
- i64.load8_u (0x31): SAFE — same as above

Crash mechanism:
For i32.store8, the raw i64 address is passed unmodified to the store instruction (ASan x0=0x100000000),
causing a BUS fault on unmapped memory. For i32.load8_s/u, ZExt32 truncates the i64 addr to 0,
silently reading mem[0] of the Wasm linear memory without throwing. In a non-ASan production build
the store crash does not occur; instead the write lands at Wasm_base+0, reading/writing the wrong
address within the sandbox.

Attack surface:
Wasm sandbox escape is not demonstrated here. The primitive gives attacker-controlled r/w within the
Wasm linear memory at an attacker-chosen low-32-bit offset, bypassing the intended OOB trap. A
second stage (heap shaping, e.g., spray JSObjects adjacent to Wasm linear memory) would be needed
for JS-heap impact.

PoC description:
poc.js (jsc) and poc.html (Safari) both:
1. Compile a Memory64 Wasm module with a 1-byte load/store at uoffset=0.
2. Warm up 10 000 iterations to force BBQ tier compilation.
3. Call with address 0x100000000n (bit 32 set). Without the bug, this should throw
   OutOfBoundsMemoryAccess. With the bug, ZExt32 folds the address to 0 and the access succeeds,
   reading/writing mem[0].
4. Negative control: i32.load (4-byte, boundary=3) should still throw (branchAddPtr fires).

Validation command (jsc):
/Users/jwalker/git/WebKit/WebKitBuild/ASan/bin/jsc --useWasmMemory64=true poc.js
