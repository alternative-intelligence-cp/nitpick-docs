# Rules on every write

A pump controller keeps a rate between zero and a chosen ceiling.
It needs the same rule to hold when code updates a local setting or reaches a stored rate through a pointer.

## Programs

The programs are in this folder, with the same text as shown.
Each file is a separate module and a complete program.

### limits_ok.npk

Every write is in range, including the argument received by the limited parameter.

```nitpick
mod:limits_ok;
error:CallFailed;

Rules<int32>:r_rate = { $ >= 0i32, $ <= 100i32 };
Rules<int32>:r_positive = { $ > 0i32 };

struct:Pump = {
    limit<r_rate> int32:rate;
    int32:serial;
};

// The rule is checked when parts receives its argument at entry.
func:share = int32(int32:total, limit<r_positive> int32:parts) {
    pass (total / parts);
};

func:main = int32(cstring[]:_~argv) {
    // Initialisation, assignment and compound assignment are write points.
    limit<r_rate> int32:level = 40i32;
    level = 60i32;
    level += 10i32;
    if (level != 70i32) { exit 10i32; }

    if ((share(100i32, 4i32) ?! CallFailed) != 25i32) { exit 10i32; }

    Pump:p = Pump{ rate: 20i32, serial: 7i32 };
    p.rate = 30i32;
    p.rate += 10i32;
    if (p.rate != 40i32) { exit 10i32; }
    // The sibling field has no rule.
    p.serial = 150i32;
    if (p.serial != 150i32) { exit 10i32; }
    exit 0i32;
};

func:failsafe = int32(Error:e) {
    pick (e) {
        (LimitViolated) { exit 44i32; },
        (CallFailed) { exit 40i32; },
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

### limits_trap_local.npk

The initial value is allowed.
The later assignment is too large.

```nitpick
mod:limits_trap_local;
Rules<int32>:r_rate = { $ >= 0i32, $ <= 100i32 };

func:main = int32(cstring[]:_~argv) {
    limit<r_rate> int32:level = 40i32;
    // This write fails the upper bound.
    level = 150i32;
    exit 10i32;
};

func:failsafe = int32(Error:e) {
    pick (e) {
        (LimitViolated) { exit 44i32; },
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

### limits_trap_field.npk

The pointer reaches the whole struct, but a write to its limited field still has to obey the rule.

```nitpick
mod:limits_trap_field;
Rules<int32>:r_rate = { $ >= 0i32, $ <= 100i32 };

struct:Pump = {
    limit<r_rate> int32:rate;
    int32:serial;
};

func:main = int32(cstring[]:_~argv) {
    Pump:p = Pump{ rate: 20i32, serial: 7i32 };
    Pump->:pp = @p;
    pp.serial = 150i32;
    // The rule still belongs to rate when reached through pp.
    pp.rate = 150i32;
    exit 10i32;
};

func:failsafe = int32(Error:e) {
    pick (e) {
        (LimitViolated) { exit 44i32; },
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

### limits_addr.npk

Taking the limited field's own address is deliberately refused.

```nitpick
mod:limits_addr;
Rules<int32>:r_rate = { $ >= 0i32, $ <= 100i32 };

struct:Pump = {
    limit<r_rate> int32:rate;
    int32:serial;
};

func:main = int32(cstring[]:_~argv) {
    Pump:p = Pump{ rate: 20i32, serial: 7i32 };
    // Refused: the pointer would let a write bypass rate's rule.
    int32->:rate_ptr = @p.rate;
    exit 0i32;
};

func:failsafe = int32(Error:e) {
    pick (e) {
        (LimitViolated) { exit 44i32; },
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

`Rules<int32>:r_rate = { $ >= 0i32, $ <= 100i32 };` declares a rule over an `int32` value.
`$` means the value being checked, and both clauses must hold.
`limit<r_rate>` puts that rule on the local `level` and on the struct field `rate`.
The rule's subject type must match the place's type.

Every write to a limited place is checked where it happens, in the -O0 and -O2 builds.
For the local, that includes initialisation, assignment and compound assignment.
For a parameter, receiving the argument is checked at the callee's entry.
Later assignments to it must also obey the rule.
For a field, a struct literal, direct assignment, assignment through a pointer and compound assignment are write points.
A failed check traps to `failsafe` as `LimitViolated`.
Arithmetic checks run before the limit check on a compound assignment, so `IntOverflow` has its own arm.

`share` receives `parts` by value with `limit<r_positive>`.
Its `$ > 0i32` rule excludes a zero divisor and also excludes the -1 divisor in signed division overflow.
That gives the body a positive divisor.
It does not constrain the sign of `total` or promise a positive quotient.
The error census still requires `DivByZero` and `DivOverflow` arms in this program.
`?! CallFailed` handles a returned error.
A limit violation traps directly under its own name.
`share` could be declared `never fails` and called with `raw` because its body cannot `fail` or `relay` a returned error.
Its limit check and division traps do not prevent that declaration.

The field rule belongs to `rate`, wherever its struct is reached from.
`Pump->:pp = @p;` takes the address of the whole struct.
`pp.rate = 150i32;` is still a checked field write.
The same value is allowed in `serial`, which has no rule.
The vacant value is the value a field holds before any write, zero for an integer.
A field rule must allow it, as the nonnegative lower bound does here.
A rule that refuses it is refused at compile time with `NITPICK-TYPE-077`.
For example, applying `r_positive` to a field named `Bad.parts` produces a message beginning:

> `limit<r_positive>` does not hold of `Bad.parts`'s vacant value, `0` (D-308)

Taking the address of a limited binding or field is refused with `NITPICK-TYPE-063`.
Borrowing a limited field with `$$i` or `$$m` is refused with the same code.
A write through such an address would be one no rule sees.
To update a limited field through a pointer, point at the whole struct, as `limits_trap_field` does.
For reading the value, `share(100i32, p.rate)` passes the rate's value and lets the parameter's own rule check it at entry.

Each program has a `failsafe` naming its reachable errors and a wildcard arm.
The wildcard does not replace the named arms.
See [Errors and failsafe](../../01_QUICK_START.md#errors-and-failsafe).

## Build and run

Work in `examples/04_limits/` with the installed tools on `PATH` and the `npkbuild` helper from INSTALL.md.
These programs print nothing.

```sh
npkbuild limits_ok
./limits_ok; echo "exit=$?"
npkbuild limits_trap_local
./limits_trap_local; echo "exit=$?"
npkbuild limits_trap_field
./limits_trap_field; echo "exit=$?"
```

The [contracts page](../03_contracts/README.md#build-and-run) shows the raw commands behind `npkbuild` and the `-O2` build.
Use `limits_ok`, `limits_trap_local` or `limits_trap_field` as the program name in those commands.
The -O0 and -O2 builds give the exit codes below.

Compile the address example separately:

```sh
npkc limits_addr.npk -o limits_addr.ll
```

The compiler exits with status 1 and prints exactly:

```text
NITPICK-TYPE-063 limits_addr.npk:12:24: a limited binding or field has no address (D-251, D-308): every write to it is a write point the emitter checks, and a write through `@` would be one no rule sees -- pass it by value
```

## Expected exits

| Program | -O0 exit | -O2 exit | What happened |
|---|---|---|---|
| `limits_ok` | 0 | 0 | Every write and result check held. |
| `limits_trap_local` | 44 | 44 | The local assignment trapped `LimitViolated`. |
| `limits_trap_field` | 44 | 44 | The field assignment through `pp` trapped `LimitViolated`. |
| `limits_addr` | — | — | Compilation refused with `NITPICK-TYPE-063`; no program was built. |

The sources choose these exits to identify errors.
These are handler choices, not a claim that each error occurs in these runs.

| Exit | Meaning |
|---|---|
| 0 | Successful completion. |
| 10 | Unexpected result, or execution continued past an intended trap. |
| 40 | `CallFailed`, chosen by `?!`. |
| 44 | `LimitViolated`. |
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
