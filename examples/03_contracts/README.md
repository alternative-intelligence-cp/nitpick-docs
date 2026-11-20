# Contracts at a function boundary

A dosing calculator divides a total by weight and raises a setting in fixed steps.
It needs to reject bad input and detect a helper that breaks its promise about the result.

## Programs

The programs are in this folder, with the same text as shown.
Each file is a separate module and a complete program.

### contracts_ok.npk

Every contract holds for these calls.
The nonnegative-result promise in `per_kilo` still has a gap for other inputs, which the proof check below finds.

```nitpick
mod:contracts_ok;
error:CallFailed;

// The caller must supply a positive divisor.
func:per_kilo = int32(int32:total_mg, int32:weight_kg)
    requires weight_kg > 0i32
    ensures result >= 0i32 {
    pass (total_mg / weight_kg);
};

// Save current at entry: the body changes it before returning.
func:step_up = int32(int32:current)
    requires current >= 0i32
    requires current <= 90i32
    ensures result == old(current) + 10i32 {
    current += 10i32;
    pass current;
};

func:main = int32(cstring[]:_~argv) {
    if ((per_kilo(12i32, 4i32) ?! CallFailed) != 3i32) { exit 10i32; }
    if ((step_up(90i32) ?! CallFailed) != 100i32) { exit 10i32; }
    exit 0i32;
};

func:failsafe = int32(Error:e) {
    pick (e) {
        (CallFailed) { exit 40i32; },
        (RequiresViolated) { exit 42i32; },
        (EnsuresViolated) { exit 43i32; },
        (DivByZero) { exit 45i32; },
        (DivOverflow) { exit 46i32; },
        (IntOverflow) { exit 47i32; },
        (Unreachable) { exit 90i32; },
        (HeapOom) { exit 91i32; },
        (HeapBadRequest) { exit 92i32; },
        (WildLeak) { exit 93i32; },
        (StackExhausted) { exit 94i32; },
        (MachineFault) { exit 95i32; },
        (*) { exit 99i32; }
    }
    exit 99i32;
};
```

### contracts_req.npk

The caller supplies a zero weight.

```nitpick
mod:contracts_req;
error:CallFailed;

// The caller must supply a positive divisor.
func:per_kilo = int32(int32:total_mg, int32:weight_kg)
    requires weight_kg > 0i32
    ensures result >= 0i32 {
    pass (total_mg / weight_kg);
};

func:main = int32(cstring[]:_~argv) {
    // Entry fails before the division can run.
    discard(per_kilo(12i32, 0i32) ?! CallFailed);
    exit 10i32;
};

func:failsafe = int32(Error:e) {
    pick (e) {
        (CallFailed) { exit 40i32; },
        (RequiresViolated) { exit 42i32; },
        (EnsuresViolated) { exit 43i32; },
        (DivByZero) { exit 45i32; },
        (DivOverflow) { exit 46i32; },
        (Unreachable) { exit 90i32; },
        (HeapOom) { exit 91i32; },
        (HeapBadRequest) { exit 92i32; },
        (WildLeak) { exit 93i32; },
        (StackExhausted) { exit 94i32; },
        (MachineFault) { exit 95i32; },
        (*) { exit 99i32; }
    }
    exit 99i32;
};
```

### contracts_ens.npk

The caller meets the positive-weight requirement, but the callee returns a negative value against its promise.

```nitpick
mod:contracts_ens;
error:CallFailed;

// The caller must supply a positive divisor.
func:per_kilo = int32(int32:total_mg, int32:weight_kg)
    requires weight_kg > 0i32
    ensures result >= 0i32 {
    pass (total_mg / weight_kg);
};

func:main = int32(cstring[]:_~argv) {
    // The positive-divisor precondition holds, but the result is negative.
    discard(per_kilo(-12i32, 4i32) ?! CallFailed);
    exit 10i32;
};

func:failsafe = int32(Error:e) {
    pick (e) {
        (CallFailed) { exit 40i32; },
        (RequiresViolated) { exit 42i32; },
        (EnsuresViolated) { exit 43i32; },
        (DivByZero) { exit 45i32; },
        (DivOverflow) { exit 46i32; },
        (Unreachable) { exit 90i32; },
        (HeapOom) { exit 91i32; },
        (HeapBadRequest) { exit 92i32; },
        (WildLeak) { exit 93i32; },
        (StackExhausted) { exit 94i32; },
        (MachineFault) { exit 95i32; },
        (*) { exit 99i32; }
    }
    exit 99i32;
};
```

### contracts_nonnegative.npk

Add `requires total_mg >= 0i32` to close the gap in `per_kilo`.

```nitpick
mod:contracts_nonnegative;
error:CallFailed;

// Both inputs now support the nonnegative-result promise.
func:per_kilo = int32(int32:total_mg, int32:weight_kg)
    requires weight_kg > 0i32
    requires total_mg >= 0i32
    ensures result >= 0i32 {
    pass (total_mg / weight_kg);
};

func:main = int32(cstring[]:_~argv) {
    if ((per_kilo(12i32, 4i32) ?! CallFailed) != 3i32) { exit 10i32; }
    exit 0i32;
};

func:failsafe = int32(Error:e) {
    pick (e) {
        (CallFailed) { exit 40i32; },
        (RequiresViolated) { exit 42i32; },
        (EnsuresViolated) { exit 43i32; },
        (DivByZero) { exit 45i32; },
        (DivOverflow) { exit 46i32; },
        (Unreachable) { exit 90i32; },
        (HeapOom) { exit 91i32; },
        (HeapBadRequest) { exit 92i32; },
        (WildLeak) { exit 93i32; },
        (StackExhausted) { exit 94i32; },
        (MachineFault) { exit 95i32; },
        (*) { exit 99i32; }
    }
    exit 99i32;
};
```

### contracts_raw.npk

This version uses `raw` on the call line, but `per_kilo` is not declared `never fails`, so the compiler refuses it.

```nitpick
mod:contracts_raw;
error:CallFailed;

// Both inputs now support the nonnegative-result promise.
func:per_kilo = int32(int32:total_mg, int32:weight_kg)
    requires weight_kg > 0i32
    requires total_mg >= 0i32
    ensures result >= 0i32 {
    pass (total_mg / weight_kg);
};

func:main = int32(cstring[]:_~argv) {
    // This one-line raw version of the call is deliberately refused.
    if ((raw per_kilo(12i32, 4i32)) != 3i32) { exit 10i32; }
    exit 0i32;
};

func:failsafe = int32(Error:e) {
    pick (e) {
        (CallFailed) { exit 40i32; },
        (RequiresViolated) { exit 42i32; },
        (EnsuresViolated) { exit 43i32; },
        (DivByZero) { exit 45i32; },
        (DivOverflow) { exit 46i32; },
        (Unreachable) { exit 90i32; },
        (HeapOom) { exit 91i32; },
        (HeapBadRequest) { exit 92i32; },
        (WildLeak) { exit 93i32; },
        (StackExhausted) { exit 94i32; },
        (MachineFault) { exit 95i32; },
        (*) { exit 99i32; }
    }
    exit 99i32;
};
```

### contracts_never_fails.npk

The same helper can be declared `never fails` because its body cannot `fail` or `relay` a returned error.
Its contracts still apply when called with `raw`.

```nitpick
mod:contracts_never_fails;
error:CallFailed;

// Both inputs now support the nonnegative-result promise.
func:per_kilo = int32(int32:total_mg, int32:weight_kg)
    requires weight_kg > 0i32
    requires total_mg >= 0i32
    ensures result >= 0i32
    never fails {
    pass (total_mg / weight_kg);
};

func:main = int32(cstring[]:_~argv) {
    // The declared never fails helper can be called with raw.
    if ((raw per_kilo(12i32, 4i32)) != 3i32) { exit 10i32; }
    exit 0i32;
};

func:failsafe = int32(Error:e) {
    pick (e) {
        (CallFailed) { exit 40i32; },
        (RequiresViolated) { exit 42i32; },
        (EnsuresViolated) { exit 43i32; },
        (DivByZero) { exit 45i32; },
        (DivOverflow) { exit 46i32; },
        (Unreachable) { exit 90i32; },
        (HeapOom) { exit 91i32; },
        (HeapBadRequest) { exit 92i32; },
        (WildLeak) { exit 93i32; },
        (StackExhausted) { exit 94i32; },
        (MachineFault) { exit 95i32; },
        (*) { exit 99i32; }
    }
    exit 99i32;
};
```

## Why it is written this way

`requires` is the caller's side of the deal: its condition must hold at entry to the callee.
`contracts_req` stops there with `RequiresViolated`, before the body divides by zero.
`ensures` is the callee's side: it must hold when the function returns a successful value with `pass`.
`contracts_ens` stops at that return with `EnsuresViolated`.
The caller met the stated requirement.
The callee's promise was too strong for its implementation.

In an `ensures`, `result` is the successful value being returned.
`old(current)` names the parameter's value on entry.
The operand of `old(...)` must be a copyable value, such as this integer.
In `step_up`, `current` enters as 90 and becomes 100 in the body, while `old(current)` remains 90.
`current += 10i32` changes only `step_up`'s own copy of the argument.
The upper precondition also leaves room for the addition without integer overflow.

`raw` is allowed only on a call to a callee declared `never fails`.
`contracts_raw` is refused because `per_kilo` lacks that declaration, even though its constant arguments meet the requirements.
`contracts_never_fails` adds the declaration and calls the helper with `raw`, exiting 0.
A function with contracts may be declared `never fails` when its body cannot `fail` or `relay` a returned error.
Contract violations still trap directly to `failsafe` under their own names, so `never fails` does not hide them.
Changing the call in `contracts_never_fails` to `raw per_kilo(12i32, 0i32)` still traps `RequiresViolated` (exit 42).
Use `?! CallFailed` when the callee can return an error, to take the successful value or trap that error as `CallFailed`.
The earlier programs use that call form because their helpers are not declared `never fails`.

Every program has a `failsafe` that names its reachable errors and includes `(*)`.
The compiler refuses a handler missing a required named arm.
The wildcard does not replace those arms.
See [Errors and failsafe](../../01_QUICK_START.md#errors-and-failsafe).
The error census still requires division-error arms here even though a positive weight prevents those errors at runtime.

A successful run checks only the inputs used in that run.
To check all inputs allowed by the contract, emit obligations and ask Z3 about them.
Each check asserts the negation of what must hold under its hypotheses: `unsat` means proved, and `sat` means not proved because a counterexample exists.

In `contracts_ok`, `per_kilo` promises `ensures result >= 0i32` without requiring `total_mg >= 0i32`.
A total of -12 and a weight of 4 give -3, exposing that gap.
`contracts_ens` shows the runtime check catching it.
`contracts_nonnegative` adds the missing precondition, making the nonnegative-result check provable.
Running Z3 alone does not remove runtime checks.
Removing proved checks from a build is a separate step (`npkg verify`, described in `meta/specs/VERIFICATION_REFERENCE.md` in the compiler clone), not covered here.

## Build and run

Work in `examples/03_contracts/` with the installed tools on `PATH` and the `npkbuild` helper from INSTALL.md.
These programs print nothing.

```sh
npkbuild contracts_ok
./contracts_ok; echo "exit=$?"
npkbuild contracts_req
./contracts_req; echo "exit=$?"
npkbuild contracts_ens
./contracts_ens; echo "exit=$?"
npkbuild contracts_nonnegative
./contracts_nonnegative; echo "exit=$?"
npkbuild contracts_never_fails
./contracts_never_fails; echo "exit=$?"
```

For `contracts_ok`, the raw commands behind the helper are:

```sh
npkc contracts_ok.npk -o contracts_ok.ll
llc -O0 -filetype=obj -relocation-model=static contracts_ok.ll -o contracts_ok.o
ld.lld -static -o contracts_ok contracts_ok.o ~/.local/lib/nitpick/npkrt.o
./contracts_ok; echo "exit=$?"
```

For an optimised build, use the same compiler output, then run:

```sh
opt -O2 -S contracts_ok.ll -o contracts_ok.opt.ll
llc -O2 -filetype=obj -relocation-model=static contracts_ok.opt.ll -o contracts_ok.o
ld.lld -static -o contracts_ok contracts_ok.o ~/.local/lib/nitpick/npkrt.o
./contracts_ok; echo "exit=$?"
```

Replace `contracts_ok` with another runnable program's name to build it the same way.
The -O0 and -O2 builds give the exit codes in the table below.

Compile the one-line `raw` version of the call:

```sh
npkc contracts_raw.npk -o contracts_raw.ll
```

The compiler exits with status 1 and prints exactly:

```text
NITPICK-TYPE-042 contracts_raw.npk:14:10: `raw` is licensed only by a `never fails` callee (D-163): declare the callee `never fails` if it cannot fail, or handle the error — `relay` it, `?|` a default, or `?!` a trap code
```

The proof part needs `z3` installed separately, for example from the distribution's `z3` package.
These pages were checked with Z3 4.16.0.
The other programs need only INSTALL.md's tools.

Emit the first program's obligations and check `per_kilo`:

```sh
npkc contracts_ok.npk -o contracts_ok.ll --obligations obl/
z3 obl/0001.smt2
```

The compiler writes one SMT-LIB file per function.
`obl/index.txt` maps files to functions.
`obl/rows.txt` lists every check with its function and kind, for tools; this page doesn't need it.
`0001.smt2` is `per_kilo` here.
Z3 prints one line per `(check-sat)`, counted by the file's `; checks N` line.
In `failsafe`'s file, `o1 exhaustive` is decided by the compiler's own checker and has no `(check-sat)`, so the output starts at `o2`.
For `per_kilo`, the output matches the `; oN` comments in order:

```text
sat
unsat
unsat
sat
```

| Output line | Header check | Meaning |
|---|---|---|
| 1: `sat` | `o1 requires` | The callee alone cannot prove that every incoming weight is positive. |
| 2: `unsat` | `o2 div-zero` | The positive-weight requirement excludes division by zero in the body. |
| 3: `unsat` | `o3 div-min` | A positive weight excludes signed division overflow. |
| 4: `sat` | `o4 ensures` | A negative total can break the nonnegative-result promise. |

The first line is about the callee's entry, not a failed check of the constant arguments in `main`.
The call-site `requires` checks are in the caller's file (`obl/0003.smt2`, `main`), and with these constant arguments they are `unsat` (proved).
Run Z3 on the other `.smt2` files to check the other functions' obligations.

Now check the version with the added total requirement:

```sh
npkc contracts_nonnegative.npk -o contracts_nonnegative.ll --obligations obl_nonnegative/
z3 obl_nonnegative/0001.smt2
```

Z3 prints:

```text
sat
unsat
unsat
unsat
```

| Output line | Header check | Meaning |
|---|---|---|
| 1: `sat` | `o1 requires` | The combined entry requirements still need checking for an arbitrary caller. |
| 2: `unsat` | `o2 div-zero` | Division by zero is excluded. |
| 3: `unsat` | `o3 div-min` | Signed division overflow is excluded. |
| 4: `unsat` | `o4 ensures` | A nonnegative total divided by a positive weight has a nonnegative result. |

## Expected exits

| Program | -O0 exit | -O2 exit | What happened |
|---|---|---|---|
| `contracts_ok` | 0 | 0 | Every contract and result check held for these calls. |
| `contracts_req` | 42 | 42 | `RequiresViolated` stopped entry to the body. |
| `contracts_ens` | 43 | 43 | `EnsuresViolated` stopped the return. |
| `contracts_nonnegative` | 0 | 0 | The stronger contract held. |
| `contracts_never_fails` | 0 | 0 | The declared `never fails` helper was called with `raw`, and its contracts held. |
| `contracts_raw` | — | — | Compilation refused with `NITPICK-TYPE-042`; no program was built. |

The sources choose distinct exits so an error can be identified.
These are handler choices, not a claim that each error occurs in these runs.

| Exit | Meaning |
|---|---|
| 0 | Successful completion. |
| 10 | Unexpected result, or execution continued past an intended trap. |
| 40 | `CallFailed`, chosen by `?!`. |
| 42 | `RequiresViolated`. |
| 43 | `EnsuresViolated`. |
| 45 | `DivByZero`. |
| 46 | `DivOverflow`. |
| 47 | `IntOverflow`. |
| 90 | `Unreachable`. |
| 91 | `HeapOom`. |
| 92 | `HeapBadRequest`. |
| 93 | `WildLeak`. |
| 94 | `StackExhausted`. |
| 95 | `MachineFault`. |
| 99 | Wildcard or final fallback in `failsafe`. |

Checked against compiler commits aefae6e and 226ebb99 (-O0 and -O2).
First written by Muse Wonder (Meta) in a first-user test; rewritten for these docs by Sol (OpenAI GPT-6.1); reviewed by Gemini 4 Argon (Google); checked against aefae6e and 226ebb99 by Nitpick management (Claude).
