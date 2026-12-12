# Arrays and lists

Drafted by Claude Duet (Opus 5.5); read by Muse Wonder (Meta); corrected after reads by Sol and Astra (OpenAI).

This page shows how to keep many values of one type together: a fixed-size array, whose length is part of its type, and `List<T>`, which grows as you add to it. It covers making them, reading and writing an element, looping over them, what happens when an index is out of range, and passing them to a function.
Read the [quick start](01_QUICK_START.md) first; this page builds and runs programs the same way. The [errors page](05_ERRORS.md) explains `?! E9`, `raw` and `failsafe`, the [control flow page](06_CONTROL.md) explains `for` and `while`, and the [strings and moves page](08_STRINGS_MOVES.md) explains owning values and `move`.

## How to run the examples

The first example is a complete program, and the later ones are pieces to put into a copy of it, as described below. Save each program at the root of the compiler clone, beside `lib/`, under the file name its `mod:` line gives, then build and run it as in the quick start:

```sh
npkbuild ar_fixed
./ar_fixed
```

The first program is shown in full. Later sections show the declarations they add above `main`, and the lines of `main` between `NioW:out = raw nio_stdout();` and `nio_end(@out) ?! E9;`. Put them in place in a copy of the first program, and change the `mod:` line and the file name to the section's name.

Every example ends with the same `failsafe` as the [structs and enums page](07_STRUCTS_ENUMS.md). When a program stops early, its exit status tells you why: `9` means that writing to the screen failed, and `90` means that an index was out of range.

The elements on this page are plain data: integers and plain structs. Lists and arrays of strings, or of anything else that owns memory, and moving an element out of one, follow further rules and are left for a later page.

## A fixed array

Save this as `ar_fixed.npk`:

```nitpick
mod:ar_fixed;
use "./lib/nio.npk".*;
error:E9;

func:main = int32(cstring[]:_~argv) {
    NioW:out = raw nio_stdout();

    int32[5]:temps = [12i32, 15i32, 9i32, 20i32, 17i32];
    nio_line(@out, `temps holds &{temps.len} numbers`) ?! E9;
    nio_line(@out, `the first is &{temps[0i64]}, the last is &{temps[4i64]}`) ?! E9;

    temps[2i64] = 11i32;
    temps[4i64] += 1i32;
    nio_line(@out, `the third is now &{temps[2i64]}, the last &{temps[4i64]}`) ?! E9;

    int32[5]:copy = temps;
    copy[0i64] = 99i32;
    nio_line(@out, `copy starts with &{copy[0i64]}, temps still with &{temps[0i64]}`) ?! E9;

    nio_end(@out) ?! E9;
    exit 0i32;
};

func:failsafe = int32(Error:e) {
    pick (e) {
        (E9)                { exit 9i32; },
        (LimitViolated)     { exit 8i32; },
        (IntOverflow)       { exit 3i32; },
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
temps holds 5 numbers
the first is 12, the last is 17
the third is now 11, the last 18
copy starts with 99, temps still with 12
```

- `int32[5]` is an array of exactly five `int32`s. The length is part of the type, so `int32[5]` and `int32[4]` are different types.
- `[12i32, 15i32, …]` is an array literal. One that lists elements must list as many as the type says: `int32[5]:temps = [12i32, 15i32, 9i32, 20i32];` is refused (`NITPICK-TYPE-007`, "expected `int32[5]`, found `int32[4]`"). `[]` alone gives an array of numbers all zero: `int32[5]:zeros = [];`.
- `temps[0i64]` is the first element and `temps[4i64]` the last. An element is a place: you can read it, assign to it and use `+=` on it.
- An element has the array's element type, and no other width converts to it by itself: `temps[2i64] = 11i64;` is refused (`NITPICK-TYPE-007`, "expected `int32`, found `int64`"), and so is `11i16`, though it would fit.
- `temps.len` is the number of elements, an `int64`.
- An array of numbers is a value, like a number. `int32[5]:copy = temps;` copies all five elements, so changing `copy` leaves `temps` as it was.

## Looping over an array

Name this one `ar_loop`:

```nitpick
int32[5]:temps = [12i32, 15i32, 9i32, 20i32, 17i32];
int64:total = 0i64;
int32:warmest = temps[0i64];
for (int32:t in temps) {
    total += t => int64;
    if (t > warmest) { warmest = t; }
}
nio_line(@out, `total &{total}, warmest &{warmest}`) ?! E9;

for (int32:t in temps) { t = 0i32; }
nio_line(@out, `temps[0] is still &{temps[0i64]}`) ?! E9;

int64:i = 0i64;
while (i < temps.len) decreases temps.len - i {
    nio_line(@out, `day &{i + 1i64}: &{temps[i]}`) ?! E9;
    i += 1i64;
}
```

It prints:

```text
total 73, warmest 20
temps[0] is still 12
day 1: 12
day 2: 15
day 3: 9
day 4: 20
day 5: 17
```

- `for (int32:t in temps)` runs its body once for each element, in order, with `t` a copy of that element. Writing to `t` changes the copy, not the array, as the second loop shows.
- The binding's type must be the element type. `for (int64:t in temps)` is refused (`NITPICK-TYPE-007`, "this iterable yields `int32` and the binding declares `int64`"). Widen inside the body instead, as `t => int64` does.
- To know where you are in the array, count with `while`. `decreases temps.len - i` is the loop's promise that it ends, as on the [control flow page](06_CONTROL.md).

## An index out of range

Every index is checked. Name this one `ar_oob`:

```nitpick
int32[3]:a = [5i32, 6i32, 7i32];
int64:i = 0i64;
while (i <= a.len) decreases a.len + 1i64 - i {
    nio_line(@out, `a[&{i}] is &{a[i]}`) ?! E9;
    i += 1i64;
}
nio_line(@out, "this line is never printed") ?! E9;
```

It prints:

```text
a[0] is 5
a[1] is 6
a[2] is 7
```

and exits with status 90. The loop runs while `i <= a.len`, one trip too many, so it reaches `a[3]` of a three-element array. That index is out of range, and the program stops there with `OutOfBounds`, which this page's `failsafe` turns into status 90. No wrong value is read, and nothing after it runs. The [errors page](05_ERRORS.md) explains such traps.

Indexes start at 0, and a negative index is out of range just as a too-large one is: `a[-1i64]` stops the program with `OutOfBounds` too. There is no counting from the end.

## A list that grows: `List<T>`

A `List<int64>` holds a count of `int64`s that isn't fixed in advance, and grows as you add them, as far as memory and the language's size limits allow. Name this one `ar_list`:

```nitpick
List<int64>:scores = raw list_init::<int64>(2i64);
drop list_push(@scores, 40i64);
drop list_push(@scores, 75i64);
drop list_push(@scores, 62i64);
nio_line(@out, `scores holds &{scores.count} numbers`) ?! E9;

scores[1i64] = 80i64;
scores[0i64] += 5i64;
int64:i = 0i64;
while (i < scores.count) decreases scores.count - i {
    nio_line(@out, `scores[&{i}] is &{scores[i]}`) ?! E9;
    i += 1i64;
}

drop list_reserve(@scores, 10i64);
nio_line(@out, `room for 10 more without growing: &{scores.cap - scores.count >= 10i64}`) ?! E9;

int64:sum = 0i64;
for (int64:s in scores[0i64...scores.count]) {
    sum += s;
}
nio_line(@out, `they add up to &{sum}`) ?! E9;
```

It prints:

```text
scores holds 3 numbers
scores[0] is 45
scores[1] is 80
scores[2] is 62
room for 10 more without growing: true
they add up to 187
```

- `list_init::<int64>(2i64)` makes an empty list of `int64`, with room for 2 to start with. The element type goes in `::<…>`, because nothing in the call shows it. Without it, `raw list_init(2i64)` is refused (`NITPICK-TYPE-022`, "`T` cannot be inferred from this call to `list_init`").
- `list_push(@scores, 40i64)` adds `40` at the end, and makes more room when it needs to. `@scores` is the list's address, as `@out` is the writer's in the quick start, so `list_push` can change the list. `list_push` is `never fails`: it never returns an error (running out of memory would stop the program through `failsafe`, as a trap does), and it gives back nothing, so the call is written with `drop`. Without it, `list_push(@scores, 75i64);` is refused (`NITPICK-TYPE-039`, "a `Result` is discarded here with no keyword").
- `scores.count` is the number of elements, an `int64`. You can read it, but only the list's own functions change it: `scores.count = 0i64;` is refused (`NITPICK-TYPE-079`, "`List<int64>.count` is `sealed`").
- `scores[i]` is an element, as in an array: read it, assign to it, use `+=` on it.
- `list_reserve(@scores, 10i64)` makes room for 10 more elements at once, so the next 10 pushes don't have to grow the list. `scores.cap` is how many elements fit before it grows again.
- `scores[0i64...scores.count]` is a view of elements `0` up to `scores.count - 1`, and `for` loops over it as over an array. `for` doesn't take the list itself: `for (int64:s in scores)` is refused (`NITPICK-TYPE-033`, "`List<int64>` is not iterable"). While the view is in use, the list itself can't be written: `drop list_push(@scores, s);` in the loop's body is refused (`NITPICK-BORROW-015`, "this write-capable access of `scores.items[…]` conflicts with the view of `scores[…]`"), and so is `scores[0i64] = s;`. Collect what you want to add, and add it after the loop. A view you give a name, such as `int64[]:v = scores[0i64...scores.count];`, can be written through, `v[0i64] += 5i64;`, and that changes the list's element. The name holds the view until its block ends, and until then `scores` itself can't be written (`NITPICK-BORROW-015`), so give `v` an inner block `{ … }` of its own. These views cover every element; a view of part of the list with constant bounds, such as `scores[0i64...1i64]`, leaves the elements outside it writable, though `list_push` is still refused while it is in use.

A list's index is checked against `count`, not against its room. Name this one `ar_list_oob`:

```nitpick
List<int64>:l = raw list_init::<int64>(4i64);
drop list_push(@l, 7i64);
drop list_push(@l, 8i64);
nio_line(@out, `l[1] is &{l[1i64]}`) ?! E9;
nio_line(@out, `l[2] is &{l[2i64]}`) ?! E9;
```

It prints:

```text
l[1] is 8
```

and exits with status 90. The list has room for 4 but holds 2, so `l[2]` is out of range, as `a[3]` was above.

A list owns the block of memory its elements live in, as a `string` owns its text, so it follows the rules on the [strings and moves page](08_STRINGS_MOVES.md). It is freed when its binding's block ends (an `exit`, as at the end of `main` here, frees nothing: the operating system takes the memory back), and `=` doesn't copy it: `List<int64>:backup = scores;` is refused (`NITPICK-TYPE-046`, "`List<int64>` owns storage that is released at scope exit, so it is move-only"). Nor does a list have a `.clone()` as a string does (`NITPICK-TYPE-019`). Hand it over with `move(...)` instead, as the last section does.

## Plain structs as elements

A struct whose fields are plain data, like page 07's, can be an element too. Name this one `ar_points`; it adds this declaration:

```nitpick
struct:Point = {
    int32:x;
    int32:y;
};
```

and these lines in `main`:

```nitpick
List<Point>:pts = raw list_init::<Point>(2i64);
drop list_push(@pts, Point{ x: 1i32, y: 2i32 });
drop list_push(@pts, Point{ x: 3i32, y: 4i32 });
pts[1i64].y += 10i32;

Point:p = pts[0i64];
p.x = 50i32;
nio_line(@out, `pts[0] is (&{pts[0i64].x}, &{pts[0i64].y}), p is (&{p.x}, &{p.y})`) ?! E9;
nio_line(@out, `pts[1] is (&{pts[1i64].x}, &{pts[1i64].y})`) ?! E9;

Point[2]:corners = [Point{ x: 0i32, y: 0i32 }, Point{ x: 8i32, y: 6i32 }];
for (Point:c in corners) {
    nio_line(@out, `corner (&{c.x}, &{c.y})`) ?! E9;
}
```

It prints:

```text
pts[0] is (1, 2), p is (50, 2)
pts[1] is (3, 14)
corner (0, 0)
corner (8, 6)
```

- `pts[1i64].y += 10i32;` changes a field of the element in place.
- `Point:p = pts[0i64];` copies the element out, so changing `p` leaves the list as it was.
- An array of structs works the same way, and `for` gives a copy of each.

## Passing arrays and lists to functions

Name this one `ar_pass`; it adds these functions:

```nitpick
func:total = int64(int32[4]:a) never fails {
    int64:sum = 0i64;
    for (int32:x in a) { sum += x => int64; }
    pass sum;
};

func:doubled = int32[4](int32[4]:a) never fails {
    int64:i = 0i64;
    while (i < a.len) decreases a.len - i {
        a[i] = a[i] * 2i32;
        i += 1i64;
    }
    pass a;
};

func:largest = int64(List<int64>:l) never fails {
    int64:best = l[0i64];
    int64:i = 1i64;
    while (i < l.count) decreases l.count - i {
        if (l[i] > best) { best = l[i]; }
        i += 1i64;
    }
    pass best;
};

func:add_twice = NIL(List<int64>->:l, int64:v) never fails {
    drop list_push(l, v);
    drop list_push(l, v);
    pass NIL;
};

func:used_up = int64(move List<int64>:l) never fails {
    pass l.count;
};
```

and these lines in `main`:

```nitpick
int32[4]:a = [1i32, 2i32, 3i32, 4i32];
int32[4]:b = raw doubled(a);
nio_line(@out, `a adds up to &{raw total(a)}, b to &{raw total(b)}`) ?! E9;
nio_line(@out, `a[3] is still &{a[3i64]}`) ?! E9;

List<int64>:l = raw list_init::<int64>(4i64);
drop list_push(@l, 7i64);
drop list_push(@l, 30i64);
drop add_twice(@l, 12i64);
nio_line(@out, `l holds &{l.count} numbers, the largest &{raw largest(l)}`) ?! E9;
int64:n = raw used_up(move(l));
nio_line(@out, `used_up took a list of &{n}`) ?! E9;
```

It prints:

```text
a adds up to 10, b to 20
a[3] is still 4
l holds 4 numbers, the largest 30
used_up took a list of 4
```

- A fixed array is passed as a copy, like a number or a plain struct. `doubled` changes its own copy of `a` and passes it back, so the caller's `a` is unchanged. To get the changed array, use the result, as `b` does. A function can also be given an array's address, as `add_twice` is given a list's below, and change it in place: the parameter is `int32[4]->`, the caller writes `@a`, and inside, an element is written `(<-a)[i]`. A later page covers addresses.
- The array's length is part of the parameter's type. Passing an `int32[3]` to `total` is refused (`NITPICK-TYPE-007`, "expected `int32[4]`, found `int32[3]`").
- A plain `List<int64>` parameter **lends** the list, as a plain `string` parameter does: `largest` reads it, and the caller still owns it afterwards. A lent list is read-only. `l[0i64] = 0i64;` inside such a function is refused (`NITPICK-TYPE-085`, "a plain parameter of an owning type is LENT"), and so is `drop list_push(@l, 1i64);`.
- To let a function change a list, give it the list's address. `add_twice` takes `List<int64>->`, the caller writes `@l`, and inside it `l` is already the address, so it calls `list_push(l, v)`.
- A `move List<int64>` parameter **takes** the list, and the caller writes `move(l)`. `used_up` owns it from then on and frees it when it returns. After `move(l)` the caller can't read `l` until it assigns a new list to it: reading `l.count` there is refused (`NITPICK-MOVE-001`).
- `largest` reads `l[0i64]`, so on an empty list it stops the program with status 90, as any index out of range does.

## In short

- `T[N]` is an array of exactly `N` elements; the length is part of the type, and `.len` gives it.
- `a[i]` reads or writes an element. Every index is checked, and one out of range stops the program with `OutOfBounds` (status 90 here).
- `for (T:x in a)` gives a copy of each element; count with `while` when you need the index.
- `List<T>` grows: make it with `raw list_init::<T>(n)`, `n` an `int64`, add with `drop list_push(@l, v)`, make room with `drop list_reserve(@l, n)`, and read `l.count`. `l[i]` is checked against `count`.
- An array of numbers is a value and copies with `=`. A `List` owns its memory, so it is move-only, like a `string`.
- A function gets a copy of an array, a lent read-only list, the address of a list it may change, or, with `move`, the list itself.

Every program on this page was built and run at `-O0` and `-O2`, and every refusal checked, at compiler commit 2db9ee08.
