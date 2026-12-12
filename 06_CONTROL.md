# Control flow

Drafted by Claude Duet (Opus 5.5); read by Muse Wonder (Meta); corrected after reads by Sol and Astra (OpenAI); retry and `unbounded` forms added after the author's question.

This page covers how a program decides and repeats: `if` and `else`, the `is` ternary, `pick` (Nitpick's match), the loops `while`, `for`, `till`, `loop` and `when`, leaving a loop with `break` and `continue`, and where `exit` may appear.
Read the [quick start](01_QUICK_START.md) first; this page builds and runs programs the same way. The [errors page](05_ERRORS.md) explains `?! E9` and `failsafe`, which every example uses.

## How to run the examples

The first example is a complete program, and the later ones are pieces to put into a copy of it, as described below. Save each program at the root of the compiler clone, beside `lib/`, under the file name its `mod:` line gives, then build and run it as in the quick start:

```sh
npkbuild ctl_if
./ctl_if
```

The first program is shown in full. Later sections show only the lines between `NioW:out = raw nio_stdout();` and `nio_end(@out) ?! E9;`, plus any declarations they add above `main`. Put them in place in a copy of the first program, and change the `mod:` line and the file name to the section's name.

Every example ends with the same `failsafe`. When a program stops early, its exit status tells you why: `91` means a loop broke its `decreases` promise (below), `9` that writing to the screen failed.

One thing about layout first: a control-flow block has no `;` after its closing brace. A `;` there ends the declaration or assignment the block sits in, such as a function's `};`.

## Choosing with `if`

Save this as `ctl_if.npk`:

```nitpick
mod:ctl_if;
use "./lib/nio.npk".*;
error:E9;

func:main = int32(cstring[]:_~argv) {
    NioW:out = raw nio_stdout();

    int32[3]:xs = [7i32, 42i32, 500i32];
    for (int32:x in xs) {
        if (x < 10i32) {
            nio_line(@out, `&{x} is small`) ?! E9;
        } else if (x < 100i32) {
            nio_line(@out, `&{x} is medium`) ?! E9;
        } else {
            nio_line(@out, `&{x} is large`) ?! E9;
        }
    }

    int32:a = 3i32;
    int32:b = 9i32;
    int32:big = is (a > b) : a : b;
    nio_line(@out, `the larger of &{a} and &{b} is &{big}`) ?! E9;

    nio_end(@out) ?! E9;
    exit 0i32;
};

func:failsafe = int32(Error:e) {
    pick (e) {
        (E9)                { exit 9i32; },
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
7 is small
42 is medium
500 is large
the larger of 3 and 9 is 9
```

- The condition goes in parentheses and must be a `bool`. There is no truthiness: `if (x)` on an `int32` is refused, so write the comparison you mean, such as `x != 0i32`.
- `else if` and `else` are optional. Only the first branch whose condition holds runs.
- `is (cond) : a : b` is an expression that gives `a` when `cond` holds and `b` otherwise. Nitpick spells it with `is` because `?` belongs to the error operators.

## Matching a value with `pick`

`pick` compares one value against a list of arms and runs the first arm that matches. The value can't be a float, a `frac` or an Optional (`NITPICK-TYPE-065`, and `NITPICK-TYPE-052` for a `frac`): compare those with `if`, and reach an Optional's value with `??`. Name this one `ctl_pick`:

```nitpick
int32[6]:ns = [0i32, 2i32, 4i32, 7i32, 12i32, 15i32];
for (int32:n in ns) {
    pick (n) {
        (0i32)          { nio_line(@out, `&{n}: none`) ?! E9; },
        (1i32, 2i32)    { nio_line(@out, `&{n}: one or two`) ?! E9; },
        (3i32..5i32)    { nio_line(@out, `&{n}: three to five`) ?! E9; },
        (6i32...10i32)  { nio_line(@out, `&{n}: six to nine`) ?! E9; },
        (*) where (n % 2i32 == 0i32) { nio_line(@out, `&{n}: some other even number`) ?! E9; },
        (*)             { nio_line(@out, `&{n}: some other odd number`) ?! E9; }
    }
}
```

It prints:

```text
0: none
2: one or two
4: three to five
7: six to nine
12: some other even number
15: some other odd number
```

- Each arm's pattern is in parentheses, and arms are separated by commas.
- `(1i32, 2i32)` matches either value.
- `(3i32..5i32)` is an inclusive range: 3, 4 and 5. `(6i32...10i32)` is exclusive: 6 to 9, not 10. The same two spellings make ranges everywhere in Nitpick. A range takes an arm of its own: `(1i32..3i32, 4i32)` is refused (`NITPICK-PARSE-005`).
- `where (…)` adds a guard: the arm matches only when the guard also holds. Otherwise the next arm is tried, which is why 15 reaches the last arm.
- `(*)` matches anything left.
- Patterns are constants of the value's own type, so `(1i32)` over an `int32`. A value known only while the program runs belongs in a guard.
- Arms don't fall through into the next one. Each arm ends by itself.

### A `pick` must cover every value

The compiler refuses a `pick` that could meet a value no arm handles, so no value can slip past every arm unseen. An `int32` has far too many values to list, so a `pick` over one needs a `(*)` arm (`NITPICK-PICK-003` without it).

A type with only a few values can be covered by naming each one. Name this one `ctl_pick_enum`; it adds this enum and two functions above `main`:

```nitpick
enum:Light = { Red; Amber; Green; };

func:seconds = int32(Light:l) never fails {
    int32:s = pick (l) {
        (Light.Red)   { give 30i32; },
        (Light.Amber) { give 3i32; },
        (Light.Green) { give 25i32; }
    };
    pass s;
};
func:name = string(Light:l) never fails {
    string:s = pick (l) {
        (Light.Red)   { give "Red"; },
        (Light.Amber) { give "Amber"; },
        (Light.Green) { give "Green"; }
    };
    pass s;
};
```

and its `main` runs:

```nitpick
Light[3]:all = [Light.Red, Light.Amber, Light.Green];
for (Light:l in all) {
    pick (l) {
        (Light.Red)   { nio_line(@out, "stop") ?! E9; },
        (Light.Amber) { nio_line(@out, "get ready") ?! E9; },
        (Light.Green) { nio_line(@out, "go") ?! E9; }
    }
}

for (Light:l in all) {
    int32:secs = raw seconds(l);
    nio_line(@out, `&{raw name(l)} lasts &{secs} seconds`) ?! E9;
}

bool:done = false;
pick (done) {
    (true)  { nio_line(@out, "finished") ?! E9; },
    (false) { nio_line(@out, "still going") ?! E9; }
}
```

It prints:

```text
stop
get ready
go
Red lasts 30 seconds
Amber lasts 3 seconds
Green lasts 25 seconds
still going
```

- Every `pick` here names all of `Light`'s variants, or both `bool` values, so none needs `(*)`. Leave out `(Light.Amber)` and the compiler says so: `NITPICK-PICK-001`, "this `pick` does not cover Amber". If someone later adds a variant to `Light`, every `pick` that missed it stops compiling until it is handled.
- Only arms without a `where` guard count toward covering: an arm `(Light.Red) where (…)` still leaves Red uncovered (`NITPICK-PICK-001`). A `pick` over a `tbb` value needs an arm for `ERR` as well, written `ERR: { … },`, which `(*)` doesn't stand in for (`NITPICK-PICK-002`). The `failsafe` then needs a `(TbbErr)` arm too (`NITPICK-REACH-002` without it). The shared one has none, so add `(TbbErr) { exit 6i32; },` before you try it.
- A `pick` can also be a value. Each arm hands its value out with `give`, as `seconds` and `name` do. Note the `;` after this `pick`'s closing brace: it ends the declaration `int32:s = …;`.

### Running a later arm too with `fall`

Arms never fall through by accident, but one can ask to. Name this one `ctl_fall`:

```nitpick
int32[3]:ns = [1i32, 2i32, 3i32];
for (int32:n in ns) {
    pick (n) {
        (1i32)         { nio_line(@out, `&{n}: first arm`) ?! E9; fall second; },
        second: (2i32) { nio_line(@out, `&{n}: second arm`) ?! E9; },
        (*)            { nio_line(@out, `&{n}: other`) ?! E9; }
    }
}
```

It prints:

```text
1: first arm
1: second arm
2: second arm
3: other
```

`fall second;` runs the body of the arm labelled `second:` without checking its pattern or its guard. The target can be any later arm of the same `pick`, even past other arms; a `fall` to the same or an earlier arm could make a hidden loop and is refused (`NITPICK-TYPE-111`). The target's pattern can't bind a name (a pattern that takes a value out of an enum, as on the [structs and enums page](07_STRUCTS_ENUMS.md)), because `fall` skips the match that would give the name its value (`NITPICK-TYPE-090`).

## Repeating with `while`

A `while` repeats its body as long as its condition holds. Every `while` also says why it ends, or that it may not. Name this one `ctl_while`:

```nitpick
int32:x = 100i32;
while (x > 0i32) decreases x {
    nio_line(@out, `x is &{x}`) ?! E9;
    x = x / 3i32;
}

int32:t = 0i32;
while (t * t <= 50i32) decreases 50i32 - t * t {
    t += 1i32;
}
nio_line(@out, `the first square over 50 is &{t * t}`) ?! E9;
```

It prints:

```text
x is 100
x is 33
x is 11
x is 3
x is 1
the first square over 50 is 64
```

- `decreases x` is a promise: `x` is a whole number that never goes below zero and gets smaller on every trip, so the loop must end. Here `x` goes 100, 33, 11, 3, 1, then 0, and the loop ends.
- The measure needn't be a counter. It can be any plain integer expression that a contract allows, except `old(…)` and `result`, so a function called in it must be `pure` and `never fails`. Call your own function as `raw f(…)` and such a builtin bare, as in `decreases string_byte_length(s)` (D-221). Otherwise it's refused, for example `NITPICK-TYPE-060` for your own function called bare, or `NITPICK-TYPE-042` when `raw` is put on a function that may fail. In the second loop, `50 - t * t` is 50, 49, 46, 41, 34, 25, 14, then 1 at the top of each trip; when `t` reaches 8, `t * t` is 64, the condition fails, and the loop ends.
- When a loop has no such number, write `unbounded` instead, as "A loop that may not end" below explains.
- A `while` with neither, or with both, is refused (`NITPICK-TYPE-072`).

The promise is checked at the top of every trip, in every build. Name this one `ctl_decreases`:

```nitpick
int32:i = 0i32;
while (i < 5i32) decreases 10i32 - (i / 2i32) {
    nio_line(@out, `trip &{i}`) ?! E9;
    i += 1i32;
}
nio_line(@out, "done") ?! E9;
```

It prints:

```text
trip 0
```

and exits with status 91. On the second trip `10 - (i / 2)` is still 10, not smaller, so the program stops with `DecreasesViolated` and `failsafe` exits 91. `done` is never printed.

The check lets a measure of 0 through, so a measure that starts at m allows at most m + 1 trips, not m: one at each of m, m − 1, …, 1 and 0. A measure that starts at 4 can run the body 5 times, and if the loop still hasn't ended, the check at the top of the sixth trip stops the program.

### Trying at most a fixed number of times

A retry loop stops for one of two reasons: the thing it tries works, or it runs out of tries. The tries left are the number that shrinks, so make them the measure, and put them in the condition too. Then running out of tries ends the loop normally, and the code after the loop decides what giving up means. Name this one `ctl_retry`:

```nitpick
int32[2]:works_on = [3i32, 8i32];
for (int32:w in works_on) {
    int32:tries = 0i32;
    bool:more = true;
    int64:left = 5i64;
    // at most 5 tries: the retry count the requirement sets
    while (more && (left > 0i64)) decreases left {
        tries += 1i32;
        if (tries == w) { more = false; }
        left = left - 1i64;
    }
    if (more) {
        nio_line(@out, `works on try &{w}: gave up after &{tries} tries`) ?! E9;
    } else {
        nio_line(@out, `works on try &{w}: done in &{tries} tries`) ?! E9;
    }
}
```

It prints:

```text
works on try 3: done in 3 tries
works on try 8: gave up after 5 tries
```

- `left` starts at 5 and drops by one on every trip, so `decreases left` holds. `left > 0i64` in the condition ends the loop after the fifth try. Without it, `left` is 0 at the top of the sixth trip, which passes the check, so a sixth try runs. If that try works, the loop ends normally; if it fails, the check at the top of the next trip stops the program with `DecreasesViolated`.
- `more` stays `true` while the tries keep failing, and after the loop it tells the two endings apart. With `w` at 3, the third try works. With `w` at 8, none of the five tries works, so the loop runs out and gives up.
- Running out of tries isn't an error here. It is a normal way out of the loop, and the `if` after it handles it.

A fixed number like this 5 needs a reason, so write where it comes from in a comment on the line right above the loop, as `ctl_retry` does. It may be a retry count that a requirement sets, as here, the size of something the loop walks, a limit a file format sets, or a bound you've proved. A number with no stated source is a guess: give the loop a measure that really shrinks, or `unbounded` with its reason. Here a correct program can run out of tries, for instance when the other end stays down, so the count goes in the condition and the code after the loop handles giving up. A countdown that is only the measure, which stops the program with `DecreasesViolated` when it runs out, is for a cap that only a bug in the program itself could reach. The compiler's `meta/specs/CONTROL_REFERENCE.md` §2.1 shows both forms.

### A loop that may not end

Some loops have no such number: an event loop that runs until the program is told to stop, or a loop that reads until the input ends. Write `unbounded` on these, with the reason in a comment on the line above:

```nitpick
// an event loop: runs until the program is told to stop
while (true) unbounded {
    …
}
```

`unbounded` is not for a loop whose number is only awkward to write. Give a loop `decreases` when a whole number gets smaller on every trip, like the tries left in `ctl_retry` or `50 - t * t` in `ctl_while`. A loop that waits on a deadline or an event, with no such number, says `unbounded` with its reason. With the reason right above the keyword, this command lists every line that contains `unbounded` in the current folder's `.npk` files, with the line above each, so it also catches comments that mention the word:

```sh
grep -B1 unbounded *.npk
```

None of this page's programs needs `unbounded`. A runnable example comes on the page where event loops arrive.

Both rules, a retry loop's measure and `unbounded` with its reason, come from decision D-316 in the compiler's `meta/specs/DECISIONS.md`, which explains why. Decision D-378 there adds the rule for a fixed number's source.

## Walking a range or an array with `for`

`for` goes through a range or the elements of an array, one at a time. (It can also walk a slice; slices come on a later page. An `Iterator` is walked with `while`, not `for`, as shown below.) Name this one `ctl_for`:

```nitpick
for (int64:i in 1i64..3i64) {
    nio_line(@out, `1..3 gives &{i}`) ?! E9;
}
for (int64:i in 0i64...3i64) {
    nio_line(@out, `0...3 gives &{i}`) ?! E9;
}

int32[3]:prices = [4i32, 8i32, 15i32];
int32:total = 0i32;
for (int32:p in prices) {
    total += p;
}
nio_line(@out, `the prices add up to &{total}`) ?! E9;
```

It prints:

```text
1..3 gives 1
1..3 gives 2
1..3 gives 3
0...3 gives 0
0...3 gives 1
0...3 gives 2
the prices add up to 27
```

- The loop variable has its type written out, `int64:i`, and it must be the element's type exactly. An untyped `for (i in …)` is refused.
- `1i64..3i64` includes 3. `0i64...3i64` stops before 3.
- There is no C-style `for (int32:i = 0i32; i < 3i32; i += 1i32)`; it is refused. Use a range, or the counted loops below.
- A range loop's variable is the loop's own counter, so you can't assign to it (`NITPICK-TYPE-108`). Copy it into a variable of your own (`int64:j = i;`) if you need one you can change, or use `while` for a counter that jumps.
- A `for` needs no `decreases`: a range, a slice or an array always ends.

### Walking an `Iterator` with `while`

An `Iterator` hands out its items one at a time: each call to its `next` gives the next item, or `NIL` when there are none left. Nothing promises that it ever gives `NIL`, so a `for` over an `Iterator` is refused (`NITPICK-TYPE-117`). Walk it with a `while` whose measure is the count of items it has left. Here `c` is an iterator whose `next` is `never fails`, which `raw c.next()` needs (`NITPICK-TYPE-042` otherwise), and `c.remaining()` is that count, a function that is `pure` and `never fails`:

```nitpick
while (true) decreases raw c.remaining() {
    int32?:o = raw c.next();
    if (o == NIL) { break; }
    s = s + (o ?? 0i32);
}
```

The count is checked at the top of every trip, and a count of 0 passes, so the last trip, at count 0, is the one whose `next` gives `NIL` and leaves by `break`. An iterator with 3 items takes 4 trips, and an empty one takes 1. An iterator whose count doesn't fall stops the program with `DecreasesViolated`. Where an iterator has no such count, give the loop another measure that really shrinks, or `unbounded` with its reason, as "A loop that may not end" above shows. The [generics and traits page](11_GENERICS_TRAITS.md) builds an iterator and walks it this way.

## Counting with `till` and `loop`

`till` and `loop` count for you. Inside the body, `$` is the current count, and it is always an `int64`, whatever type the bounds have. Name this one `ctl_counted`:

```nitpick
string:seen = "";
seen = "till(4, 1):";
till(4i32, 1i32) {
    seen = seen + " " + int_to_string($);
}
nio_line(@out, seen) ?! E9;
seen = "till(10, 3):";
till(10i32, 3i32) {
    seen = seen + " " + int_to_string($);
}
nio_line(@out, seen) ?! E9;
seen = "loop(5, 8, 1):";
loop(5i32, 8i32, 1i32) {
    seen = seen + " " + int_to_string($);
}
nio_line(@out, seen) ?! E9;
seen = "loop(10, 0, 4):";
loop(10i32, 0i32, 4i32) {
    seen = seen + " " + int_to_string($);
}
nio_line(@out, seen) ?! E9;

int32:runs = 0i32;
till(0i32, 1i32) {
    runs += 1i32;
}
nio_line(@out, `till(0, 1) ran &{runs} times`) ?! E9;
```

It prints:

```text
till(4, 1): 0 1 2 3
till(10, 3): 0 3 6 9
loop(5, 8, 1): 5 6 7
loop(10, 0, 4): 10 6 2
till(0, 1) ran 0 times
```

- `till(limit, step)` counts up from 0 and stops before `limit`.
- `loop(start, limit, step)` counts from `start` toward `limit` and stops before it. It works out the direction from the two bounds: `loop(10i32, 0i32, 4i32)` counts down, though the step is positive.
- The step is only the size of each jump, so it must be positive. A step written as `0` or a negative number is refused (`NITPICK-TYPE-068`). A step worked out while the program runs is checked when the loop starts: 0 or less sends `BadStep` to `failsafe`. The shared `failsafe` has no arm for it, so add one, such as `(BadStep) { exit 98i32; },`, before you try a computed step (`NITPICK-REACH-002` without it). Because you never write the direction, it can't disagree with the bounds.
- A `till` whose limit is 0 or less runs no trips.
- A bound is an integer or a `tbb` of at most 64 bits (`NITPICK-TYPE-068` for a wider one; a `tbb` bound also needs the `(TbbErr)` arm), and a value that doesn't fit `$`'s `int64` stops the program with `IntOverflow`, as does a step whose next value would pass the `int64` edge. So wherever a `till` or `loop` can run, the `failsafe` needs an `(IntOverflow)` arm (`NITPICK-REACH-002` without it); the shared one has it. The compiler's `meta/specs/CONTROL_REFERENCE.md` §2.4 has the full rule.
- Like `for` over a range or an array, these always end, so they need no `decreases`.

## Knowing whether a loop ran: `when`, `then`, `end`

`when` is a `while` that remembers whether its body ran at all. After the loop, `then` runs if the body ran at least once, and `end` runs if it never ran. Name this one `ctl_when`:

```nitpick
int32:n = 0i32;
n = 3i32;
when (n > 0i32) decreases n {
    n -= 1i32;
} then {
    nio_line(@out, `started at 3: counted down to &{n}`) ?! E9;
} end {
    nio_line(@out, "started at 3: nothing to count") ?! E9;
}
n = 0i32;
when (n > 0i32) decreases n {
    n -= 1i32;
} then {
    nio_line(@out, `started at 0: counted down to &{n}`) ?! E9;
} end {
    nio_line(@out, "started at 0: nothing to count") ?! E9;
}

n = 5i32;
when (n > 0i32) decreases n {
    if (n == 2i32) { break; }
    n -= 1i32;
} then {
    nio_line(@out, `started at 5, stopped early at &{n}: then ran`) ?! E9;
} end {
    nio_line(@out, `started at 5, stopped early at &{n}: end ran`) ?! E9;
}
```

It prints:

```text
started at 3: counted down to 0
started at 0: nothing to count
started at 5, stopped early at 2: then ran
```

- Starting at 3, the body ran, so `then` ran. Starting at 0, the condition was false from the start, so `end` ran.
- A `break` out of the body still counts as having run, so the third loop runs `then`.
- Both clauses are optional. When both are written and the loop ends by its condition or by its own `break`, exactly one of them runs, never both. A `pass` or `exit` in the body, or a `break` or `continue` aimed at an outer loop, leaves before either runs. This saves you a "did it run?" flag of your own.
- A `when` states `decreases` or `unbounded`, like a `while`.
- The compiler doesn't follow which clause will run, so a variable given its first value only inside `then` and `end` still counts as unset after the loop, even when both set it (`NITPICK-ASSIGN-001`). Give it a value before the loop.

## Leaving early with `break` and `continue`

`break` leaves the innermost loop, and `continue` skips to its next trip. To act on an outer loop, put a label before it. Name this one `ctl_break`:

```nitpick
int32:i = 0i32;
while (i < 20i32) decreases 20i32 - i {
    i += 1i32;
    if (i % 3i32 != 0i32) { continue; }
    if (i > 12i32) { break; }
    nio_line(@out, `&{i} is a multiple of 3`) ?! E9;
}

rows: for (int64:r in 1i64..4i64) {
    for (int64:c in 1i64..4i64) {
        if (c > r) { continue rows; }
        if (r * c == 6i64) { break rows; }
        nio_line(@out, `&{r} x &{c} = &{r * c}`) ?! E9;
    }
}

int32:k = 0i32;
scan: while (k < 10i32) decreases 10i32 - k {
    k += 1i32;
    pick (k) {
        (4i32) { break scan; },
        (*)    { continue; }
    }
}
nio_line(@out, `the scan stopped at &{k}`) ?! E9;
```

It prints:

```text
3 is a multiple of 3
6 is a multiple of 3
9 is a multiple of 3
12 is a multiple of 3
1 x 1 = 1
2 x 1 = 2
2 x 2 = 4
3 x 1 = 3
the scan stopped at 4
```

- In the first loop, `continue` skips the numbers that aren't multiples of 3, and `break` ends the loop when `i` reaches 15, so 12 is the last number printed.
- `rows:` labels the outer `for`. `continue rows;` moves on to the next row, and `break rows;` ends both loops at once, when `r * c` is 6.
- Inside a `pick` arm, even within an `if` there, a bare `break` is refused (`NITPICK-TYPE-110`): an arm ends by itself, and in some other languages a `break` there leaves only the match, so the line could mean something else to the reader. To leave the loop from an arm, label the loop and write `break scan;`, as the last loop does. `continue` is allowed in an arm. A loop written inside the arm is the innermost loop there, so a bare `break` in it is fine and leaves just that loop.
- A `break` or `continue` with no loop around it is refused (`NITPICK-TYPE-109`). An `if` or a `pick` is not a loop.

## Ending the program with `exit`

`exit status;` ends the whole program with that `int32` status, after running any `defer` blocks still waiting (the [errors page](05_ERRORS.md) covers `defer`). It may appear only in `main` and in `failsafe`. Anywhere else it is refused (`NITPICK-TYPE-010`), because it would skip every caller's error handling; a function reports trouble with `fail` instead, as the [errors page](05_ERRORS.md) shows. It isn't allowed inside a `defer` body either, even in `main` (`NITPICK-TYPE-040`).

## Which loop to use

| You want to | Use |
|---|---|
| repeat while a condition holds, with a number that shrinks each trip | `while (…) decreases …` |
| try something at most N times, then give up | `while (more && (left > 0i64)) decreases left`, with `left` counting the tries down |
| repeat with no such number (an event loop, reading until the input ends) | `while (true) unbounded`, with the reason on the line above |
| go through every element of an array, or a range of values | `for (T:x in …)` |
| go through the items of an `Iterator` | `while (true) decreases raw it.remaining()`, as "Walking an `Iterator` with `while`" above shows |
| count from 0 up to a limit | `till(limit, step)` |
| count between two bounds, up or down | `loop(start, limit, step)` |
| know afterwards whether the body ran at all | `when … then … end` |

## In short

- `if` takes a `bool` in parentheses; `is (c) : a : b` picks between two values.
- `pick` runs the first arm that matches: values, lists, `a..b` and `a...b` ranges, `where` guards and `(*)`. It must cover every value, and it never falls through unless you write `fall`.
- Every `while` and `when` says why it stops, `decreases` or `unbounded`; the `decreases` promise is checked as the program runs.
- `for` over a range, a slice or an array, `till` and `loop` always end. An `Iterator` is walked with `while`, its count of items left the measure. `$` is the count in `till` and `loop`, and their step is always positive.
- `break` and `continue` act on the innermost loop, or on a labelled one.
- `exit` belongs to `main` and `failsafe` only.

Every program on this page was built and run at `-O0` and `-O2`, and every refusal checked, at compiler commit 2db9ee08.
