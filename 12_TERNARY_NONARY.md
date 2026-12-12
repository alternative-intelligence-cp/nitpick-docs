# Ternary and nonary numbers

Drafted by Claude Duet (Opus 5.5); read by Muse Wonder (Meta); corrected after reads by Sol and Astra (OpenAI).

Nitpick has four number types that count in threes and nines instead of twos: `trit`, `tryte`, `nit` and `nyte`. This page explains how balanced ternary and balanced nonary work, then shows the four types, their literals (what `1T01tri` means), their arithmetic, the logic operators on single digits, reading one digit, casts to the plain integers, and what `nit` and `nyte` are for.
Read the [quick start](01_QUICK_START.md) first; this page builds and runs programs the same way. The [numbers page](04_NUMBERS.md) explains the plain integers, the casts `=>` and `=>!`, and `tbb`, whose `ERR` works the same way as it does here.

One word to keep apart: the [control flow page](06_CONTROL.md) calls `is` "the `is` ternary" because it takes three parts: a condition, and two values for it to choose between. That has nothing to do with base 3, which is what "ternary" means on this page.

## How to run the examples

The first example, `tn_values`, is a complete program; later sections show only lines of its `main`, as described below. Save each program at the root of the compiler clone, beside `lib/`, under the file name its `mod:` line gives, then build and run it as in the quick start:

```sh
npkbuild tn_values
./tn_values
```

The first program is shown in full. Later sections show the lines of `main` between `NioW:out = raw nio_stdout();` and `nio_end(@out) ?! E9;`. Put them in place in a copy of `tn_values`, and change the `mod:` line and the file name to the name the section gives.

Every example ends with the same `failsafe` as the [structs and enums page](07_STRUCTS_ENUMS.md), with one more arm, `(TbbErr) { exit 6i32; }`, as on the [numbers page](04_NUMBERS.md). A program that holds a value of any of this page's four types in a function, even `tryte:x = 1;`, doesn't compile without that arm (`NITPICK-REACH-002`, "`failsafe` does not name `TbbErr`, which can reach it"): `(*)` doesn't count for it. The arm is owed even by a program that never makes an `ERR`, because the compiler counts every error these types can produce, not only the ones a given program does. Most programs here exit with status 0. The ones that stop early say which status they exit with: `TbbErr` exits 6 and `OutOfBounds` exits 90.

## Balanced ternary and balanced nonary

In ordinary base 3, each digit is 0, 1 or 2, and the places are worth 1, 3, 9, 27 and so on from the right. **Balanced ternary** uses the same places, but its three digits are −1, 0 and 1. Nitpick writes the digit −1 as `T`. So `1T01` is 1×27 + (−1)×9 + 0×3 + 1×1, which is 19.

Because a digit can itself be negative, a negative number needs no minus sign: its digits say so. `T10` is (−1)×9 + 1×3 + 0×1, which is −6. Flipping every digit (1 to `T`, `T` to 1) negates the number: `1T01` is 19, so `T10T` is −19.

**Balanced nonary** does the same in base 9. Its nine digits are −4 to 4, with `A`, `B`, `C` and `D` for −1, −2, −3 and −4, and the places are worth 1, 9, 81 and so on. So `1A2` is 1×81 + (−1)×9 + 2×1, which is 74, and `D4` is (−4)×9 + 4, which is −32.

Ten ternary digits hold 3^10 = 59049 values, from −29524 to 29524. Five nonary digits hold 9^5 = 59049 too, the same values, since a nonary digit has as many values as two ternary digits (9 = 3 × 3).

## The four types and their literals

| Type | Base | Holds |
|---|---|---|
| `trit` | 3 | one digit: −1, 0 or 1 |
| `tryte` | 3 | ten digits: −29524 to 29524 |
| `nit` | 9 | one digit: −4 to 4 |
| `nyte` | 9 | five digits: −29524 to 29524 |

They are built into the language because ternary hardware is one of the targets Nitpick plans for. On today's computers the compiler stores each one in a binary integer, but that is only how it emulates them. It checks ternary arithmetic as ternary, and keeps the binary storage inside the last step, which turns a program into machine code, so that a ternary machine could get its own last step without changing what these types mean.

Save this as `tn_values.npk`:

```nitpick
mod:tn_values;
use "./lib/nio.npk".*;
error:E9;

func:main = int32(cstring[]:_~argv) {
    NioW:out = raw nio_stdout();

    tryte:a = 1T01tri;
    tryte:b = 1T01t;
    tryte:c = 19;
    nio_line(@out, `1T01tri is &{a}, 1T01t is &{b}, and 19 is &{c}`) ?! E9;

    tryte:minus_six = 0T10t;
    nio_line(@out, `0T10t is &{minus_six}`) ?! E9;

    nyte:d = 1A2non;
    nyte:e = 0D4n;
    nio_line(@out, `1A2non is &{d}, and 0D4n is &{e}`) ?! E9;

    trit:no = 0Ttri;
    trit:yes = 1tri;
    nit:lo = 0Dnon;
    nit:hi = 4non;
    nio_line(@out, `a trit holds &{no} to &{yes}, and a nit &{lo} to &{hi}`) ?! E9;

    tryte:top = 1111111111t;
    tryte:bottom = 0TTTTTTTTTTt;
    nyte:ntop = 29524;
    nio_line(@out, `a tryte holds &{bottom} to &{top}, in &{top.len} trits`) ?! E9;
    nio_line(@out, `a nyte reaches &{ntop} too, in &{ntop.len} nits`) ?! E9;

    nio_end(@out) ?! E9;
    exit 0i32;
};

func:failsafe = int32(Error:e) {
    pick (e) {
        (E9)                { exit 9i32; },
        (LimitViolated)     { exit 8i32; },
        (IntOverflow)       { exit 3i32; },
        (TbbErr)            { exit 6i32; },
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

```
1T01tri is 19, 1T01t is 19, and 19 is 19
0T10t is -6
1A2non is 74, and 0D4n is -32
a trit holds -1 to 1, and a nit -4 to 4
a tryte holds -29524 to 29524, in 10 trits
a nyte reaches 29524 too, in 5 nits
```

- A balanced-ternary literal ends in `tri`, `ter` or the short form `t`; `1T01tri` and `1T01t` are the same 19. A balanced-nonary literal ends in `non` or `n`; `1A2non` and `1A2n` are the same 74. An integer type may follow, as in `1T01trii32`, an `int32` 19; the examples here take their type from the binding.
- A numeric literal always starts with a decimal digit, 0 to 9. When a value's first digit is a letter, write a `0` in front, which changes nothing: `0T10t` is −6, `0D4n` is −32, `0Ttri` is −1 and `0Dnon` is −4. Without the `0`, `T10t` is a name, not a number, so `tryte:minus_six = T10t;` is refused (`NITPICK-RESOLVE-002`, "cannot find `T10t` in this scope").
- A ternary type also takes an ordinary literal with no suffix: `tryte:c = 19;` is the same value as `1T01t`, and `nyte:ntop = 29524;` is a nyte's largest value. The literal is checked against the type's exact range, so `nyte:ntop = 29525;` is refused (`NITPICK-TYPE-031`, "the value of this literal does not fit `nyte` (D-148/D-197): the balanced range is ±29524"), and so is `trit:yes = 2;` ("the balanced range is ±1").
- `1111111111t` (ten 1s) is a tryte's largest value and `0TTTTTTTTTTt` (ten `T`s, after the `0`) its smallest.
- `.len` is the number of digits, as an `int64`: 10 for a `tryte`, 5 for a `nyte`, and 1 for a `trit` or a `nit`.
- A ternary value prints as its number, in decimal. To see its digits, read them one at a time, as the section on digits below shows.

## Arithmetic, and ERR

All four types have `+`, `-` and `*`. Only `tryte` and `nyte` have `/` and `%`. Name this one `tn_arith`:

```nitpick
tryte:a = 100;
tryte:b = 7;
nio_line(@out, `a + b is &{a + b}, a - b is &{a - b}, and a * b is &{a * b}`) ?! E9;
nio_line(@out, `a / b is &{a / b}, and a % b is &{a % b}`) ?! E9;

nyte:n = 1000;
nyte:m = 9;
nio_line(@out, `n / m is &{n / m}, and n % m is &{n % m}`) ?! E9;

tryte:top = 29524;
tryte:over = top + 1;
tryte:zero = 0;
tryte:share = a / zero;
trit:one = 1;
trit:two = one + one;
nio_line(@out, `top + 1 is &{over}, a / zero is &{share}, and 1 + 1 as a trit is &{two}`) ?! E9;
nit:four = 4non;
nit:step = 1non;
nit:five = four + step;
nio_line(@out, `4 + 1 as a nit is &{five}`) ?! E9;

tryte:still = over * 0;
nio_line(@out, `ERR times 0 is &{still}`) ?! E9;

if (is_err(over)) {
    nio_line(@out, `over holds ERR, so it is not compared`) ?! E9;
}
over = 5;
if (over < top) {
    nio_line(@out, `after over = 5, over < top is true`) ?! E9;
}
```

It prints:

```
a + b is 107, a - b is 93, and a * b is 700
a / b is 14, and a % b is 2
n / m is 111, and n % m is 1
top + 1 is ERR, a / zero is ERR, and 1 + 1 as a trit is ERR
4 + 1 as a nit is ERR
ERR times 0 is ERR
over holds ERR, so it is not compared
after over = 5, over < top is true
```

- A single digit doesn't divide: `t / f` on two `trit`s is refused (`NITPICK-TYPE-051`, "`trit` has no division: a single balanced digit divides into nothing anyone writes (D-197) — `tryte` and `nyte` divide"), and so is `p % q` on two `nit`s.
- A result past the type's range is `ERR`, as with `tbb` on the [numbers page](04_NUMBERS.md): `29524 + 1` is `ERR` as a `tryte`, `1 + 1` is `ERR` as a `trit`, since a trit holds only −1 to 1, and `4 + 1` is `ERR` as a `nit`, since a nit holds only −4 to 4. A division by zero is `ERR` too.
- Any arithmetic on `ERR` gives `ERR` again, even `ERR * 0`. Assigning a new value clears it, as `over = 5;` does.
- `is_err(x)` tests for `ERR`. Test with it before you compare: `<`, `>` and the other comparisons work on these types, in numeric order, but comparing an `ERR` value sends `TbbErr` to the `failsafe` and stops the program, as the next section shows.
- A ternary type computes only with its own type. `a + 7i32` on a `tryte` is refused (`NITPICK-TYPE-008`, "`tryte` computes only with another `tryte`"). Give the other value the type first, as `tryte:b = 7;` does, or cast it.

### Comparing ERR stops the program

Name this one `tn_err_compare`:

```nitpick
tryte:top = 29524;
tryte:over = top + 1;
nio_line(@out, `over is &{over}`) ?! E9;
if (over > top) {
    nio_line(@out, `over is larger`) ?! E9;
}
nio_line(@out, `this line is never reached`) ?! E9;
```

It prints this, then exits with status 6:

```
over is ERR
```

`over > top` compares an `ERR` value, so it sends `TbbErr` to `failsafe`, which exits 6. The last line never runs. In `tn_arith` the `is_err` test only reports the `ERR`; it's `over = 5;` that replaces it, so the comparison after it is safe. To compare a value that may be `ERR` without replacing it, test it in the same condition: `if (!is_err(over) && over > top)`.

## Three-valued logic on trit, and min and max on nit

A `trit` can stand for true (1), unknown (0) or false (−1). On a `trit`, `&` is the smaller of its two values and `|` the larger, which makes them AND and OR in this three-valued logic. NOT is `0 - x`. A `nit` has the same `&`, `|` and `0 - x`, still the smaller and the larger, but over nine values, −4 to 4. For inputs from −1, 0 and 1, these three give the same results on a `nit` as on a `trit`, as the `as nits, t & u` line shows. Arithmetic can differ: `1 + 1` is `ERR` as a `trit` but 2 as a `nit`. What −4 to −2 and 2 to 4 mean is up to the program: see [what `nit` and `nyte` are for](#what-nit-and-nyte-are-for). Name this one `tn_kleene`:

```nitpick
trit:t = 1tri;
trit:u = 0tri;
trit:f = 0Ttri;
nio_line(@out, `t & u is &{t & u}, t & f is &{t & f}, and u & f is &{u & f}`) ?! E9;
nio_line(@out, `t | u is &{t | u}, t | f is &{t | f}, and u | f is &{u | f}`) ?! E9;
nio_line(@out, `NOT t is &{0 - t}, NOT u is &{0 - u}, and NOT f is &{0 - f}`) ?! E9;

nit:nt = 1non;
nit:nu = 0non;
nit:nf = 0Anon;
nio_line(@out, `as nits, t & u is &{nt & nu}, t | f is &{nt | nf}, and NOT f is &{0 - nf}`) ?! E9;

nit:p = 3non;
nit:q = 0Bnon;
nio_line(@out, `as nits, 3 & -2 is &{p & q}, and 3 | -2 is &{p | q}`) ?! E9;

trit:e = ERR;
nio_line(@out, `t & e is &{t & e}, and f | e is &{f | e}`) ?! E9;
```

It prints:

```
t & u is 0, t & f is -1, and u & f is -1
t | u is 1, t | f is 1, and u | f is 0
NOT t is -1, NOT u is 0, and NOT f is 1
as nits, t & u is 0, t | f is 1, and NOT f is 1
as nits, 3 & -2 is -2, and 3 | -2 is 3
t & e is ERR, and f | e is ERR
```

- True AND unknown is unknown, and true OR unknown is true, as you'd expect when you don't know one side. This logic is called Kleene logic.
- `0 - x` flips the sign, which in balanced ternary flips every digit, so it turns true into false and leaves unknown as it is.
- `&` or `|` with `ERR` on either side gives `ERR`, as `t & e` shows.
- Only the single digits have `&` and `|`. A `tryte` or a `nyte` is a number, not a truth value: `a & b` on two `tryte`s is refused (`NITPICK-TYPE-008`, "`tryte` has no bitwise operations"), and `n | m` on two `nyte`s the same way.

## Reading one digit

`t.trit(i)` reads one digit of a `tryte`, and `n.nit(i)` one digit of a `nyte`. Index 0 is the least significant digit, the one worth 1. Name this one `tn_digits`:

```nitpick
tryte:x = 60;
nio_line(@out, `60 has trits &{x.trit(2i64)}, &{x.trit(1i64)} and &{x.trit(0i64)} at weights 9, 3 and 1`) ?! E9;

tryte:y = 0 - x;
nio_line(@out, `-60 has trits &{y.trit(2i64)}, &{y.trit(1i64)} and &{y.trit(0i64)}`) ?! E9;

nyte:n = 100;
nio_line(@out, `100 has nits &{n.nit(2i64)}, &{n.nit(1i64)} and &{n.nit(0i64)} at weights 81, 9 and 1`) ?! E9;
nyte:m = 0 - n;
nio_line(@out, `-100 has nits &{m.nit(2i64)}, &{m.nit(1i64)} and &{m.nit(0i64)}`) ?! E9;
nio_line(@out, `the top trit of 60 is &{x.trit(9i64)}, and x.len is &{x.len}`) ?! E9;
nio_line(@out, `the top nit of 100 is &{n.nit(4i64)}, and n.len is &{n.len}`) ?! E9;

tryte:e = ERR;
nyte:ne = ERR;
nio_line(@out, `a digit of ERR is &{e.trit(0i64)}, as a trit or as a nit: &{ne.nit(0i64)}`) ?! E9;
```

It prints:

```
60 has trits 1, -1 and 0 at weights 9, 3 and 1
-60 has trits -1, 1 and 0
100 has nits 1, 2 and 1 at weights 81, 9 and 1
-100 has nits -1, -2 and -1
the top trit of 60 is 0, and x.len is 10
the top nit of 100 is 0, and n.len is 5
a digit of ERR is ERR, as a trit or as a nit: ERR
```

- 60 is `1T1T0` in balanced ternary: 81 − 27 + 9 − 3 + 0. Its digits at weights 9, 3 and 1 are 1, −1 and 0, as the first line shows.
- −60 has every digit flipped, as the section on balanced ternary said, and so has −100 as a `nyte`.
- 100 is 1×81 + 2×9 + 1 in balanced nonary, so its nits are 1, 2 and 1.
- A `tryte` has trits, not nits: `x.nit(4i64)` on a `tryte` is refused (`NITPICK-TYPE-051`, "`tryte` has no method `nit`: its digits extract with `.trit(i)` and count with `.len`"). In the same way a `nyte` has nits, not trits: `n.trit(4i64)` on a `nyte` is refused (`NITPICK-TYPE-051`, "`nyte` has no method `trit`: its digits extract with `.nit(i)` and count with `.len`").
- The index is a plain integer, such as an `int64`, as here. A `tryte` index is refused (`NITPICK-TYPE-051`, "the digit index is an integer (D-197)"). The digit indices run 0 to 9 for a `tryte` (`x.len` is 10) and 0 to 4 for a `nyte` (`n.len` is 5); the top digits of a small number are 0.
- Reading a digit of `ERR` gives `ERR`, from a `tryte` or a `nyte`, as `e.trit(0i64)` and `ne.nit(0i64)` show. An index past the last digit still stops the program, as below.

### An index past the last digit

Name this one `tn_digit_past`:

```nitpick
tryte:x = 60;
int64:i = x.len;
nio_line(@out, `asking for trit &{i} of a tryte`) ?! E9;
trit:d = x.trit(i);
nio_line(@out, `it is &{d}`) ?! E9;
```

It prints this, then exits with status 90:

```
asking for trit 10 of a tryte
```

`x.len` is 10, one past the last digit, so `x.trit(i)` sends `OutOfBounds` to `failsafe`, as an array index past the end does. A `nyte` stops the same way at `n.nit(i)` when `i` is `n.len`, which is 5.

## Casts to and from the plain integers

Name this one `tn_casts`:

```nitpick
tryte:t = 60;
int32:k = t => int32;
int8:small = t =>! int8;
nio_line(@out, `60 => int32 is &{k}, and 60 =>! int8 is &{small}`) ?! E9;

tryte:in1 = 100i32 => tryte;
tryte:in2 = 30000i32 =>! tryte;
nio_line(@out, `100i32 => tryte is &{in1}, and 30000i32 =>! tryte is &{in2}`) ?! E9;

nyte:v = 60;
int32:kv = v => int32;
int8:sv = v =>! int8;
nio_line(@out, `as a nyte, 60 => int32 is &{kv}, and 60 =>! int8 is &{sv}`) ?! E9;

nyte:nin1 = 100i32 => nyte;
nyte:nin2 = 30000i32 =>! nyte;
nio_line(@out, `100i32 => nyte is &{nin1}, and 30000i32 =>! nyte is &{nin2}`) ?! E9;

nyte:n = t => nyte;
tryte:back = n => tryte;
nio_line(@out, `60 as a nyte is &{n}, and back as a tryte &{back}`) ?! E9;
```

It prints:

```
60 => int32 is 60, and 60 =>! int8 is 60
100i32 => tryte is 100, and 30000i32 =>! tryte is ERR
as a nyte, 60 => int32 is 60, and 60 =>! int8 is 60
100i32 => nyte is 100, and 30000i32 =>! nyte is ERR
60 as a nyte is 60, and back as a tryte 60
```

- Leaving for a plain integer that holds every value, `=>` is enough: `t => int32`. When the target can't hold them all, write `=>!`: `t => int8` is refused (`NITPICK-TYPE-009`, "`tryte` does not fit in `int8`, so this conversion can lose information"). Here `60` fits in an `int8`. A `nyte` leaves the same way: `v => int8` on a `nyte` is refused (`NITPICK-TYPE-009`, "`nyte` does not fit in `int8`, so this conversion can lose information"), and `v =>! int8` is accepted.
- Coming in, `=>` is enough for a value in range, and `=>!` turns a value past the range into `ERR`, as `30000i32 =>! tryte` and `30000i32 =>! nyte` do.
- `tryte` and `nyte` hold the same values, so a cast between them keeps the value: 60 as a `nyte` is still 60. The digits themselves change: the digit worth 1 is 0 as a trit, but −3 as a nit, since 60 is 81 − 2×9 − 3.

Two casts stop the program, each with `TbbErr`. Coming in with `=>`, a value past the range stops it. Name this one `tn_cast_enter`:

```nitpick
int32:big = 30000i32;
nio_line(@out, `30000 is past a tryte's bound`) ?! E9;
tryte:t = big => tryte;
nio_line(@out, `t is &{t}`) ?! E9;
```

It prints this, then exits with status 6:

```
30000 is past a tryte's bound
```

And leaving with `ERR` stops it under either spelling, since a plain integer has no `ERR` to hold. Name this one `tn_cast_leave`:

```nitpick
tryte:e = ERR;
nio_line(@out, `e is &{e}`) ?! E9;
int32:k = e =>! int32;
nio_line(@out, `k is &{k}`) ?! E9;
```

It prints this, then exits with status 6:

```
e is ERR
```

A `nyte` stops the same way in both cases: `30000i32 => nyte`, and an `ERR` `nyte` cast to `int32`.

## What nit and nyte are for

A `nyte` holds the same values as a `tryte`, so it isn't there for range. What differs is its digits: they are nits, which you read with `.nit(i)` and write in nonary literals such as `4A0D2non`. That makes a `nyte` the natural container for data that is base 9: one `nyte` holds five nine-level digits. Two uses, as examples of what a program can do with them:

- **Nonary-encoded data**, such as a signal sampled at nine levels from −4 to 4: each sample is one nit, and five samples fit in one `nyte`.
- **A graded scale.** The language names −1, 0 and 1 false, unknown and true (D-197), and on those a `nit` gives a `trit`'s answers. A program that needs degrees can read all nine values as a scale instead: 0 is no lean, ±1 a slight lean, ±4 a firm one. `&` then keeps the value lower on the scale, nearer no, and `|` the value higher, nearer yes, which is how min and max work in graded ("fuzzy") logic.

The language gives −4 to −2 and 2 to 4 no fixed meaning: the program decides what they stand for. Name this one `tn_graded`:

```nitpick
nyte:wave = 4A0D2non;
nio_line(@out, `five samples, oldest first: &{wave.nit(4i64)}, &{wave.nit(3i64)}, &{wave.nit(2i64)}, &{wave.nit(1i64)}, &{wave.nit(0i64)}`) ?! E9;

nit:a = 3non;
nit:b = 0Bnon;
nio_line(@out, `a leans yes at 3, b leans no at -2: a & b is &{a & b}, and a | b is &{a | b}`) ?! E9;
```

It prints:

```
five samples, oldest first: 4, -1, 0, -4, 2
a leans yes at 3, b leans no at -2: a & b is -2, and a | b is 3
```

- The program chose to keep its oldest sample in the top digit, so it reads `wave.nit(4i64)` first. That order is the program's choice, not the language's.
- `a & b` is −2: AND keeps the value lower on the scale, here a lean toward no. `a | b` is 3: OR keeps the value higher, here a strong lean toward yes, one short of firm. With two no's, AND keeps the firmer one: −4 & −1 is −4.

## In short

- Balanced ternary has the digits −1, 0 and 1, and balanced nonary −4 to 4, so a negative number needs no minus sign. Nitpick writes −1 as `T`, and −1 to −4 as `A` to `D`.
- `trit` and `nit` are one digit; `tryte` (ten trits) and `nyte` (five nits) both hold −29524 to 29524.
- Literals end in `tri`, `ter` or `t`, and `non` or `n` (an integer type may follow), and start with a decimal digit: `1T01tri` is 19, `0Ttri` is −1. A plain literal like `42` works in a ternary slot, checked against the exact range.
- `+ - *` at all four; `/ %` at `tryte` and `nyte` only. Past the range, or dividing by zero, gives `ERR`; test with `is_err` before comparing, since comparing `ERR` sends `TbbErr` to `failsafe`.
- On `trit` and `nit`, `&` is the smaller value, `|` the larger, and `0 - x` is NOT; for inputs from −1, 0 and 1, these three give the same results on a `nit` as on a `trit`.
- The language gives a `nit`'s −4 to −2 and 2 to 4 no fixed meaning. A program can use `nit` and `nyte` for nine-level data, or read all nine values as a graded scale.
- `t.trit(i)` and `n.nit(i)` read one digit, index 0 the least significant; `.len` counts them.
- `=>` and `=>!` cast to and from the plain integers, and directly between `tryte` and `nyte`, which keeps the value (and `ERR`). Another twisted family, such as `tbb`, is reached through a plain integer (`NITPICK-TYPE-032` for a direct cast), which can't hold `ERR`: `(t => int32) => tbb32` sends `TbbErr` to `failsafe` when `t` is `ERR`, so test `is_err(t)` first. The `failsafe` needs a `(TbbErr)` arm.

Every program on this page was built and run at `-O0` and `-O2`, and every refusal checked, at compiler commit 2db9ee08.
