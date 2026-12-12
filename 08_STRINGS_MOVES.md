# Strings and moves

Drafted by Claude Duet (Opus 5.5); read by Muse Wonder (Meta); corrected after reads by Sol and Astra (OpenAI).

A number is just bits, and `=` copies them. A `string` is different: it can own a block of memory that holds its text, and Nitpick makes sure every such block has exactly one owner, so it is freed at most once. This page shows what that means in practice: what `=` does with a string, what happens when you pass one to a function or return one, how `move` hands a string to a new owner, and how all of this carries over to a struct with a `string` field.
Read the [quick start](01_QUICK_START.md) first; this page builds and runs programs the same way. The [errors page](05_ERRORS.md) explains `?! E9` and `failsafe`, and the [structs and enums page](07_STRUCTS_ENUMS.md) explains structs.

## How to run the examples

The first example is a complete program, and the later ones are pieces to put into a copy of it, as described below. Save each program at the root of the compiler clone, beside `lib/`, under the file name its `mod:` line gives, then build and run it as in the quick start:

```sh
npkbuild sm_owns
./sm_owns
```

The first program is shown in full. Later sections show the declarations they add above `main`, and the lines of `main` between `NioW:out = raw nio_stdout();` and `nio_end(@out) ?! E9;`. Put them in place in a copy of the first program, and change the `mod:` line and the file name to the section's name.

Every example ends with the same `failsafe` as the [structs and enums page](07_STRUCTS_ENUMS.md). When a program stops early, its exit status tells you why: `9` means that `nio_line` returned an error while writing to the screen, and `92` that memory ran out.

## A string owns its text

Save this as `sm_owns.npk`:

```nitpick
mod:sm_owns;
use "./lib/nio.npk".*;
error:E9;

func:main = int32(cstring[]:_~argv) {
    NioW:out = raw nio_stdout();

    string:greeting = "hello";
    string:longer = greeting + ", world";
    nio_line(@out, `greeting is &{greeting}, &{greeting.len} bytes`) ?! E9;
    nio_line(@out, `longer is &{longer}, &{longer.len} bytes`) ?! E9;

    greeting = greeting + "!";
    nio_line(@out, `greeting is now &{greeting}`) ?! E9;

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
greeting is hello, 5 bytes
longer is hello, world, 12 bytes
greeting is now hello!
```

- A `string` is a small header (where the text is, how long it is, how much room there is) and its text. A literal such as `"hello"` owns no block: its text is part of the program, and its room, `greeting.cap`, is 0. A string made while the program runs, such as `greeting + ", world"`, gets a block of memory of its own, and its binding owns that block (an empty result, such as `"" + ""`, needs none).
- `greeting.len` is the length in bytes, an `int64`.
- `greeting + ", world"` makes a **new** string with its own block. `greeting` keeps its own text, as the first line shows.
- `greeting = greeting + "!";` builds the new text first, then gives it to `greeting`, which now owns a block. Whatever block a string owned before such an assignment is freed at that point, because nothing owns it any more; here the old text was the literal, so there was nothing to free.
- When a binding's block ends, the string it owns is freed; that and an assignment over it, as above, are how a string is released. `exit`, which ends these programs' `main`, frees nothing: the program stops, and the operating system takes back all its memory. `drop` has nothing to do with it: `drop greeting;` is refused (`NITPICK-TYPE-007`, "`drop` needs a `Result`, and this is `string`"). To free a string early, declare it inside an inner block `{ … }` that ends where you want it gone.
- `cstring`, the type of each element of `main`'s `argv`, follows the same rules as `string` for owning, lending, `move` and `.clone()`, but has no `+`, `.eq` or `.cmp` (`NITPICK-TYPE-008`, `NITPICK-TYPE-019`). These pages don't use it: `_~argv` discards `argv`.

## `=` does not copy a string

With a number, `int32:b = a;` makes a second copy. With a string that could give one block two owners, and both would free it. So `=` is refused for every `string`, even one holding a literal, which owns no block:

```nitpick
string:first = "draft";
string:second = first;
nio_line(@out, second) ?! E9;
```

The error is `NITPICK-TYPE-046`: "`string` owns storage that is released at scope exit, so it is move-only". There are two ways to say what you mean instead: make a real copy with `.clone()` (this section), or hand the string over with `move` (two sections down).

Name this one `sm_clone`. Note the `raw` in `if (raw first.eq(third))`: `.eq` returns a `Result`, like the other string methods here, so `raw` takes its `bool`.

```nitpick
string:first = "draft";
string:second = first.clone() ?! E9;
second = second + " two";
nio_line(@out, `first is &{first}, second is &{second}`) ?! E9;

string:third = first.clone() ?! E9;
if (raw first.eq(third)) {
    nio_line(@out, "first and third hold the same text") ?! E9;
}
if (raw first.eq(second)) {
    nio_line(@out, "first and second hold the same text") ?! E9;
} else {
    nio_line(@out, "first and second differ") ?! E9;
}
```

It prints:

```text
first is draft, second is draft two
first and third hold the same text
first and second differ
```

- `first.clone()` makes a second string with its own block and the same text. `second` owns that copy, so changing `second` leaves `first` as it was.
- `.clone()` returns a `Result`, so use it like any other `Result`; here `?! E9` takes the copy. Unlike `.eq` below, `.clone()` isn't declared `never fails`, so `raw first.clone()` is refused (`NITPICK-TYPE-042`). Running out of memory for the copy doesn't come back as that error: the program stops with `HeapOom`, and `failsafe` exits 92. Writing `string:second = first.clone();` is refused (`NITPICK-TYPE-007`, "expected `string`, found `Result<string>`").
- To compare two strings, use `.eq`. `a == b` is refused on a string (`NITPICK-TYPE-034`: "`string` has no built-in `==`"). `.eq` is a method that can't fail, so `raw first.eq(third)` takes its `bool`, as `raw` does for any such call (the [errors page](05_ERRORS.md) explains `raw`). Without `raw`, `if (first.eq(third))` is refused (`NITPICK-TYPE-007`: "this must be a `bool`, and is `Result<bool>`").
- To put two strings in order, use `.cmp`. `a < b` is refused on a string, as `==` is (`NITPICK-TYPE-008`: "`string` has no ordering"). `a.cmp(b)` returns a `Result<Ordering>` that can't fail, so `raw a.cmp(b)` gives the `Ordering`, `Less`, `Equal` or `Greater`, by the bytes of the text, and a `pick` sorts it out, as `sm_order` below does. Without `raw`, `Ordering:o = a.cmp(b);` is refused (`NITPICK-TYPE-007`, "expected `Ordering`, found `Result<Ordering>`").

Name this one `sm_order`; it adds this function:

```nitpick
func:order = string(string:a, string:b) never fails {
    pick (raw a.cmp(b)) {
        (Ordering.Less)    { pass "comes before"; },
        (Ordering.Equal)   { pass "is the same as"; },
        (Ordering.Greater) { pass "comes after"; }
    }
};
```

and these lines in `main`:

```nitpick
string:a = "apple";
string:b = "banana";
string:c = "app";
nio_line(@out, `&{a} &{raw order(a, b)} &{b}`) ?! E9;
nio_line(@out, `&{a} &{raw order(a, c)} &{c}`) ?! E9;
nio_line(@out, `&{b} &{raw order(b, b)} &{b}`) ?! E9;
```

It prints:

```text
apple comes before banana
apple comes after app
banana is the same as banana
```

## Passing a string to a function

Name this one `sm_lend`; it adds these functions:

```nitpick
func:letters = int64(string:s) never fails {
    pass s.len;
};

func:shout = string(string:s) never fails {
    pass s + "!";
};
```

and these lines in `main`:

```nitpick
string:name = "Ada";
int64:n = raw letters(name);
string:loud = raw shout(name);
nio_line(@out, `&{name} has &{n} letters; &{loud}`) ?! E9;
```

It prints:

```text
Ada has 3 letters; Ada!
```

- `s.len` counts bytes, so `letters` counts letters only in text like `Ada`, where each letter is one byte: for `Zoë` it gives 4.
- A plain parameter such as `string:s` **lends** the string to the function. The function can read it, and the caller still owns it afterwards: `name` is printed after both calls.
- A lent string is read-only. `s = s + "!";` inside the function is refused (`NITPICK-TYPE-085`: "a plain parameter of an owning type is LENT"). Build a new string instead, as `shout` does.
- `pass s + "!";` returns a new string, and the caller owns it: `loud` would be freed when its block ends, but `main` ends with `exit`, so the operating system takes that memory back instead.

## Handing a string over with `move`

Name this one `sm_move`; it adds this function:

```nitpick
func:keep = int64(move string:s) never fails {
    pass s.len;
};
```

and these lines in `main`:

```nitpick
string:name = "Ada";
string:other = move(name);
int64:n = raw keep(move(other));
nio_line(@out, `kept &{n} bytes`) ?! E9;

name = "Grace";
nio_line(@out, `name is now &{name}`) ?! E9;
```

It prints:

```text
kept 3 bytes
name is now Grace
```

- `move(name)` hands the string to a new owner. `other` now holds the text, and `name` holds nothing. (These are literals, so there is no block to free; a string that owns one moves the same way.)
- After a move the old binding can't be read. Reading `name` before the next line would be refused (`NITPICK-MOVE-001`: "this binding was moved out of and is invalid until it is assigned again"). Moving it a second time is refused the same way.
- Assigning a new value makes it usable again: `name = "Grace";` is fine, and `name` then holds the new text.
- `move string:s` declares a parameter that **takes** the string. The caller writes `move(other)` at the call, so every hand-over is visible where it happens; a new string, such as `"Ada" + "!"`, goes in as it is. The function then owns `s`, and frees it when it returns, unless it has handed it on: back with `pass s;`, to another `move` parameter, or into a struct it returns.
- A function with a plain parameter can't pass it on to a `move` parameter, because it was only lent the string. `pass raw keep(move(s));` there is refused (`NITPICK-TYPE-047`: "this parameter was lent, not given"). Declare the parameter `move` instead.

## A struct with a `string` field

The [structs and enums page](07_STRUCTS_ENUMS.md) copied a struct with `=`. That works only for a struct whose fields are plain data. A struct with a `string` field owns that string, so it follows the same rules as a string, though it has no `.clone()` of its own (`NITPICK-TYPE-019`) unless you write `#[derive(Clone)]` on the line before its `struct:`. Name this one `sm_struct`; it adds these declarations:

```nitpick
struct:Label = {
    string:text;
    int32:uses;
};

func:describe = string(Label:l) never fails {
    pass `&{l.text} (used &{l.uses} times)`;
};

func:retire = int32(move Label:l) never fails {
    pass l.uses;
};
```

and these lines in `main`:

```nitpick
Label:a = Label{ text: "draft", uses: 2i32 };
nio_line(@out, raw describe(a)) ?! E9;

a.uses += 1i32;
a.text = a.text + " v2";
nio_line(@out, raw describe(a)) ?! E9;

Label:b = move(a);
int32:n = raw retire(move(b));
nio_line(@out, `retired after &{n} uses`) ?! E9;

a = Label{ text: "fresh", uses: 0i32 };
nio_line(@out, raw describe(a)) ?! E9;
string:copy = a.text.clone() ?! E9;
nio_line(@out, `a copy of its text: &{copy}`) ?! E9;
```

It prints:

```text
draft (used 2 times)
draft v2 (used 3 times)
retired after 3 uses
fresh (used 0 times)
a copy of its text: fresh
```

- `describe` takes a plain parameter, so the whole `Label` is lent to it, string and all, and `a` is still usable after the call.
- `a.text = a.text + " v2";` builds new text and stores it in the field. Old text that owned a block would be freed; here it was the literal `"draft"`, so there was nothing to free.
- `Label:b = a;` is refused (`NITPICK-TYPE-046`, "`Label` owns storage … so it is move-only"), just as for a string. `move(a)` hands over the whole struct, and `retire` takes it with a `move` parameter.
- Moving any field out of a struct, even a number, makes the whole binding unusable until it is assigned again, though only that field is handed over. After `string:t = move(a.text);`, reading `a.uses` is refused (`NITPICK-MOVE-001`), even though `uses` is a number. Move the whole struct, or `.clone()` the field, as the last lines do. To copy a number field, just read it: `int32:n = a.uses;`, with no `move`.
- Assigning a whole new `Label` to `a` makes it usable again.

## In short

- A non-empty `string` made while the program runs owns its text. It is freed when its binding's block ends (at `exit` the operating system takes it back), never by `drop`.
- `=` from one string binding to another is refused. Write `.clone()` for a copy (it returns a `Result`) or `move(...)` to hand it over. A `fixed` string can be lent or cloned but not moved (`NITPICK-TYPE-084`).
- `+` makes a new string; compare strings with `.eq`, not `==`, and order them with `.cmp`, not `<`.
- A plain parameter lends a string: the function reads it and the caller keeps it. A `move` parameter takes it, and the caller writes `move(...)`.
- A moved-from binding can't be read until you assign it again.
- A struct with a `string` field follows the same rules, and moving any of its fields makes its whole binding unusable.

Every program on this page was built and run at `-O0` and `-O2`, and every refusal checked, at compiler commit 2db9ee08.
