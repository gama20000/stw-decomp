> **For sharing.** Catalogue of techniques for matching GameCube functions (MWCC 2.7, stw-decomp project), organised by
> symptom. Generated and validated by agents (Claude Opus, Sonnet and GPT Astra) using A/B builds; the labels
> [RELIABLE] / [PARTIAL] / [TO BE MEASURED] indicate the confidence in each technique. Contains no game bytes, compiler
> files or personal paths. References to report folders (`w12_plano/`, `validacao_opus*/`, `astra_revisao*/`)
> refer to our local archive and are not published; function addresses are those in the GameCube `main.dol`. To
> reproduce any example you need your own `main.dol` and your own CodeWarrior compilers (see the stw-decomp
> README).

# Matching techniques by symptom (MWCC GC 2.7, stw-decomp)

Consolidated on 2026-12-08 from the notes of our matching waves and the independent reviews. Nothing here copies DOL bytes: the code is generic. The bracketed tags at the end of entries (`[memory]`, `[report]`, `[opus_w16_b]`, ...) name the internal note an entry came from; those notes are not published.

**How to use:** find the symptom you see in `verify.py --diff` / disassembly, read the lever, check its **scope**
(when it does NOT work), and only then compile. Each entry ends with its source `[memory]` or `[report]`.
Conventions: OP = instruction difference, REG = register only, PERM = changed order. "scratch" = disposable file, never
included in the PR. Pragmas are for DIAGNOSIS only.
**Labels (Opus final review, 2026-12-07):** [RELIABLE] = reproduced with A/B in `w12_plano/revisao_final/` or an Astra r29 test;
[PARTIAL] = works in the examples but there are counterexamples within its scope or submission was withheld; [TO BE MEASURED] = no dedicated A/B
(a note from a single report). Unlabelled entries = facts/records without a lever to test.
**T73–T107 (Opus final validation, 2026-12-07, after Astra V1/V2; report `validacao_opus2/relatorio.md`):** 32 entries →
9 [RELIABLE] (T75, T79, T83, T85, T90, T97, T99, T104 triage, T105), 19 [PARTIAL], 4 [TO BE MEASURED] (T76, T82, T84, T106).
**T108–T132 (W15; Opus final validation, 2026-12-08, after Astra V3/V4; report `validacao_opus3/relatorio.md`):** 22 entries →
4 [RELIABLE] (T112, T113, T120, T132), 16 [PARTIAL], 2 [TO BE MEASURED] (T127, T130 — downgraded from Astra's proposal).
**T133–T141 (W16; Opus final validation, 2026-12-08, after Astra V4; report `validacao_opus4/relatorio.md`):** 9 entries →
3 [RELIABLE] (T134, T135, T137), 4 [PARTIAL] (T138–T141), 2 [TO BE MEASURED] (T133 diagnosis, T136 cast that only guides CSE).
**T142–T146 (W17; Opus final validation, 2026-12-08, after Astra V5; report `validacao_opus5/relatorio.md`):** 5 entries →
2 [RELIABLE] (T143, T144), 3 [PARTIAL] (T142, T145, T146); [TO BE MEASURED] subcases: T142 8001c8e4/800350ec, T145 80201de8.
**T147–T154 (W17-e/f, W18-h/i/j; Opus final validation, 2026-12-08, after Astra V6; report `validacao_opus6/relatorio.md`):** 8 entries →
2 [RELIABLE] (T153, T154), 6 [PARTIAL] (T147–T152); [TO BE MEASURED] subcases: T148 standalone inline, T151 `lwzx`, T152 origin of the local, T154 reverse/T139.
**T155 (W18-l; Opus final validation, 2026-12-08, after Astra V7; report `validacao_opus7/relatorio.md`):** 1 entry → 1 [RELIABLE] (scalar members only; arrays and nested V4 excluded).

## QUICK CHECKLIST (decision order based on `verify.py --diff`)

1. Different TOTAL word counts (N vs DOL M)? → OP/shape: go to steps 4–7. Same total and registers only? → REG: step 2. Same instructions in a different order → PERM: step 3.
2. **REG:** local element pointer? → T04 (remove the local). Two locals swapped → T06/T05 (DECLARATION order; only if not propagated — T70 in scratch). Reloaded pointer vs constant → T69 in scratch, then T01/T02. 0x4330 / `x4>>4` → T02 (1st slot) or T03 (`x4+c` slots).
3. **PERM:** parameter loads above/below stores → T20/T18 (`const` on the PARAMETER); argument/field order → T24; destination before the call → T16.
4. **OP reload** (the DOL reloads the field, we merge the loads) → T19 (free inline `const T *` for one use; never on a global object or an already `const` parameter). Both loads above the stores → P1 (wall: stop).
5. **OP addressing:** `add`+`addi` same register → T11 (Arr, unsigned index); raw ptr → T12 (Vec); `addi r0,i*k,off`+`stwx` → T13 (reference accessor); `addi` does not fold merely because of colour → T07.
6. **OP float:** extra fmadds → T28; `stfs` from an FPR never written → T31 (`V4 v; v = V4(..)`); dead V4 stores → T32; constant operand first → T27.
7. **OP ctor/vtable:** vptr after the fields → T53; `mr` of this → T54/T55; handwritten vtable → T56. Before submission: A1 (emitted vtable size).
7b. **Validated on 2026-12-07 (T73–T107):** reload/shape → T75, T79, T83, T90, T99 [RELIABLE]; guards → T85/T97/T105 [RELIABLE]; old `volatile` → T104 [RELIABLE, triage]. The [PARTIAL] entries (T73, T74, T77, T78, T80, T81, T91–T96, T98, T100–T103, T107) apply only within the scope stated on the “Validation” line. T76/T82/T84/T106 remain [TO BE MEASURED] leads.
7c. **Validated on 2026-12-08 (T108–T132, W15):** pipelined V4 copy → T112 (`const V4 *` source) [RELIABLE]; flag `li 1` before two tests → T113 (two nested `if`s) [RELIABLE]; int↔float bit reinterpretation or word swapping → T120 (C union) [RELIABLE]; `li 1/b/li 0` vs `li 0…li 1` in a `bool` inline → T132 (choose the `return` shape based on `li` order) [RELIABLE]. The [PARTIAL] entries (T108–T111, T114–T116, T121–T126, T128, T129, T131) apply only within the scope stated on the “Validation” line. T127/T130 are [TO BE MEASURED] diagnostic leads.
7d. **Validated on 2026-12-08 (T133–T141, W16):** predicate flag in r3 and base in r0 → T134 (`return a && b && …;`, ≥4 comparisons) [RELIABLE]; `lwz rN,0(r3); lwz r12,OFF(rN)` → T135 (class with `virtual`; slot and signature require their own evidence) [RELIABLE]; P2 where the local compared with a literal must survive → T137 (`s32`, not `int`) [RELIABLE]. The [PARTIAL] entries (T138 T19 reader, T139 loops in the body, T140 C4 element reference, T141 store order through chains) apply only within the scope on the “Validation” line. T133 (vreg order) and T136 (`(f32)` cast on the 2nd product) are [TO BE MEASURED] diagnostics: do not submit.
7e. **Validated on 2026-12-08 (T142–T146, W17):** word passed without `extsh` (after `fctiwz`/arithmetic, neither `lha` nor a literal) → T143 (`int` parameter, width only) [RELIABLE]; materialised 0/1 + `clrlwi.` in an `if` condition → T144 (`bool` value: inline or local; direct branches = test in the `if`) [RELIABLE]. The [PARTIAL] entries (T142 float getter/local after call, T145 `const` on the .rodata table declaration, T146 do not name the decoded pointer) apply only within the scope on the “Validation” line.
7f. **Validated on 2026-12-08 (T147–T154, W17/W18):** `bne corpo; b fim` (or `ble`) on the last test of a guard → T153 (`if (a || b) return;`, compound `||` guards only) [RELIABLE]; `li rA,0; mr rB,rA` where we have `li; li` → T154 (zeros inside an inline with a real operation) [RELIABLE]. The [PARTIAL] entries (T147 locals b,a in the comparison inline, T148 repeated inner test, T149 copy before the test, T150 address acquired before `bctrl`, T151 `Arr<T,N> *`/`Arr` members, T152 mutable local in `fmadds` — diagnosis only) hold in one body; see the “Validation” line.
7g. **Validated on 2026-12-08 (T155, W18-l):** field-by-field block copy with `lfs/stfs` only for floats and `lwz/lbz/lhz` for integers, skipping padding → `*d = *s;` in C++ (implicit `operator=`) [RELIABLE] for scalar members; with an array member MWCC generates a loop (keep it manual); a V4 subobject needs its own 4-field `operator=`; if the DOL copies whole words over padding, it is C assignment.
8. One diagnostic build (T69–T72, scratch) BEFORE variants; if the pragma does not change the area, the mechanism is different — do not persist with the lever.
9. **STOP** when: the symptom is a P1–P11 wall; 3 variants of the same lever do not change the difference count; the exact source requires removing `volatile`, `const` on a written global, a null guard, a truncated vtable, a pragma or an unsupported copy (A1–A9).
10. Exact ≠ submittable: run A1–A13, `conferir_lote.py`, a clean clone, and a header with evidence. Log each build in `work/compilacoes.log`.

## Index by symptom (shortcuts)

| What I see in the diff | Entry |
|---|---|
| `lwz` of the same field 2× in the DOL, 1× in ours | T19 [RELIABLE]; P1/P5 if global or all above stores |
| `lfd`/0x4330 and `x4` base swapped | T02 [RELIABLE in 800c911c]; T03 for `x4+c` [RELIABLE] |
| `add`+`addi` with offset in the index | T11 [RELIABLE]/T12; `addi r0,..`+`stwx` → T13 [RELIABLE] |
| `stfs` from a saved FPR never written | T31 [RELIABLE] |
| Only 2 GPRs swapped between locals | T06/T05 [RELIABLE in 8026b5ec]; T04 if there is a local `&arr[k]` |
| `lwz` of argument before `stw r0` (LR) | T18 |
| `mr rX,r30` in inlined ctor | T54 [RELIABLE]/T55 |
| `fmadds` where the DOL has `fmuls`+`fadds` | T28 |
| Constant 0.5 / K as 1st operand | T27 |
| `li; bne; li` vs branchless | T45 [TO BE MEASURED — only "close"] |
| Writes to 0xCC008000 | T64 [PARTIAL — withheld A5] |
| `__sinit` / many global writes | T61 |
| Search loop: slot formed before match (1 fewer word) | T75 [RELIABLE] (free inline on `const` container) |
| Stack `stfs`/`stw` never reloaded alongside the register value | T79 [RELIABLE] (address-taken local; NOT T82) |
| `lfs`/`lfd` of sda2 constant with different colours/OP | T83 [RELIABLE] (literals, not `extern`); T90 [RELIABLE] (`lfs` before cos/tan = `f32 k = K;`) |
| `lbz guard; extsb.; bne` … `stb 1` for constant | T85/T97 [RELIABLE] (C++ local `static`); r13-0x7939 guard → T105 [RELIABLE] |
| `addi rX,1; stw; divwu; stw` without reload | T99 [RELIABLE] (`u32 n = ++i; i = n % N;`) |
| Old source only "hacked" because of `volatile` | T104 [RELIABLE, triage] (compile without `volatile`; never for a real callback/hardware write) |
| `bl alloc; or.; beq; args; bl ctor` | T74 [PARTIAL — check ctor symbol] |
| `stw` at 8(r1) + `lfs` (int→float bit reinterpretation) | T76 [TO BE MEASURED — do not submit, aliasing] |
| `cmpwi` after `clrlwi 16` | T101 [PARTIAL] |
| Small local vtables emitted | T94 [PARTIAL — dtor in the DOL slot] |
| Pipelined V4 copy `lfs x; lfs y; stfs x; …` with two FPRs | T112 [RELIABLE] (`const V4 *` source; confirm callees only read) |
| `li r,1` before two tests, `li r,0` on fallthrough | T113 [RELIABLE] (`flag = 1;` + two nested `if`s); bits of the same byte → also T110 [PARTIAL] |
| `stw` at 8(r1) + `lfs` (int→float) or `u32 *` swap over struct | T120 [RELIABLE] (C union; in C++ see T76) |
| `bool` inline with `||`: `li 1/b/li 0` in targets vs `li 0` before and `li 1` at the end | T132 [RELIABLE] (two `return`s vs `return a || b;`) |
| Return `clrlwi`/`addic` after `lmw` | T108 [PARTIAL] (`bool f(){ int ok; return ok; }`) |
| `1/sqrt` in the FPR holding 1.0 and products in new FPRs | T109 [PARTIAL] (`d *= 1.0f / sqrtf(n2)`) |
| `li 0` + `mr` on reset before the 2nd loop | T111 [PARTIAL] (separate counter) |
| Reload of xyz after a copy, we merge the loads | T116 [PARTIAL] (`operator+` without trailing `const`; read components) |
| REG only in vector `fsubs` (result in the minuend's FPR) | T121 [PARTIAL] (`r = a - V3(..)` by value) |
| Conversion `extsb`/`extsh` too early (vreg order) | T123 [PARTIAL] (`char`), T125 [PARTIAL] (`s16` parameter) |
| Field load before a test, used afterwards | T124 [PARTIAL] (inline argument) |
| Colours swapped between index and `this` in an inline | T127 [TO BE MEASURED — diagnosis only] |
| r0/r3 (f0/f1) swapped between two values, no OP | T133 [TO BE MEASURED — diagnosis only] (variable vs temporary); predicate flag → T134 [RELIABLE] (`return a && …;`) |
| P2: `opt_propagation off` pragma closes the match and the local compared with a literal must survive | T137 [RELIABLE] (`s32` local or inline parameter, not `int`) |
| P2 float: pragma + field in a local closes the match, float local without pragma is propagated | T142 [PARTIAL] (inline field getter if the original reads it through a method; or local assigned immediately after a call) |
| Extra `extsh` before a call/`bctrl` (DOL passes the word as is) | T143 [RELIABLE] (`int` parameter, not `short`; `lha`/literal are inconclusive) |
| `li 0 … li 1; clrlwi.; beq` vs direct branches inside an `if` | T144 [RELIABLE] (inline/local `bool` value vs test in the `if` itself) |
| RGBA table loads in reverse order (a, b, g, r), same colours | T145 [PARTIAL] (.rodata table declared `const`, not just the view) |
| Three address temporaries with rotated colours, source in a named local | T146 [PARTIAL] (decode/call the accessor at each use, without a local) |
| Two values from the SAME inline read in the reverse order to `cmpw` | T147 [PARTIAL] (locals `cb`, `ca` declared in that order + `return ca == cb;`) |
| Two consecutive `beq`s on the same cr0 | T148 [PARTIAL] (repeated inner test; inline only with its own operation) |
| Stack variable read before a test, stored on only one path and reloaded at the join | T149 [PARTIAL] (local copy before the `if`) |
| Subobject address calculated before a `bctrl` that feeds the same call | T150 [PARTIAL] (address acquired earlier: inline parameter or local pointer) |
| `lhzx` with base/index swapped in a pointer field; queue `addi`+`stw` instead of `add`+`stw off` | T151 [PARTIAL] (`Arr<T,N> *` with proven N; manager's `Arr` array members) |
| `fmadds` with literal first (DOL: variable first) | T152 [PARTIAL — diagnosis] (`f32 k = K;` non-const; do not submit on this basis alone) |
| `bne corpo; b fim` / `ble corpo; b fim` on the last test of a guard | T153 [RELIABLE] (`if (a || b) return;`) |
| `li rA,0; mr rB,rA` for two zeros (we have `li; li`) | T154 [RELIABLE] (locals live in an inline; twins = shared inline) |
| Handwritten member-by-member block copy (`lfs/stfs` for floats, integers by type, padding skipped) | T155 [RELIABLE] (`*d = *s;` in C++; array member → manual; V4 member with its own `operator=`) |
| Bytes stored at +off from an `add base,i*4` (C4 colour in an element), colours swapped | T140 [PARTIAL] (`Arr<C4,N>` + an element reference; typed pointer in C) |
| Virtual call: vptr in rN and target in r12 (DOL: both in r12), 2 REG | T135 [RELIABLE] (class with `virtual`, not a pointer table) |
| Repeated product merged (`fadds` where DOL has `fmadds` with constant first) | T136 [TO BE MEASURED — cast only to guide CSE; do not submit] |
| Scalar field loaded before another argument's temporary V4 stores | T138 [PARTIAL] (T19 free reader in the argument) |
| `li rOff,0; li rI,0; mr rZ,rOff` before channel loops | T139 [PARTIAL] (loops in the function body, not in an inline); siblings T78 |
| Constant stores to a local matrix in “scrambled” order | T141 [PARTIAL] (chains `a = b = … = K;`, stored from end to start) |

## Section index

- A. Swapped integer registers (REG): T01–T10
- B. Addressing/index shape (add/addi/lwzx): T11–T17
- C. Reloads, load order and `const`: T18–T26
- D. Float (FPR, fmadds, operands): T27–T38
- E. Stack, copies and temporaries: T39–T44
- F. Integers, branches, bitfields: T45–T52
- G. Constructors, vtables, classes: T53–T60
- H. Globals, data, pools, FIFO: T61–T68
- I. Quick diagnostics (scratch): T69–T72
- Final sections: WALLS · REVIEW PITFALLS · PROCESS

---

## A. Swapped integer registers

### T01 — REG swap between a reloaded pointer and a neighbouring constant/temporary [PARTIAL: 1 function]
- **Symptom:** the DOL has the reloaded pointer (`o->x20`, two reads in the same expression) in a LOWER colour than a hoisted `li`; ours is the opposite.
- **Lever:** the DOL has no IR CSE for that read. Put the instruction in an **inline method of an embedded subobject** (`o->x20->health.reset_hp()`, `this = x20 + 0x310`) or in a derived→base conversion in an argument.
- **Scope:** inline members of the object itself, named locals and copies do NOT change anything. Diagnosis: T69.
- **Examples:** 80035d04 (closed, 19 builds saved). **[ir-cse-temp-colour; w12_L1]**

### T02 — 0x4330 (int→float) vs `x4` slot base swap registers in `x4 - (x4>>4)*16` [RELIABLE in 800c911c (C4, 0/315); PARTIAL elsewhere]
- **Symptom:** the DOL gives the 0x4330 word a higher colour than `x4`; ours is the reverse.
- **Lever:** the two `x4` reads must be different IR expressions: `struct O : Strip { Hd *x0; u32 x4; }` and `i = o->x4 - blk_first(o)` with `static inline blk_first(Strip *s)` (derived→base conversion in the argument).
- **Scope:** these do NOT separate them: named local, reference, `(*o).x4`, int field, `o->method()`, member `&o->s`, arrays, `x4 + 0`. `const` separates them but adds a load; a by-value copy makes a real copy. A pair at `+8/+0xc` requires an empty `Rng : Strip` (800bf6c4, no evidence → withheld). First confirm that the slot base is a simple field read (`work/slotsrc.py`). w10d variant: the 4 clean exact matches use `k -= k & ~15` and `&pp[qq]` in their own block.
- **Examples:** 800c911c (exact), 1st half of 800c1c0c. **[mwcc-cse-0x4330-swap; w11d; w10d]**

### T03 — `rlwinm ..,0,0,27` mask lands in the dead base register / `subf` moves above `lhz` (`x4 + c` slots) [RELIABLE]
- **Measurement (final review):** 800ca670 `q` shape = 0/379; local pointers instead of `blk(q)` = 42/379 (`w12_plano/revisao_final/c4_*`).
- **Symptom:** HUD slot `n = o->x4 + c` (c=2,3,4); two neighbouring values swap (w28/x4).
- **Lever:** a single named `q = k >> 4`: `u32 k = o->x4 + 2; u32 q = k >> 4; k -= q * 16; Seg *s = o->blk(q);` (`blk(u32 b){return &x0[b];}` takes the segment NUMBER).
- **Scope:** not for the first slot `x4` alone (use T02 there). These do not work: `blk(n)` with `n>>4` inside, a new `k`, writing `&x0[i>>4]` twice (CSE), replacing both calls to `blk(q)` with local pointers and indexing (42/379 in 800ca670). `k -= k & ~15` is equivalent to `k -= q * 16` when there is a single named `q` (measured C4). Also works outside HUD (800d17bc: 31 REG+4 OP → 29 REG, 0 OP). Copying both size fields as a struct (`S2 x30; sz = o->x30;`) gives the DOL's two reloads. Base-first colour: accessor `C4 *x140(){return tab->x140;}` used as `(h->x140()+h->h6)[k].set(...)`; does not work for byte `x180` (scale 1 → stbx). A `blk()` returning the header (copies to the iterator) helped 800c1c0c but not 800ca01c.
- **Examples:** 800ca670, 800c1c0c, 800d17bc (partial), 800c080c; 800d2bbc (W14-d: `O::blk(q)` + `Hd::at(k)` copied from 800ca670 matched first try, 7 OP + 10 REG → 0, without `optimization_level 2`); in 800d3200 the same shape only takes 17 → 15 REG (colour of shared `-1`). **[slot-block-number-local; opus_paredes]**

### T04 — two live values swap registers and one is a local `Slot *t = &arr[k]`
- **Symptom:** local element pointer vs long-lived pointer (manager, slot) swapped.
- **Lever:** remove the local and write `r->slot[k].campo` / `&tab[i]` at each use: the address becomes a late CSE temporary and gets the other register. Also inside an inline helper (`return &tab[i]` + `fn(&tab[i], e)`).
- **Scope:** an element local is an antipattern here. The same applies to `p->get(i)` at each use (T22). [PARTIAL: 2 functions, no A/B in this review]
- **Examples:** 8013ee14 (2 OP + 11 REG → exact, after 41 builds; WITHHELD under A3), 80044474 (28 words). **[cse-temp-colour; w12_L6; w12_L1]**

### T05 — flag derived from a pointer with a HIGHER colour than the pointer [RELIABLE as a shape; submission of 8026b5ec withheld under A1]
- **Measurement (final review):** 8026b5ec `u8 a; S *s = *pp;` = 0/100; swapping the two declarations = 10/100 (`revisao_final/ord_8026b5ec_*`).
- **Symptom:** DOL gives r31 to flag `a = s->x44 != 0` and r30 to pointer `s`; either initialised order gives the reverse.
- **Lever:** `u8 a;` declared FIRST, without an initialiser; `S *s = *pp;` afterwards; `a = ...` assigned later in Xbox order. Inline parameter `u8` (not `bool`).
- **Scope:** `bool` local/parameter → propagation to the parameter's vreg (late/lower colour). `opt_propagation off` did not help here. In 8014a600 (propagation-off family), declarations without initialisers are NOT enough.
- **Examples:** 8026b5ec (12 REG → exact, but withheld: see Pitfalls). **[first-declared-local-colour; w12_L10]**

### T06 — two locals only swap saved registers (declaration order vs assignment order) [RELIABLE for non-propagated locals (see T05 A/B); confirm with T70 if the local is a simple field load]
- **Symptom:** diff only swaps two registers between locals; instruction order follows assignments but colour follows declarations.
- **Lever:** the 1st declared gets the HIGHEST non-volatile register: declare at the top whatever the DOL places highest (`f32 *c, *b, *a;`) and assign in instruction order. Two consecutive loops: `u32 i; u32 j;` (one counter per loop); counters in the same `for` (`u8 i, cur; for (i = 0, cur = o->xe4; ...)`); declaring the element pointer before the counter swaps r26/r27.
- **Scope:** only applies to NON-propagated locals; simple field loads propagate to the use (declaration order changes nothing, w10d CL34). A local defined by an indexed global-array load is NOT propagated (80281a38). w11a/w10a references: 801774dc, 8026af38, 8021ddc4, 8006d83c, 801ef498.
- **Examples:** 8021ddc4, 801774dc, 8026af38, 8006d83c, 801ef498. **[w11a; w10a; w11c; cse-temp-colour]**

### T07 — ours: `lwz X+N(rB)` + `addi rA,rB,N`; DOL: `addi rA,rA,N` + `lwz X(rA)` [PARTIAL: only 8013ee14 (withheld A3); the pragma measures the global effect — confirm local folding in the diff (C5)]
- **Symptom:** the source "looks right" but addi does not fold.
- **Lever:** this is the post-allocation peephole: in 8013ee14 register allocation affects the address shape. It is a COLOUR issue, not a shape issue: test declaration order of the inline's locals (in 8013ee14 declaring `Ring *r_` last solved post).
- **Scope:** `#pragma peephole off` (scratch) confirms it; opt_propagation/common_subs/lifetimes/strength_reduction change nothing. Beware of confusion with T11 (Arr), which changes shape as well as colour.
- **Examples:** 8013ee14, fn_8013f0a4 (the same function folds when inlined in 8013f270 but not out of line). **[peephole-addi-fold; w11e]**

### T08 — message ring (`Failed to find a message`): 37 REG with the macro [PARTIAL: reproduced by Astra and Opus, 800afd10: `r_` assigned after the call 0/462, before 43/462 (r31 base); the number 37 and the full-ring path (8013ee14) untested]
- **Astra test 31.** 43/462 different words, r31 base in the control and r5 in the DOL. The measurement isolates assignment timing in 800afd10. The number 37 describes another contrast. The full-ring path ends with `s = 0` followed by a write and requires a guard review (8013ee14 withheld).
- **Lever:** the "release loop" is a separate inline taking `Ring *`, and `r_` is assigned AFTER any call preceding post (otherwise it lands in r31). The order of i_/s/st_ does not solve r_. Start from `include/match/FP/n17t/ring17.h` (fork-stw).
- **Examples:** 800afd10, 8013ee14/8013f270 (`set_flag` folds `posted_types` in one occurrence but not another — contrast still unexplained). **[ring-post-shape; w10c]**

### T09 — extra `mr` from a `bool` parameter / extra `clrlwi` [PARTIAL: reproduced by Astra and Opus only for the return, 801660fc: `bool` 0/258, `u8` 1/258 (srwi becomes rlwinm); bool parameters (8026b5ec, 8020902c) untested]
- **Astra test 31.** 1/258 different, `srwi` becomes `rlwinm` in the tail. In 801660fc the mask is in the instruction itself. The parameters of 8026b5ec and 8020902c require dedicated tests and confirmation from callers.
- **Symptom:** copy `mr` in the callee; `clrlwi` after `subfze`.
- **Lever:** `bool` as a callee parameter gives `mr`; with `u8` it disappears (8026b5ec, fn_80098e34). Conversely, `bool` as the LAST parameter of 8020902c removes the `clrlwi` from `subfze` (the callee tests `clrlwi.`). C++ `bool` return gives a `cntlzw/srwi` tail without a mask; `u8` adds the mask (801660fc). `clrlwi.` after `li 0/li 1` = inline returning `bool` in C++.
- **Scope:** depends on the caller testing only the low byte; confirm in callers.
- **Examples:** 8026b5ec, 8020902c, 801660fc. **[w12_L2; w10c; w11f; w10e]**

### T10 — `mr rA,rB; addi rA,rA,N` before a loop / field pointers in registers [PARTIAL: reproduced by Astra and Opus only in the twin inline of 80213304 (inline 0/30, body in the function 7/30, `mr r31,r30` becomes `li r31,0`); matrix-row copies and camera pointers (P6) untested]
- **Astra test 31.** 7/30 different, including `mr r31,r30` becoming `li r31,0`. Confirms the counter in 80213304. Matrix rows and P6 camera pointers are separate cases.
- **Lever:** copy INLINE parameters to locals (`f32 (*m)[4]`, `b = m[1]`, `c = m[2]`, `a = m[0]`); writing the loop directly in the function does not give the copies. Also: twin inline inlined in another function (the `mr` at the start of the counter gives it away; 80213304 ↔ 0x80213200). Row addresses in registers preserved across calls = local pointers declared before the calls.
- **Scope:** `&cam->pos/&cam->fwd` in registers NOT reproducible (T-wall P6).
- **Examples:** 80213304, 8020bba0, 802550a4. **[w10e; w10b; w11a]**

---

## B. Addressing / index shape

### T11 — `add rX,base,i*k` + load with `off+campo(rX)` + `addi rX,rX,off` in the SAME register [RELIABLE as a shape; submission requires cited recurrence (A11)]
- **Measurement (final review):** 8017bdf8 Arr = 0/54, native array = 4/54 (`revisao_final/c5_*`). 8017bdf8 remains withheld under A2.
- **Symptom:** native array gives `addi`+`add` (offset folded into index) or base/element in different registers (REG-only).
- **Lever:** `template <class T,int N> struct Arr { T m[N]; T &operator[](int i){ return m[i]; } };` as a member. Always test `operator[](unsigned int)` (reused u8 index → `int` introduces `clrlwi`; 8022f000 17 REG → closed; 8008d79c 26→14 REG).
- **Scope:** unsuitable for an array of pointers read immediately (80075044: matches with List+Arr but contradicts the out-of-line copy 80074f68 → HELD); with an int index it did not help 802180e0; Astra accepts Arr as a "grey call" only with recurrence cited in the header. May eliminate the need for `opt_propagation off`/`opt_lifetimes off` (8024cb14, 80240c34).
- **Examples:** 8017bdf8 (withheld for another reason), 8024d0d8, 801c5274, 8024cb14, 8024d398, 8017b990, 8022f000, 8008d79c. `x100` at +0x100 of particle buffer: `Arr<int,16> x100` (8024d398, 8020ec04, 8027cc6c). **[arr-operator-index-shape; w12_L4; w12_L10; w12_L11]**

### T12 — raw pointer folds `+off` into the index (lbzx/stbx with addi first); DOL adds `base + k*size` first [PARTIAL: 1 approved function]
- **Lever:** `template <class T> struct Vec { T *data; int x4; int count; T &operator[](int i){return data[i];} };` (dynamic counterpart of T11).
- **Examples:** 8005cf8c (stride 0xea0, approved). **[arr-operator-index-shape; astra27]**

### T13 — DOL `addi r0,i*k,off` + `stwx/lwzx` (offset IN the index) [RELIABLE]
- **Measurement (final review):** 8024d398 `e->w() = 0` = 0/75; direct `e->buf->pos[e->idx].w = 0` = 5/75 (`revisao_final/acc_*`).
- **Lever:** reference accessor: `u32 &Em::w(){ return buf->pos[idx].w; }` used as `e->w() = 0`; or `Blk::at(k){return &x18[k];}`. Also the reverse to avoid: `static inline int *id_of(E *e){return &e->id;}` folds the offset into the index (`stwx/lwzx/lbzx`).
- **Scope:** direct access `buf->pos[idx].w = 0` gives `add` + `stw 0xc(r)`.
- **Examples:** 8024d398, 800dd574, 802769c4, 8020ec04, 8027cc6c, 80208d98; `&campo` accessor: 801a1e6c, 8022aa94, 8020ecbc, 800dd338, 80260870 w. **[ref-accessor-index-fold; w10b]**

### T14 — `char *` view: `add base,off` then load with field displacement [PARTIAL: 801a3bec A 0/61 vs without `char *` view 3/61 (Astra and Opus); load shape at one site]
- **Astra test 31.** 3/61 different, `add/lwz +0x1640` becomes `addi/lwzx`. The code effect is measured. A cast with no purpose other than changing generated code falls under the AGENTS.md prohibition. Submission requires a justified memory view.
- **Lever:** `((T *)(char *)base->arr)[i].campo`.
- **Examples:** 801a3bec, 800a24f8/800a2594, 80249fa8, 801fa6d4, 800c7188, 80085700, 80213304 (`lwzu`), 800a006c (`lwzu`), 800dd04c (`stb`). Prefer T11 if there is evidence of Arr; the `char *` view needs justification in the header. **[w10b]**

### T15 — handle decoding `{E *base; u16 x4; u16 x6;}` / `x8[h>>16].at(h&0xffff)` [PARTIAL: 8020ec04 A 0/46 vs direct `at` 2/46 (Astra and Opus); only the table read at +0x18; empty entries and P8 need their own evidence]
- **Astra test 31.** 2/46 different, `addi/lwzx` becomes `add/lwz`. 8020ec04 confirms table addressing. The function stores the handle in a `u16`, confirmed in review 28. Empty entries and P8 cases require separate evidence.
- **Lever:** `Q::get(u32 h){ return x8[h >> 16].at(h & 0xffff); }`, `Blk::at(u32 k){ return &x18[k]; }`; current entry `base[x6]` through `E &cur()`; 16-byte entries with `xc == 0xffffffff` = empty. Copy types from `matched/8020ec04_*.cpp`.
- **Scope:** none of the 3 near-exact matches in w10a closed (802499d4, 800dd51c, 800c3a64, 801c1b88, 8020ecf8 still open).
- **Examples:** 8020ec04, 8027cc6c, pool 8019a390/8019a8f8. **[w10a; w12_L11; ref-accessor-index-fold]**

### T16 — store destination calculated BEFORE the call [RELIABLE: reproduced by Astra and Opus, 802352b8 A 0/45 vs B (`a[j++]=f()`) 26/45; only the non-swap case — 8005d1b8 remains a wall]
- **Astra test 31.** 26/45 different, the `+0x3c` base is loaded after the call. In 802352b8 the DOL preserves the pre-call base and index. The swap case in 8005d1b8 remains open.
- **Lever:** `T *dst = &a[j++]; *dst = f(...);` reproduces the order (802352b8). Sorting with pointer swaps (8005d1b8): `t = at(j); at(j) = at(i); at(i) = t` gets the base right, locals a/b get the loads right — neither gets both (wall). **[w10b; w12_L4]**

### T17 — subobject accessor inline before a `switch` (`mr r3,r7` in cases) [PARTIAL: 8012c1e8 A 0/175 vs direct `activity.x8` 174 words (Astra and Opus); one site]
- **Astra test 31.** 174 words versus 175. `addi r7,r3,0x24c` disappears, and the case recalculates the address. The test isolates the `state` method of 8012c1e8. Bit-test placement and the single-case `switch` were not varied.
- **Lever:** `switch (owner->activity.state())` with an inline Activity method forms `&owner->activity` in the dominating block; a bit test that the DOL reads from the owner (`lbz 0x24c(r3)`) must be an OWNER method. Repeated cases (`case 0x5c:` and `default:` with the same call) remain two blocks; `beq` to the body + `b` out = single-`case` `switch` (802305ec..f4).
- **Examples:** 8012c1e8. **[w10a; w11a]**

---

## C. Reloads, load order and `const`

### T18 — prologue with argument `lwz` BEFORE `stw r0` (LR) [RELIABLE: reproduced by Astra and Opus, 8002385c `const K *` 0/35 vs 3/35 (middle of function) and 8017204c prologue `const O *` 0/12 vs 2/12 (stw r0 before lwz); .sdata2 -0.1f/0.1f checked against DOL]
- **Astra test 31.** 3/35 different, `lfs` from `+0x38` moves after the owner load. Confirms order in the middle of the function. The 8017204c prologue and the other 27 candidates remain to be reproduced.
- **Lever:** the pointer parameter is `const` (`const O *`). Also in the middle of a function: read-only parameter whose load starts call preparation → `const K *k` (8002385c, closed 2 OP PERM).
- **Scope:** `-O4,p` flags do not reproduce it. 27 other functions have the prologue (801699e0, 80239138..80239340, 80227740, 8008b24c…): candidates.
- **Examples:** 8017204c, 8002385c. **[const-param-prologue; w12_L1]**

### T19 — 2nd read of the same field not merged (DOL reloads) [RELIABLE for loaded pointer and NON-const parameter; PARTIAL for accessor placement (C3)]
- **Measurement (final review):** 80023b50 `target_of(const Ctl *)` = 0/39; same inline with `Ctl *` = 38 words (`revisao_final/c2_*`).
- **Lever:** "const lever": FREE inline with a `const T *` parameter (not `const T &`!) at one use, including a call argument. In 8013ee14, `const` accessor in ALL caller reads and the method reads the field directly (uniform).
- **Scope:** works with a pointer LOADED from memory (8013ee14, 800183d4, 801d9850) and with the function's own parameters NOT declared `const` (80023b50, 80229214; C2). Failed for parameters of 80209298 and 80084d20 (P5) — no guarantee. NOT on a global/SDA object (800c2718, 80088e3c, Pool 8000795c/800071f0, `-relax_pointers` 80124734) or when the parameter is already `const` (all reads merge). NEVER declare a global written by the DOL `const` to obtain the reload (A2). There are only TWO load classes (plain/const): a 3rd read merges with the const one (800b6650). Bool predicate `&&/||` materialises (+words). Member `get() const` failed in 800183d4 (worked in 8013ee14). `!x233.b7 && !x233.b6`: const accessor only on the 2nd operand (80044474). Anim-state id read 2× at +0x1ac: `state_of(const Ent *)` (800b1230, 80283760; named local swaps registers → read `o->x4` at each use).
- **Examples:** 8013ee14, 800183d4, 801b9744 and family, 8012f6c8, 800563b8, 801d9850, 80023b50, 801c1b88. **[const-lever-scope; cse-temp-colour; w10b; w11e]**

### T20 — parameter loads move above stores to another object (order differences only) [RELIABLE: reproduced by Astra and Opus, 80157cc8: `const V4 *a` 0/95; only parameter non-const (helper kept const) 13/95; preheader and load merging (80084d20) without dedicated test]
- **Astra test 31.** 13/95 different, loads become interleaved with writes. The test changes both signatures together. The destination global remains writable. Preheader and read merging have their own conditions.
- **Lever:** `const V4 *` parameter (80157cc8: 4 `lfs` before the 4 stores to the global array); `const T *` with parameter loads in 80084d20 (but then all parameter loads merge); loop invariant in the preheader: declare parameter `const E *`, invariant written in the loop condition and `a*b` in a named local before the loop (801d7a80).
- **Scope:** without const, loads interleave. **[const-lever-scope; w11b; w10b]**

### T21 — reload immediately after a write (float stored and reloaded without a call) [TO BE MEASURED: direct test also matches — 800dd888 0/185 without reference, reproduced by Astra and Opus; missing a variant that suppresses the reload]
- **Astra test 31.** 0/185 different. `1 checked: 1 match, 0 differ`. In 800dd888 the reference is unnecessary for the reload. A variant suppressing it remains to be isolated.
- **Lever:** inline taking the field by reference: `at_least(o->x24, 3.0f)` (800dd888). **[w11a]**

### T22 — list element reloaded through accessor and register colour [PARTIAL: 801eeb10 reused local 9/48 REG without OP (Astra and Opus); changes colours, not size; 800545d4 is independent]
- **Astra test 31.** 9 REG/48, no OP. `extsb` stays at the same point. In 801eeb10 this control has 48 words, like the DOL. The previously mentioned 49 refer to another variant yet to be identified. The 800545d4 case is independent.
- **Lever:** `p->get(i)` at each use (test, call, assignment) instead of `T *e = p->get(i)` (801eeb10; Astra control with local: 48 words, 9 REG). `s8` loop counter: `arr[i]` repeats `extsb` at the top; already-extended `int` avoids it (800545d4). **[w11c; w12_L7]**

### T23 — local from an indexed global array loaded early (not propagated) [TO BE MEASURED: diagnosis without isolated control]
- **Astra test 31.** No build. The contrast compares an indexed global array with simple fields. Still need to vary only the capture of `D_tab[type]` and observe load timing.
- **Lever/diagnosis:** `def = D_tab[type]` stays loaded early, unlike simple field loads (80281a38). Hypothesis to test with the same indexed access written directly. **[w11c; w10d]**

### T24 — argument / operand evaluation order [PARTIAL: 80192334 A 0/52 vs `const V4 &` ctor 2/52 (Astra and Opus); only this V3 constructor]
- **Astra test 31.** 2/52 different. Load order changes from z,y,x to y,z,x. The measurement covers (b). Other orders depend on the expression, destinations and compiler.
- **Symptom/lever:** (a) inline arguments evaluated right to left: three fields read backwards before writes = inline arguments (80211914). (b) `V3(f32,f32,f32)` called with the three fields reproduces z,y,x order; `V3(const V4 &)` gives y,z,x (80192334). (c) `a != b` with two bool conversions: evaluates the RIGHT operand first; with simple loads, the left. (d) `fadds/fsubs` with constants out of textual order: pass the fields as inline parameters (value, centre, tolerance) (8008b71c). (e) Xbox V4 operators compute z,y,x: GC `r.z, r.y, r.x` (800e122c). (f) store order = ADDRESS order when destinations are distinct globals (80073034, 80072fc8: square stored last). (g) matrix constructor: zero order reveals GC/Xbox transposition. (h) [TO BE MEASURED, W15-a] `V3 operator-/+/*` operators returning `V3(a.x op b.x, …)` (3-argument ctor) give z..x load order also in a point addition `(V3 &)p = o->x4->x14 + n` (8001d4ec 9 → 3 REG; with px/py/pz locals, z/y loads swap).
- **Scope:** when only FPR colours are shifted by one, try (f) first.
- **Examples:** 80211914, 80192334, 8008b71c, 800e122c, 80073034. **[w11a; w11c; xbox-shape-recovery; w12_L1]**

### T25 — hidden register argument passed unchanged / prototype forwarding registers [TO BE MEASURED: ABI diagnosis]
- **Astra test 31.** No build. An unchanged register alone is compatible with several prototypes. Cross-check caller preparation against callee use or Xbox ABI evidence. Returning `this` requires its own evidence.
- **Symptom:** call reads r5 (or f1) which the function never writes; `lis r4` instead of `lis r3` at the end reveals a 2nd argument; `fmr f1,dt` before a callee that does not read f1.
- **Lever:** inspect callers; if they set r5/f1, the function itself has an extra parameter (extra `float` with Xbox `ret N` + stack argument). Descriptor constructor returning `this` (following `mr r5,r3`): declare `FxDesc *` with evidence in the header (#14).
- **Examples:** 800a006c, 80084d20, 8021f2fc, 8019d1c0, 80197884, 800419a4. **[w10b; w11e; w11c; w12_L5]**

### T26 — `new` with catalogue-named constructor: extra `mr r0,r3` [RELIABLE: reproduced by Astra and Opus, 8026af38 inline `new_X()` 0/52 vs allocation+guard in body 53 words; EH-off, allocator fn_80268b30]
- **Astra test 31.** 53 words versus 52. `mr r0,r3` appears before `or.`. Confirms the helper boundary with the same null guard. Exception settings and other allocators are outside this test.
- **Lever:** inline `new_X()` with allocation + null test + constructor (the `new` expression sequence) gives the DOL's `or. rN,r3,r3` (8026af38). With exceptions enabled `new T(args)` changes code; with the game's placement allocator (fn_80268b30) it does not. **[w11a; w12_L7]**

### T73 (W14-e) — comparison of two float fields: DOL loads the RIGHT operand first [PARTIAL]
- **Validation (2026-12-07):** Astra [PARTIAL], Opus [PARTIAL]; scope: one body (8005d1b8); const getter on BOTH operands, never selectively.
- **Symptom:** `lwzx`/`lfs` of the two operands of `fcmpo fE,fD` swapped (REG/PERM): DOL loads the RIGHT operand's pointer and float first; with direct fields MWCC always loads the left first (and gives it f1).
- **Lever:** read the key through a const getter on BOTH operands: member `f32 key() const { return x14; }` or free inline `f32 key(const E *e)`. Choose the operator so the operand loaded first by the DOL is on the RIGHT.
- **A/B (8005d1b8, 49 words):** getter on both = 0/49 (member and free); direct fields = 8 REG; getter only on right = 6 PERM; only on left = 8 REG; `key(a) > key(b)` also evaluates right first (ble instead of bge). Inline comparators with float parameters (`less(f32,f32)`, `gt`) are propagated and retain left-first order.
- **Scope:** one function. Apply uniformly (getter on only one operand = selective accessor, withheld). **[const-getter-right-operand-first; w14_e]**

### T74 (W14-d) — `bl fn_80268b30; or.; beq; <cargas dos args>; bl <ctor>; mr rX,r3`: real `new` expression with out-of-line ctor [PARTIAL]
- **Validation (2026-12-07):** Astra [PARTIAL], Opus [PARTIAL]; scope: effect reproduced (802712c4 0/48 vs 5 REG; 802715cc 0/84 vs 34 REG); both withheld for ctor symbol (`__ct__3EntFUii` vs `__ct__1DFii` and 0x5c vs 0x60; `__ct__3EntFv` vs `fn_8028dfd8`): check exported symbol, signature and `sizeof` before submission.
- **Symptom:** game allocation + null test + out-of-line constructor whose return becomes the object; fields passed to the ctor are read AFTER allocation; REG only between parameter and saved locals (r28/r30) with explicit form.
- **Lever:** `inline void *operator new(unsigned long, char *file, char *name, int line, int align)` returning `fn_80268b30(...)`; `struct Ent { char body[0x60]; Ent(u32, int); };` (sizeof = size in `li r3`); `Ent *e = new (file, pool + off, 0x33, 4) Ent(d->x70, id);`.
- **A/B (802712c4, 48 words):** `o = alloc(); if (o) o = ctor(o, s->x70, b);` = 5 REG; inline `new_O(k, n)` = 5 OP (s->x70 read before allocation); `new` expression = 0/48. Wrong `sizeof` gives 1 OP (`li r3`).
- **Sweep:** `opus_w14_d/work/scannew.py` finds 45 sites `bl fn_80268b30; or.; beq; …; bl ctor; mr rX,r3` (34 in exact functions: `EntLoad_*` family 8026b098..80271990; 11 in 800d6060 and 801f9138, nonexact). In sibling 80271990 the `new` expression also gives 0/36 (as did the old explicit form), so it is a consistent family shape; only in 802712c4 (locals and calls before allocation) does the explicit form fail.
- **2nd site with A/B (W14-c, 802715cc, 84 words):** stack descriptor with inline ctor (memset + loop) before allocation; `x = alloc(); if (x) x = fn_8028dfd8(x);` = 34 REG (`ld` and `obj`/`i` with rotated colours, r28/r29 versus r29/r24); `new (heap, pool + 0x1c2, 0x33, 4) Ent` with argumentless `Ent()` = 0/84. Confirms the "locals/calls before allocation" condition.
- **Scope:** one function closed by this technique. Ctor gets a mangled name: `conferir_referencias` says "not decidable" — cite the ctor address in the header. Xbox pair 0x141420 shows `operator new` 0x1b8d09 + ctor. See T26 (inline catalogue ctor). **[placement-new-out-of-line-ctor; w14_d]**

### T75 (W14-d) — search loop: DOL `addi r0,rI,off; lwzx` for id and `add rS,base,rI` only after match (ours: slot formed earlier, 1 fewer word) [RELIABLE]
- **Validation (2026-12-07):** Astra [RELIABLE], Opus [RELIABLE]; scope: 800c6bd0 0/87 vs 86 and 800c6998 0/142 vs 141 (approved rev. 32); use when DOL forms the slot address only after the match.
- **Symptom:** 6 OP; `#pragma opt_common_subs off` (scratch) reproduces DOL → MWCC performs CSE on `base+i*k` between the test and `&a[i]`.
- **Lever:** test through a FREE inline on the `const` container: `static inline bool owns(const Bank *bk, int i, Unit *u) { return bk->slot[i].owner.is(u); }`. The `cmplw carregado, param` order came from a const member of the embedded field (`Owner::is(Unit *) const { return who == u; }`).
- **A/B (800c6bd0, 87 words):** `owns(const Bank *)` = 0/87; member `Bank::has(i,u) const`, accessor `u32 &id(i)`, `id_of(Slot *)`, embedded `Slots` with `at(i)`, `slot_at(Bank *, i)` = 6 OP; `k->slot[i].id == v` without `Owner::is` = 1 REG. Derived→base conversion (`Bank : Slots` + `slot_at(Slots *, i)`) also matches but needs hierarchy evidence (P11).
- **Scope:** 800c6bd0 and twin 800c6fdc (same shape, 0/107); sweep siblings 800c6998 (0/142, `owns(const Slot *, i, u)` on the slot vector + T03 member `blk(q)`; without `blk` it had 22 REG) and 800c6d2c (0/172, first try with same shape). Partial: 800c691c (6 REG, slot colour r5/r4) and 800c6618 (3 OP: single-use slot in loop 1 folds +0xc into index). Related to T19 (const class) and T02 (distinct IR expressions). **[const-inline-breaks-address-cse; w14_d]**

### T78 (W14-d) — RGBA colour in saved registers: `li` for the 1st occurrence of each value and `mr` for repeats (e.g. `li r31,0; li r30,0x80; mr r29,r31; mr r28,r30`), written at a common end [PARTIAL]
- **Validation (2026-12-07):** Astra [PARTIAL], Opus [PARTIAL]; scope: reduces 72→23 in 800c6618 without closing; one site; alpha scaling (800c62b4) is another variant.
- **Symptom:** branches (switch/if) choose 4 colour bytes later stored by a common `setc`; we give 4 `li` per branch (OP).
- **Lever:** colour is a local `C4 c;` written by inline `c.set(r, g, b, a)` (copies of inline arguments give the `mr`s), then `setc(k, c.r, c.g, c.b, c.a)` at the end.
- **A/B (800c6618, 193 words):** locals `u8 r,g,b,a` = 30 OP; `int` = 30 OP; chained assignment `b = r = 0` = propagated constants (li); with `#pragma opt_propagation off` (draft) also no; `C4 c; c.set(...)` = 3 OP + 20 REG (the 20 REG close with `Slot *sl` shared by both loops).
- **Variant (800c62b4, 173 words):** colour in a local `C4` passed by pointer, alpha = `(u8)(fade * 128)` in each branch: `set(u8, u8, u8, f32 alfa)` with scaling `* 128.0f` INSIDE the inline gets `li`/store order and `fmuls` FPR colour right (alpha already scaled outside: 10 REG; `(int)` outside: 14 REG; scale inside: 4 REG, remainder from another cause).
- **Sweep (`opus_w14_d/work/scanli.py`: saved `li rA` + `mr rB,rA` + `stb rB`):** 4 functions; exact matches 80277390 and 802777c4 have the same origin (constant passed to an inline, `rel(o, s, 0, -1)` with `s->x3a = z`), supporting the mechanism; 800c6618 and 800ca01c are nonexact. Precedent: the inv3 draft of 800ca01c (3 OP + 44 REG) already used three `Col` locals per case, with the same observation ("DOL shares equal constants with mr, as MWCC does for struct locals").
- **Scope:** two functions, both still open for another cause. **[colour-c4-set-li-mr; w14_d]**

### T76 (W14-b) — integer stored at 8(r1) at every step and reloaded with `lfs` before `stfs` to a float field: type pun `*(f32 *)&n` [TO BE MEASURED]
- **Validation (2026-12-07):** Astra [TO BE MEASURED], Opus [TO BE MEASURED]; scope: exact text (801a2d54 0/113 vs 5 OP+4 REG) but reading u32 through `f32*` itself is why 801a2d54/80209b74 (33/B), 80261578/80278178/802786e0 (34/E) and 8008d138 (34/D, `Entry` through `u32*`) were withheld; union also without guarantee, memcpy/char do not match. Diagnosis only (stw+lfs = bit transfer); do not submit.
- **Symptom:** `stw rX,8(r1)` after EVERY u32 operation (srwi, addi, or) and `lfs f0,8(r1)` + `stfsx` to the field; with a local union the slot lands at 0xc(r1) and the neighbouring accessor's base/index swap.
- **Lever:** address-taken `u32 n` and `campo_float = *(f32 *)&n;` (the field can be `union { u32 u; f32 f; }` read through `.u` and written through `.f`).
- **A/B (801a2d54, 113 words):** `*(f32 *)&n` = 0/113; local union `t.u`/`t.f` = 8/113 (slot +0xc, 2 REG); declaring the union at the top changes nothing.
- **Scope:** one function. Grey call (type pun): cite repeated `stw`s and reload `lfs` in the header (CONTRIBUTING: type pun accepted with binary evidence). **[int-float-pun-stack-slot; w14_b]**

### T79 (W14-b) — constants stored to the stack and never reloaded (dead stores) alongside register use: address-taken local V3 [RELIABLE]
- **Validation (2026-12-07):** Astra [RELIABLE], Opus [RELIABLE]; scope: 8019fa44 0/132 vs 129 and 801b075c 0/268 vs 260 (33/B, 33/A); requires stack xyz stores and real use of the same local; one type suffices (see T82).

Symptom: DOL does `stfs` of values at 8/0xc/0x10(r1) that are never read, and uses the same registers for destination fields; our V3 (or f32[3]) is scalarised and the frame is 0x10 smaller. Lever: `V3 t; V3 *p = &t;` and write/read through `p->`. Measured only in 8019fa44 (129 → 132 words, 0/132). 2nd partial site: 8017f3cc (V3 at 0x1c and V4 at 0xc(r1); frame 0x20 → 0x40, slots match DOL; function still nonexact). 3rd partial site: 8002c558 (V4 at 8(r1), correct slots; 11 REG remaining elsewhere). Each use requires its own A/B; cite dead stores in the header.

### T77 (W14-b) — `#pragma auto_inline on` / `inline_depth` family (97 census rows): unit options `-inline auto -Cpp_exceptions off` [PARTIAL]
- **Validation (2026-12-07):** Astra [PARTIAL], Opus [PARTIAL]; scope: unit diagnosis; does not separate the two options; catalogue changes belong to the maintainer; P4 (strings) remains.
- **Symptom:** old source with `inline_depth(N)` + `auto_inline on` (+ `exceptions off`); without pragmas the out-of-line template member (`Pool<T>::alloc`) has 74 words (self-call not expanded) or is not emitted (if declared `inline`).
- **Diagnosis:** all 97 old sources WITHOUT any `#pragma`, `verify.py --flags="<GAME> -inline auto -Cpp_exceptions off"` = 96/97 exact (only 8007c580 fails). Each option alone: 27 and 8; neither: 5. `inline_depth(4)` is unnecessary (depth 8 also gives 0/212 in 801174e8).
- **Scope:** NOT a source lever: changing `data/functions.csv` is the maintainer's responsibility (AGENTS.md). Even with the options, 74 of the 101 sources use string-pool padding; `D_802fa548 + 0x189` gives 211/212 (P4). Without padding (23 rows, e.g. 80064cbc, 8008d9cc, 802670b0, 80009fbc) they would be clean. Data: `opus_w14_b/work/sweep/`. **[inline-pragma-family-unit-flags; w14_b]**

### T80 (W14-a) — identical final block in two sibling functions: shared inline; inline boundary gives reload after write and shared zero in one register (replaces `volatile`/`opt_propagation off`) [PARTIAL]
- **Validation (2026-12-07):** Astra [PARTIAL], Opus [PARTIAL]; scope: one tail shared by two callers = one example (8025cd3c/8025c7a8).
- **Symptom:** `stfs f0,+0x30` immediately followed by `lfs f2,+0x30` (value reloaded and retained for final call); early `li r4,0` and zero `stb/sth` and final test use r4; `li r3,1; stb r3,..; mr r4,r3`.
- **Lever:** common block (here recording a trail point) as `static inline void record(Trail *t)` called at the end of both functions; inside the inline `f32 h = t->yaw;` reloads on its own and literal zeros use the flag's register. Declaration order (`u16 i;` before `u8 add = 0;`) and `int n = i + 1; if ((u16)n >= i)` fix registers (A/B: 4 and 11 words without each).
- **Measurement:** 8025cd3c 0/105 and 8025c7a8 0/234. Same code written in function body: 107 words (OP, zeros with their own `li`, flag in saved register); a `const` getter for the reload is unnecessary inside the inline (A/B 0/105 with and without). Two functions, one unit: each use requires A/B. **[shared-tail-inline; w14_a]**

### T81 (W14-a) — owner/handle comparison with handle loaded BEFORE 1st `cmplw` (r4 = object, r5 = handle): member inline of the OTHER object with both as arguments [PARTIAL]
- **Validation (2026-12-07):** Astra [PARTIAL], Opus [PARTIAL]; scope: one function (801b075c).
- **Lever:** `(*voice)->plays(this, id)` with `u8 Voice::plays(Emitter *e, u32 h) { u8 r = 0; if (e == owner && h == handle) {...} return r; }` — arguments are evaluated before the body and remain in parameter registers. A member returning `bool` from `&&` materialises the bool (+8 words). Measured in 801b075c (2 sites in function). **[w14_a]**

### T82 (W14-a) — stack vectors (dead stores) AND inlined by-value vector arithmetic in the same function [TO BE MEASURED]
- **Validation (2026-12-07):** Astra [TO BE MEASURED], Opus [TO BE MEASURED]; scope: refuted: 33/A closes 801b075c with a single V4 without destructor (`~V3(){}` emitted an extra symbol and EH). Do not use.
- **Symptom:** camera and difference written at sp+0x18/sp+0x8 (x,y,z, never reloaded) and `pos += vel*dt` without `fmadds` (products first, x,z,y order).
- **Lever:** two types: `V3` with `~V3() {}` for stack locals (constructed with 3-argument ctor), `V4` without destructor for by-value `operator*`/`operator+=`. A function returning a class with a destructor by value is NOT inlined (bl `__ml__`, `__mi__`): V3 with dtor everywhere = 277 words; no dtor = 260 (vectors in registers, constant FPR colours swapped); two types = 0/268 (801b075c). T32 chain (member → copy → pointer) does not work here (276). Alternative without dtor: pointer to local (T79). **[game-eh-off-empty-dtor; w14_a]**

### T83 (W14-a) — .sdata2 constants written as literals rather than `extern f32 sda2_mXXXX` [RELIABLE]
- **Validation (2026-12-07):** Astra [RELIABLE], Opus [RELIABLE]; scope: 8004f044 0/148 vs 150 and 801b075c 0/268 vs 260; check load width and bits at r2+off in DOL; do not infer data from exact text alone (see T106).
- **Measurement:** 8004f044: literals 20.0f/0.5f/0.0f/5.0f = 0/n; same as `extern` = 11 OP (FPR colours and load order). Each literal's value must be checked in DOL (verify.py does not do this). **[w14_a]**

### T84 (W14-a) — recursive `Pool<T>::alloc` (inline_depth family): `inline` member + out-of-line call reproduces depth-4 unrolling without pragma [TO BE MEASURED]
- **Validation (2026-12-07):** Astra [TO BE MEASURED], Opus [TO BE MEASURED]; scope: cited example only matches with `#pragma exceptions off` and padding; P4.
- **Measurement:** 80112e14 0/190 in the body (variant `12e14_d`), but only with the pool literal at the right offset; with `D_802fa548 + 0x189` it returns to P4 (119). Complements T77 (unit options). **[w14_a]**

### T85 (W14-a) — local static guard (`lbz; extsb.; bne` + `stb 1` + `stfs` in r13): `static f32 x = 11.0f;` inside C++ function [RELIABLE]
- **Validation (2026-12-07):** Astra [RELIABLE], Opus [RELIABLE]; scope: 8025c7a8 0/234 vs 218 and 801cc26c 0/172 vs 155 (33/A, 33/B); guard, storage and 1st write must match DOL; guard shared across functions = T105.
- **Measurement:** 8025c7a8 0/234 with `static f32 speed = 11.0f; static f32 turn = 9.0f;` (sda guards -0x628c/-0x6284, values -0x6290/-0x6288 in declaration order). Replaces guard and value `extern`s. **[w14_a]**

### T102 (W14-a) — chain of N identical tests (`cmpwi r0,0x2d`) ending in a `bl` to itself: natural auto-inlined recursion (atoi/atof), unit options as in T77 [PARTIAL]
- **Validation (2026-12-07):** Astra [PARTIAL], Opus [PARTIAL]; scope: atoi exact only with `-inline auto` (catalogue = maintainer); atof 5/6 levels.
- **Symptom:** old goto source (or `inline` + `inline_depth`) repeating the same prefix N times (`if (*s == '-')`) and only calling itself at the end; N copies of the body follow.
- **Measurement:** 8007c2a8 (atoi) 0/182 with naturally written recursion (`if (*s == '-') return -f(s + 1);` + digit loop) and `--flags "<GAME> -inline auto"` (9 tests = 8 levels); with GAME_FLAGS it has 29 words. Accumulator must be `n *= 10; n += *s++ - '0';` (DOL adds digit to n*10 before subtracting '0'; `n = n * 10 + *s++ - '0'` reassociates, 36 words). 8007c580 (atof, next sibling) only reaches 5 levels (275/328; DOL has 6): auto-inline size limit cuts it short and only `inline_max_size` raises it (prohibited pragma). **[w14_a]**

### T90 (W14-c) — f32 constant loaded with `lfs` before `bl cos/tan` (+ `frsp` afterwards): local float `f32 slope = K;` [RELIABLE]
- **Validation (2026-12-07):** Astra [RELIABLE], Opus [RELIABLE]; scope: load width only: local gives `lfs`, literal gives `lfd` (8007204c +1 OP, with 6 unrelated REG; 80167818 0/210 vs 1 OP).
- **Measurement:** 8007204c `cosf(0.7853982f)` = 1 OP (`lfd` of a folded double) + 6 REG; `f32 half_cone = 0.7853982f; cosf(half_cone)` = 6 REG (OP solved). 80167818 exact with `f32 slope = 0.34906584f; tanf(slope)`. `static const f32` does not help (8007204c). Before T35, local cost an FPR (19 REG) while `rot_y` still used `(f32)cos`. **[w14_c]**

### T91 (W14-c) — commutative `fmuls` with quotient FIRST (`fmuls f1,f1(q),f8(k)`): quotient in a named local [PARTIAL]
- **Validation (2026-12-07):** Astra [PARTIAL], Opus [PARTIAL]; scope: both multiplications belong to the same normalisation (801b84e0) = one example.
- **Measurement:** 801b84e0 `V3(d.x / len * speed, …)` = 2 REG (`fmuls f1,f8,f1`); `f32 nx = d.x / len; … nx * speed` = 0/134. A `V3 dir(d.x/len, 0, d.z/len)` also matches. Swapping textual order (`speed * (d.x/len)`) or putting `speed` in a local changes nothing. **[w14_c]**

### T92 (W14-c) — vector sum passed by pointer without copying w: `const V4 &` parameter and sum passed directly [PARTIAL]
- **Validation (2026-12-07):** Astra [PARTIAL], Opus [PARTIAL]; scope: one function (802332a4); prove the form received by the callee and the consumers of w.
- **Measurement:** 802332a4 `V4 t = pos + up; f(&t)` copies the temporary with uninitialised w (`stfs f31` + `stfd f31` in prologue, 150 words); `f(pos + up)` with `void f(void *, const V4 &)` = 8 OP from stack placement alone; with block in an inline (T33/inline-locals-stack-order) = 0/145. A/B also included `--timer == 0` → `timer--; if (timer == 0)` (DOL's `lhz` reload). **[w14_c]**

### T93 (W14-c) — inline `operator delete[]` generates exception code (`mr r31,r1`, aligned frame, cleanup blocks): declare only `void operator delete[](void *);` [PARTIAL]
- **Validation (2026-12-07):** Astra [PARTIAL], Opus [PARTIAL]; scope: 801a4b94 0/138 vs 146 (EH); one site, withheld for symbols (`__dla__FPv`, Effect/Segment): EH cleanup diagnosis.
- **Measurement:** 801a4b94 with `delete[]` defined inline = extra EH code; declaration only = 0/138 (real `new[]`/`delete[]` 802c3214/802c2f6c). Reference remains "not decidable" in conferir_lote, as does `::operator delete` in 8019d498. Inline placement `operator new[]` does not have this effect. **[w14_c]**

### T94 (W14-c) — hierarchy without key function emits small local vtables (A1): declare each level's virtual destructor [PARTIAL]
- **Validation (2026-12-07):** Astra [PARTIAL], Opus [PARTIAL]; scope: suppression reproduced (80272b18 0/204; without four dtors 202 words); withheld because dtor lands at +0x0c while DOL has it at +0x7c: declare dtor in the slot shown by DOL (see root-vtable-80314708).
- **Measurement:** 80272b18 without dtors = same code but `.o` defined 208 bytes of `.data` (vtables); with `virtual ~X();` declared in each derived class (present at +0x7c of each DOL table) = 0/204 without tables. Root 0x80314708 still has no dtor (T54). **[w14_c]**

### T95 (W14-c) — `add base,i*k` + displacement load when index contains a constant: OWNER member accessor over `Arr` [PARTIAL]
- **Validation (2026-12-07):** Astra [PARTIAL], Opus [PARTIAL]; scope: weak: 8012a804 6 vs 9 words, no exact source; 801fe8c4 unchanged.
- **Measurement:** 8012a804 `u16 Moves::move_flags(int mv) { return flags[mv - 0x31]; }` (with `Arr<u16,8>`) gives `addi/slwi/add` + `lhz 0x2a(r3)` as in DOL; indexing in caller gives `addi 0x2a` + `lhzx`. 801fe8c4 (`Pack::slot_at`, `Model::kind_of`) the same. Counterexample: 801c0770 write `group[g]` (hoisted `add` + `sth 0x9e`) responds to neither Arr nor owner accessor. **[w14_c]**

### T96 (W14-b) — position difference with y `fsubs` BEFORE x (.y loaded first) and x,y,z stores: locals `dy, dx, dz` calculated in that order, then stored [PARTIAL]
- **Validation (2026-12-07):** Astra [PARTIAL], Opus [PARTIAL]; scope: separating subtractions from stores helps (8002c558 11 vs 19 REG; 8017f3cc 6 vs 24); dy,dx order does NOT matter (identical control); beware of source/destination overlap.

Symptom: DOL loads and subtracts y components first, then x and z, but stores (or multiplies) in x, y, z order. Lever: `f32 dy = a.y - b.y; f32 dx = a.x - b.x; f32 dz = a.z - b.z;` then `d.x = dx; d.y = dy; d.z = dz;` (or products). Measured in 8002c558 (19 → 11 REG) and 8017f3cc (entire distance block correct, 24 → 6 lines). The same dy, dx, dz order appears in the old 80054bc0 source. Writing assignments in y, x, z order is NOT enough (only swaps stores).

### T97 (W14-b) — initialisation guard (`lbz guard; extsb.; bne; ... li 1; stb guard`) for a CONSTANT value in mid-function: local static `static T x = K;` in C++ [RELIABLE]
- **Validation (2026-12-07):** Astra [RELIABLE], Opus [RELIABLE]; scope: 801cc26c 0/172 and 801ad848 0/49 vs 42 (33/B, 34/E); declare at the point dominated by the same tests; check guard and value addresses.

Symptom: DOL tests a byte in r13 (sbss), and if 0, stores a constant in another r13 slot and sets the byte to 1. MWCC 2.7 in C++ does this even with a constant initialiser. In 801cc26c `static f32 step = 0.1f; static int max_count = 20;` give both guards (801cc298..801cc2e0); old source used `static float sA = cf(0.1f)` with an identity, which is unnecessary. Only the int is read later. 2nd site: 800b5be8, `static s8 warned = 0;` reproduces guard r13-0x7246 / value r13-0x7247 (old source wrote the guard manually).

### T98 (W14-c) — locals with colours BELOW parameters/pointers (DOL gives the parameter higher registers than values read in the loop): pass values as inline parameters [PARTIAL]
- **Validation (2026-12-07):** Astra [PARTIAL], Opus [PARTIAL]; scope: only 8006b580 shows the specific prediction; 8023ce18 is another inline-boundary effect; no universal register order.
- **Measurement:** 8006b580 (83 words) with `u32 id = d->ids[d->head]; u32 v = d->values[d->head];` in loop body = 29 REG; with `deliver(d, d->ids[d->head], d->values[d->head])` (inline that tests and delivers) = 2 REG + counter OP, closed by T99 = 0/83.
- **Scope:** one site. Related to T54/first-declared-local-colour (virtual-register creation order).

### T99 (W14-c) — two consecutive writes to the same field without reload (`addi r0,rX,1; stw r0,..; divwu ..; stw ..`): `u32 n = ++i; i = n % N;` [RELIABLE]
- **Validation (2026-12-07):** Astra [RELIABLE], Opus [RELIABLE]; scope: 8006b580 0/83 vs 85 and 800670c0 0/134 vs 136 (33/C, 34/D); u32 ring fields with two writes without reload; another divisor/asynchronous counter requires evidence.
- **Measurement:** 8006b580 `i++; i %= 2000;` = 85 words (reloads field); `static inline void step(u32 &i) { u32 n = ++i; i = n % 2000; }` = 83 exact words.
- **Scope:** one site (ring head/tail counter).

### T100 (W14-c) — 5-word structure stored WHOLE to the stack on every loop test, but only one field compared (and load forwarded): `it.cur != list.end().cur` (field read from returned temporary) [PARTIAL]
- **Validation (2026-12-07):** Astra [PARTIAL], Opus [PARTIAL]; scope: one site (801018ac), 38 REG remaining.
- **Measurement:** 801018ac (101 words): `it != end()` with `operator!=(const Iter &)` = temporary eliminated (75 words); by value = stores + extra `mtctr` copy; `it.cur != end().cur` = 101/101 words. Loads in member order (prev before next, data-1 before data+count) = ctor with initialiser list from a block reference (`Iter(T *c, Chunk &ch) : cur(c), lo(ch.data - 1), ...`); separate arguments evaluate right to left. 48 OP → 0 OP (38 REG remain).
- **Scope:** one site.

### T101 (W14-c) — u16 counter compared with signed `cmpwi` after `clrlwi 16`: `(s32)i < N` [PARTIAL]
- **Validation (2026-12-07):** Astra [PARTIAL], Opus [PARTIAL]; scope: 800a13dc 0/105 vs 1 OP; 8018c7e4 opcode only; cast explains the branch, not the function (800a13dc withheld for `1 << 32` with level 33).
- **Measurement:** 800a13dc (105 words): `for (u16 i = st; i < 0x10; ...)` = 1 OP (`cmplwi`); `int i` with `(u16)i < 0x10` = 2 OP (extra `clrlwi` at entry); `(s32)i < 0x10` with `u16 i` = 0/105.
- **Scope:** one site. An explicit cast with no semantic effect: note it in the header as a grey area.

### T103 (W14-b) — 1st loop counter in the LOWER register (r25), used in DOL for the pointer in subsequent loops: ONE function-scope `Handle *e;`, shared across loops [PARTIAL]
- **Validation (2026-12-07):** Astra [PARTIAL], Opus [PARTIAL]; scope: one site (80209b74 0/242 vs 3); withholding is due to T76, not the cursor.
- **Measurement:** 80209b74 (242 words, three loops over 120 handles): `Handle *e = ...` in each loop = 3 REG (1st loop counter in r28); separate counter (`u32 k`, before or after `i`, or in `for`) = 3 REG; loop 1 as inline method = 5; `Handle *e;` declared once at the top and only assigned in loops = 0/242.
- **Scope:** one site. Old C style (declarations at the top), with no semantic effect. Each new use requires its own A/B.

### T104 (W14-f) — old source "hacked" only by `volatile` (forced reload, `volatile int pad`, volatile cast): compile FIRST without the word `volatile` [RELIABLE]
- **Validation (2026-12-07):** Astra [RELIABLE], Opus [RELIABLE (triage)]; scope: triage: 801a5c44/802610f4/801e62c8 neutral; control 80006b84 (real callback write) needs volatile. Does not authorise submitting permuter sources; review provenance and options.
- **Triage:** `opus_w14_f/work/tvol.py` (old sources with only the volatile flag, ≤ 250 words, no pragma/steer/asm): 43 of 92 match 0/N just by removing `volatile` (list in `opus_w14_f/work/tvol_0.csv`). MWCC does not forward store → load: `a = K; b = a;` reloads (801e62c8 0/91); `o->n--; if (i != o->n)` reloads, `o->n = o->n - 1` does not (802610f4 82 vs 83).
- **Exceptions:** 2nd read of a bit byte through a `const` parameter merges — T19 (free inline `const T *` at one use, non-const parameter) separates it (801f88c8 66 → 67). Flag written by DVD callback/interrupt: keep `volatile` with `// VOLATILE-OK: <porquê> 0x<escritor>` (80006b84; AGENTS.md rule, accepted by census).
- **Scope:** many are permuter output: rewrite from scratch from DOL, do not clean up old source. Exact matches this wave: 801e62c8, 801a5c44, 801f88c8 (and 802610f4, 80261578 with other levers). **[volatile-hack-unneeded; w14_f]**
- **New sites for W14 leads (W14-f, dedicated A/B):** T76 in 80278178/802786e0/80261578 (local union loses a store: 183/184, 152/153); T79 in 80278178/802786e0 with 16-byte local (`Slot step; V3 *d = &step.p;`, direct V3 181/184); T78 in 802610f4/8026125c (inline `stop(e, first)` block; written out 17/83); T85/T97 in 80006b84 and 80166e64 (declaration placement within block matters: before calls 8 PERM); T75 in 80277158 (87 → 88 words, 10 REG remain).
- **More sites (W14-f, 2nd half):** T19 in 8005008c, 8002d6e4 (direct 140/141) and 800180f4 (inline in argument = 2nd read; direct 182/184); reload only separates between pointers of different constness (80042570: `const T *cf = f`, member getter and subobject getter merge, 138/139). T85 in 800ee1ec (`static M4` with constructor), 801cba40 (two statics), 801ad848, 802163ec. T11 (`Arr<C4,16>::operator[]`) in 800bd2f8 (0x143 in displacement; `C4 col[1]` 168/166).

### T105 (W14-f) — r13-0x7939 guard + 16 stores to 8034c0fc = ONE static identity shared by 103 functions [RELIABLE]
- **Validation (2026-12-07):** Astra [RELIABLE], Opus [RELIABLE]; scope: 800ee1ec/802163ec (34/D, 34/E): identical text on both sides, difference only in `.bss`/`.sbss`; matrix 8034c0fc + guard r13-0x7939; 103 guard LOADS, not 103 functions.
- **Symptom:** `lbz rX, -0x7939(r13); extsb.; bne` followed by 1.0/0.0 stored at 8034c0fc..8034c138 (stfsu + 15 stfs), then 64-byte copy (lwz/lwzu ×8) to a local matrix.
- **Measurement:** 800ee1ec (180) and 802163ec (109) match 0/N with local `static Ident id;` (identity constructor) and `M m = id;`. But DOL has **103** functions with this guard: in the game it is a single object, almost certainly a header `inline`'s local static. Each source with its own static creates a separate .bss copy (conferir_lote: `.bss: 64 .sbss: 1`).
- **Scope:** matches the function; a linked build needs a common header (maintainer decision). State in the source header that the object is shared. **[shared-identity-static; w14_f]**
- **W14-f, 800d92b8:** with TWO uses in one function, two local `static Ident`s give "two own globals map to 8034c0fc" in conferir_lote; a single static inside `static inline const Mat &identity() { static Ident unit; return unit; }` used both times matches 0/210 and clears conferir (also the likely common-header shape).

### T106 (W14-f) — unit string pool starts with the 18 PIXEL_FORMAT names: write them as header arrays instead of padding [TO BE MEASURED]
- **Validation (2026-12-07):** Astra [TO BE MEASURED], Opus [TO BE MEASURED]; scope: refuted: 800d92b8 text matches (0/210 vs 209) but the 72 B of pointers do not exist in DOL (34/D).
- **Symptom:** unit literals at `pool + 0x172` (or later), `lis/addi/addi off` per use; old sources use a `strpad` function with padding string or `D_pool + off` (T65, P4 wall with two uses).
- **Lever:** `static const char *pixel_format_name[] = { "PIXEL_FORMAT_555 ", ... "PIXEL_FORMAT_COUNT" };` (14) and `static const char *compressed_pixel_format_name[] = { "COMPRESSED_PIXEL_FORMAT_DXT1", "..._DXT3", "..._DXT5", "..._COUNT" };` (4), names read from DOL (two have trailing spaces); then normal literals (`""`, formats, `"rigid_body.cpp"`) land at DOL offsets.
- **Measurement:** 800d92b8: 4 literals at +0x172/0x173/0x17e/0x18d, 0/210 without padding. conferir_lote counts 400 bytes of text and 493 of .data (pointer arrays + strings; array existence in DOL unchecked).
- **Scope:** one function. Only solves it when the unit pool has ONLY PIXEL names before the literal: in 801e2838 there are another 0x30 bytes of neighbouring functions' literals (`%s_Trigger_Medusa`, `%s_m%d`, `%s_Medusa`, `%s_Stopwatch`), so it is insufficient there. **[string-pool-pixel-prefix; w14_f]**

### T107 (W14-f) — .rodata block copied to stack at the start of each call = local array with initialiser [PARTIAL]
- **Validation (2026-12-07):** Astra [PARTIAL], Opus [PARTIAL]; scope: one function (80095cc8); external aggregate copy also gives 0/201: check table ownership.
- **Symptom:** `lis/addi` of a .rodata/.data block and `lwz/lwzu/stw/stwu` copy with `mtctr N` to stack before anything else; old source declares the block `extern` and copies it.
- **Lever:** local `V3 where[13] = { {0.181f, ...}, ... };` (not `static`), values read from DOL with the fewest digits that reproduce the float.
- **Measurement:** 80095cc8: two tables of 13 V3 (802f41e8, 802f4284) = 0/201 (with other colour adjustments). conferir_lote counts them as owned .rodata.
- **Scope:** one function. **[w14_f]**

### T102 (W14-c) — inline body (previously forced with `always_inline`) written directly in the function: declare locals in REVERSE order [PARTIAL]
- **Validation (2026-12-07):** Astra [PARTIAL], Opus [PARTIAL]; scope: one site (8005f108), 3 OP remaining.
- **Measurement:** 8005f108 (192 words): `srch` body copied to `fn_8005f108` with original local order = ix/iz swapped on stack (8/0xc) + FPR f28..f31 and r26..r31 reversed (≈30 lines); reversed declarations = 0 REG and matching stack. 3 OP remain: dead branch of `for(;;)` left only by inline expansion (`b end` + `b` to test).
- **Scope:** one site. Consistent with "inline locals land below caller locals" (801e0480).

---

### T108 (W15-d) — tail `addic/subfe` and `clrlwi r3,r0,24` AFTER `lmw` (ours: before): `bool` return from an `int` returned directly [PARTIAL]
- **Lever:** `bool f(...) { int ok = 1; ... return ok; }` (implicit int→bool conversion in `return`).
- **A/B (80135ffc):** `u8` + `return ok != 0;` = 2/140 (clrlwi before lmw); `bool` + `return ok != 0;` = 139 words (no clrlwi); `bool` + `return ok;` = 0/140.
- **Evidence:** Xbox 0xbbe80 stores `ok` in dword and returns `setne al`; caller 80135100 tests only the byte. Replaces old source's `u8 done; u32 out = done; return out;` chain (scheduling-only local).
- **Scope:** one site; awaiting validation (Astra + Opus). **[bool-return-int-local; opus_w15_d]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: one body (80135ffc, approved 35/C); `bool` + `return ok;` 0/140, `bool` + `!= 0` 139 words, `u8` + `!= 0` 2/140; confirm caller tests only the byte before changing return type.

### T109 (W15-c) — `1/sqrt` reciprocal in constant 1.0's FPR and three products in new FPRs (ours: z product reuses reciprocal's FPR): IN-PLACE scaling `d *= 1.0f / sqrtf(n2)` [PARTIAL]
- **Symptom:** `lfs f0,1.0; fdivs f0,f0,f1; fmuls f2,..,f0; fmuls f1,..,f0; fmuls f3,..,f0` in DOL; ours has `fdivs f2` and last `fmuls` returns to f2 (6 REG, no OP).
- **Lever:** `void V4::operator*=(f32 k) { x *= k; y *= k; z *= k; }` and `d *= 1.0f / sqrtf(dist2);` (difference vector normalised in place, no new local). `V4 n = d; n *= 1.0f / sqrtf(..)` and `operator*` written as copy + `*=` per component also match.
- **A/B (8007204c, 287 words):** `f32 inv = 1/sqrtf; V4 n = d * inv` (3-argument ctor) = 6 REG; without `inv` (`d * (1/sqrtf)`), inline `dot()`, products in `if`, `V4 n; n = d * inv`, components `n.x = d.x * inv` and `n = d; n *= inv` = 6 REG; `d *= 1.0f / sqrtf(dist2)` = 0/287.
- **Scope:** one site; reciprocal must be the `*=` argument (with `inv` in a local still 6 REG). **[w15_c]**
- **2nd site (W15-b):** 801495e8 (265 words): in-place `dy *= k` and `k = dz * k` = 8 REG (ny/nz in f4/f3); `V3::normalize() { f32 len = sqrtf(...); *this *= 1.0f / len; }` with member `operator*=` = 0 REG (Xbox 0xe62d0 calls normalize 0x1ad8b0 in place).
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: reproduced (Opus): 8007204c 0/287 vs by value 6 REG, corrected interface 2 vs 8 REG; 801495e8 0/265 vs scalar 8 REG. 8007204c remains WITHHELD (35/B: radius in f1, unsupported virtual slots) for a reason unrelated to scaling; reciprocal must be the `*=` argument (or `*this *= 1.0f/len` in member `normalize()`).

### T110 (W15-b) — bit predicate `u8 r = 1; if (!b2 && !b1) r = 0;`: DOL does `li 1` BEFORE tests (bne, bne, li 0), ours `li 0 … li 1` with inverted test: local pointer to bit byte inside inline [PARTIAL]
- **Symptom:** `li rX,1; rlwinm. b2; bne T; rlwinm. b1; bne T; li rX,0; T: clrlwi. rX` in DOL; direct `u->f.b2`/`u->f.b1` gives `li rX,0` at top, `beq` on 2nd test and `li rX,1` (8 OP in 8018da04, two calls).
- **Lever:** `static inline u8 busy(Character *c) { u8 r = 1; Bits8 *f = &c->activity.x0; if (!f->b2 && !f->b1) r = 0; return r; }` (const or not, same result).
- **A/B (8018da04, 148 words):** direct field = 8 OP; pointer to byte = 0/148. Same shape already matched in `ok()` of 80133144 (8013335c..7c).
- **Scope:** one measured site (+ identical shape in 80133144). Lead: confirm on another bit predicate before using as a rule. **[busy-bits-pointer-local; w15_b]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: three callers of the SAME predicate (b2/b1 of byte +0x24c): 8018da04 0/148 vs 8/148, 8018c7e4 0/252 vs 4/252, 80133144 3 vs 7 (close); T113 nested `if`s fix the same block WITHOUT a pointer: one of two shapes, prefer whichever the evidence (Xbox/siblings) suggests.

### T111 (W15-b) — ours: `li rA,0` followed by `mr rB,rA` where DOL has two `li 0` when resetting result and counter before 2nd loop: SEPARATE counter in 2nd loop [PARTIAL]
- **Symptom:** `best = 0; for (i = 0; …)` after a 1st loop with the same `i`: MWCC copies 0 (`mr r30,r31`); DOL does `li r31,0; li r30,0`.
- **Lever:** `for (s8 j = 0; j <= 7; j++)` in 2nd loop (new variable); if 1st loop colours swap, declare result before counter (T06).
- **A/B (801495e8, 265 words):** same `i` = 1 OP (`mr`); `idx = i = 0`, `for (idx = 0, i = 0; …)` and swapped order = 1 OP; separate `j` = 0 OP (+8 order REG, closed with `s8 best_i; s8 i;`).
- **Scope:** one site. Xbox (0xe62d0) zeroes both separately. **[w15_b]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: one body (801495e8, approved 35/B): separate `s8 j` 0/265, reused `i` 1 OP + 8 REG; preserve signed type and declare `best_i` before `i` (T06).

### T112 (W15-b) — PIPELINED field-by-field V4 copy with two FPRs (`lfs x; lfs y; stfs x; lfs z; stfs y; lfs w; stfs z; stfs w`), ours alternating `lfs/stfs` in one FPR: source is a `const V4 *` parameter [RELIABLE]
- **Symptom:** 3 OP + 3 REG only in copy `e->at = *p` (MWCC does not move next load above previous write because store may write to source).
- **Lever:** declare source parameter `const V4 *p` (T20 variant); confirm callees receiving `p` only read it (here fn_8017f610 only has `lfs` on r29 and does same pipelined copy at 8017fa40).
- **A/B (8017f3cc, 145 words):** `V4 *p` = 3 OP + 3 REG (with `operator=` or implicit copy; locals loaded first give all 4 loads first); `const V4 *p` = 0/145.
- **Scope:** one site (+ identical copy in 8017f610). **[w15_b]**
- **2nd site (W15-a):** 80146978 (151): source `s->at` comes from a `T *` parameter; with `const T *s`, x,y,z loads move up and stores interleave with subsequent loads (0/151; non-const = 7 OP/REG in all copy forms). Independent evidence: callee is catalogued as `fn_80146bd4__FP1OPC1TPC2V4ii` (`const T *`). Copy to 16-byte local through `V4(const V3 &)` writing only xyz (Xbox 0x1ad1f0).
- **Validation (2026-12-08):** Astra [RELIABLE], Opus [RELIABLE]; scope: reproduced (Opus): 8017f3cc `const V4 *` 0/145 vs `V4 *` 3 OP+3 REG; 80146978 `const T *` 0/151 vs `T *` 5 OP+3 REG; only qualifier changes; both approved (35/B, 35/A); 80146978 callee symbol confirms `const`. Use when field-by-field copy should interleave loads/writes with two FPRs and source is read-only (confirm in callees).

### T113 (W15-a) — flag `li 1` BEFORE two tests and `li 0` at end (`li r,1; …; blt T; …; blt T; li r,0; T:`), ours `li 0 … li 1` with 2nd test inverted: `flag = 1;` and TWO NESTED `if`s [RELIABLE]
- **Symptom:** boolean result set to 1 first; each test jumps to end; only full fallthrough sets 0. `||`, `!(!a && !b)`, ternary, `&&` in a single `if` and inline with early `return` are normalised by MWCC to `li 0 … li 1`.
- **Lever:** `bool near = true; if (!(a < K)) { if (!(b < K)) near = false; }` (floats) or `u8 r = 1; if (!f.b2) { if (!f.b1) r = 0; }` (bits). Bit alternative: T110 (local pointer to byte).
- **A/B:** 80138374 (86 words): `&&` in an `if` = 4 OP + 3 REG; nested = 0 OP + 3 REG. 8018c7e4 `busy()` (252): `||` = 5 extra OP; nested = only OP in other areas (function later exact, see T114).
- **Scope:** two sites by same author; Xbox pair is inconclusive (0xbd0d0/0xb7f20 compile tests differently). **[nested-if-flag-one-first; w15_a]**
- **Validation (2026-12-08):** Astra [RELIABLE], Opus [RELIABLE]; scope: reproduced (Opus): activity bits 8018c7e4 0/252 vs `&&` 5 OP and 8018da04 0/148 vs 9 OP (same predicate = one example, both approved); float distance 80138374 3 REG vs 4 OP+3 REG (close; the 4 resolved OP are the block's two immediate loads and two branches). Covers only `li 1` + jumps to end + `li 0` on fallthrough; preserve order and negation of float comparisons.

### T114 (W15-a) — boolean argument set directly in argument register (inline `li r4,1/0`; `clrlwi. r0,r4`; `bne`; call; `srwi r4`), ours `mr r4,r3` + `mr r4,r0`: `f(s, a() || b() < K)` with callee parameter `bool` [PARTIAL]
- **Lever:** pass the `||` expression directly (as Xbox does, 0xb80f0..0xb810e), C++ `bool full()`, and callee prototype with `bool` (callee tests only low byte: `clrlwi.` of saved register). With `u8 r = full(); if (!r) r = …; f(s, r);` two `mr`s remain (copy propagation: test uses inline temporary); with `u8` parameter an extra `clrlwi r4,r4` remains.
- **A/B (8018c7e4, 252):** local `u8 r` = 2 OP (`mr`); C `||` with `u8` = addic/subfe (+1); C++ `||` + `bool full()` + `u8` parameter = 1 OP (`clrlwi`); + `bool` parameter = 0 OP. Also: inline `pick(s, u8 r)` with `if` inside gives 0 OP, but is an unsupported helper.
- **Scope:** one site; changing parameter type of an already published callee requires confirmation that it only tests the byte (T09). **[bool-param-or-arg; w15_a]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: one caller (8018c7e4, approved 35/A): `u8` parameter or `bool`/`u8` local give 253 words; changing the type of an already published callee requires confirmation that it only tests the byte (T09) and review of other callers.

### T115 (W15-a) — "write if changed" setter inside a loop: DOL forms element address TWICE (test: `dono + (i*k + off_total)`; setter: `&sub + (i*k + off)`), ours once (CSE): free `const` getter in BOTH reads and direct write [PARTIAL]
- **Lever:** `static inline f32 slot_t(const Stats *st, u8 i) { return st->slot[i].t; }` used in loop test and setter comparison (`if (v != slot_t(st, i)) st->slot[i].t = v;`); `u8` index in inlines (`int` introduces extra `mulli` when combined with T101's `(int)i < 8`).
- **A/B (8018c7e4):** direct reads = single address (6 OP); getter only in setter = 0 OP in loop; getter in both = 0 OP (uniform form, preferred); pointer `f32 *slot_t()` everywhere = full CSE (worse). Related to T75/T19.
- **Scope:** one site; Xbox (0xb7fb6/0xb7fc0) also reloads field. **[w15_a]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: one body (8018c7e4): getter in both uses 0/252 and getter ONLY in setter also 0/252 (“BOTH” is unnecessary, it is the preferred uniform form); direct reads or non-`const` getter 251 words; retain `u8` index and T101.

### T116 (W15-c) — DOL RELOADS a field after stores that may touch it (field-by-field copy to another object), ours reuses load: read goes through `const` (`const` member/`const V4 &`) — read without `const` [PARTIAL]
- **Symptom:** interleaved `lfs/stfs` copy from `pos` to a global then another `lfs` from `pos.z/y/x` for a sum; ours combines sum with copy loads (3 fewer words, OP).
- **Lever:** inverse of T19: `const`-class loads merge across stores. Write sum with simple reads (`V4(p->pos.x + one, p->pos.y + one, p->pos.z + one)`) or NON-const `operator+` (`V4 operator+(V4 &v)`).
- **A/B (8007441c, 142 words):** `p->pos + V4(1,1,1)` with `operator+(const V4 &) const` = 139 (10 OP); implicit or handwritten `operator=` = 139; direct components = 0/142 (with `f32 one = 1.0f;`, T27); non-const `operator+(V4 &)` = 0/142.
- **Scope:** one site. Confirm it really is a reload (repeated loads from same address after stores). **[w15_c]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: reproduced (Opus): 8007441c components 0/142; `operator+(const V4 &) const` 139 words; same operator without TRAILING `const` 0/142. Decisive qualifier is the RECEIVER's, not right operand's `const V4 &`. One body; 80036f3c (withheld 35/B) is not an example of this technique.

### T120 (W15-d) — int→float type pun (`stw` at every step + `lfs` before `stfs`) or wordwise swap (`u32 *` over struct): union in C [RELIABLE]
- **Lever:** **C** file with `typedef union Word { u32 u; f32 f; } Word;`, `Word packed; u32 *n = &packed.u;`, steps through `*n` and read through `packed.f` (pointer to member keeps object in memory: one `stw` per step as in DOL). Entry swap: `union Entry { struct {...} f; u32 w[2]; }` and swap through `w[]`.
- **A/B:** 801a2d54 C with member pointer = 0/113; union used directly (`packed.u`) = 5 OP (loses stores); 8008d138 C union = 0/155 (struct copy 176, memcpy 170).
- **Why C:** reading a different union member is defined in C99 6.5.2.3; C++ gives no guarantee (why Astra test 33-B with `u32 &n = packed.u`, which also matched, was withheld).
- **Conversion to C:** C V3 struct copy = `lwz/stw` (C++ = `lfs/stfs`) → copy field by field; `Arr::operator[]`/`T &w()` → pointer-based `static inline` (`byte_at(Bytes16 *, u32)`, `word_of(Handle *)`) give same code; declarations at block top in same order.
- **V3 operators in C:** `V3(x*k, …)` → 3-value setter (`v3_set(r, a->x*k, a->y*k, a->z*k)`); `*d = v * k` with C++ temporary → `{ V3 o; v3_mul(&o, &v, k); v3_copy(d, &o); }` (directly in `*d` = 5 words, 80278178).
- **Scope:** 6 functions (801a2d54, 8008d138, 80209b74, 80261578, 80278178, 802786e0). The 3 particle functions share types/helpers in a `game/particle.h` header (less overlap). **[union-pun-in-c; opus_w15_d]**
- **Validation (2026-12-08):** Astra [RELIABLE], Opus [RELIABLE]; scope: reproduced (Opus) in six sources approved in 35/C: 801a2d54 0/113 (direct union 8/113: member pointer needed there), 8008d138 0/155 (struct 159), 80209b74 0/242 (memcpy 246), 80261578 0/153 (162), 80278178 0/184 (189), 802786e0 0/158 (167). Scope: C file, MWCC/Gekko, 32-bit members, read through declared member; two uses (int→float type pun; swap of two aligned words). In C++ T76 remains [TO BE MEASURED].

### T121 (W15-b) — `a - b` (vector) results in FPRs of the SUBTRACTED vector (dying constants/product), ours in `a`'s FPRs: BY-VALUE operator (`r = a - V3(...)`), not `a -= V3(...)` [PARTIAL]
- **Symptom:** REG only in block `x' = x*k - 0; y' = y - c*g; z' = z*k - 0`: in DOL each `fsubs` writes to the dying right operand's register (0.0, `c*g`); ours writes to the minuend's register.
- **Lever:** `p->vel = v - V3(0.0f, 9.82f * g, 0.0f);` with by-value `V3 operator-(const V3 &) const` (result = new object), instead of `v -= V3(...); p->vel = v;`.
- **A/B (8027e3a0, 105 words):** in-place `-=` = 16 REG; by-value operator = 0/105.
- **Scope:** one site. Inverse of T30 (there result stays in loaded value's register because it is the same variable). **[w15_b]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: one body (8027e3a0, approved 35/B): by value 0/105, `-=` 16 REG; T30 is a distinct lead.

### T122 (W15-c) — difference vector stored to stack BETWEEN two caller locals (x/y/z stores never reloaded), ours always has temporary below: NAMED V4 (3-argument ctor) read through pointer, declared before next local [PARTIAL]
- **Symptom:** frame with `handle` at 0xc, difference at 0x18 (16 bytes, only xyz stored) and buffer at 0x28; our `const V4 &d = a - b` (reference-bound temporary) ALWAYS lands at lowest offset, below handle, regardless of declaration order.
- **Lever:** `V4 d(a.x - b.x, a.y - b.y, a.z - b.z); V4 *pd = &d;` (T79) and use `pd->` — named local follows declaration order (1st declared = highest). With `V4 d = a - b` (by-value operator), undefined `w` is copied (+1 `stfs`); `V3` shrinks frame by 0x10.
- **A/B (80195060, 162 words):** `const V4 &` temporary = 11 OP (swapped offsets); handle in an inline (lands below everything) fixes offsets but failed test jumps to inline's `return -1` (2 extra words); named `V4 d` + pointer = only extra `w`; direct ctor = 3 OP (remainder: `&h` formed before test, closed with `Handle *ph = &h`).
- **Scope:** one site; other three levers in same function (global address before test, `range(k)` accessor only on 2nd read, `ph`) are grey calls with instruction cited in header. **[w15_c]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: one body (80195060, 35/B): named V4 + pointer 0/162, `const V4 &` temporary 9/162, without pointer 157 words; pointer read is a reconstruction (DOL uses registers); keep w out of calculation.

### T123 (W15-a) — character-test inline: DOL flag `u8` in r3 (`li r3,0` BEFORE `extsb r0`) and converted value in r0; ours flag in r0 and `extsb` in high rN: inline parameter is `char` (conversion in comparison, AFTER `r = 0`), not `int` (conversion at call, BEFORE flag) [PARTIAL]
- **Symptom:** `li rX,0; extsb rY,c; cmpwi rY,'a'; …; li rX,1; clrlwi. r0,rX,24` with rX/rY colours swapped (rest of loop shifts one register).
- **Lever:** `static inline u8 isLow(char c) { u8 r = 0; if (c >= 'a' && c <= 'z') r = 1; return r; }`. With `isLow(int c)` conversion comes from argument and vreg is created before flag; with `char` it is created at comparison, afterwards.
- **A/B:** 80189528 (193 words): `int c` = 14 REG; `char c` = 0 (exact). No effect: `int c = ch;` inside inline, `&&` in `return`, named flag in `up()`, local flag in `strup` (9–11 REG).
- **Scope:** one site; old source needed file-level `opt_common_subs off`. Likely general rule: vreg creation order (where conversion happens) decides who gets r0. **[char-param-late-convert; w15_a]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: one body (80189528, 35/A): `char` 0/193, `int` 14 REG.

### T124 (W15-a) — field loaded in block BEFORE a test, used only afterwards (DOL reads `b->radius` before `den >= 0`), ours loads after branch: value is an ARGUMENT to an inline performing the test [PARTIAL]
- **Symptom:** `lfs fN, off(rX)` immediately before `fcmpu`/`bne`, 1st use only in next block; ours lacks load there (OP) and has it in use block. MWCC does not hoist loads above branches, so load comes from source code before test.
- **Lever:** pass value as parameter to inline containing test (`cross(pl, from, dir, b->radius, out)`): arguments evaluate at call, before body. A named local before `if` does NOT work (saved register, 34 differences), nor does `const Body *`.
- **A/B:** 80162fb4 (110 words): body in function = 9 OP + 9 REG; inline with radius as argument = exact.
- **Scope:** one site; related to T98 (loop values as inline arguments). **[inline-arg-load-before-branch; w15_a]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: one body (80162fb4, 35/A; Xbox passes radius by value): argument 0/110, body in inline 24/110, test in caller 18/110. An early load alone does not prove an inline: check signature and caller.

### T125 (W15-c) — argument `extsh` scheduled AFTER other argument loads (DOL loads `c->pawn` then `c->goal_region` + `extsh`), ours `extsh` first: prototype with `s16` parameter and `int` field passed WITHOUT cast [PARTIAL]
- **Symptom:** before `bl`, `lwz r3,pawn; lwz r0,field; addi r3,r3,off; extsh r6,r0`; ours `lwz r0,field; lwz r3,pawn; extsh r6,r0; addi …` (2 OP, same count).
- **Lever:** declare callee parameter `s16` and pass `c->goal_region` (int) without `(s16)`: implicit conversion is created during argument passing, after preceding arguments. Callee evidence: extends value again (`extsh r8,r30` in 80089cc4), indicating `s16` parameter. Related: local `int reg = t->region` (s16 field) loads with `lha` directly into saved register (DOL `lha r29` + `mr r5,r29`); with `s16 reg` it gives `lha r5` + `mr r29,r5`.
- **A/B (800350ec, 165 words):** explicit `(s16)` + `s16 reg` = 2 OP + 70 REG; `int reg` = 2 OP + 52; + `s16` prototype without cast = 0 OP + 52 REG. Remaining 52 REG (c/reg swapped r29/r31) do not respond to order, scope or const.
- **Scope:** one site, does not close function; links to T123 (where conversion is created determines vreg order). **[s16-param-implicit-extsh; w15_c]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: reproduced (Opus): 800350ec implicit `s16` 0 OP+52 REG, `int`+cast 2 OP+52 REG, `s16`+cast 0 OP+52 REG: lever is ONLY parameter type `s16`, “WITHOUT cast” is irrelevant. Function close (52 REG), no submission; callee support (extsh in 80089cc4).

### T126 (W15-a) — loop `linha[i] = k * ult[i] + linha[i]` with counter and index address shifted one register (DOL: `add r3,this,i` in r3 and counter in r4; ours counter r3 and `add` in r7): compound assignment `linha[i] += k * ult[i]` [PARTIAL]
- **Symptom:** REG only in matrix translation loop: `operator[]`'s `add` temporary gets DOL's lowest register and our highest, and subsequent lines shift.
- **Lever:** `m[0][i] += v->x * m[3][i];` instead of `m[0][i] = v->x * m[3][i] + m[0][i];` (same machine code, different vreg creation order: address formed once for read and write).
- **A/B:** 80228f28 O::Init (187 words), with member `Mtx::Translate` over `Row::operator[]`: long form = 21 REG; `+=` = 6 REG (only angle/cos pair, closed by `cosf/sinf` T35) → exact.
- **Scope:** one site; upstream context of 80210020 uses long form without `operator[]` (another function). **[compound-assign-index-colour; w15_a]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: one body (80228f28, 35/A), with T35 fixed: `+=` 0/187, long form 15 REG.

### T127 (W15-f) — register pair swapped between inline loop index and object pointer (DOL i r7 / this r8, ours reversed): inline PARAMETER ORDER decides which is created first [TO BE MEASURED]
- **Symptom:** REG only in search inline (`findBest`) with two live loop values: counter `i` (from a `u8` parameter) and table pointer; both colours swap and nothing in body (types, declaration order, where `i = s` happens) moves them.
- **Lever (diagnosis):** inline parameter order: free `findBest(u8 s, S3 *o)` = exact; `findBest(S3 *o, u8 s)` or member `S3::findBest(u8)` (this first) = 8 REG. Parameter vregs are created in list order (related to T123/T125: vreg creation point determines colour).
- **A/B (801296a8, 247 words):** member = 8 REG; free `(S3 *, u8)` = same 8 REG; free `(u8, S3 *)` = 0/247. But Xbox (thiscall 0xc6f00, this = &x24->x3a0) and GC twin 80127f40 (r3 = table, r4 = s) show this first → NOT submitted; only usable if evidence puts scalar first.
- **In the same case:** const accessor `prio(const Sl *)` (T19) only in 2nd comparison gives DOL's reload of `t[i].p` (uniform = extra reloads), and T06 orders m/n/pick/bestv/j; together they take 14 OP + 57 REG → 8 REG. **[inline-param-order-colour; opus_w15_f]**
- **Validation (2026-12-08):** Astra [TO BE MEASURED], Opus [TO BE MEASURED]; scope: diagnosis only, reproduced (Opus): 801296a8 scalar first 0/247, object first or member 1 OP+8 REG; exact form contradicts GC (80127f40) and Xbox (thiscall): do NOT submit; use only when evidence puts scalar first.

### T128 (W15-a) — all saved GPRs shifted one register (DOL saves one more: r27..r31) and final pointer value reuses another parameter's register: in previous branch the same pointer was in a NAMED LOCAL shared with function end; write it without a local (`*h->grip() - c->actor->pos`) [PARTIAL]
- **Symptom:** DOL loads `c->actor` into a saved register before a virtual call and uses it afterwards; same register holds reloaded actor at end. With our `Actor *a` used in both places, final actor lands in `c`'s register and one saved GPR is missing.
- **Lever:** in branch, unnamed operand (`*h->grip() - c->actor->pos`: right operand of `operator-` formed before call); at end, local `a = c->actor`. No effect: separate local at end, repeated load, `id` initialised at top, declaration order.
- **A/B:** 8000f1ec (177 words): named local = 57 REG (50 after T35); without local = exact.
- **Scope:** one site. **[unnamed-operand-before-call; w15_a]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: one body (8000f1ec, 35/A), T35 fixed: unnamed operand 0/177, shared local 50 REG; check load timing relative to call.

### T129 (W15-e) — loop filling an `Arr` in a fixed-size record: DOL does `add base,i*k` + `sth off(rX)`, ours `sthx`: loop lives in a MEMBER inline of the record (`this` in register) over `Arr<T,N>::operator[]` [PARTIAL]
- **Symptom:** in ctor or `__sinit` traversing records (size `mulli`), inner loop stores with `sthx`/`stwx` where DOL forms address with `add` and stores with displacement.
- **Lever:** `void Rec::init_x40(){ s8 j; for (j = 0; j < 9; j++) remap[j] = j; max_health = 1; }` with `Arr<u16,9> remap`, called as `rec[i].init_x40()`. No effect: loop written in table ctor (`sthx` returns), local pointer to record (8 REG), declaration order.
- **A/B:** 801702b8 (`__sinit`, 148 words): direct loop = `sthx`; local pointer = 8 REG; member inline = 0/148.
- **Scope:** one site; A11 requires cited Arr recurrence (here 8004d2f0/f4, 8004e4a0/a4 with `add`+`lhz 0x40`, 8016e894 0/1528 with Arr). **[arr-member-inline-loop; opus_w15_e]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: one body (801702b8, 35/A): member 0/148, direct loop 9/148 (`sthx`), pointer 12 or 8/148; readers 8004d2f4/8004e4a4 support Arr, not method boundary.

### T130 (W15-e) — stream read (buffer memcpy + virtual refill) whose value DOL moves into a saved register IMMEDIATELY afterwards (`lwz r28,8(r1)` already inside next read): by-value reader `u32 readU32(){ u32 v; read(&v, 4); return v; }` [TO BE MEASURED]
- **Symptom:** value read into stack temporary is loaded before next read ends; with `u32 ver; f.read(&ver, 4);` load appears only at test.
- **A/B (8023ee1c, 287 words):** direct read = 42 OP + 29 REG (287/287); `u32 ver = f.readU32();` = 23 OP + 40 REG (286/287; missing `this` copy in r30 in 2nd read and temporary placement). Partial.
- **In same target:** class of vtable 0x803115f0 constructed in place (stores +0x0, +0x10, +0x18 and vtable last) = data in a non-virtual base with inline ctor (vptr-last memory); virtual calls through member inlines (`isOpen(){ return vf14(); }`), because on a local object MWCC devirtualises `f.vf14()` to `bl`. **[stream-read-by-value; opus_w15_e]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [TO BE MEASURED]; scope: Opus DISAGREES: reproduced 8023ee1c by value 23 OP+40 REG but 286 words (loses one word) vs direct read 42 OP+29 REG with 287 words; early load at +0x120 appears, but effect is mixed, function is close and submission blocked by destructor (fn_8000ba74). Diagnostic lead only.

### T131 (W15-e) — identity `static inline T *fd(T *v){ return v; }` used to change colours = member accessor `A::at(k){ return x570[k]; }`: same code, no trick [PARTIAL]
- **A/B (800306d4, 405 words):** `b = fd4id0_0(a->x570[k])` and `b = a->at(k)` give same 65 REG; without boundary (`a->x570[k]`) = 72 REG. Effect comes from inline boundary (T98), not identity.
- **Use:** clean old sources without losing effect. **[identity-to-accessor; opus_w15_e]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: one close site (800306d4): identity and `at(k)` give same .text (65 REG), direct access 72; useful for cleaning old sources, accessor needs its own meaning.

### T132 (W15-e) — `bool` inline with `||` where DOL places `li r0,1 / b / li r0,0` at test targets (ours `li r3,0` before and `li r3,1` at end): `if (a || b) return true; return false;` instead of `return a || b;` [RELIABLE]
- **A/B (80128b64, 207 words, 3 inline expansions):** `return a || b;` = 203 words; `if (a || b) return true; return false;` = 207/207, 0 OP.
- **Caution:** DOL has both forms; in 801cad60 `return sda_m7068[1] || sda_m7068[0];` (published in 80147338) gives DOL's `li r3,0` first. Choose by `li` order. **[bool-or-return-form; opus_w15_e]**
- **Validation (2026-12-08):** Astra [RELIABLE], Opus [RELIABLE]; scope: reproduced (Opus) both ways, independent inlines: `if` form 8018c7e4 0/252 (direct 251 words) and 80128b64 0 OP+27 REG (direct 203 words); direct form 80147338 0/267 (`if` 268) and 801cad60 343 words (`if` 344). Choose by DOL `li` order: `li 1`/b/`li 0` at targets = two `return`s; `li 0` before and `li 1` at end = `return a || b;`.

### T133 (W16-b) — P2 family “r0/f0 in DOL, r3/f1 in ours”: value with HIGHEST virtual register gets r0/f0; non-propagated named locals are numbered BEFORE expression temporaries [TO BE MEASURED]
- **Minimal study (`opus_w16_b/work/estudo/e2..e13`, MWCC 2.7 -O4,s):** in `a == b` with two simple loads, right operand is created later and ALWAYS gets r0 (2nd operand of `cmpw`). 252 natural forms (getters, inline args, locals, `const`, swapped `==`/`!=`) never gave `cmpw r0,rX`; an operand that is an inline call moves to 2nd position.
- `cmpw r0,rX` (left in r0) only appears when right is a VARIABLE: `#pragma opt_propagation off` or local defined before a loop and used inside (`for(;;){…break;}` disappears and retains it). Both diagnosis only. These do not block propagation: `do{}while(0)`, goto, blocks, `const &`, `&local`.
- **Interpreting the symptom:** ask which value is a named local in our source; to give a value r0, make it an expression (or the other a variable). Reverse case solved: T134. **[p2-vreg-order-r0; opus_w16_b]**
- **Validation (2026-12-08):** Astra [TO BE MEASURED], Opus [TO BE MEASURED]; scope: diagnosis only. Reproduced (Opus) Astra minimum: normal `cmpw r4,r0`/`fcmpu f1,f0`; with `opt_propagation off`, right survives as local and gives `cmpw r0,r4`/`fcmpu f0,f1`; controls with two swapped direct accesses do not change. Shows physical register, not virtual numbering (still a hypothesis); pragma never goes in submitted source. Real use: T134/T137.

### T134 (W16-b) — inline predicate flag in r0 in DOL (ours r3; container base in r0): `return c1 && c2 && …;` instead of `u8 r = 0; if (…) r = 1; return r;` [RELIABLE]
- **A/B:** 8006de18 `u8 r` form 5 REG/165 → `return` form 0/165; twin 8006dbcc 17 REG/147 → 0/147 (also in member predicate `holds() const`). Both emit `li 0 … li 1; clrlwi.`; only colour changes. Mini: with 2 comparisons both give r0; from 4 onwards variable form swaps.
- **Different from T132** (chooses `li` ORDER; this chooses colour with same order). Mechanism: T133. **[flag-return-expression-r0; opus_w16_b]**
- **W16-a confirmation:** 8006d39c (Box/Band contains with `u8 in`) 5 REG/165 → 0/165 with `return a && b && …;` in both predicates.
- **Validation (2026-12-08):** Astra [RELIABLE], Opus [RELIABLE]; scope: reproduced (Opus): 8006de18 `return a && …` 0/165 vs `u8` flag 5 REG; 8006dbcc (`const` member predicate) 0/147 vs 17 REG; isolated minimum: with 4 and 6 comparisons named flag goes to r3 and base leaves r3, with 2 forms coincide. Three functions (including 8006d39c) are one trigger family; label rests on minimum isolating mechanism. Only byte-returning inline predicates with ≥4 comparisons; retain float-test order; `li` order is T132.

### T135 (W16-c) — virtual call: DOL `lwz r12,0(r3); lwz r12,OFF(r12)`, ours `lwz rN,0(r3); lwz r12,OFF(rN)` (2 REG): call through a C++ class with `virtual`, not a handwritten function-pointer table [RELIABLE]
- **A/B:** 80036f3c table `struct { char p[0x108]; u8 (*f)(V *, F *); }` 2 REG/173 → class with virtual slot 0/173; 8007204c table +0xa0 2/287 → 0/287. Only a real virtual call loads vptr directly into r12.
- **Slot evidence without redeclaring everything:** compare callee class vtable with base vtable (e.g. 0x8032e4c4 and 0x80311bd8 = 0x80316cf0 in all non-overridden slots) and reuse already accepted base interface (Class_v80316cf0 from 8018df58/801c8300, PR #69, each slot with DOL body and Xbox `ret N`). Declare derived class `struct X : Class_v80316cf0 { campos };` without new slots; confirm object emits no vtable (A1).
- **Scope:** complements T56 (handwritten vptr in ctors). **[vtable-slot-override-evidence; opus_w16_c]**
- **Validation (2026-12-08):** Astra [RELIABLE], Opus [RELIABLE]; scope: reproduced (Opus): 80036f3c slot +0x108 0/173 vs handwritten table 2 REG; 8007204c (corrected interface 36-A) +0xa0 0/287 vs 2 REG. Two independent dispatches with MWCC's normal `virtual` code (vptr and target in r12). r12 only proves call is virtual: slot, signature and declared prefix need their own evidence (override, Xbox `ret N`, A1). 80036f3c remains withheld for unrelated reason (80037584 shared symbol `f__1AFv`).

### T136 (W16-a) — identical product written TWICE (`0.5f * b` in argument and again in sum): DOL forms it twice with constant first (`fmuls fD,fK,fB`, then `fmadds fD,fK,fB,fR`), ours merges (CSE → `fadds`) or, with `b / 2.0f`, variable comes first: `(f32)b` conversion in 2nd product [TO BE MEASURED]
- **A/B (8013c19c, 375 words):** `frand(0.5f * b) + 0.5f * (f32)b` 0/375; `… + 0.5f * b` (or `b * 0.5f`, `b * (1.0f / 2.0f)`, copy `f32 h = b`) 3/375 (CSE: `fadds` instead of `fmadds`); `… + b / 2.0f` 1 REG (`fmadds` with variable first, T27); double `b * 0.5` 377 words.
- **Header evidence:** Xbox 0xc0bac computes `b * 0.5` twice without a shared temporary. `(f32)` cast on an f32 is a conversion node that MWCC CSE does not merge with first product; a grey call (no value change) — use only with Xbox/DOL evidence of two products. **[cast-blocks-cse-product; opus_w16_a]**
- **Validation (2026-12-08):** Astra [TO BE MEASURED], Opus [TO BE MEASURED]; scope: diagnosis only. Reproduced (Opus): 8013c19c with `(f32)b` 0/375, without cast 7 OP+2 REG (3 words). f32-to-f32 cast changes no value and serves only to prevent CSE: 36-A withheld source for this reason. GC and Xbox prove both products, but legitimate spelling giving them with constant first remains to be found.

### T141 (W16-c) — local matrix constants stored in “scrambled” order (1.0 and 0.0 groups not following row order; missing stores): CHAINED assignments `e[0][0] = e[1][1] = e[2][2] = e[3][3] = 1.0f;` — MWCC stores from end to start [PARTIAL]
- **A/B (801912f0):** ident() + row-by-row setPos = 18 OP + 37 REG, 330 words; zero chain before one chain = 15 OP (327 words, PERM); ones before zeros = exact matrix `a`; same chains in setRotX/setRotY (order taken from DOL: 1st store of each group is LAST chain term) = 0/327.
- **Interpretation:** list stores for each value in DOL order and reverse = chain term order. Elements never stored by DOL before a real value (translation column) are excluded from chain: setter writes them itself. Neither constant aggregate copy nor 16-argument ctor gives this order (W15-c).
- **In same function:** row loops with `lfsx/stfsx` and hoisted base = row pointers `f32 *p = e[0], *q = e[2];` (T12) removed 37 OP. **[chained-assign-store-order; opus_w16_c]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: one function (801912f0, approved 36-A). Reproduced (Opus): chains 0/327; separate stores in textual order 36 OP; separate stores from last term to first also 0/327. Lever is store ORDER; chain is natural spelling giving it, reversed separate stores equivalent. Check column receiving xyz remains outside chain.

### T137 (W16-b) — clean form of P2: local `s32` (`signed long` in SDK) compared with a constant is NOT propagated by MWCC; `int` is [RELIABLE]
- **A/B (801dc768, 190 words):** `int mode = u->mode;` (or direct `u->mode == 0`) 7 REG; `s32 mode = u->mode;` + `if (mode == 0)` 0/190, also with catalogue flags. Same result as `#pragma opt_propagation off` (diagnosis: pragma + local `int mode` also 0/190).
- **Mini (`opus_w16_b/work/estudo/e19.cpp`, `e21.cpp`):** these block propagation: `s32 m` compared with literal (`== 0`, `== 5`, `!= 0`, `< 0`), `int m` compared with `0L`, `s32 m` passed to real call with `int` parameter, inline `s32` parameter compared with literal. These do NOT block it: `s32` compared with another variable (`l != id`), `if (m)`, `u32` locals, cast `(s32)m == 0`.
- **Scope:** only when pragma closes function and local that must survive is compared with constant. 800edea0 (variable-variable comparison) does not close with this. **[s32-local-const-compare-unpropagated; opus_w16_b]**
- **Validation (2026-12-08):** Astra [RELIABLE], Opus [RELIABLE]; scope: reproduced (Opus): 801dc768 `s32 mode` 0/190 vs `int` 7 REG; 8004f7a8 (C, inline parameter `s32 slot`) 0/51 vs `int` 43 words (`cmpwi 6` disappears). Two independent bodies (C++ local and C inline parameter), accepted in 36-A (801dc768) and 36-B (8004f7a8); e21 minimum separates `== K` (blocks) from `if (m)` and cast (do not block). GC 2.7; explicit literal comparison only; confirm from use that value is signed before choosing `s32`.
- **W17-a confirmation (2026-12-08):** 8014d7ec `s32 mode = o->body->mode; if (mode == 2)` closes integer half (mode r3 / 0x4330 r0): 9 → 3 REG; function closes 0/173 with T142 in float half. **[opus_w17_a]**

### T138 (W16-d) — scalar call argument loaded BEFORE temporary vector stores for an earlier argument (DOL `lwz r5,campo` between `fadds` and stack V4 `stfs`; ours after `stfs`): call through an inline (Xbox method, thiscall) whose arguments MWCC evaluates RIGHT to left [PARTIAL]
- **A/B (80179114, 190 words):** direct call `f(p, a + V4(..), o->x18)` = 4 OP + 8 REG; inline `FxSys::add(const V4 &, int)` over same call = `lwz` moves before stores but field propagates from `switch` value (189 words); + free reader `kind(const O *)` (T19) in 2nd argument = 0/190. Inline `fx(int n, const V4 &)` (int on left) changes nothing (int evaluated afterwards again).
- **Same observation in 80214554:** `mkA(&p, wrap(a), wrap(b))` computes `wrap(b)` first (1st result in DOL's FPR), does not close.
- **With T124 (801fe8c4, 115 words):** field loaded before test and used after (`pool`) + slot address: inline `drop(Ent **d, char *pool)` called as `drop(&p->slot_at(i), p->pool)` = branch colours match DOL (16 → 11 REG; both parameter orders give same result).
- **Header evidence:** Xbox calls a method (thiscall) with vector and integer; field reload comes from DOL. **[inline-args-right-to-left; opus_w16_d]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: one body (80179114, corrected 36-A). Reproduced (Opus): member + reader `kind(o)` 0/190; DIRECT call + same reader also 0/190; member with direct field 189 words. Demonstrated lever is free field reader (T19); inline method (Xbox) is compatible but unnecessary, and title's “right to left” evaluation was not isolated (Astra: reversing member parameters gives 12/190).

### T139 (W16-d) — channel loop with saved 0 copied from byte offset (`li rOff,0; li rI,0; mr rZ,rOff`), ours `li rI,0` + two `mr`s from index: loops written IN FUNCTION with literal 0, not inline `stop(e, first)` with start as parameter [PARTIAL]
- **A/B (80277158, 88 words):** inline `stop(q, u, 0)` with `for (i = first; …) release(…, first, -1)` = 1 OP + 9 REG (shape of exact siblings 802610f4/8026125c, T78); three loops in function with `release(q, u, i, 0, -1)` = 0/88. `release` parameter order and access without local pointer: no effect.
- **Interpretation:** whichever materialises constant 0 first determines `mr` source; with start from an inline parameter 0 is created in index, with literal it is created in strength-reduction offset. Check `li` order in loop prologue before choosing T78 form or this one. **[loop-literal-zero-origin; opus_w16_d]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: one body (80277158, corrected 36-A). Reproduced (Opus): loops in function 0/88; same loops in inline `stop(u, q)` with LITERAL zeros 1 OP+9 REG, as with `first` parameter (Astra). Lever is loop body in function itself, not literal versus parameter. T78 siblings (802610f4/8026125c) close with inline: choose by DOL `li`/`mr` order.

### T140 (W16-e) — bytes (C4 colour) stored with displacement from ONE `add base,idx*4` (DOL `add r3,r4,r3` and `stb +0x140..+0x143` from same register; ours colours swapped, 5–7 REG): `Arr<C4,N>` + ONE reference `C4 &d = col[i]; d.r = …; d.g = …` [PARTIAL]
- **A/B (802769c4, 88 words):** plain array + `col[i].r = …` per byte 5 REG (close since W12); `Arr<C4,16>` + per byte 7 REG; plain array + reference 89 words; `Arr<C4,16>` + reference 0/88 (in `set_col` member or caller). Twin 80276b24 0/82 (plain array + reference 83 words).
- **In same function:** `Arr<int,16>` for data word `p + x6*4` before `+0x100` (T79/T80) and accessor `f32 &w()` for last store `idx*16+0xc` + `stfsx` (ref-accessor-index-fold). **[arr-element-reference-colour; opus_w16_e]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: one family (twins 802769c4/80276b24, corrected 36-B). Reproduced (Opus): 80276b24 `Arr<C4,16>` + `C4 &d = col[i]` 0/82 vs per-byte `col[i].r = …` 1 OP+7 REG; in C (802769c4) a typed pointer gives same result (0/88). In palette minimum both spellings give same code: gain depends on context and is measured in caller.

### T142 (W17-a) — P2 in FLOAT: `opt_propagation off` pragma with field in named local closes area, but without pragma float local propagates (constant/operands with swapped colours): read field through small inline `const` getter (or put local immediately after a call) [PARTIAL]
- **Symptom (801c740c, 162 words):** test `y < 0.25f + ground`: DOL `lfs` K (f0), ground (f2), y (f1), `fadds f0,f0(K),f2`; ours 1 OP + 3 REG with `ground + t` or 5 words with `t + ground`.
- **Diagnosis (scratch):** `#pragma opt_propagation off` + `f32 g = ground; return y < t + g;` = 0/162 (P2: ground survived as variable). Float locals without pragma (`g`, `g` and `h`, assignment in condition) propagate: 4–5 words.
- **Lever:** `c->actor->y < 0.25f + c->actor->floor_height()` with `f32 floor_height() const { return ground; }` = 0/162 (also with catalogue flags). In same wave, 8014d7ec: `f32 h = o->body->heading;` declared AFTER call to `atan2` and used in `a - h` closes f2/f3 swap (with T137 in integer half) = 0/173.
- **Scope / counterexamples:** 8001d4ec (pragma closes block but breaks another) unchanged with getters `angle()`/`target()` (3 REG). Float counterpart of T137 (only applies to integers compared with literal). 1–2 builds; stop if unchanged. **[p2-float-getter-instead-of-local; opus_w17_a]**
- **W17-c (two more cases, same [TO BE MEASURED] label):** 8001c8e4 `f32 sc = 0.05f * n / owner->get_t1();` (`const` getter instead of `f32 t1 = owner->t1;`) closes entire rot_y/scale block, 34 → 18 REG (heading/x34/pos getters do not affect remaining blocks). **Also in GPR:** 800350ec (parameter `c` in r29 instead of r31, read values in r31/r30): `V4 *pos = t->get_pos(); int reg = t->get_region();` (inline getters, in THIS order) = 0/165; only one getter, reversed order or direct fields = 25–71 REG; passing pos/reg as inline parameters (T98) = 52. **[opus_w17_c]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: only 801c740c (ground getter; Xbox 27a40 and GC 801c4cb4 read height through method) and 8014d7ec (local assigned AFTER `atan2`, one body). Reproduced (Opus): getter 0/162, field 1 OP+4 REG, getter without `const` also 0/162 (`const` is not lever); local 0/173, expression 3 REG. 8001c8e4 `t1` getter (18 vs 34 REG) and 800350ec GPR pair (0/165; reversed order 25 REG) remain [TO BE MEASURED]: no independent getter in original and pair depends on written order.

### T143 (W17-d) — integer value passed WITHOUT `extsh` to callee/virtual slot = parameter is `int`, not `short` (MWCC extends in CALLER) [RELIABLE]
- **Symptom:** published signature with `short`/`s16` parameter, but caller passes word as is (e.g. `lwz` of `fctiwz` result); declaring `short` introduces `extsh` before call (1 extra word).
- **A/B (80053b04, 92 words):** slot +0x138 with 2nd parameter `short` = 93 words (`extsh r5,r0` before `bctrl`); `int` = 0/92. `extsh r4,r4` at entry to 800468e0 only exists because value goes on to `Health_ApplyDamage(short)`: callee-side `extsh` does not prove `short`.
- **Use:** one-line prototype evidence (header). Retyped PR #69 slot +0x138 (80035d04, 801c8300 and 8018df58 remain exact with `int`). Converse of T125. **[no-extsh-int-param; opus_w17_d]**
- **Validation (2026-12-08):** Astra [RELIABLE], Opus [RELIABLE]; scope: only words not yet extended (`lwz` after `fctiwz`, arithmetic); `lha` or literal also pass without `extsh` to `short` and are inconclusive. Only proves width: `unsigned int` also gives 0/92. Reproduced (Opus): 80053b04 `int` 0/92, `short` 93 words (`extsh r5`); independent call 8004fe54→800214dc `short` 3 OP+4 REG; Opus minimum (`validacao_opus5/work/minimos/t143`) isolates caller `extsh` (direct and virtual) and `lha`/literal countercase.

### T144 (W17-d) — `li 0 … li 1; clrlwi. ; beq` inside a condition = helper `bool` inline; DOL branches directly to result register = test written in `if` itself [RELIABLE]
- **Symptom:** `a && b` term inside larger `||`: with `bool` inline MWCC materialises 0/1 and tests it (`clrlwi.`), in both `return` forms (T132); 8004fe54 DOL puts `li r6,0 … li r6,1` directly in argument register.
- **A/B:** 8004fe54 inline (`return x && !b` or `if (..) return true; return false;`) = 147/142 words; test in `if` = 0/142 (Xbox has out-of-line helper at 0x27860, so Xbox is inconclusive). 800468e0 is reverse case: DOL has `li r3,0 … li r3,1; clrlwi.` → inline `is_dying()` = 0/124.
- **Use:** count `clrlwi.` tests of freshly set 0/1 before choosing helper or in-place test. Related: T132, T134. **[inline-bool-materialized-in-condition; opus_w17_d]**
- **Validation (2026-12-08):** Astra [RELIABLE], Opus [RELIABLE]; scope: only within `if`/`||` condition. `clrlwi.` proves a `bool` VALUE (inline or local), not helper; choose by load placement: local brings them earlier (800468e0 125 words). As argument/value both spellings give same code. Reproduced (Opus): 8004fe54 in `if` 0/142, inline 146/147 words, local 146; 800468e0 inline 0/124, expanded 120 words; Opus minimum (`validacao_opus5/work/minimos/t144`) isolates pair.

### T145 (W17-b) — inline argument loads in BODY order (r, g, b, a) but with right-to-left evaluation colours (a in “first” register): source is `const` — MWCC propagates each load to its use inside inline [PARTIAL]
- **Symptom (800d17bc, 99 words):** `dst.set(c->r, c->g, c->b, c->a)` with non-const table loads a, b, g, r (right-to-left args) with SAME colours as DOL, which loads r, g, b, a (10 words, order only). Struct copy or field-by-field const-table copy fixes order but swaps colours (11/14 REG).
- **Lever:** declare table (in .rodata) `extern const C4 D_x[]` and `const C4 *c`; same `set(c->r, …)` = 0/99. With const source no inline store kills loads, so each argument expression propagates to its use (loads emitted in body order), but vregs retain evaluation numbering.
- **Same mechanism in float (80201de8):** `V4 v(0, 0, sp); v.rot_x(a1); v.rot_y(a2);` only computes y' = y·c − z·s AFTER a2 trig calls (as DOL does) when input z is a variable never written again (named `f32 sp`); with direct expression in ctor y' comes before (240/248 words). 15 → 10 REG.
- **Scope/caution:** only with evidence object is read-only (DOL .rodata section; never `const` on a global DOL writes). If DOL RELOADS source after stores (800d3d6c), `const` view merges reads (T116) and is unsuitable. **[const-source-inline-arg-propagation; opus_w17_b]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: one body (800d17bc; 802f60a8 in D4 = .rodata). Lever is `const` in table DECLARATION: `const C4 *` view over mutable table gives 2 OP+8 REG, like both mutable. Reproduced (Opus): 0/99; reversed setter 4 OP+4 REG. Float case 80201de8 is another mechanism (does not qualify table): remains [TO BE MEASURED].

### T146 (W17-c) — three address temporaries with rotated colours (element pointer r7/r6/r5 in DOL, ours source model in r7) when SOURCE is field-derived pointer held in named local (`Ent *s = r->ent();`): call accessor at EVERY use (`r->ent()->info()`, `r->ent()->point()`), letting CSE merge loads [PARTIAL]
- **Symptom (801fe8c4, 115 words):** copy `(*d)->point().pos = s->point().pos; (*d)->info().raw = kind;` with `Ent **d = &slot[i]` and `Ent *s = row->ent()`: 11 REG (DOL: slot address r7, `*d` r6, s model r5; ours r6/r5/r7). s/d order, `Ent *&d`, inline `take(d, s)` (both orders) and direct `Arr` access unchanged (last gives 3 OP, T13 shape).
- **Lever:** `u8 kind = r->ent()->info().f.type; (*d)->point().pos = r->ent()->point().pos;` = 0/115 (also with catalogue flags; and same body inside `take(&p->slot_at(i), r)`). Xbox (0x1645c0) also derives entity from row word only once, so form is natural (accessor), not a copy.
- **Interpretation:** dual of T128/T133 — named local numbered before temporaries gets “higher” colour; CSE temporary created later. 1–2 builds. **[accessor-per-use-not-local; opus_w17_c]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: one body (801fe8c4). Lever is NOT naming decoded pointer: repeated mask `link & ~0x40000000` also gives 0/115 and named version 11 REG, so accessor optional (GC 801ff408 and Xbox 164370 perform same mask). Reproduced (Opus): accessor per use 0/115, `Ent *e = r->ent()` 11 REG. Original call count remains open.

### T147 (W17-f) — comparison of two values computed by SAME inline, loaded in reverse comparison order (DOL reads/converts `b` before `a` and does `cmpw a,b`): comparison inline with named locals `int cb = f(b); int ca = f(a); return ca == cb;` [PARTIAL]
- **Symptom (80074f68, 55 words):** case-insensitive name comparison; `lower(a) == lower(b)` gives 8 REG (evaluates a first), `lower(b) == lower(a)` gives 1 REG (right order, but `cmpw b,a`).
- **Lever:** inline `same_char(a, b)` with two locals declared in b, a order and comparison `ca == cb` = 0/55 (vflags OK). Locals fix evaluation order; final expression fixes `cmpw` operand order.
- **Interpretation:** related to T138 (right-to-left args) and T102 (inline-body locals in reverse order); 1 build. Scope: one body. **[inline-locals-eval-order]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: one body (80074f68; 8006a260 only corroborates sequence). Reproduced (Opus, rev38): b, a locals + `ca == cb` 0/55; a, b locals 8 REG; `lower(b) == lower(a)` 1 REG (`cmpw` only). b, a order is what DOL shows, not a general rule.

### T148 (W17-e) — two consecutive `beq`s on SAME cr0 (no comparison between them) inside branch already guarded by that test: inline helper repeating its own guard (`if (killed) { fatal_blow(a, killed, impact, unstoppable); ... }` with `if (killed && ...)` in body) [PARTIAL]
- **Symptom (8004b050, 837 words):** `clrlwi. r0,r25; beq NK; beq IMP10` (8004b8ec/8004b8f4). `if (killed) {...} else {...}` form gives single `beq`; in-place `if (killed && …)` also matches but is visibly redundant.
- **Lever:** inline with bool parameter and references to values it changes = 0/837. MWCC does not merge branches on an already known condition.
- **Interpretation:** Xbox (0xd0706) tests once (MSVC folds it). 2 builds. Scope: one body. **[inline-repeated-guard]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: one body (8004b050, withheld in rev39 for other reasons). Lever is repeated inner test, not inline: same body expanded in caller also gives 0/837 (Astra). Reproduced (Opus): 0/837; without `killed &&` 836 words (2nd `beq` disappears). Use inline only if operation (fatal blow) has its own basis; standalone inline repeating guard remains TO BE MEASURED.

### T149 (W17-e) — address-taken stack variable loaded BEFORE a test and stored on only one path, reloaded after join: local by-value copy before `if` (`u16 level = impact; if (!unstoppable && …) impact = remap(level);`) [PARTIAL]
- **Symptom (8004b050):** `lbz deny; lhz r5,impact; cmplwi deny` and `sth` only on remapping paths, `lhz` again for `impact == 0xe`. An inline always returning value (`impact = f(impact, …)`) stores on every path and does not reload; inline with `u16 *out` also fails (7 REG).
- **Lever:** named local copy before condition = 0 differences in area. Related to T124 (load before test = inline argument) for memory values.
- **Interpretation:** Xbox (0xd08c2) reads `impact` after tests. Scope: one body. **[stack-var-copy-before-test]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: one body (8004b050, same as T148). Reproduced (Opus): `level` copy 0/837; late read 835 words (19 OP+6 REG); common return and pointer output 835 (Astra). Xbox reads `impact` only after tests: form applies to GC order, not as evidence of original.

### T150 (W17-e) — pointer argument (subobject address) calculated BEFORE virtual call providing another argument to same call: virtual call inside inline body receiving object (`score_kill(&a->progress->score, self, 0x29)` with `self->vf0f8()` in body) [PARTIAL]
- **Symptom (8004c5d8, 8004cf1c):** `addi r3,progress,0xd0` saved in register before `lwz r12,0(self); lwz r12,0xf8(r12); bctrl`. With in-place call (`s->fn(…, self->vf0f8(), …)`, free function or method), MWCC evaluates virtual call first, then address.
- **Lever:** inline with already calculated pointer as parameter; virtual call in body. Closed order in three scoring calls of 8004c5d8 (function still has colour wall).
- **Interpretation:** Xbox has out-of-line pair (0xcc630 kill_score). Scope: one body, no exact match. **[inline-virtual-arg-order]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: one nonexact body (8004c5d8, three sites; 8004cf1c is part of it). Lever is acquiring address before call: explicit local pointer gives same 51/879 as inline (Astra), so inline optional. Reproduced (Opus): A 51/879; three direct calls 876 words. Order relative to 1st vtable load (cf20 before cf24) unexplained.

- **Naming note (W17-e):** `battle_stats_bits.h` masks are GC's (8004b050 tests +0x79 & 0x08 = BREAKABLE_SHIELD before breaking shield; Xbox mirrors to 0x10). With MSB-first bit-fields, declare each byte from mask 0x80 to 0x01. Old character_hit `BattleFlags77` swapped UNINTERRUPTIBLE/EXPLOSIVE (GC 0x30 = EXPLOSIVE): corrected in `opus_w17_e/matched/include`.

### T151 (W18-h) — `lhzx`/`lwzx` with index and base swapped (DOL base,index) in a POINTER field to fixed-size array: type field as `Arr<T,N> *` and read `(*p->f)[j]` [PARTIAL]
- **Symptom (80199a60):** inside loop, reloaded weight `s->x4[j]` gives `lhzx r0,rIdx,rBase` (ours) versus `lhzx r0,rBase,rIdx` (DOL); REG only. `u16 *`, `u16 (*)[46]`, `*(x4+j)`, `j[x4]`, const getter, local pointer: unchanged.
- **Lever:** field `Arr<u16,46> *x4` (T11 wrapper with member `operator[]`; `int` or `unsigned` index makes no difference) and `(*s->x4)[j]` in both uses: 1 REG -> 0/51. Required evidence: size N proven by caller (80066cd0 fills 0x2e u16 on stack and passes address).
- **Sibling (80069bd4):** queue of two 2000-entry arrays in manager's own +0x48/+0x1f88 members (Xbox 0x133070: push with this = manager): `Arr<u32,2000>`/`Arr<int,2000>` as direct members and manager's `push()` method give `add base,i*4` + `stw off(rX)` like DOL (4 OP+2 REG -> 0/135); with separate `struct Ring`, `&args` is hoisted to saved register. Scope: two examples. **[arr-pointer-field-index-order]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: one body per mechanism (weights 80199a60, queue 80069bd4 = T11 case). Reproduced (Opus, rev40): weights `Arr<u16,46> *` 0/51, plain pointer 4 REG (“1 REG” above is getter only in product); queue `Arr` members 0/135, native arrays 4 OP+2 REG. Requires N proven by caller; extension to `lwzx` TO BE MEASURED.

### T152 (W18-i) — `fmadds fD,fVAR,fK,fC` (variable first in multiply-add product `c + x * K`), ours `fmadds fD,fK,fVAR,fC` with literal: constant in NON-const float local `f32 k = K;` [PARTIAL]
- **Symptom (80201de8):** `sp = 4.0f + r3 * 12.0f;` gives `fmadds f20,f1(12.0),f31(r3),f0(4.0)`; DOL has `fmadds f20,f31,f1,f0` (1 REG). `12.0f * r3` and `r3 / (1.0f / 12.0f)` unsuitable (2nd changes code).
- **Lever:** `f32 k = 12.0f; sp = 4.0f + r3 * k;` → DOL order, `lfs` loads stay in same place; 10 → 9 REG/248 (remainder another colour wall). Extends T27's `f32 half = 0.5f;` idiom (`fadds`) to `fmadds`; `extern const f32 sda2_…` also gave order but is prohibited by T83.
- **Scope:** one site, no exact match; A/B = only constant line (literal 10 REG, local 9 REG). **[fmadds-const-local-operand-order]**
- **Validation (2026-12-08):** Astra [PARTIAL], Opus [PARTIAL]; scope: one site in nonexact function (80201de8); Astra minimum reproduces swap. Reproduced (Opus): mutable local 9 REG/248; literal 10; `const` local 10. Useful for diagnosing factor order; FPR swap alone does not justify submitting single-use local (origin in original TO BE MEASURED). Do not extend to other T27 operators.

### T153 (W18-j) — last guard test INVERTED to jump to body and `b` to exit (`bne corpo; b fim` or `ble corpo; b fim`), ours direct `beq fim`: early exit `if (a || b) return;` instead of `if (!a && !b) { corpo }` [RELIABLE]
- **Symptom (8008c7c8, 40 words):** `extsh. n; beq fim; cmpw n,h6a; bne corpo; b fim` (1 more word than our `beq fim; cmpw; beq fim`).
- **A/B:** `if (n != 0 && n != o->h6a) { … }` 39 words (2 OP); `if (n == 0 || n == o->h6a) return; …` 40/40, branch matches DOL. Same shape in clean exact match 80088f28 (`if (code < 0xdd00 || code > 0xddff) return;` → `ble corpo; b fim`).
- **Scope:** two bodies (one clean exact, one grey exact for another reason); 1 build. **[early-return-guard-branch]**
- **Validation (2026-12-08):** Astra [RELIABLE], Opus [RELIABLE]; scope: compound `||` guards whose last test jumps to body. Two independent bodies (80088f28 code range, clean exact; 8008c7c8 node equality, contrast retained without grey reference: 40/39) and mechanism isolated in minimum (23/22). Reproduced (Opus): 0/49 vs block 48; 0/40 vs block 39. Natural form (80088f28 already exits early at 0xb00b). Single-test or `&&` guards untested.

### T154 (W18-j) — two flags zeroed with `li rA,0; mr rB,rA` (shared zero) where ours has `li; li`, especially in twin functions differing only in one field: body is shared inline taking that field as parameter, with locals inside (stack variables in reverse order, T102) [RELIABLE]
- **Symptom (801b8ed8 and 801b88b0, 60 words each, identical except list at +0x28/+0x38):** `li r10,0; mr r9,r10` for `found`/`flags`; our two `= 0`s in function give `li r9,0; li r10,0` (1 OP), also with chain `flags = found = 0`.
- **A/B:** body in function 1 OP 60/60; body in `static inline f32 nearest(N *head, …)` called with `o->x28` / `o->x38`, `V4 e;` declared before `V4 d(…)` (inline: reversed stack) → both exact. Same shared zero in 8021320c (loop in inline over entry: `li r29,0; mr r30,r29`) and 8008c5e8 (flags from two inlines).
- **Scope:** 4 clean exact bodies; contrast with T139 (loops in function with literal 0 give `li; li; mr`) not isolated. **[inline-shared-zero-mr]**
- **Validation (2026-12-08):** Astra [RELIABLE], Opus [RELIABLE]; scope: `li; mr` vs `li; li` when initialising zeros = body inside inline. Independent: twins 801b8ed8/801b88b0 count as ONE search, 8008c5e8 (`near_xz` predicate) and 8021320c (10-entry traversal, Astra 8/62) are other operations; Astra minimum isolates effect (inline `li; mr`, direct `li; li`). Reproduced (Opus): 801b88b0 0/60 vs body in `for` 1 OP+1 REG; 8008c5e8 0/71 vs expanded `near_xz` 1 (`mr r0,r6` → `li r0,0`). Only applies with real operation for inline; slots/colours checked separately; inverse (`li; li` ⇒ no inline) and contrast with T139 remain TO BE MEASURED.

### T155 (W18-l) — handwritten field-by-field parameter block copy in catalogue (`lfs/stfs` for float, `lwz/stw` for int, pipelined): IMPLICIT C++ struct assignment [RELIABLE: scalar members only; arrays and nested V4 separate]
- **Symptom (80170b30, 124 words):** 35 copies `d->xNN = s->xNN` from `const C *s`, with `lfs/stfs` only for float members.
- **A/B:** `*h->settings = *from;` with scalar-only `struct Settings` (C++, implicit `operator=`) gives 0/124 on 1st try. In 801be794 block has two `V4` members: without V4's own `operator=`, implicit copy uses `lwz/stw` for those 32 bytes (OP); with 4-field `operator=` (Xbox 0x1ad6f0) returns to `lfs/stfs`.
- **Scope:** 1 exact (80170b30) + 1 area of 801be794 (function left open for another reason: DOL reloads source fields after copy). In C struct assignment copies words. **[implicit-struct-assign-memberwise]**
- **Validation (2026-12-08):** Astra [RELIABLE], Opus [RELIABLE]; scope: blocks of SCALAR members copied whole in C++ (implicit `operator=`). Three independent bodies (different structures, sizes and modules): 80170b30 (0x8c block, 35 fields) 0/124, 800bc6a8 `copy_rec` (9 u8/int/u16/f32 members, skips padding) 0/19, 802319e8 (19-member descriptor at +0x18, skips 3 bytes after u8) 0/81; manual list gives same bytes in all three, with game and catalogue flags (reproduced by Opus, 12 builds). A legitimate SIMPLIFICATION: DOL does not distinguish implicit from manual, but distinguishes C from C++ (in C, 800bc6a8 = 12 words, 19 OP+2 REG, wordwise copy). Reproduced limits: `int[8]` member (8022fb8c) → MWCC emits loop (32 OP+8 REG, 51/59) and only manual copy is exact; `V4` subobject (801be794) → without own `operator=` copy is `lwz/stw` (64 OP+38 REG, 124/125), with 4-field version `lfs/stfs` (40 OP+55 REG, 118/125; function open for another reason). Do not use when DOL copies padding (whole words over alignment bytes = C assignment) or with unions (untested). Converting catalogue `.c` to C++ requires `extern "C"` and catalogue symbol.


### T156 (W19-b) — addition to field with RIGHT operand loads first: `x->f = x->f + y->g` instead of `x->f += y->g` [TO BE MEASURED]
- **Symptom (800081f0, 139 words):** DOL loads chain `other->h->buf->len` before `s->h->buf->len` and adds `add r0, s_len, o_len`; ours (with `+=`) loads `s` first (6 REG).
- **A/B:** `s->h->buf->len += other->h->buf->len;` 6 REG; with propagated local `u16 added = other…;` beforehand, no effect; `s->h->buf->len = s->h->buf->len + other->h->buf->len;` 0/139.
- **2nd case, reverse direction (W19-a, 800e147c):** DOL reloads float field after branch choosing `k` (and reloads 0.0f); `f->level -= k * dt;` 0/46 without pragma; `f->level = f->level - k * dt;` reuses comparison's read (45 words). Compound form reloads its lvalue at assignment point; explicit form lets CSE use earlier read.
- **Scope:** two functions, opposite directions: choose by DOL read. Lead: MWCC evaluates compound assignment lvalue address before right side. **[explicit-add-vs-compound-assign]**

### T157 (W19-a) — `li rX,K` + `cmpw rX,rY` (constant in register, on LEFT) where ours has `cmpwi rY,K`: constant lives in `long` local [TO BE MEASURED]
- **Symptom (8014f0a4, 65 words):** DOL does `li r3,0xe6` and `cmpw r3,r0` against field `clip_id` and reuses 0xe6 in `stw` to same field; ours folds into `cmpwi r0,0xe6` (64 words). Old source used `#pragma opt_propagation off` + `int st = 0xe6;`.
- **A/B:** `long id = 0xe6; if (id != c->anim.clip_id) {...}` 0/65; same with `int id` 3 OP (64 words). Extension of T137 (SDK `s32` = `signed long`): a `long` local with constant VALUE compared with field is also not propagated.
- **Scope:** one function; do not confuse with T137 (local loaded from field and compared with literal). Lead: cmpw with register constant as left operand = `long` local. **[long-const-local-cmpw]**

### T158 (W19-a) — constant materialised at ENTRY (`li r0,-1` / `li r6,0` before test), used only in branch: invariant hoisted to loop preheader [TO BE MEASURED, diagnosis only: do not submit]
- **Symptom (800dd51c, 22 words):** DOL does `li r0,-1` before loading handle and uses it in `stwx` inside `if (w != 0xffffffff)`; ours puts `li` after `beq` (1 OP). Old source used `#pragma opt_propagation off`. Same family as 801d820c (`li r6,0` at entry).
- **A/B:** accessor `Em::w()` (from 800dd574) without loop 1 OP; local `u32 &w` same; same body in `for (i = 0; i < 1; i++)` over `Em *em[1]` 0/22 (constant moves to preheader). In 801d820c, `long` local and inline with `long` parameter do not hoist `li`.
- **Scope:** diagnosis. Xbox pair 0x5a360 has NO loop (`or edx,-1` shared by `cmp` and `mov`, `w()` read twice), so 1-iteration loop is steering and is not submitted. Useful for recognising family: real form must produce same hoist without invented loop. **[loop-preheader-constant-hoist]**

### T159 (W19-b) — bool converted to float with swapped conversion slots: `(f32)(c ? 1 : 0)` instead of `(f32)(c)` [TO BE MEASURED]
- **Symptom (8024efac, 153 words):** in `t = (f32)tab[0] + x + (f32)(e >= 6)` DOL puts `tab[0]` conversion in slot 0x40 and bool in 0x48; ours (with `(f32)(e >= 6)`) swaps slots and surrounding colours (14 OP/REG, same size).
- **A/B:** `(f32)(e >= 6)` and `(f32)(6 <= e)` differ; `(f32)(e >= 6 ? 1 : 0)` 0/153; `s32 hi = 6; (f32)(e >= hi)` also 0/153, but unnecessary.
- **Scope:** one function. Lead: ternary creates bool expression later in IR than raw comparison, so its conversion temporary comes later. **[bool-ternary-conversion-slot]**

## D. Float (FPR)

### T27 — `fmuls fD,fVAR,fCONST(0.5)` (variable first) / `fadds fD,fVAR,fK` [PARTIAL: reproduced by Astra and Opus only for `fmuls`, 8025a26c: `len / 2.0f` 0/79, `len * 0.5f` 1/79 REG; `fadds` and comparisons untested]
- **Astra test 31.** 1 REG/79. Operands of `fmuls f0,f3,f0` swap positions. In 8025a26c multiplication puts constant first. Rule for `fadds`, comparisons and reverse textual order needs separate test.
- **Lever:** `x / 2.0f` (MWCC converts to `*0.5` but loads in DOL order; 8025a26c, 8022a6a8). `fadds` with K 2nd: use NON-const local `f32 half = 0.5f;` (literal or const local puts K first; 80023744). `if (f)` gives `fcmpu f,0`; `f != 0.0f`, `0.0f != f`, `f == 0.0f` give `fcmpu 0,f`.
- **Scope:** `x * 0.5f` and `0.5f * x` were described with constant first in this context. **[mwcc-float-idioms; activity-virtual-dtor; w11b]**

### T28 — DOL has `fmuls`+`fadds` where ours has `fmadds` [RELIABLE: reproduced by Astra and Opus, 801d7a80 product local 0/65 vs integrated expression 64 (fmadds); may change word count]
- **Astra test 31.** 64 words versus 65. `fmuls` and `fadds` give way to `fmadds`. Confirms expression/product placement combination in this function. In 8008bf9c size still prevents matching.
- **Lever:** product (or one operand) in named local before addition (801d7a80, 80040bec `h = 0.5*dt*dt`); V3 bound to by-value return's `const V &` also stops fusion and stores x/y/z on stack (8025a26c). `1+0.5*x` without fmadds using intermediate gives 37 OP but 359 words (8008bf9c, wall).
- **Scope:** named local may change word count. **[mwcc-float-idioms; w10e]**

### T29 — `mfcr; rlwinm. r0,r0,2,31,31` after `fcmpo` [RELIABLE: reproduced by Astra and Opus, 8025a26c `bool u=f(); if(!u)` 0/79 vs `if(!f())` 77 without mfcr/rlwinm.]
- **Astra test 31.** 77 words versus 79. `bgt` branch eliminates `mfcr` and `rlwinm.`. Confirmed for this predicate and branch in 8025a26c.
- **Lever:** float comparison stored in named `bool`, then tested; testing inline directly gives simple branch (8025a26c). **[mwcc-float-idioms]**

### T30 — float result in SAME register as loaded value (`fadds f4,f4,fX` after `lfs f4`) [TO BE MEASURED: separate result also matches — 8001a4d4 separate `cur`/`n` 0/163 (Astra and Opus); 8 REG form unidentified]
- **Astra test 31.** 0/163 different. `1 checked: 1 match, 0 differ`. In 8001a4d4, separate `cur` and `n` also use expected FPR. Earlier eight-REG form still unidentified. V3 case 800d906c remains separate.
- **Lever:** accumulate in local: `n = cur_of(w); ... n += d;` (8001a4d4). Lerp + addition in same FPR and else branch loading same FPRs: single variable `V3 pos; pos = pa + (pb-pa)*t; pos.x += b->x;` (else `pos.x = b->x`) — as Xbox overwrites V4 local in place (800d906c 29→4 REG). Separate `x = r.x + b->x` shifts all colours. **[mwcc-float-idioms; w12_L5]**

### T31 — FPR never written but STORED in `V4.w` (`stfs fN` from FPR saved in prologue and never written) [RELIABLE]
- **Measurement (final review):** 8024cb14 `V4 v; v = V4(..)` = 0/303; `V4 v = V4(..)` = 306 words (`revisao_final/v4_*`).
- **Lever:** `V4 v; v = V4(x, y, z);` with 3-argument constructor writing only xyz + 4-field assignment. Declare, then assign LATER; `V4 v = V4(...)` elides copy and no longer matches. If Xbox calls out-of-line `operator=` (0x1ad6f0), write copy manually (field-by-field `operator=` or `V4(const V4 &v){ *this = v; }`), otherwise temporary stays on stack.
- **Scope:** census `[UNSET2]`/`[UR1a]` family. Eliminates `opt_propagation off` + deliberately uninitialised read. Each PR use cites UNSET line with call address (pitfall A9). Variant: `stfs f31` from never-written f31 in whole V4 copy (8019fd78); V4 w passed to FUN_80077eb8 (unwritten sp+0x20, read in 800780bc).
- **Examples:** 8024cb14, 80240c34, 802403c8, 8020ec04, 80208d98, 800b09cc (tail), 8019fd78, 800c9608, 800ca670. **[v4-unset-w-assign; w11c; w12_L3; w12_L11]**

### T32 — V4 "temporary + copy" stored on stack and never reloaded (dead stores) [PARTIAL: 8025d898 (close) A 16/231 vs without copy 226 words (Astra and Opus); explains dead stores, no exact function proving it]
- **Astra test 31.** 226 words versus 231. Four stack `stfs` are missing in block. Example 8025d898 already had 16 REG. Control isolates copy without validating all steps or justifying empty destructor to force code.
- **Lever (without destructor):** chain `member → by-value copy → pointer helper`: `inline f32 V4::yaw() const { return yawp(*this); }  yawp(V4 v){ return yawb(&v); }  yawb(const V4 *v){...}`; temporary is member's `this` (`(x2e4 - x14).yaw()`); `mag2b` in chain squares in y,x,z order via `sqd(double)` (colours of 3 frsp).
- **Scope:** every omitted step PROMOTES objects to registers (no pointer, local in member, free `yawp(a-b)`). Fallback: `~V4() {}` keeps both objects, but with destructor `operator-` stops being inlined (bl). Game compiled without exceptions (T59).
- **Examples:** 80017ab8 (face block), 8025d898 (22→16 REG), 801e0480, 8001782c, 8005130c. `operator-` returning 4-float vector (unwritten w) explains frame +8 even with V3 inputs (801c1b88). **[game-eh-off-empty-dtor; w12_L7; w10a]**

### T33 — whole V4 copy as Xbox does (change one component and assign back) [RELIABLE: reproduced by Astra and Opus, 8005363c copy+y+assignment 0/180 vs field write 4 REG; implicit `operator=` suffices — no field-by-field definition needed]
- **Astra test 31.** 4 REG/180. f1/f4 pair becomes f0/f1. In 8005363c whole copy documented in Xbox and GC source uses implicit assignment. No need to define field-by-field `operator=` in this example.
- **Lever:** write local copy, change y and assign with field-by-field `operator=`, even if DOL shows only one store. Dead x/z/w loads occupy FPRs before allocation and push colours (8005363c: f0/f1 → f1/f4). Likewise a V4 field write landing in f1 rather than f0 (800430e8).
- **Examples:** 8005363c (closed after 11 attempts), 800430e8. **[inline-locals-stack-order; w11c]**

### T34 — float differences in swapped FPRs (dx/dz, d.mag2) [PARTIAL: reproduced by Astra and Opus, 800419a4: local `f32 k` 0/185, direct field 6/185 REG; difference vector and `operator*` untested]
- **Astra test 31.** 6 REG/185, no OP. Test covers local supported by Xbox slot. Difference vector and `operator*` signature need independent evidence.
- **Lever:** `V3 d = a - b; d.mag2() > r*r` (member `operator-` and `mag2`) instead of three scalar differences (800e2300); inline `dist2(a,b){ return (a-b).mag2(); }`. Reused Xbox slot = named GC local: `f32 k = o->x310->x4;` before `(a-b)*k*K` (800419a4 6 REG → exact). Scaling after normalize: Xbox member by-value `operator*(f32)` evaluates argument before object; only `const f32 &` moves load and was rejected (800c080c). **[mwcc-float-idioms; w12_L5; xbox-shape-recovery; opus_paredes]**

### T35 — MSL inline trigonometric functions [PARTIAL: reproduced by Astra and Opus, 800c911c: inline `cosf`/`sinf` 0/315, `(f32)cos`/`sin` 8/315 REG; `atan2f` and `rotY` untested; .sdata2 constants not rechecked]
- **Astra test 31.** 8 REG/315. `frsp` result moves from f5 to f6. Eight differences refer to this control. Previous 15→7 measures another stage. `atan2f` and preserving x in `rotY` not isolated.
- **Lever:** MSL cmath `cosf/sinf/atan2f` with include as in published src 8016a910 (`#define MSL_INLINE inline` + cmath; do not mix with `match/ctx.h`); `rotY` with `x` retained before calls (angle/cos f28/f29 swapped in 8017c4ac/8005363c). 800c911c 15→7 words. **[opus_paredes; inline-locals-stack-order]**
- **2nd site (W14-b) [TO BE MEASURED]:** 800273e0 `rot_y` of V4(0,0,1) with `cosf/sinf` = 0/78; with `(f32)cos/sin` = 6 REG (angle and cos swap f30/f29); declaration orders in `rot_y` and angle in local unchanged.
- **3rd and 4th sites (W14-c) [TO BE MEASURED]:** 80167818 `rot_y` with `(f32)cos/sin` = 6 REG (angle f30/cos f29 swapped), `cosf/sinf` resolves; `(f32)tan` → `tanf` closed last 4 REG (0/210). 8007204c: `cosf/sinf` in `rot_y` resolves angle-branch REG (13 → 6 words).
- **5th site (W14-c, partial) [TO BE MEASURED]:** 8001c8e4 `Mv::update` with `V4::rot_y(cosf/sinf)`, assigned `p` (uninitialised w) and directly initialised `q`: 74 → 38 REG (0 OP). Remaining REG start at `sinf` result (DOL gives it f3 and a new register to `-si`); `cosf/sinf` insufficient here.
- **6th site (W15-a) [TO BE MEASURED]:** 80228f28 O::Init, inline member `Mtx::SetRotY(f32 a)` (Xbox 0x1ac330): with direct `cos`/`sin`, angle and cos swap f31/f30 (6 REG; parameter `const f32 &`, `f64`, local `t`, declaration order and named `-s` unchanged); `cosf/sinf` → exact.
- **7th site (W15-a) [TO BE MEASURED]:** 8000f1ec, in-place `V4::rot_y` (x saved before calls): direct `cos`/`sin` swap saved x/angle/cos (f31/f30/f29) in 1st branch; `cosf/sinf` resolves (57 → 50, then exact with T128).

### T36 — .sdata2 constant 1 ulp from a round literal (0x3c23d70b vs 0.01f) [RELIABLE: reproduced by Astra and Opus, DOL 0x8047a488=3c23d70b (lfs at 0x8001a514), f32(0.1f*0.1f)=3c23d70b, 0.01f=3c23d70a; WARNING verify.py does not compare .sdata2 — `0.01f` gives false 0/163; `rr` part of 80224b54 remains to be measured]
- **Astra test 31.** 0/163 in text. `1 checked: 1 match, 0 differ`. Literal data `3c23d70a`, product `3c23d70b`. Load at 0x8001a514 reads 0x8047a488, whose DOL value is `3c23d70b`. T30 object preserves product. Interpretation of `rr` in 80224b54 remains to be measured.
- **Lever:** folded product `0.1f * 0.1f`. Xbox 0x27db5c float 0.0 = scale `rr(0.9,0.9)` with result discarded on GC (80224b54). **[mwcc-float-idioms; w12_L6]**

### T37 — float→integer conversion [PARTIAL: reproduced by Astra and Opus, 8025c588: (u32) cast 0/136, (u16) 137 vs 136 (fctiwz appears); to_byte helper untested]
- **Lever:** `(u16)` gives `fctiwz`; DOL with `__cvt_fp2unsigned` + `extsh` is `(u32)` passed to `short` parameter (8025c588). `u8 to_byte(f32 v){return (int)v;}` is flagged `steer_inline` by scan_pr: use `(u8)(int)x`. **[w11a; w10b]**

### T38 — V4 derived from V3 / literal passed by `const T &` [PARTIAL: only literal by `const T &` reproduced by Astra and Opus in 8026cb98 (literal 0/98, s32 local 100 vs 98; DOL r13-0x7b44 = 0x3e8 checked manually); flat V4 vs V3 and Rgba aggregate without new test]
- **Lever:** flat V4 (not derived from V3) removes field promotion (800c911c 356 words); GC puts literal passed by `const T &` in single-use constant in r13, Xbox in stack temporary (8026cb98). Partially constant aggregate `Rgba c = {a,b,c,0x80};` gives constant word `lwz` + variable `stb`s. **[opus_paredes; w10a]**

---

## E. Stack, copies and temporaries

### T39 — stack offsets: caller temporary higher in DOL than earlier local [PARTIAL: reproduced by Astra and Opus only in close function: 801e0480 with inline `dist2(a,b)` 38/586, expanded in caller 45/586 (temporary moves from +0x28 to +0x38); no exact case]
- **Lever:** INLINE locals and temporaries come after all caller's (1st declared = highest offset). Move earlier block to inline (`dist2(a,b)`) instead of `V4 a; V4 *pa=&a; set3(pa,...)` (801e0480). Unnamed temporary bound to member operator's `this` is stored on stack; named V4 local stays in registers. **[inline-locals-stack-order]**

### T40 — small struct: construction ≠ assignment [PARTIAL: reproduced by Astra and Opus, 801c1d88: x2c(col) in initialiser list 0/39, assigned in body 41 vs 39 (three lbz/stb pairs); only C3, arrays untested]
- **Lever:** by-value constructor/argument `lhz/lbz` vs assignment `a = b` in three `lbz/stb` (3-byte C3, 801c1d88). Full initialiser list reproduces member order (subobject cleared first and assigned at end). Structures without array scalarise and merge with scalar reads; with array, `lwz/stw` block and no merging. 2-iteration copy in `-O4,s` is not unrolled (ctr). **[w11c; w12_L9]**

### T41 — colour setter: stack `lwz→stw` + 4 `lbz/stb` to field [RELIABLE: reproduced by Astra and Opus, 80211914 `set_col(Col c)` 0/128 vs `const Col &` 125 words; other 9 sites are pattern occurrences, not tests]
- **Lever:** setter taking colour BY VALUE (`Col::set(Col c)`, `SetC(E *, Col c)`) and copying field by field. 10 sites: 80091d1c, 800928a0, 80093398, 800e08f4, 801bf928, 80210020, 80211914, 80215548, 8023a460, 8023bf78 (scanner `opus_w12_L10/work/tools/scan_col.py`). Cite list in header. **[colour-setter-by-value]**

### T42 — single-use template in .sbss2/.sdata2 copied to stack [PARTIAL: reproduced by Astra and Opus, 800812ec: aggregate `GXColor c = {0,0,0,0}` 0/152, assignments 144 vs 152 (r2-0x2148 load disappears); only this template, A5 withholding remains]
- **Lever:** local aggregate `= {0, 0, 0, 0}` (800812ec). **[gx-fifo-nonvolatile; w12_L3]**

### T43 — zeroing struct bytes in ascending order / `!f()` [PARTIAL: reproduced by Astra and Opus only in close function, 802769c4: `b[7] = … = b[0] = 0` 5/88, reverse order 13/88 (eight writes reverse); `!f()` untested]
- **Lever:** `b[7] = b[6] = ... = b[0] = 0;` (chain stores end to start; `b[0] = ... = b[7]` comes out reversed; loop does not unroll, 802769c4). `return !f();` gives bool `rlwinm ..,0x18,0x1f`; DOL `srwi` wants `f() == 0 ? 1 : 0` (8024d398). **[ref-accessor-index-fold; w12_L11]**

### T44 — table-copy loops / duplicated tail / header allocator [TO BE MEASURED: new index unnecessary — 8009c72c reusing `i` 0/133 (Astra and Opus); copy, allocator and tails need dedicated tests]
- **Lever:** (8009c72c) final loop in function body gives 0/133 with either new index or reused `i`. `operator=` variant remains to be measured. `(char *)` cast at `void *` allocator call site adds `mr`; use inline helper already returning `char *`. Duplicated tail in two branches: explicit `if/else` with block in each branch (early return merges tails, 8021a120). Word size for grow: `u32 w = (cap*2*4+3)>>2;` before `cap *= 2`, then `alloc(w << 2)` (`& ~3` schedules `cap<<1` first; 8000ba74; 13 grow sites with this allocator in 8000a760..8000e8f0, 8000a760 and 8000b0e8 nonexact). **[w11a; w11c; first-declared-local-colour; w12_L10]**

---

## F. Integers, branches, bitfields

### T45 — differing constant ternary (branch `li/bne/li` vs branchless) [TO BE MEASURED for submission: enumerator > 0xffff lacks evidence; phrase "u8/u16 enum adds clrlwi" vs "u8/u16 → branchless" not reconfirmed]
- **Symptom:** `x = (m==2)?0x1c:0x1b` compiles branchless (`subfic/cntlzw/srwi/addi`); `int k=0x1b; if(m==2) k=0x1c;` does too.
- **Lever:** int-sized enum (one enumerator > 0xffff) retains `li; bne; li` without `clrlwi`; u8/u16 enum adds `clrlwi`; int or u8/u16 → branchless.
- **Scope:** large enumerator has no evidence of its own → only "close", never a submittable trick. Tested in 8000ec30: ternary in init list, `if` in inline, `if` in middle body, `!=` — none gave branch.
- **Examples:** 8000ec30. **[enum-ternary-branch; w11f]**

### T46 — `lbz`+`cmpwi` on a byte / `rlwinm 2,22,29` mask [PARTIAL: reproduced by Astra and Opus only in close function, 8007bc74: int `file_error` 152/299, u8 153/299 (cmpwi becomes cmplwi after same lbz); rlwinm mask untested]
- **Lever:** byte passed through an `int` (inline returning `int`, e.g. MSL `ferror`): `u8` gives `cmplwi`, `char` gives `extsb.`. Mask 0x3fc in byte index = byte narrowed again to u8 (int parameter + `D[(u8)a]`). **[w10e; w11c]**

### T47 — `unsigned short` one-bit fields in 8000ec30: `lbz/stb` [PARTIAL: reproduced by Astra and Opus, 8000ec30 (L12, same build as T55): unsigned short allocation-unit bitfields give lbz/stb where DOL has lhz/sth, 14/178; only this declaration]
- **Measurement:** MWCC 2.7 narrows `AF` fields in 8000ec30 to byte. L12 batch reports same with other versions and declarations (u16, short, union, neighbouring wide field). Per-bit `lhz; rlwimi; sth` in DOL is NOT a simple bitfield (`__rlwimi` gives width but materialises 1 late). Xbox test `test byte [x],0x10` ↔ GC `rlwinm. 29,31,31` (5th 1-bit field counting from MSB); two masks together (`&3`) = two 1-bit fields tested sequentially. **[activity-virtual-dtor; w11c; w12_L12]**

### T48 — `bne` to body vs `beq`+`b` [RELIABLE: reproduced by Astra and Opus, 80230530 single-case `switch` 0/79 vs `if` 78 words]
- **Lever:** single-`case` `switch` gives `beq` body + `b` out (802305ec..f4); `&&`, nested `if` and `if` with empty branch give direct `bne`. **[w11a]**

### T49 — recursive inline function without `#pragma inline_depth` [PARTIAL: reproduced by Astra and Opus, 80009fbc: with `template struct Pool<int>;` 0/98, without it symbol not emitted; expansion depth without pragma remains to be measured]
- **Lever:** in MWCC 2.7 an `inline` member calling itself expands 8 levels inside its out-of-line copy, and callers use `bl`. Copy is emitted only if used in unit (out-of-line template member with `template struct X<T>;` or real caller). `alloc__` family (inline_depth 4) does not come out this way.
- **Examples:** `Pool<T>::dec_chain` in 7 units, `all_flag`, FUN_80066998. **[w11b]**

### T50 — static with constructor vs function (`verify.py` picks `__sinit`) [TO BE MEASURED: documentary diagnosis]
- See T61 and pitfall A7 (`__sinit` selected by `verify.py` pitfall).

### T51 — `va_start` before initialised local buffer (C++) [PARTIAL: 8007bc74 only close — va_start before buffer 152/299 vs after 183/299 (Opus); improves prologue but no exact match proving it]
- **Lever:** if DOL calculates `va_list` in r29..r31 before copying buffer template, put `va_start` before buffer declaration. **[w10e]**

### T52 — SDK compilation option outliers [TO BE MEASURED: no contrast — in 802a586c source matches (0/17, Astra) with neighbours' -O4,p and also -O3,p (source note), so test does not distinguish options; missing a case matching only neighbours' options; Opus did not recompile]
- **Lever:** before blaming source, test options of NEIGHBOURS in same file: 802a586c (0/17 with neighbours' options, `-O4,p`; `-O3,p` is catalogue outlier), 802a7fc0 (-inline deferred), 802ad8dc (2.7), 802cc014 (-O4,s -relax_pointers); 8005ad5c matches in 2.7 `-O4,s` (catalogue's 1.2.5n is residue of old hack). EXIBios unit 802d3084..802d42c0 without scheduling: maintainer tooling only. **[w11c; w10a]**

---

## G. Constructors, vtables, classes

### T53 — ctor stores vptr AFTER fields [RELIABLE: reproduced by Astra and Opus, 8000ba54 non-virtual base 0/8 vs flat class with vptr 7/8 (vptr at +0, fields +4); A1 applies]
- **Lever:** NON-virtual base class with data and `D : B { D(); virtual ...; }`: vptr follows inherited data; base ctor runs before vptr store; also gives vptr offset (≠ +0). Example: 8000ba54 (0/8). **[vptr-last-ctor-base; w12_L2]**

### T54 — `mr r7,r30; mr r10,r7` (this copies) in chains of inlined ctors [RELIABLE as diagnosis; 8003306c is not exact]
- **Measurement (final review):** 8003306c root without dtor = 129/133 words (with both `mr`s); root with pure dtor = 128 (loses pair). Remainder (4 words) still open. Do not accept emitted vtable shorter than DOL's (A1).
- **Lever:** only appear if root has NO destructor. Root 0x80314708 modelled `Class_v80314708() {}` WITHOUT dtor; declare dtor in `Class_v80316cf0` (1st new slot, +0x7c). Giving root a dtor (pure, inline or normal) removes copies. Chain: 0x80314708 → 0x80316cf0 (70 slots) → 0x80311d24 → 0x803145bc (+0x120..+0x148) → derived. See C1 measurement.
- **Examples:** 8003306c. **[root-vtable-80314708]**

### T55 — Activity: `mr r8,r29` (middle level's this copy) in inlined ctor [PARTIAL: 8000ec30 L12 with dtors 14/178 vs dtors→`d0` 177 words without `mr r8,r29` (Astra and Opus); explains `mr` and length, does not close function]
- **Lever:** `virtual ~Activity()` (slot +8 of vtable 0x80311958 = 80022bbc `Activity_base_dtor`; derived 0x8031bc48 → 800a33bc, 0x803116a4 → 8000f5e4) and dtors in derived classes: L12 variant of 8000ec30 has 178 words, 14 different. Replacing only three destructors with `d0` gives 177 words. act3.h's `d0()` is that dtor.
- **Scope:** changing act3.h affects ALL sources using it — measure first. **[activity-virtual-dtor; w12_L12]**

### T56 — handwritten vtable (`t->vtbl = D_...`) gives 0 OP + 2 REG [RELIABLE: reproduced by Astra and Opus, 800d1ad0: real classes (w11c `_v`) 0/15, manual vptr (`_a`) 2/15 REG; verify.py masks addresses, so vtable slot contents still require their own evidence (A1)]
- **Lever:** base vtable's `lis` lands in a lower register; same function with real C++ classes (inline base ctor, `virtual ~X();`) matches. Try explicit form first (80073118 matched first try), then real classes; before using real classes confirm vtable has few known slots. Constructor comparison does not test function-pointer-table calls. Use of r12 alone does not identify a virtual call.
- **Examples:** 800d1ad0, 801e27d0, 80073118. **[w11c; ir-cse-temp-colour]**

### T57 — typing a virtual slot [TO BE MEASURED: documentary diagnosis]
- **Lever:** collect bodies installed in that slot in ALL derived vtables (199 DOL vtables with ≥25 entries matching 0x80316cf0) and inspect r4/r5/f1: lwz/lfs base → pointer; `clrlwi` → u8; passed without `extsh` to published s16 parameter → s16; result in f1 → f32 return; Xbox override `ret N` gives stack argument count. signatures_80x.csv signatures omit ignored arguments but overrides READING argument count. Vtables only up to last used slot, with body cited (precedent `V800bc6f4` in 80193f64) — ONLY when unit does NOT emit that vtable; if `.o` emits it, size and entries must equal DOL (A1: 8000ba74, 8026b5ec, 801c5274 withheld for this).
- **Finding:** 0x8033aa88 +0x144 returns f32 (8022a440, 8022940c), not void; +0x14c with 4 args only in 0x8033aa88 family (8018df58); +0x130 returns u8.
- **Examples:** 8018df58, 80028d90, 801c8300 (accepted after this evidence). `vN` names in groups match old tree and fail sobreposicao.py: use offset-based names (`at0f8`). **[vtable-slot-override-evidence; w12_L2; w11f; w10b]**

### T58 — slots/prototypes from CALLERS [TO BE MEASURED: documentary diagnosis]
- **Lever:** callee invoked with extras (r5, f1) or whose caller tests only low byte: declare `extern` with evidence (#14 approved). Return `u8`/`bool`/`s32` according to all call sites (221 callers in SoundStream_is_active). Shared catalogue name (`a`, `act`, `all_flag`, `f__1TFv` at 7 addresses): use `fn_<endereço>`. **[maintainer-rulings; w11f; w11a; astra27]**

### T59 — game compiled without C++ exceptions (`-Cpp_exceptions off`) [TO BE MEASURED: documentary diagnosis]
- **Evidence:** DOL extabindex lists only 5 MSL functions (0x802c2f6c..0x802c3214), whereas GAME_FLAGS would give extab to all non-leaf functions. Survey supports compilation without exceptions. Presence of V4 destructor needs its own evidence. Static objects with destructor may generate `__register_global_object` (T61). **[game-eh-off-empty-dtor; w12_L7]**

### T60 — `struct Entity : VO { char p4[2]; u16 uid; }` [PARTIAL: 801774dc 0/82 reproduced by Astra and Opus, no negative control — typing/readability, not code lever]
- Avoids casts to read uid at +6 when entity is also used through `VO` slots (w11a). Activity vs entity dtor: see T55. **[w11a]**

---

## H. Globals, data, pools, FIFO

### T61 — `__sinit` (many global writes, call to 802c2f24) [PARTIAL: reproduced by Astra and Opus, 8028970c: with `~O() {}` __sinit has 183 words 0/183, without it 158; remaining __sinit rules without new test]
- **Lever:** write as C++ GLOBALS with constructors in layout order (not handwritten C function); address-based names (`D_`, `sda_m`, `sda2_m`); constants read from .sdata2 (#6); odd store order → assignments in ctor body WITH evidence; objects with dtor generate `__register_global_object` automatically; user-defined empty dtor. Keep `fn_<addr>` name (maintainer decision: `__sinit_<file>_cpp` is not evidence).
- **Scope:** 8028970c 96,7% → exact by copying fn_80015760 shape (H16 0x7fff/0x4000 in sda, M44 identity m[3][1]=-2000, RGB5A1[5] from `u32 rgb`). Unit statics from single `lis/addi` base (`rX+0, +0x2000, +0x6000`): declare all `static` in file in offset order (one `extern` per symbol or single struct unsuitable).
- **Pitfall:** static with constructor (even empty) generates `__sinit` which `verify.py` may select instead of function if filename contains address: use type without ctor or confirm symbol. **[sinit-cpp-globals; w10e]**

### T62 — global ≤ 8 bytes addressed through r13 vs `lis/addi + lwz 0(r3)` [RELIABLE: reproduced by Astra and Opus, 80230530: 0x28-byte table 0/79, reduced to 4 bytes 11 OP and 77 vs 79 words (r13 addressing instead of lis/addi)]
- **Lever:** `lis/addi` also occurs with incomplete external array. To establish size, use largest offset read by methods (D_8038d280 = 0x28 bytes; clock 80360434 = 0x14; 3 floats in 8017bed0). Unknown size without r13: `extern T g[];` (incomplete array) prevents small data (8021a120). With 4 bytes and `-sdata 8`, `lwz r3,0(0)` appears in diff. **[w11a; w11c]**

### T63 — .sbss bases offset by 2 bytes between two unit functions [TO BE MEASURED: documentary diagnosis]
- **Lever:** one hypothesis is another function's local static in same unit: scan DOL r13 references in range (verify cannot see it: masks SDA21). E.g. 80478d9c/d (fn_8014b0d8) + 80478d9e/f (8014b7c8) + float +4 + guard +8. **[w10e; w11g]**

### T64 — GX FIFO writers (immediate mode)
- **[PARTIAL — DO NOT SUBMIT without maintainer decision]** form reproduces DOL but removes FIFO `volatile` (A5).
- **Lever:** `PPCWGPipe D_cc008000 AT_ADDRESS(GXFIFO_ADDR);` (type/macro from dolphin/gx.h, WITHOUT volatile) + `static inline void vtx(f32 x,f32 y,f32 z,u16 c){ D_cc008000.f32 = x; ... D_cc008000.u16 = c; }`; per-vertex values computed in EVERY call (inline `rgba4(c,a)`), not packed into locals.
- **Scope:** cast `(*(WGPipe *)0xCC008000)` → reloads globals (161 w, PERM); SDK `volatile GXWGFifo` → constants (0.0f, 448.0f) reloaded after every volatile store (168 w). Tell: 0.0f in ONE FPR across `stfs -0x8000(rX)` and global read once between stores. **Withheld by Astra** (A5).
- **Examples:** 800812ec (152 w); candidates 80089018, 80081ce0 family. **[gx-fifo-nonvolatile; astra26]**

### T65 — string pools: `D_pool + deslocamento` [PARTIAL: reproduced by Astra and Opus, 8022a6a8: `D_80308d80 + 0x172` 0/165, literal 164 vs 165; DOL 0x80308ef2 = "DESTRUCTABLE_AMPHORA" checked; two uses (8028d7f4) in P4]
- **Lever:** `fn_80268b30(tamanho, nome_ficheiro, D_pool + desloc, 0x38, 4)`; "GC_HW2_Release_Prefix.h" in unit pool; with 1 use `D_pool + off` matches (5 functions; 8002a10c `D_802df758 + 0x172`; inline placement `operator new` in 8022a6a8). With 2 uses MWCC reuses address in register and DOL does not (8028d7f4 → P4 wall). Literal inside inline substituted as constant and only hoists pool base.
- **Examples:** `*_new_*` (5 functions), 8022a6a8, 8002a10c. **[w11c; w11b; w10e]**

### T66 — `lis` with incorrect arithmetic [TO BE MEASURED: documentary diagnosis]
- Always check: `lis -0x7fcf` = 0x8031xxxx (not 0x8030xxxx); `lis -0x7fc7` + `addi -0x3568` = 0x8038ca98. `verify.py` masks relocations and does NOT flag it; `conferir_lote.py` does. **[w11c]**

### T67 — alliance table 0x8038ca98 / Xbox 0x30f970 / constants read from DOL [TO BE MEASURED: documentary diagnosis]
- On Xbox it is object with thiscall methods: 0x9b100 writes byte at `this+0x84+equipa` (2 u8 args), 0x9b190 traverses matrix. Out-of-line test copies at 0xa4f9d, 0xacb4d, 0xacab1, 0x1012bf. **[w10d]**

### T68 — `pre_[]` lists / palette initialisers (rulings) [TO BE MEASURED: documentary diagnosis]
- Palettes as constants OK (#6); `pre_[]` only if array exists in DOL. See `maintainer-rulings`. **[maintainer-rulings]**

---

## I. Quick diagnostics (scratch ONLY)

- **T69 — IR CSE [TO BE MEASURED: documentary diagnosis]:** `#pragma opt_common_subs off`, or replace ONE read with `((u32 *)o)[1]` / `((T *)o)[n]`. If difference disappears, investigate two distinct expressions hypothesis (T01/T02). If not (800c9c1c, 800c62b4, 800c1f08, 2nd part of 800c1c0c), this is not the mechanism.
- **T70 — propagation [TO BE MEASURED: documentary diagnosis]:** `#pragma opt_propagation off`. MWCC substitutes locals/inline parameters defined by simple field loads at use point (through nested inlines, `const &`, `u8/u16/u32/int` conversions); does not substitute indexed global-array load. If area matches DOL, clean form must retain that temporary (and colour follows DECLARATION order — see P2).
- **T71 — peephole [TO BE MEASURED: documentary diagnosis]:** `#pragma peephole off` (T07). **Scheduling:** `#pragma scheduling off` changes colours (MWCC schedules BEFORE allocation; colour-only difference may come from overlap no longer visible in final schedule).
- **T72 — by value [TO BE MEASURED: documentary diagnosis]:** declaring struct parameter by value reproduces block (see P1), but check callers.
- **Also:** by-value `V4` in Xbox operator; `#pragma peephole off`; compiling 2.5/2.6/3.0 does NOT help (P2).

---

# WALLS (still without a clean form)

### P1 — "two reads of same field, both above stores" (two-reads-floating-wall) [PARTIAL: wall; list checked by Opus against reports, no new test; 800bc058 and 8008cbc8 documented (by-value diagnosis refuted by callers); 800c8fe0 and 800bdfc8 are analogies only]
- **Symptom:** parameter field loaded twice (copy to object + scalar use) and ALL parameter loads above stores to other object.
- **Already tested:** `const T *`/`const T &` merge reads; plain `T *` retains them but they do not move up; const inline parameter / `key() const` merges (inline parameters propagated before CSE). **Reproducing diagnosis:** BY-VALUE struct parameter (800bc058 exact top block).
- **Why unsuitable:** MWCC copies by-value struct IN CALLER; callers passing global or `&o->membro` without copy (800bbff8, 8008c6cc) refute prototype.
- **Functions:** 800bc058 (twin 802938e0; Xbox 0x3a2c0, still outside final.csv — "three element pointers formed before Rng call"), 8008cbc8. L9 draws analogy with 800c8fe0 and 800bdfc8, where L3 identifies two read classes for a constant table. **[two-reads-floating-wall; w12_L3; w12_L9]**

### P2 — `#pragma opt_propagation off` family (179 census rows) [PARTIAL: reproduced by Astra and Opus in test case 8014a600 (u,s,a,b: A with pragma 0/31, B without pragma 5/31); 179 census is historical and includes functions already matching without pragma (8024cb14 approved in rev. 28)]
- **Symptom:** DOL with non-propagated locals; our MWCC replaces them with loads and recreates pointer as CSE temporary.
- **Already tested (8014a600, 31 words, test case):** with pragma matches only with locals `u,s,a,b` declared in that order; reverse order = our result without pragma. Compilers 2.5/2.6/3.0a3/3.0a5.2 unchanged; neighbours match without pragma (not a unit option). **Do not prevent propagation:** parameter/local `const`, inline accessors, member method, inline args in any order, `register`, `u8 *const &`, modified parameter (`b += i>>3`), declarations without initialiser (L10), `tst(&bm[i>>3],…)` (changes colour without changing instructions; 8019a390), inline/temporary/local struct/`const &` for register constants (`li` at top, `li+cmpw`, `li+slwi`).
- **Functions:** 8014a600, 8019a390 and palloc family, 8012eaac, 80190fb8 (DOL copies r30 to other booleans and `ok=false`), +~175 from census. Some match WITHOUT pragma after T11/T31 (8024cb14, 80240c34, 8024d398…): test old source without pragma first. **[cse-temp-colour; w12_L6; w12_L11; w11a]**

### P3 — 0x4330 family residues [PARTIAL: wall list; 800c911c recompiled 0/315 (Opus) — closed, not a residue; others without new test]
- 800c911c closed at 0/315 in w11d (C4). Still documented: 800bf6c4 (exact withheld: pair at +0x08 needs unsupported `Rng : Strip`), 800c2718 and 800c2b40 (+8/+0xc pair; global), 800c9c1c/800c62b4/800c1f08 (not CSE), 800c080c/800c0e1c/800c3b40/800c4d30/800c52c4/800bfcec/800c2530 (structural OP not solved by `Strip`; 800bfcec and 800c2530 also have colour table "wall D"). Candidates not yet tried with T02: see w11d. Already tested without effect: declaration order/placement, index before/after block, division form, ctor with assignments in body. **[w11d; opus_paredes]**

### P4 — string pool with 2 uses (8028d7f4) and string search with literal inside inline (8007bc74, w10e). Described variants did not close these cases. **[w10e; w11c]** [PARTIAL: wall; list checked by Opus against reports, no new test; two distinct cases: 8028d7f4 (2 pool uses, w11c) and 8007bc74 (literal in inline, w10e, see T51/T46)]

### P5 — const lever on globals and SOME parameters (80023b50/80229214 parameters work, T19): 80088e3c (SDA), 80124734 (-relax_pointers), 800c2718, Pool 8000795c/800071f0, 3rd read (800b6650), 80209298 (only form with two casts; W8-C "(base+off)+disp" wall), 80084d20. [PARTIAL: wall; list checked by Opus against reports, no new test; const parameters work (T19, T18, T20 reproduced); written globals and 80209298/80084d20 remain counterexamples]

### P6 — field pointers (`&cam->pos/fwd/dir`) in registers (8008bf9c, 800601dc): local references, pointer-returning accessors and local pointers tested in 8008bf9c; MWCC folds them all. Also: fcmpo against 0.0 with loaded register, 1+0.5*x without fmadds (T28) and extra `fmr`/`b` in sqrt branches. [PARTIAL: wall; list checked by Opus against reports, no new test; three pointer variants are from 8008bf9c, 800601dc only shares symptom]

### P7 — others (w10b): index constant propagation (80092828, 80091ca4); CSE across calls without pragma (80212b28, 8008cb80, 800c8e48); FP/GPR colour (80257adc, 800918ac, 8018c238, 800ab8c8; 8014a600 left this list: closes with pragma, see P2); `neg`+`add` with shared zero (80063724); global reload without asynchronous writer (80088e3c); float argument load order (80197884; 8002385c later closed through T18). [PARTIAL: historical wall; list checked by Opus against reports, no new test; 8002385c closed (T18) and 8014a600 closes with `#pragma opt_propagation off` (P2, 0/31): both should leave this list]

### P8 — near-exact handle/slot families: 802499d4, 800dd51c, 800c3a64, 801c1b88, 8020ecf8 (T15); 8008d79c (only hash `find` has unresolved colours); 800d17bc (t/iv colour); 800c1c0c and 800ca670 (historical residues, both exact and corrected in review 26); 80075044 (twin 80074f68). [PARTIAL: wall list; 800c1c0c 0/191 and 800ca670 0/379 recompiled (Opus) — closed; others without new test]

### P9 — residual register, width or order differences: 8020b89c (V4(const f32 *linha,f32 w) and 16-float ctor give REVERSE colour; DOL evaluates row 2 first and z first; best = W10-E draft with V4 rows per argument), 801df14c (`m40 = 1` shares register with `handle_ok`'s `return 1`: `mr r6,r4`), 8014db4c (`mr r0,r3` for predicate result), 8012ed40 (r4/r5: reloaded `o->x2c` vs `v`), 8004a1ac (`const Sl *q=&p[i]` reloads through q and lands in r7 vs DOL r6), 801f1ee0 (f4/f7 swap k vs l/inv; +0x14/+0x28 slots unproven), 80082114 (base ctor block `mr r29,r3; li r6,0` before vtables), 8000ec30 (L12 recovered constructor `mr`; width differences and missing enumerator evidence persist, T45/T55). [PARTIAL: wall; list checked by Opus against reports, no new test; mixes colour residues with order OP (80082114) and width OP (8000ec30, see T47)]

### P10 — EXIGetState 802d4280 (w10a). Test supports EXIBios 802d3084..802d42c0 options hypothesis; catalogue changes belong to maintainer (T52). [PARTIAL: list checked by Opus against reports, no new test; test covers only 802d4280; extension to 802d3084..802d42c0 is inference and catalogue changes belong to maintainer]

### P11 — `Rng : Strip` / members at +8: no evidence (T02). [PARTIAL: withheld; list checked by Opus against reports, no new test; `Rng : Strip` gives 0/130 in 800bf6c4 but type evidence missing (Xbox treats both pairs alike)]

**Already tested generally and does NOT help:** compiler versions (2.5/2.6/2.7/3.0), `-O4,p` flags, `register`, references, `this`, members, arrays, `+ 0`, named locals (for T01/T02), pragmas as solution (banned in submissions).

---

# REVIEW PITFALLS (why Astra withholds)

Audit BEFORE submitting any "exact match". Byte match + scan_pr are NOT enough.

- **A1 — incomplete emitted vtable vs DOL.** ALWAYS check size and entries of compiler-generated vtable. Withheld for this: 8000ba74 (emits 0x14 bytes, DOL has 0x28, missing 5 methods at +0x14..+0x24; object exports dtor and ctor but catalogue identifies by fn_8000ba74), 8026b5ec (two tables end at +0x11c, omit +0x120..+0x128; last table's +0x94 resolves to inherited method 80066a48 while DOL calls 80098ef0), 801c5274 (12-byte vtable with RTTI and only `__dt__1OFv`; in DOL 8032ff50 has 801c5274, 801c5440, 801c5880 from +8; 8032ff64 points to 801c4bfc at +8 and candidate `__dt__1CFv`). Fixing hierarchy or tables "exceeds a shape correction". Table audit: `work/tabelas.txt`.
- **A2 — global pointer declared `const` but written by DOL.** 8017bdf8 (`Pool *const`, written in 8017b5dc and 8017b630; capturing value in local over writable global gives 21 different words out of 54). Check who WRITES extern before using `const` (w12_L4). T19 also does not apply to globals.
- **A3 — null guard changing code.** 8013ee14: with full ring `post` returns zero after stub; DOL dereferences pointer at 8013f040/44; minimal guard gives 166 words vs 164. No invariant excluding this path proven (8007bb7c returns 1, null pointer prepared and written). Do not "tidy up" with guard; if exact source dereferences null, header must say so.
- **A4 — unproven radius/capacity.** 80071c04: capacity of nine entries in 80065ba8; radius comes from descriptor +0x2c (80231748/54) and write in 80071cfc uses counter without consulting `max`; arithmetic example radius 25 → 16 entries. Before accepting array/pool sizes, prove caller bound.
- **A5 — FIFO `volatile`.** 800812ec withheld: successive writes to same address 0xCC008000 are FIFO TRANSACTIONS; treating it as ordinary C++ object (without volatile) loses observable semantics; volatile variant gives 166 words vs 152. Preserving constants in registers "demonstrates scheduling" but does not justify losing semantics. Header must state grey call with DOL evidence (T64).
- **A6 — provenance.** AI-generated header, evidence with addresses (DOL SHA-1 6e9372ec…, commit up/master 742ac99, r13=8047fc80, r2=80482300), overlap ≤4 lines/<60 tokens, no `volatile`/asm/pragmas/`steer_inline` identity; Xbox pair with level (C/D) recorded; pairs outside `correspondence/final.csv` (e.g. 1210b0 for 8022f000) do not count as evidence. Maintainer #8: steering trick only if GC/Xbox shows it existed; `j = i` (801a5040) and `y = h` (80071118) rejected.
- **A7 — `verify.py` and SDK vs catalogue symbol names.** `verify.py --src` finds function through catalogue `symbol` column (802a586c defines `AIRegisterStreamCallback` vs catalogue `AIRegisterDMACallback` → "function not found"; 802a7fc0 AXInit with 1.2.5n options differs 7/9). Check each address against clean upstream clone; `verify.py --src F a1 a2` checks several; `FUN_x` → `fn_x` by address in name; statics with ctor generate `__sinit` (T61). Use `fn_<addr>` when catalogue name repeats (`all_flag` 80066434/801466ec; `Activities_StartImpactInAir_v2` at 2 addresses; `f__1TFv` at 7).
- **A8 — unsupported local copies/helpers.** "Plain copy locals stay unsent" (maintainer #8). Accepted copies have evidence: 8005363c (Xbox cfdc0 copies entire position before changing y), 800419a4 (factor copy in ab21c), 800e2300 (floor read/write order visible in DOL), 8023bf78 (by-value setter repeated in 800928a0 and 8023a460; "shape attributed to helper is inference"). Without evidence (800db25c `Arr::operator[]`, 8024b864 local `step`, 801cf1ac u8 cast, 80275488 `int *` cast, 80166d04/80075dd0 virtual slots with args) → withheld.
- **A9 — undefined reads (UNSET).** `data/unset_reads.tsv` does NOT exist in reference commit; for each function list read (e.g. 80028d90 f31 at stack+0x30; 8018df58 f31; 800c9608 stack+0x14 → 800780bc reads +0xc; 800419a4 u.w; 8005363c s.w; 8017ca08 f1 at +0x1c; 8026b5ec f28; 80208d98; 8020ec04; 802403c8; 80240c34; 8024cb14) with DOL addresses.
- **A10 — virtual interfaces still need "checking".** Astra compared 54/81/82/86 entries (80028d90/80035d04/8018df58/801c8300) including zero pure slots; types depend on who supplies/consumes arguments (+0x104, +0x114/+0x118, +0x138: 2nd arg comes from callee and last from caller).
- **A11 — Arr/Vec as representation.** Accepted as "grey call" with cited recurrence in 3+ consumers (8017b9d8..e0, 801c52ac..b0, 8024cf0c..14); unsupported `Arr` → withheld (800db25c, 80075044).
- **A12 — duplicate queue.** Cross-check QUEUE against `envio_final`/`pr_novas2` before wave (8017ca08, 8023bf78 already submitted). Published source for these targets absent from fork-stw: rewrite from Xbox.
- **A13 — vtable root.** Check destructor effect in each constructor's prologue, as in 8003306c (T54).

---

# PROCESS (reading order for an agent)

1. Read `TECNICAS.md` FIRST (symptoms → lever → scope); only then open function and Xbox pair.
2. Reread `MEMORY.md` before each new target (memories `tecnicas-por-sintoma`, `const-lever-scope`, `cse-temp-colour`, `arr-operator-index-shape`… have recent examples).
3. Triage: open `verify.py --diff`; classify symptom (A–H); run corresponding scratch diagnosis (T69–T72) ONCE before exploring variants.
4. Find Xbox pair (correspondence/final.csv or `work/xcalls.py` through callers) and copy SHAPE (by value, z/y/x order, whole copy, inline vs out of line).
5. Compile a few well-chosen variants; log in `work/compilacoes.log`; stop when symptom is known wall (P1–P11) instead of wasting builds.
6. Write memories as discoveries emerge (one fact per file, update instead of duplicating; no deletion), with `Why`/`How to apply`.
7. **Propagation sweep for each new technique:** when technique closes a function, find siblings (same symptom) with scanner (`scan_col.py`, `scan4330.py`, `scan_ring.py`, `slotsrc.py`, `lwz` before LR prologue…) and try it on them before considering technique complete; update this file (scope and example functions).
8. Before submission: review against PITFALLS (A1–A13), `conferir_lote.py`, `verify.py` in clean clone, overlap; header with evidence.
9. **NEW TECHNIQUE VALIDATION (user rule, 2026-12-07; memory `technique-validation-workflow`):** new technique enters here only as lead, marked **[TO BE MEASURED]** (unlabelled entry = single source, not reproduced), and advances to [RELIABLE]/[PARTIAL] only after TWO validations in this order: (a) **Astra review** (cheap: reproduces confirmatory test, checks consistency with other rules and review withholdings, looks for dangerous generalisations); (b) **final review by an Opus** (reproduces A/B, establishes scope, labels entry). Discovering agent writes memory and [TO BE MEASURED] entry; orchestrator schedules both reviews at end of each wave. Production agents treat unlabelled or [TO BE MEASURED] entries as leads, not rules.

---

# CONTRADICTIONS and GAPS detected during consolidation

- **C1 — root 0x80314708. RESOLVED.** 29-entry model (+8..+0x78), with first virtual destructor at +0x7c of 0x80316cf0, reproduces both `this` copies in 8003306c. Adding pure destructor to root loses copies. In DOL, root +0x7c is zero and +0x80 starts “skeleton.cpp”. In derived 80316cf0 and 803145bc, +0x7c points to 8003ae8c and 8002e324. Boundary rests on table and constructor test together.
- **C2 — reload through const accessor. RESOLVED.** When DOL reloads field and MWCC merges loads, try `const T *` read accessor at one use. Works with parameter itself in 80023b50 (0/39 versus 38 words) and 80229214 (0/103 versus 102), and loaded pointer in 801d9850 (0/34 versus 33). Parameter test did not help in 80209298 and 80084d20. Intervening store can eliminate need for accessor only when disassembly already shows reload. In synthetics, direct global object and already-const parameter give single load. In 800b6650 third read merges. Preserve writable globals' declarations.
- **C3 — const accessor placement. RESOLVED.** In 8013ee14 caller uses const accessor and setter reads field directly (0/164). Using two direct reads or two accessor reads produces 162 words. In 80044474 qualifying only second read leaves 4/1166 register differences, qualifying both produces 1162 words. These pairs support distinguishing both uses. Placement working in each function is a starting point. Reverse placement remains unmeasured. 8013ee14 withholding for possible null dereference remains.
- **C4 — segment indices and 0x4330. RESOLVED.** In 800c911c first index uses `blk_first(Strip *)` (0/315). Alternative also changing header calculation to `blk(o)` leaves 35/315 differences. For calculated indices, `k -= q*16` and `k -= k & ~15` match in 800ca670 (0/379) and 800c2154 (0/206). In 800ca670 replacing both `blk(q)` calls with local pointers and explicit indexing leaves 42/379 differences, even reading pointers AFTER q. In 800c2154 pp declared before qq in both exact variants. Choose index and access form according to function. Isolated load-order effect remains unmeasured.
- **C5 — index shape and peephole. RESOLVED.** In 8017bdf8 Arr gives 0/54 and native array 4/54 (3 OP lines and 2 aligned REG). In DOL add precedes load at +0x50. In native array addi precedes add and load uses +0x30. Arr with peephole disabled produces 57 words. In 8013ee14 disabling it produces 170 instead of 164. Declaring ring pointer first leaves 2 OP lines and 37 REG. Use patterns to choose between investigating indexing and local order. Size difference with pragma only shows pass's global effect. Confirm local transformation in diff. Both functions remain withheld by review 27.
- **C6 — local order in 8014a600. RESOLVED.** With `opt_propagation off`, u,s,a,b gives 0/31 and b,a,s,u gives 5/31. With normal options both orders give 5/31. Initialising at declaration in u,s,a,b order preserves result in each configuration. Evidence covers measured variants of this function. Clean source still to be found. In remaining P2 entries evaluate source with catalogue options (see P2). Pragma exclusively in diagnostic copy.
- **Gaps:** w12_L13 exists (`opus_w12_L13/relatorio.md`) but was not in source list; w11a/w11f reports have no dedicated "For others" section (I used per-function notes); `maintainer-rulings` memory says `CONTRIBUTING.md` now has "Rulings" section which was not reread; still need to map which of ~27 const-prologue functions (T18) and which of 10 by-value setter sites (T41) have already closed; no clean form for P2 (≈180 functions) and P1.
