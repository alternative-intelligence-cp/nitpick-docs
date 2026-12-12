# Numbers in Nitpick

Drafted by Claude Duet (Opus 5.5); read by Muse Wonder (Meta); corrected after a read by Sol (OpenAI).

This page walks through Nitpick's number types: which integer to pick, what happens on overflow, wide integers, floats, `frac`, `tfp`, the two casts `=>` and `=>!`, and the rounding you can rely on.
Read the [quick start](01_QUICK_START.md) first; this page builds and runs programs the same way.

## How to run the examples

The first example is a complete program; the later ones are lines of its `main`, as the next paragraph explains. Save each one at the root of the compiler clone, beside `lib/`, under the file name its `mod:` line gives (for a later example, the name its section gives), then build and run it as in the quick start:

```sh
npkbuild num_ints
./num_ints
```

The first program is shown in full. The later sections show only the lines between `NioW:out = raw nio_stdout();` and `nio_end(@out) ?! E9;`; put them in place of the first program's lines there, and change the `mod:` line and the file name to the section's name.
Some sections also add a declaration at module scope, and say so.

The `failsafe` function at the bottom names every error that can reach it. The ones that matter on this page exit with their own status, so you can see which one fired: `IntOverflow` exits 3, `DivByZero` 4, `CastRange` 5 and `TbbErr` 6. Type `echo $?` right after a run to see the status.

## Choosing an integer type

Save this as `num_ints.npk`:

```nitpick
mod:num_ints;
use "./lib/nio.npk".*;
error:E9;

func:main = int32(cstring[]:_~argv) {
    NioW:out = raw nio_stdout();

    int8:small = 100i8;
    uint8:byte = 200u8;
    int32:count = 70000i32;
    int64:big = 9000000000i64;
    uint64:top = (1u64 << 63u64) + 9u64;
    nio_line(@out, `small &{small}, byte &{byte}, count &{count}`) ?! E9;
    nio_line(@out, `big &{big}, top &{top}`) ?! E9;

    int64:total = (count => int64) + big;
    nio_line(@out, `total &{total}`) ?! E9;

    int32:a = -7i32;
    int32:b = 2i32;
    nio_line(@out, `-7 / 2 is &{a / b}, -7 % 2 is &{a % b}`) ?! E9;

    nio_end(@out) ?! E9;
    exit 0i32;
};

func:failsafe = int32(Error:e) {
    pick (e) {
        (E9)                { exit 9i32; },
        (IntOverflow)       { exit 3i32; },
        (DivByZero)         { exit 4i32; },
        (CastRange)         { exit 5i32; },
        (TbbErr)            { exit 6i32; },
        (DivOverflow)       { exit 7i32; },
        (ShiftRange)        { exit 8i32; },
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
small 100, byte 200, count 70000
big 9000000000, top 9223372036854775817
total 9000070000
-7 / 2 is -3, -7 % 2 is -1
```

and exits with status 0.

- The everyday signed types are `int8`, `int16`, `int32` and `int64`, and the unsigned ones `uint8` to `uint64`; wider ones are covered under "Wide integers" below. Pick one wide enough for every value the number can take; `int32` and `int64` are the usual choices for counts and sizes.
- On this page every integer literal names its type with a suffix: `100i8`, `200u8`, `9000000000i64`. A literal without one takes its type from where it's used, as in `int32:x = 5;`. A literal's digits must also fit a signed 64-bit number, so a larger value such as `top` above is built with arithmetic (`9223372036854775817u64` is refused, `NITPICK-LEX-004`). The minus sign isn't part of a literal, so `-128i8` is refused (`NITPICK-TYPE-031`): the digits `128` don't fit an `int8`. Write the smallest value as `-127i8 - 1i8`.
- Two values of different types never mix by themselves. `count + big` is refused (`NITPICK-TYPE-007`), so you write the widening cast `count => int64` and the addition happens in `int64`.
- A `uint64` prints its full value, also above the largest `int64`.
- Integer `/` rounds toward zero, so `-7 / 2` is `-3`. The remainder `%` takes the sign of the left operand, so `-7 % 2` is `-1`.

## Overflow stops the program

Name this one `num_trap`:

```nitpick
int8:level = 100i8;
level = level + 20i8;
nio_line(@out, `level is &{level}`) ?! E9;
level = level + 20i8;
nio_line(@out, `level is &{level}`) ?! E9;
```

It prints:

```text
level is 120
```

and exits with status 3: `100 + 20` fits in an `int8`, but `120 + 20` does not, so the second addition sends `IntOverflow` to `failsafe`. The last line never runs.
The same holds for `+`, `-`, `*` and `+=` at every integer width, signed and unsigned. Dividing by zero is a separate error, `DivByZero`. The divisor below is a variable. When the compiler can work out both operands, as in `10i32 / 0i32`, it refuses the division instead (`NITPICK-TYPE-004`):

```nitpick
int32:total = 10i32;
int32:parts = 0i32;
nio_line(@out, `dividing &{total} by &{parts}`) ?! E9;
int32:each = total / parts;
nio_line(@out, `each is &{each}`) ?! E9;
```

This one (`num_div_trap`) prints `dividing 10 by 0` and exits with status 4.

When the overflow is in constants at 64 bits or narrower, the compiler refuses the program instead of waiting for the run: `int8:x = 100i8 + 100i8;` is `NITPICK-TYPE-076`. A wider constant expression, such as `(1u128 << 127u128) * 2u128`, is still checked when it runs.

## When you want wrapping

Hashes, checksums and random-number generators want the low bits and nothing else. The wrapping operators `+%`, `-%` and `*%` (and `+%=`, `-%=`, `*%=`) give exactly that, and never stop the program. Name this one `num_wrap`:

```nitpick
uint8:x = 250u8;
uint8:zero = 0u8;
nio_line(@out, `250 +% 10 is &{x +% 10u8}`) ?! E9;
nio_line(@out, `0 -% 1 is &{zero -% 1u8}`) ?! E9;
nio_line(@out, `250 *% 2 is &{x *% 2u8}`) ?! E9;

uint32:seed = 1u32;
for (int32:i in 1i32..3i32) {
    seed = (seed *% 1103515245u32) +% 12345u32;
    nio_line(@out, `step &{i}: &{seed}`) ?! E9;
}
```

It prints:

```text
250 +% 10 is 4
0 -% 1 is 255
250 *% 2 is 244
step 1: 1103527590
step 2: 2524885223
step 3: 662824084
```

Of this page's types, only the plain integers have them. On a float, a `tbb`, a `frac` or a `tfp` they are refused with `NITPICK-TYPE-078`.

## When overflow should be a value: tbb

Sometimes a program should notice an overflow and carry on, rather than stop. The `tbb` types do this. There are six, `tbb8`, `tbb16`, `tbb32`, `tbb64`, `tbb128` and `tbb256`, and this page's examples use `tbb8`. Each keeps its most negative bit pattern as a marker called `ERR`, so `tbb8` holds `-127` to `127`. An overflow or a division by zero gives `ERR`, and any arithmetic on `ERR` gives `ERR` again. Name this one `num_tbb`:

```nitpick
tbb8:level = 100tbb8;
tbb8:up = level + 27tbb8;
tbb8:over = level + 28tbb8;
nio_line(@out, `100 + 27 is &{up}, 100 + 28 is &{over}`) ?! E9;
nio_line(@out, `is_err(over) is &{is_err(over)}`) ?! E9;

tbb8:still = over * 0tbb8;
nio_line(@out, `ERR * 0 is &{still}`) ?! E9;

tbb8:none = 0tbb8;
tbb8:share = level / none;
if (is_err(share)) {
    nio_line(@out, "100 / 0 gave ERR, so use a default") ?! E9;
    share = 1tbb8;
}
nio_line(@out, `share is &{share}`) ?! E9;
```

It prints:

```text
100 + 27 is 127, 100 + 28 is ERR
is_err(over) is true
ERR * 0 is ERR
100 / 0 gave ERR, so use a default
share is 1
```

- `is_err(x)` tells you whether `x` is `ERR` without stopping anything.
- A `tbb` compares with `==` and `!=` only; it has no `<` or `>` (`NITPICK-TYPE-008`).
- Comparing an `ERR` value sends `TbbErr` to `failsafe`. So test with `is_err` first, as above.
- Assigning a new value clears `ERR`, as `share = 1tbb8;` does.

Four more types, `trit`, `tryte`, `nit` and `nyte`, count in threes and nines instead of twos, and their `ERR` works the same way as a `tbb`'s. They have a page of their own: [ternary and nonary numbers](12_TERNARY_NONARY.md).

## Wide integers

When 64 bits are not enough, there are `int128`, `int256`, `int512`, `int1024`, `int2048` and `int4096`, and the same widths of `uint`. They behave like the smaller integers, including the overflow trap and division.
The standard library does not print them yet, so this example adds a small function that turns a `uint256` into decimal text. Add it at module scope, after `error:E9;`:

```nitpick
func:wide_text = string(uint256:n) {
    if (n == 0u256) { pass "0"; }
    string:s = "";
    uint256:rest = n;
    while (rest != 0u256) decreases rest {
        uint64:digit = (rest % 10u256) =>! uint64;
        s = `&{digit}&{s}`;
        rest = rest / 10u256;
    }
    pass s;
};
```

Then the body of `main` (`num_wide`):

```nitpick
uint128:f = 1u128;
for (uint32:i in 1u32..34u32) {
    f = f * (i => uint128);
}
nio_line(@out, `34! is &{wide_text(f => uint256) ?! E9}`) ?! E9;

uint256:p = 1u256 << 200u256;
nio_line(@out, `2^200 is &{wide_text(p) ?! E9}`) ?! E9;

uint256:third = p / 3u256;
uint256:left = p % 3u256;
nio_line(@out, `2^200 / 3 is &{wide_text(third) ?! E9} rem &{wide_text(left) ?! E9}`) ?! E9;
```

It prints:

```text
34! is 295232799039604140847618609643520000000
2^200 is 1606938044258990275541962092341162602522202993782792835301376
2^200 / 3 is 535646014752996758513987364113720867507400997927597611767125 rem 1
```

`decreases rest` in `wide_text` is the loop's promise that `rest` gets smaller on every trip, so the loop must end; the [control flow page](06_CONTROL.md) explains it.
The loop counter is a `uint32` because `int32 => uint128` is refused: a negative `int32` has no `uint128` value. `34!` still fits in a `uint128`; `35!` would overflow and stop the program.

## Floats

`flt32` and `flt64` are IEEE 754 binary floats. Name this one `num_floats`:

```nitpick
flt64:a = 0.1f64;
flt64:b = 0.2f64;
nio_line(@out, `0.1 + 0.2 is &{a + b}`) ?! E9;

flt32:small = 0.1f32;
flt64:widened = small => flt64;
nio_line(@out, `flt32 0.1 is &{small}, as flt64 &{widened}`) ?! E9;

flt64:zero = 0.0f64;
flt64:up = 1.0f64 / zero;
flt64:down = -1.0f64 / zero;
flt64:nan = zero / zero;
nio_line(@out, `1/0 is &{up}, -1/0 is &{down}, 0/0 is &{nan}`) ?! E9;
nio_line(@out, `nan == nan is &{nan == nan}, nan != nan is &{nan != nan}`) ?! E9;

flt64:negzero = -zero;
nio_line(@out, `-0.0 prints &{negzero}, -0.0 == 0.0 is &{negzero == zero}`) ?! E9;
nio_line(@out, `1e20 prints &{1.0e20f64}, 1/1024 prints &{1.0f64 / 1024.0f64}`) ?! E9;
```

It prints:

```text
0.1 + 0.2 is 0.30000000000000004
flt32 0.1 is 0.1, as flt64 0.10000000149011612
1/0 is inf, -1/0 is -inf, 0/0 is nan
nan == nan is false, nan != nan is true
-0.0 prints -0.0, -0.0 == 0.0 is true
1e20 prints 1e+20, 1/1024 prints 0.0009765625
```

- Every result is rounded to the nearest float, which is why `0.1 + 0.2` is not quite `0.3`.
- Float arithmetic never stops the program: dividing by zero gives `inf`, `-inf` or `nan`. A cast to an integer can, as the casts section shows.
- `nan` is not equal to anything, itself included, and `!=` is true for it.
- A float prints the shortest digits that read back as the same value. Very large and very small values print with an exponent, as `1e+20` does. To write that value in a program, put a digit on each side of the point: `1.0e20f64` (`1e+20` is refused, `NITPICK-LEX-003`).
- `flt32` keeps about 7 significant digits and `flt64` about 16. Widening `flt32` to `flt64` with `=>` is exact, and shows the binary value a `flt32` really holds.
- `flt128` only stores and moves values for now. It has no literals and no arithmetic (`NITPICK-TYPE-030`), and converting to or from it doesn't build yet either.

## Exact fractions: frac

`frac8`, `frac16`, `frac32` and `frac64` hold exact fractions, so nothing is ever rounded. There are no `frac` literals: you make one from an integer with `=>` and divide. Name this one `num_frac`:

```nitpick
frac32:one = 1i32 => frac32;
frac32:third = one / (3i32 => frac32);
frac32:sixth = one / (6i32 => frac32);
nio_line(@out, `1/3 + 1/6 is &{third + sixth}`) ?! E9;

frac32:tenth = one / (10i32 => frac32);
frac32:sum = 0i32 => frac32;
for (int32:i in 1i32..10i32) { sum = sum + tenth; }
nio_line(@out, `ten tenths make &{sum}, sum == 1 is &{sum == one}`) ?! E9;

frac32:x = (21i32 => frac32) / (8i32 => frac32);
frac32:y = -x;
nio_line(@out, `21/8 is &{x}, its negative is &{y}`) ?! E9;
nio_line(@out, `parts of -21/8: &{y.whole} &{y.num} &{y.denom}`) ?! E9;
nio_line(@out, `-21/8 =>! int32 is &{y =>! int32}`) ?! E9;

frac32:bad = x / (0i32 => frac32);
nio_line(@out, `21/8 / 0 is &{bad}`) ?! E9;
```

It prints:

```text
1/3 + 1/6 is 1/2
ten tenths make 1, sum == 1 is true
21/8 is 2 5/8, its negative is -2 5/8
parts of -21/8: -2 -5 8
-21/8 =>! int32 is -2
21/8 / 0 is ERR
```

- A `frac` prints as a mixed number, with the sign once: `-2 5/8` is minus two and five eighths.
- `.whole`, `.num` and `.denom` read the parts. Both `.whole` and `.num` carry the sign, so the value is the whole part plus the fraction num/denom: -2 + (-5/8) = -21/8.
- `=>!` to an integer drops the fraction toward zero. On `ERR` it sends `TbbErr` to `failsafe`, and a whole part the integer can't hold sends `CastRange`.
- A result that is not exact, such as a division by zero or a value too large for the width, is `ERR`. Comparing an `ERR` value sends `TbbErr` to `failsafe`, so test with `is_err` first.
- A `frac` has `+`, `-`, `*`, `/` and the comparisons `<`, `<=`, `>`, `>=`, `==` and `!=`. It has no `<=>` (`NITPICK-TYPE-088`) and no `%` (`NITPICK-TYPE-052`).

## Fixed point: tfp

The `tfp` types hold a fixed number of binary fraction digits. There are four: `tfp32` has 16 bits of whole number and 16 bits of fraction, `tfp64` has 32 and 32, `tfp128` 64 and 64, and `tfp256` 128 and 128. This page's examples use `tfp32`. Results come out the same on every machine. As with `tbb`, an overflow or a division by zero gives `ERR`, and comparing an `ERR` value sends `TbbErr` to `failsafe`. Unlike `tbb`, a `tfp` has `<` and `>`. Name this one `num_tfp`:

```nitpick
tfp32:a = 1.5tfp32;
tfp32:b = 2.25tfp32;
nio_line(@out, `1.5 * 2.25 is &{a * b}, 1.5 - 2.25 is &{a - b}`) ?! E9;

tfp32:one = 1tfp32;
tfp32:third = one / 3tfp32;
tfp32:minus_third = -third;
nio_line(@out, `1/3 is &{third}, -1/3 is &{minus_third}`) ?! E9;
nio_line(@out, `third * third is &{third * third}`) ?! E9;
nio_line(@out, `minus_third * third is &{minus_third * third}`) ?! E9;

tfp32:c = 2.75tfp32;
tfp32:d = -c;
nio_line(@out, `floor &{c.floor()} &{d.floor()}, trunc &{c.trunc()} &{d.trunc()}`) ?! E9;
nio_line(@out, `2.75 as flt64 is &{c => flt64}`) ?! E9;

tfp32:big = 30000tfp32;
tfp32:over = big * 2tfp32;
nio_line(@out, `30000 * 2 is &{over}, is_err &{is_err(over)}`) ?! E9;
```

It prints:

```text
1.5 * 2.25 is 3.375, 1.5 - 2.25 is -0.75
1/3 is 0.3333282470703125, -1/3 is -0.3333282470703125
third * third is 0.1110992431640625
minus_third * third is -0.111114501953125
floor 2.0 -3.0, trunc 2.0 -2.0
2.75 as flt64 is 2.75
30000 * 2 is ERR, is_err true
```

- A literal takes the type as its suffix: `1.5tfp32`, `30000tfp32`.
- A `tfp` prints its exact value: `1/3` is stored as the nearest step of 1/65536 at or below it, and prints all of that step's digits.
- Multiplication rounds down, toward minus infinity, which is why `minus_third * third` is `-0.111114501953125`, one step further from zero than `third * third`. Division rounds toward zero.
- `.floor()` rounds toward minus infinity and `.trunc()` toward zero. `-32767.5tfp32` floors to `ERR`, because −32768 is the pattern a `tfp32` keeps for `ERR`.
- `tfp32 => flt64` is exact for a value that isn't `ERR`; on `ERR` it sends `TbbErr` to `failsafe`, as the casts section says. A `tfp` has no bitwise operators (`NITPICK-TYPE-008`).

## Casts: `=>` and `=>!`

`=>` is the safe cast. Between the plain integers, `flt32` and `flt64`, and into a `frac`, it is accepted only where every value of the source has the same value in the target, and the compiler refuses it anywhere else, before the program runs (`NITPICK-TYPE-009`): `int64 => int32`, `int32 => uint32`, `flt64 => int32`, `int64 => flt64` and `flt64 => flt32` are all refused. An `int32 => flt64`, as in an example below, is accepted: every `int32` has an exact `flt64` value, but not every `int64` does. Into a `frac` of the same width, a constant whose value fits is accepted, as `1i32 => frac32` is in `num_frac`, but an `int32` variable needs `=>!`, which gives `ERR` where the value doesn't fit.
Entering a `tbb` with `=>` is checked when the program runs instead: a value the `tbb` can't hold, out of its range or its `ERR` pattern such as `-128` for a `tbb8`, sends `TbbErr` to `failsafe`, and with `=>!` it becomes `ERR`. A cast out of a `tbb` or a `tfp` on an `ERR` value also sends `TbbErr`, under both `=>` and `=>!`.
`=>!` says that you accept the loss. Name this one `num_casts`:

```nitpick
int32:n = -7i32;
int64:wide = n => int64;
flt64:asfloat = n => flt64;
nio_line(@out, `-7 => int64 is &{wide}, -7 => flt64 is &{asfloat}`) ?! E9;

int32:m = 300i32;
nio_line(@out, `300 =>! uint8 is &{m =>! uint8}, -7 =>! uint32 is &{n =>! uint32}`) ?! E9;

flt64:f = 3.7f64;
flt64:g = -3.7f64;
nio_line(@out, `3.7 =>! int32 is &{f =>! int32}, -3.7 =>! int32 is &{g =>! int32}`) ?! E9;
```

It prints:

```text
-7 => int64 is -7, -7 => flt64 is -7.0
300 =>! uint8 is 44, -7 =>! uint32 is 4294967289
3.7 =>! int32 is 3, -3.7 =>! int32 is -3
```

- Between integers, `=>!` keeps the low bits: `300` in a `uint8` is `44`, and `-7` in a `uint32` is `4294967289`.
- From a float to an integer, `=>!` drops the fraction toward zero.
- A float that has no integer value in the target, such as `nan`, an infinity or a number too large, stops the program with `CastRange`. This one is `num_cast_trap`:

```nitpick
flt64:f = 3000000000.0f64;
nio_line(@out, `f is &{f}`) ?! E9;
int32:i = f =>! int32;
nio_line(@out, `i is &{i}`) ?! E9;
```

It prints `f is 3000000000.0` and exits with status 5.

## Rounding you can rely on

- **Integer `/` and `%`:** the quotient rounds toward zero; the remainder has the sign of the left operand. The one pair with no answer, a signed type's smallest value and −1 (`-128` and `-1` in an `int8`), stops the program with `DivOverflow`, for `%` as well as `/`.
- **Float literals:** a literal is the nearest value of its type to the number written, ties going to the even neighbour. A literal that rounds to infinity, or a nonzero one that rounds to zero, is refused (`NITPICK-TYPE-031`). `3.4028235e38f32`, a little over the largest `flt32`, rounds down to it and is kept, and so is one in the subnormal range, such as `1.0e-40f32`.
- **Float arithmetic:** IEEE 754, each result rounded to the nearest float.
- **Float to integer with `=>!`:** toward zero, or `CastRange` when there is no integer answer.
- **`tfp` arithmetic:** today, multiplication rounds down, and division and `%` round toward zero (`%` takes the sign of the left operand). These three are still open design questions and may change. `.floor()` and `.trunc()` do what their names say.
- **`tfp` to a narrower `tfp` with `=>!`:** to the nearest value, ties to the even one (D-386), as `tfp` literals do, so repeated narrowing doesn't drift one way. Half a `tfp32` step, `0.00000762939453125tfp64`, narrows to `0.0` with either sign, and three half steps, `0.00002288818359375tfp64`, narrow to two steps, `0.000030517578125`. A value that rounds past the target's range gives `ERR`. Carry the wide type through a calculation and narrow once, at the end.
- **`tfp` to an integer with `=>!`:** toward zero, like integer `/`. `-1.5` becomes `-1`.
- **`frac` arithmetic:** never rounds. Every result is exact or `ERR`. Leaving the family can: `=>!` to an integer drops the fraction toward zero, and `=>!` to `flt64` rounds to the nearest float, so `1/3` becomes `0.3333333333333333`.
- **Integers:** never round and never wrap with `+`, `-` and `*`. Use `+%`, `-%` and `*%` when you want the wrap.

Every program on this page was built and run at `-O0` and `-O2`, and every refusal checked, at compiler commit 2db9ee08.
