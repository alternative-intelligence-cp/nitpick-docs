# Errors and failsafe

Drafted by Claude Duet (Opus 5.5); read by Muse Wonder (Meta); corrected after reads by Sol and Astra (OpenAI).

This page covers what happens when something goes wrong: functions that can fail and the `Result` they return, the ways to use one (`?|`, `?!`, `raw`, `relay`), setting one aside on purpose (`drop`, `discard`), declaring your own errors, the `failsafe` function every program has, and how `defer` behaves when a program stops.
Read the [quick start](01_QUICK_START.md) first; this page builds and runs programs the same way.

## How to run the examples

The first example is a complete program, and the later ones are pieces to put into a copy of it, as described below. Save each program at the root of the compiler clone, beside `lib/`, under the file name its `mod:` line gives, then build and run it as in the quick start:

```sh
npkbuild err_result
./err_result
echo $?
```

The first program is shown in full. The later sections show the functions they add, which go where the first program has `half` and `twice`, and the lines between `NioW:out = raw nio_stdout();` and `nio_end(@out) ?! E9;`. Each section says which of `half` and `twice` it keeps, because its lines call them; remove the other. Put both in place in a copy of the first program, and change the `mod:` line and the file name to the section's name.

Every example declares the same three errors, `E9`, `EOdd` and `ENeg`, and ends with the same `failsafe`. Each error that matters here exits with its own status, which `echo $?` prints right after a run, so you can see which one fired: `EOdd` exits 20, `ENeg` 21, `E9` 9 and `OutOfBounds` 90.

## A function that can fail

Save this as `err_result.npk`:

```nitpick
mod:err_result;
use "./lib/nio.npk".*;
error:E9;
error:EOdd;
error:ENeg;

func:half = int32(int32:x) {
    if (x % 2i32 != 0i32) { fail EOdd; }
    pass x / 2i32;
};
func:twice = int32(int32:x) never fails {
    pass x * 2i32;
};

func:main = int32(cstring[]:_~argv) {
    NioW:out = raw nio_stdout();

    int32:a = half(10i32) ?| 0i32;
    int32:b = half(7i32) ?| 0i32;
    nio_line(@out, `half of 10 is &{a}`) ?! E9;
    nio_line(@out, `half of 7 failed, so the fallback is &{b}`) ?! E9;

    int32:c = raw twice(21i32);
    nio_line(@out, `twice 21 is &{c}`) ?! E9;

    nio_end(@out) ?! E9;
    exit 0i32;
};

func:failsafe = int32(Error:e) {
    pick (e) {
        (E9)                { exit 9i32; },
        (EOdd)              { exit 20i32; },
        (ENeg)              { exit 21i32; },
        (IntOverflow)       { exit 3i32; },
        (DivByZero)         { exit 4i32; },
        (DivOverflow)       { exit 7i32; },
        (OutOfBounds)       { exit 90i32; },
        (DecreasesViolated) { exit 91i32; },
        (HeapOom)           { exit 92i32; },
        (HeapBadRequest)    { exit 93i32; },
        (Unreachable)       { exit 94i32; },
        (WildLeak)          { exit 95i32; },
        (StackExhausted)    { exit 96i32; },
        (MachineFault)      { exit 97i32; },
        (*)                 { exit 99i32; }
    }
    exit 99i32;
};
```

It prints:

```text
half of 10 is 5
half of 7 failed, so the fallback is 0
twice 21 is 42
```

and exits with status 0.

- `half` can fail. Its body says so with `fail EOdd;` on odd input, and `pass` gives the answer otherwise. A function like this returns a `Result`: either its value or an error. The caller has to say what to do with both.
- `twice` is declared `never fails`. The compiler checks that claim: a `never fails` function that contains `fail` is refused (`NITPICK-TYPE-037`).
- `half(7i32) ?| 0i32` means "the value, or `0` if it failed". The fallback has the value's type.
- `raw twice(21i32)` takes the value of a call that can't fail. `raw` is allowed only on a `never fails` function; on `half` it is refused (`NITPICK-TYPE-042`).
- Some built-in functions that can't fail, such as `mono_now()` or `int_to_string(…)`, return the plain value and no `Result`. You use them directly; `raw mono_now()` is refused (`NITPICK-TYPE-007`, "`raw` needs a `Result`").

## Stopping the program with `?!`

When a failure means the program can't go on, `?!` turns it into a stop with a name you choose. Name this one `err_unwrap`; it keeps `half`:

```nitpick
int32:a = half(8i32) ?! EOdd;
nio_line(@out, `half of 8 is &{a}`) ?! E9;
nio_line(@out, "now half of 7") ?! E9;
int32:b = half(7i32) ?! EOdd;
nio_line(@out, `half of 7 is &{b}`) ?! E9;
```

It prints:

```text
half of 8 is 4
now half of 7
```

and exits with status 20. `half(8i32)` works, so `?!` gives its value. `half(7i32)` fails, so `?! EOdd` sends the error `EOdd` to `failsafe`, whose `(EOdd)` arm exits 20. The last line never runs. This is called a trap: the program stops at that point and `failsafe` decides the exit status.

Every `nio_line(…) ?! E9` on this page works the same way: if `nio_line` ever returned an error, the program would stop with `E9`.

## Stopping the program yourself with `!!!`

`?!` stops the program when a call fails. Sometimes there is no failing call: your own check finds that the program can't go on. `!!! ENeg;` sends the error you name straight to `failsafe`, the same way `?!` does. Name this one `err_bang`; it keeps neither `half` nor `twice`:

```nitpick
int32[3]:ages = [30i32, 7i32, -2i32];
for (int32:n in ages) {
    if (n < 0i32) { !!! ENeg; }
    nio_line(@out, `age &{n} is fine`) ?! E9;
}
nio_line(@out, "every age is fine") ?! E9;
```

It prints:

```text
age 30 is fine
age 7 is fine
```

and exits with status 21. The first two ages pass the check. At `-2` the check fails, so `!!! ENeg;` sends `ENeg` to `failsafe`, whose `(ENeg)` arm exits 21, and the last line never runs. It is a trap like `?!`.

Use `?!` when the failure comes back from a call as a `Result`. Use `!!!` when your own code decides to stop and there is no `Result` to look at. Inside a function that can fail, `fail` hands an error to the caller instead, which can deal with it; `!!!` never returns to anyone.

## Passing a failure up with `relay`

A function that can fail can hand a failure from a call straight up to its own caller with `relay`. Name this one `err_relay`; it keeps `half` and adds these functions:

```nitpick
func:quarter = int32(int32:x) {
    int32:h = relay half(x);
    int32:q = relay half(h);
    pass q;
};
func:check = NIL(int32:x) {
    if (x < 0i32) { fail ENeg; }
    pass NIL;
};
func:check_both = NIL(int32:x) {
    relay check(x);
    relay check(x - 5i32);
    pass NIL;
};
```

and its `main` runs:

```nitpick
int32:a = quarter(12i32) ?| -1i32;
nio_line(@out, `quarter of 12 is &{a}`) ?! E9;

Result<int32>:r = quarter(6i32);
if (r.is_error) {
    pick (r.err) {
        (EOdd) { nio_line(@out, "quarter of 6 failed with EOdd") ?! E9; },
        (*)    { nio_line(@out, "quarter of 6 failed with something else") ?! E9; }
    }
}
int32:c = quarter(-4i32) ?| 99i32;
nio_line(@out, `quarter of -4 is &{c}`) ?! E9;

check_both(3i32) ?| NIL;
nio_line(@out, "check_both 3: done") ?! E9;
```

It prints:

```text
quarter of 12 is 3
quarter of 6 failed with EOdd
quarter of -4 is -1
check_both 3: done
```

and exits with status 0.

- `relay half(x)` is the value if `half` worked. If it failed, `quarter` stops there and returns that same error to whoever called `quarter`.
- `relay check(x);` on its own line does the same for a call that returns no value. `check_both(3i32)` fails at the second check (`-2` is negative), and `main` lets it go with `?| NIL`.
- A `Result` can also be kept and looked at: `r.is_error` says whether it failed, and `pick (r.err)` chooses by which error it was. A `pick` over an error needs a `(*)` arm for the rest. Read `r.err` only where `r.is_error` has been tested, as here: an unguarded `pick (r.err)` is refused (`NITPICK-TAINT-001`), and so is `raw r` (`NITPICK-TYPE-042`).
- Only an `if` or a `pick` counts as that test, not `&&` or `||`: `if (r.is_error && r.err == EOdd)` is refused (`NITPICK-TAINT-001`). Nest the tests instead: `if (r.is_error) { if (r.err != EOdd) { … } } else { … }`.
- `relay` needs an enclosing function that can fail. In `main` and in `failsafe` it is refused (`NITPICK-TYPE-010`); handle the error there with `?|`, `?!` or a `pick`.

## Setting a result aside on purpose

The compiler never lets a result disappear without a word. A call on its own line, like `check(5i32);`, is refused (`NITPICK-TYPE-039`). Keeping it in a binding, as in `Result<int32>:r = half(4i32);`, counts as using it, even if `r` is never read. Name this one `err_ignore`; it keeps `half` and `twice`, and adds `check` from `err_relay` and:

```nitpick
func:note = NIL(NioW->:w, string:s) never fails {
    nio_line(w, s) ?| NIL;
    pass NIL;
};
```

and its `main` runs:

```nitpick
drop note(@out, "note: drop runs a never-fails call for its effect");

check(5i32) ?| NIL;
check(-5i32) ?| NIL;
nio_line(@out, "check(-5) failed, and ?| NIL let it go") ?! E9;

discard(raw twice(4i32));
discard(half(9i32) ?| 0i32);
nio_line(@out, "both values discarded") ?! E9;
```

It prints:

```text
note: drop runs a never-fails call for its effect
check(-5) failed, and ?| NIL let it go
both values discarded
```

and exits with status 0. A call standing alone as a statement has four spellings:

| statement | when |
|---|---|
| `drop f();` | `f` is `never fails` and returns no value: run it for its effect |
| `f() ?\| NIL;` | `f` can fail and returns no value: a failure is let go |
| `f() ?! E;` | `f` can fail and returns no value: a failure stops the program as `E` |
| `relay f();` | inside a function that can fail, and `f` returns no value: a failure goes to the caller |

- Outside `async` code, `drop` is allowed only on a `never fails` function. `drop check(5i32);` is refused (`NITPICK-TYPE-042`).
- To throw away a value, wrap the expression that gives it in `discard(…)`: `discard(raw twice(4i32))` for a call that can't fail, `discard(half(9i32) ?| 0i32)` for one that can.

## Declaring your own errors

An error is a name declared at module scope:

```nitpick
error:EOdd;
```

That is all a declaration needs. `fail EOdd;` returns it from a function, and `?! EOdd` stops the program with it. Use a name that says what went wrong, and declare one per kind of failure you want to tell apart. Compiler messages print it with its module's name in front, such as `err_result.EOdd`.

## `failsafe`

Every program has exactly one `failsafe` function, and every trap ends there, except one inside `failsafe` itself, as below. It takes the error, `pick`s on it with a `pick` that always runs (one inside an `if` is `NITPICK-REACH-001`), and exits with a positive status. The compiler checks three things:

- **Every error that can reach it is named.** The compiler works out which errors this program can stop with: every error at a `fail`, `?!`, `??!` or `!!!`, the errors of the operations the program uses (overflow, division by zero, an index past the end, …), the errors the libraries it imports can raise, and six that every program can meet: `Unreachable`, `HeapOom`, `HeapBadRequest`, `WildLeak`, `StackExhausted` and `MachineFault`. The count covers code that nothing calls, too. Leave one out and the program is refused, `NITPICK-REACH-002`, with one line per missing name, such as "`failsafe` does not name `err_result.EOdd`, which can reach it". Add an arm for each name it lists; one arm can name several, as in `(EOdd, ENeg) { exit 20i32; }`. Naming an error that can't reach it is fine.
- **The `pick` also has a `(*)` arm**, because a `pick` must cover every value (`NITPICK-PICK-003` without it). `(*)` doesn't count as naming anything: an error that can reach `failsafe` still needs its own arm.
- **The exit status is positive.** 0 means success to the operating system, so a `failsafe` whose exit status is written as 0 or less is refused (`NITPICK-REACH-004`). The shell's `echo $?` sees only the low byte of the status, so keep it between 1 and 255: `exit 256i32;` shows as 0. A status that is worked out while the program runs is checked then: if it is 0 or less, the program exits with status 70. So does a trap inside `failsafe` itself, such as a failing `?!` there: `failsafe` doesn't run again. A program with no `failsafe` is refused too (`NITPICK-REACH-003`).

The point of the first rule is that a new way to fail can't slip in quietly: add a `fail ENew;` anywhere, and the program doesn't build until `failsafe` says what to do about `ENew`.

**What `failsafe` is for.** The examples on this page only exit with a status that tells you which error happened. That's a fine use for a small program, but it isn't the main one. In the programs Nitpick is aimed at, `failsafe` is where a controlled shutdown happens: a robot arm parks and its gripper lets go safely, a motor stops, a valve closes, and only then does the program exit. A trap can come when the program is already in a bad state, so `failsafe` can't count on everything it could use a moment earlier. The guidance is to set up whatever the shutdown needs, such as memory, before anything goes wrong. A full example of that is beyond this page.

## `defer`, and what a trap skips

A `defer` block runs when the block it is written in ends, whichever way it ends: at its closing brace, by `pass`, or by `exit`, which runs the pending `defer` blocks before the program ends. Written at the top of a function, as here, it runs when the function returns. Name this one `err_defer`; it keeps `half` and adds:

```nitpick
func:work = int32(NioW->:w, int32:x) {
    defer { nio_line(w, "  cleanup") ?! E9; }
    nio_line(w, `  working on &{x}`) ?! E9;
    if (x > 9i32) { pass 0i32; }
    int32:h = relay half(x);
    pass h;
};
```

and its `main` runs:

```nitpick
nio_line(@out, "work(4)") ?! E9;
int32:a = work(@out, 4i32) ?| -1i32;
nio_line(@out, `result &{a}`) ?! E9;
nio_line(@out, "work(20)") ?! E9;
int32:b = work(@out, 20i32) ?| -1i32;
nio_line(@out, `result &{b}`) ?! E9;
nio_line(@out, "work(7)") ?! E9;
int32:c = work(@out, 7i32) ?| -1i32;
nio_line(@out, `result &{c}`) ?! E9;
```

It prints:

```text
work(4)
  working on 4
  cleanup
result 2
work(20)
  working on 20
  cleanup
result 0
work(7)
  working on 7
  cleanup
result -1
```

and exits with status 0. The cleanup runs on the normal return (`4`), on the early `pass 0i32` (`20`), and when `relay` returns the failure (`7`).

A trap is different: the program stops where it is, and no `defer` runs. Name this one `err_defer_trap`; it keeps `half` and adds:

```nitpick
func:work_or_stop = int32(NioW->:w, int32:x) {
    defer { nio_line(w, "  cleanup") ?! E9; }
    nio_line(w, `  working on &{x}`) ?! E9;
    int32:h = half(x) ?! EOdd;
    pass h;
};
```

and its `main` runs:

```nitpick
nio_line(@out, "work_or_stop(7)") ?! E9;
int32:a = work_or_stop(@out, 7i32) ?| -1i32;
nio_line(@out, `result &{a}`) ?! E9;
```

It prints:

```text
work_or_stop(7)
  working on 7
```

and exits with status 20. `?! EOdd` stops the program inside `work_or_stop`, so `cleanup` never prints, and nor does anything after it in `main`. The lines already written stay on the screen, because standard output is written a line at a time.

Inside a `defer` body you can't `relay` or `fail` (`NITPICK-TYPE-040`): the function is already on its way out. Handle a call that can fail there with `?!` or `?| NIL`, as `work` does.

## Traps the language raises

Some operations stop the program by themselves when they can't give a right answer. Name this one `err_index_trap`; it keeps neither `half` nor `twice`:

```nitpick
int32[3]:a = [10i32, 20i32, 30i32];
int64:i = 0i64;
while (i < 4i64) decreases 4i64 - i {
    nio_line(@out, `a[&{i}] is &{a[i]}`) ?! E9;
    i = i + 1i64;
}
```

It prints:

```text
a[0] is 10
a[1] is 20
a[2] is 30
```

and exits with status 90. `decreases 4i64 - i` is the loop's promise that `4i64 - i` gets smaller on every trip, so the loop must end; the [control flow page](06_CONTROL.md) explains it. The array has three elements, so `a[3]` stops the program with `OutOfBounds`. Overflow (`IntOverflow`) and division by zero (`DivByZero`) work the same way when the values are known only as the program runs; with constants of 64 bits or narrower, such as `1i32 / 0i32`, the program is refused when it's compiled. The [numbers page](04_NUMBERS.md) shows both. These are traps like `?!`: no `defer` runs, and `failsafe` picks the status.

## In short

- A function that can fail returns a `Result`; one declared `never fails` never returns an error, and the compiler checks it. It can still stop the program with a trap, such as a `?!` inside it.
- Use a result with `?|` (a fallback), `?!` (stop the program as a named error), `relay` (hand it to your caller), or `raw` (only on `never fails`).
- A result never vanishes silently: set one aside with `drop` (a `never fails` call with no value) or `?| NIL`, and throw away a value with `discard(…)` once it is out of its `Result`.
- `failsafe` names every error the program can stop with, has a `(*)` arm, and exits with a positive status.
- `defer` runs when its block ends, on every return and at `exit`, and never on a trap.

Every program on this page was built and run at `-O0` and `-O2`, and every refusal checked, at compiler commit 2db9ee08.
