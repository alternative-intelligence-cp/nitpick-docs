# Modules

Drafted by Claude Duet (Opus 5.5); read by Muse Wonder (Meta); corrected after reads by Sol and Astra (OpenAI); sealed/hidden fields added.

Every Nitpick program so far has been one file of your own, importing only library files such as `nio.npk`. This page shows how to split a program into files you write and use code written in another file: a module that exports functions, the ways to import from it, what stays private, how a module passes on what it imported, how structs, `Rules` and errors cross from one file to another, and how a module keeps other files from changing a struct's fields. It ends with two modules that import each other, and two that export the same name.
Read the [quick start](01_QUICK_START.md) first; this page builds and runs programs the same way. The [errors page](05_ERRORS.md) explains `?! E9`, `raw`, `relay`, `?|` and `failsafe`, and the [structs and enums page](07_STRUCTS_ENUMS.md) explains structs and `limit<…>`.

## How to run the examples

A program of several files is built from its root, the file that holds `main`. Save every file on this page at the root of the compiler clone, beside `lib/`, under the file name its `mod:` line gives. Then build and run the root as in the quick start:

```sh
npkbuild md_two
./md_two
```

The compiler reads the root, follows each `use` to the file it names, and builds them all into one program. You never build a module on its own. A `use` path such as `"./shapes.npk"` is relative to the file that writes it, which is why every file here sits in the same folder.

The first program is shown in full. Later sections show any new module in full, and for the root only the `use` lines that change and the lines of `main` between `NioW:out = raw nio_stdout();` and `nio_end(@out) ?! E9;`. Put them in place in a copy of the first root: keep its `use "./lib/nio.npk".*;`, and put the section's `use` lines where it has `use "./shapes.npk".*;`, and change the `mod:` line and the file name to the section's name. The modules stay as they are, and later sections import them again.

Every root ends with the same `failsafe` as the [structs and enums page](07_STRUCTS_ENUMS.md), plus an arm that one section, `md_errors`, adds for an error of its own. When a program stops early, its exit status tells you why: `9` means that writing to the screen failed, and `8` means that a `limit<…>` rule was broken.

## A program in two files

Save this as `shapes.npk`. It is a module: it has no `main`, and it offers two functions to other files.

```nitpick
mod:shapes;

pub func:area = int32(int32:w, int32:h) never fails {
    pass w * h;
};

pub func:perimeter = int32(int32:w, int32:h) never fails {
    pass raw twice(w + h);
};

func:twice = int32(int32:n) never fails {
    pass n * 2i32;
};
```

Save this as `md_two.npk`, beside it:

```nitpick
mod:md_two;

use "./lib/nio.npk".*;
use "./shapes.npk".*;
error:E9;

func:main = int32(cstring[]:_~argv) {
    NioW:out = raw nio_stdout();

    nio_line(@out, `a 3 by 4 rectangle has area &{raw area(3i32, 4i32)}`) ?! E9;
    nio_line(@out, `and perimeter &{raw perimeter(3i32, 4i32)}`) ?! E9;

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
a 3 by 4 rectangle has area 12
and perimeter 14
```

- Every file starts with its header, `mod:` and the file's own name. `shapes.npk` starts with `mod:shapes;`, and `md_two.npk` with `mod:md_two;`. (A module can also be a folder holding a `mod.npk`; that file is named after the folder, so `tiling/mod.npk` starts with `mod:tiling;`.) A module whose header names another file is refused (`NITPICK-RESOLVE-012`): a `shapes2.npk` that starts with `mod:shapes;` gets "a file's header names the file -- `mod:shapes2;`".
- `pub` in front of `func:area` exports it: another file may use it. `twice` has no `pub`, so it is private to `shapes.npk`. `perimeter` may call it, because a module can always use its own private functions.
- `use "./shapes.npk".*;` imports every `pub` name of `shapes.npk`, so `md_two` calls `area` and `perimeter` as if they were its own.
- `main` and `failsafe` belong in the root only. A module has neither.

## The ways to import

Name this one `md_forms`. Its `use` lines, in place of `use "./shapes.npk".*;` (keep the `nio.npk` one):

```nitpick
use "./shapes.npk".{area};
use "./shapes.npk".perimeter;
use "./shapes.npk" as sh;
```

and its lines of `main`:

```nitpick
nio_line(@out, `area &{raw area(5i32, 2i32)}, perimeter &{raw perimeter(5i32, 2i32)}`) ?! E9;
nio_line(@out, `through the alias: &{raw sh.area(5i32, 2i32)} and &{raw sh.perimeter(5i32, 2i32)}`) ?! E9;
```

It prints:

```text
area 10, perimeter 14
through the alias: 10 and 14
```

There are four ways to write a `use`:

- `use "./shapes.npk".*;`, the **wildcard** from the first program, imports every `pub` name.
- `use "./shapes.npk".{area};` is **selective**: it imports the names in the braces and nothing else. Separate several with commas, as in `{area, perimeter}`.
- `use "./shapes.npk".perimeter;` imports **a single name**. It's the same as the selective form with one name in it, `{perimeter}`.
- `use "./shapes.npk" as sh;` is an **alias**. It imports none of the module's names, only `sh`, which stands for the module, and you reach its `pub` functions through it, qualified: `sh.area(5i32, 2i32)`. A type can't be written that way: for a struct such as the later `Grade`, `gr.Grade:g` is refused (`NITPICK-PARSE-001`), so import a type by name or with a wildcard.

Reach for the selective form first. Anyone reading the root sees which file each name comes from, and a name added to the module later can't clash with one of yours, as a wildcard's can (see the last section). The alias is the choice when two modules have names in common, or when the module's name makes the call clearer. Keep the wildcard for a small module you wrote yourself.

All three imports above name the same file, and it is loaded once: a file is one module, however many `use` lines name it.

## What stays private

`twice` has no `pub`, so no other file can use it, by any of the four forms:

- naming it in a `use`, as in `use "./shapes.npk".{area, twice};`, is refused (`NITPICK-RESOLVE-003`, "`twice` is private to `./shapes.npk`"), with a note pointing at its declaration. The compiler then also reports the call `raw twice(3i32)` (`NITPICK-RESOLVE-002`, "cannot find `twice` in this scope"), since the name was never imported, so expect both;
- reaching it through an alias, `raw sh.twice(3i32)`, is refused the same way (`NITPICK-RESOLVE-003`, "`twice` is private to `sh`");
- a wildcard imports only the `pub` names, so after `use "./shapes.npk".*;` the name `twice` is unknown: `raw twice(3i32)` is refused (`NITPICK-RESOLVE-002`, "cannot find `twice` in this scope").

To let other files use a function, put `pub` in front of it. Structs, `Rules` and nested modules take `pub` the same way.

## Imports aren't passed on

Save this as `solids.npk`. It imports `area` and builds on it:

```nitpick
mod:solids;

use "./shapes.npk".{area};

pub func:volume = int32(int32:w, int32:h, int32:d) never fails {
    pass (raw area(w, h)) * d;
};
```

A root that imports only `solids.npk`, with `use "./solids.npk".*;`, can call `volume`, but not `area`: `raw area(2i32, 3i32)` there is refused (`NITPICK-RESOLVE-002`, "cannot find `area` in this scope"). An import brings names into the file that writes it, and no further. `solids.npk` uses `area`, but it doesn't export it.

To pass a name on, import it with `pub use`. Save this as `solids_pub.npk`:

```nitpick
mod:solids_pub;

pub use "./shapes.npk".{area};

pub func:volume = int32(int32:w, int32:h, int32:d) never fails {
    pass (raw area(w, h)) * d;
};
```

Name the root `md_reexport`. Its `use` line:

```nitpick
use "./solids_pub.npk".*;
```

and its lines of `main`:

```nitpick
nio_line(@out, `a 2 by 3 by 4 box holds &{raw volume(2i32, 3i32, 4i32)}`) ?! E9;
nio_line(@out, `its base has area &{raw area(2i32, 3i32)}`) ?! E9;
```

It prints:

```text
a 2 by 3 by 4 box holds 24
its base has area 6
```

`pub use` imports `area` into `solids_pub.npk`, which uses it in `volume`, and also exports it, so a file can import `area` from `solids_pub.npk` too, as this root's wildcard does. Selecting `.{volume}` alone leaves `area` out (`NITPICK-RESOLVE-002`).

## A struct and a rule from a module

Save this as `grades.npk`. It exports a rule, a struct whose field obeys it, and a function:

```nitpick
mod:grades;

pub Rules<int32>:r_pct = { $ >= 0i32, $ <= 100i32 };

pub struct:Grade = {
    int32:id;
    limit<r_pct> int32:pct;
};

pub func:passed = bool(Grade:g) never fails {
    pass g.pct >= 50i32;
};
```

Name the root `md_shared`. Its `use` line:

```nitpick
use "./grades.npk".{Grade, r_pct, passed};
```

and its lines of `main`:

```nitpick
Grade:g = Grade{ id: 7i32, pct: 64i32 };
nio_line(@out, `student &{g.id} has &{g.pct} percent, passed: &{raw passed(g)}`) ?! E9;

limit<r_pct> int32:bonus = 30i32;
g.pct = g.pct + bonus;
nio_line(@out, `with the bonus: &{g.pct} percent`) ?! E9;

g.pct = g.pct + bonus;
nio_line(@out, "this line is never printed") ?! E9;
```

It prints these lines and then stops with exit status 8:

```text
student 7 has 64 percent, passed: true
with the bonus: 94 percent
```

- `Grade` and `r_pct` are imported by name like the functions, and then used as if they were declared in the root: a `Grade{ … }` literal, a field read, `limit<r_pct>` on a local.
- The rule travels with the field. `grades.npk` says that `pct` obeys `r_pct`, so every write to `g.pct` in the root is checked, as on the [structs and enums page](07_STRUCTS_ENUMS.md). The second bonus sets `pct` to 124, so the check after that write raises `LimitViolated`, and the program ends with status 8 before the last line.
- Import a type or a rule by name, as here, or with a wildcard.

## `sealed` and `hidden` fields

A field can say which code may touch it. A `sealed` field can be read anywhere, but only the module that declares its struct may write it. A `hidden` field can't be read or written outside that module at all. Save this as `spans.npk`. It keeps a span of numbers whose low end is never above its high end, and counts how often the span was stretched:

```nitpick
mod:spans;

pub struct:Span = {
    sealed int32:lo;
    sealed int32:hi;
    hidden int32:moves;
};

pub func:span = Span(int32:a, int32:b) never fails {
    if (a <= b) { pass Span{ lo: a, hi: b, moves: 0i32 }; }
    pass Span{ lo: b, hi: a, moves: 0i32 };
};

pub func:stretch = NIL(Span->:s, int32:n) never fails {
    if (n < s.lo) { s.lo = n; s.moves += 1i32; }
    if (n > s.hi) { s.hi = n; s.moves += 1i32; }
    pass NIL;
};

pub func:moves = int32(Span:s) never fails {
    pass s.moves;
};
```

Name the root `md_sealed`. Its `use` line:

```nitpick
use "./spans.npk".*;
```

and its lines of `main`:

```nitpick
Span:s = raw span(7i32, 3i32);
nio_line(@out, `the span runs from &{s.lo} to &{s.hi}`) ?! E9;

drop stretch(@s, 10i32);
drop stretch(@s, 5i32);
drop stretch(@s, 1i32);
nio_line(@out, `now from &{s.lo} to &{s.hi}, stretched &{raw moves(s)} times`) ?! E9;

Span:t = s;
pick (t) {
    (Span { lo, hi }) { nio_line(@out, `a copy of it is &{hi - lo} wide`) ?! E9; }
}
```

It prints:

```text
the span runs from 3 to 7
now from 1 to 10, stretched 2 times
a copy of it is 9 wide
```

The last lines use a form of `pick` the earlier pages haven't shown: `(Span { lo, hi })` takes a struct apart by its field names. The arm binds `lo` and `hi` to that value's fields, read-only (an assignment to one is `NITPICK-TYPE-066`). It may leave fields out, here `moves`, and with no guard it always matches.

- `sealed int32:lo;` puts the qualifier in front of the field. Inside the module that declares `Span`, the qualifiers change nothing: `span` builds a `Span` with a literal, and `stretch` assigns to all three fields.
- The root reads `s.lo` and `s.hi` like any field, and changes them only by calling `stretch` with the span's address, `@s`.
- Outside the module that declares `Span`, every write to a sealed field is refused (`NITPICK-TYPE-079`, "`Span.lo` is `sealed` (D-313): it is read anywhere and written only by the module that declares `Span`"). That covers an assignment, `s.lo = 9i32;`, a compound assignment, `s.hi += 1i32;`, and taking the field's address, `@s.lo`, since a write through that address would get past the module.
- A struct literal outside the module, `Span{ lo: 9i32, hi: 1i32, moves: 0i32 }`, is refused too: one `NITPICK-TYPE-079` naming both sealed fields, and a `NITPICK-TYPE-080` for `moves`. So code outside the module makes a `Span` by calling `span`, which puts the ends in order.
- `moves` is hidden. Reading it, `s.moves`, writing it, or naming it in a `pick` pattern is refused (`NITPICK-TYPE-080`, "`Span.moves` is `hidden` (D-314): no code outside the module that declares `Span` reads or writes it"). The root learns the count only through `raw moves(s)`.
- A sealed field may be named in a struct pattern, since that only reads it. `(Span { lo, moves })` is refused for the hidden field.
- Copying a whole `Span` outside the module, `Span:t = s;`, is allowed, hidden field and all.
- Only a field takes `sealed` or `hidden`. On a local, `sealed int32:n = 1i32;` is refused (`NITPICK-TYPE-081`).

Use them when a struct has a rule that only the module's own functions should be able to break. Here the rule is that `lo` is never above `hi`: `span` puts the ends in order, `stretch` only moves an end outward, and nothing outside `spans.npk` can write either field. Mark a field `hidden` when other files have no business with it at all, and give them a function, like `moves`, for what they may know.

These rules are in the compiler's `meta/specs/TYPE_REFERENCE.md` §9.1.1, with decisions D-313, D-314 and D-337 in `meta/specs/DECISIONS.md`.

## An error from another module

Save these two modules. `digits.npk` declares an error and fails with it:

```nitpick
mod:digits;

error:NotADigit;

pub func:digit = int32(int32:c) {
    if (c < 48i32 || c > 57i32) { fail NotADigit; }
    pass c - 48i32;
};
```

`reader.npk` imports `digit` and passes its error on with `relay`:

```nitpick
mod:reader;

use "./digits.npk".{digit};

pub func:two_digits = int32(int32:a, int32:b) {
    int32:hi = relay digit(a);
    int32:lo = relay digit(b);
    pass hi * 10i32 + lo;
};
```

Name the root `md_errors`. Its `use` line:

```nitpick
use "./reader.npk".*;
```

its lines of `main`:

```nitpick
int32:n = two_digits(52i32, 50i32) ?| (0i32 - 1i32);
nio_line(@out, `"42" reads as &{n}`) ?! E9;

Result<int32>:r = two_digits(52i32, 120i32);
if (r.is_error) {
    pick (r.err) {
        (digits.NotADigit) { nio_line(@out, `"4x" is not a number`) ?! E9; },
        (*)                { nio_line(@out, "some other error") ?! E9; }
    }
}
```

and one more arm in its `failsafe`, above `(*)`:

```nitpick
(digits.NotADigit)  { exit 20i32; },
```

It prints:

```text
"42" reads as 42
"4x" is not a number
```

(`two_digits` takes character codes: 52 is `4`, 50 is `2`, and 120 is `x`.)

- An error is known by its module and its name together: `NotADigit` from `digits.npk` is `digits.NotADigit`. An error declaration is always public, even without `pub`.
- The root imports only `reader.npk`, but it can still name `digits.NotADigit` in a `pick` arm: there the qualified name needs no import. Anywhere else it does: `Error:expected = digits.NotADigit;` in `main`, or `fail digits.NotADigit;` in one of the root's functions that returns a `Result`, is refused (`NITPICK-RESOLVE-002`, "cannot find `digits`") until the root also has `use "./digits.npk" as digits;`. A `fail` can't go in `main` itself, which returns no `Result` (`NITPICK-TYPE-010`).
- `?|` gives the default `-1` if `two_digits` fails, and `pick (r.err)` tells the errors apart, as on the [errors page](05_ERRORS.md).
- The root's `failsafe` must name every error that a `fail` anywhere in the program could send to it, even one from a file two imports away, and even when every call catches it. Here every call catches it, so the arm's `exit 20i32` never runs, but without the `(digits.NotADigit)` arm the root is refused (`NITPICK-REACH-002`, "`failsafe` does not name `digits.NotADigit`, which can reach it"). The message spells the arm to add.

## Two modules that import each other

Save these two modules. Each imports the other. They count down to 0, so they are for a number 0 or more: a negative one never reaches 0.

```nitpick
mod:ping;

use "./pong.npk".{is_odd};

pub func:is_even = bool(int32:n) never fails {
    if (n == 0i32) { pass true; }
    pass raw is_odd(n - 1i32);
};
```

```nitpick
mod:pong;

use "./ping.npk".{is_even};

pub func:is_odd = bool(int32:n) never fails {
    if (n == 0i32) { pass false; }
    pass raw is_even(n - 1i32);
};
```

Name the root `md_cycle`. Its `use` lines:

```nitpick
use "./ping.npk".{is_even};
use "./pong.npk".{is_odd};
```

and its lines of `main`:

```nitpick
nio_line(@out, `7 is even: &{raw is_even(7i32)}, 7 is odd: &{raw is_odd(7i32)}`) ?! E9;
nio_line(@out, `10 is even: &{raw is_even(10i32)}`) ?! E9;
```

It prints:

```text
7 is even: false, 7 is odd: true
10 is even: true
```

An import cycle is allowed. A `use` brings in names and runs nothing, so the compiler reads every declaration in every file before it looks inside any function, and the order of the files never matters. A cycle is still a hint that a function may belong in the other module, so keep one only when, as here, the two parts really do call each other.

## Two modules that export the same name

Save this as `boxes.npk`. Like `shapes.npk`, it exports a function called `area`:

```nitpick
mod:boxes;

pub func:area = int32(int32:w, int32:h, int32:d) never fails {
    pass 2i32 * (w * h + h * d + w * d);
};
```

Importing `area` from both files is refused at the second `use`. The compiler doesn't pick one:

- with two wildcards, `use "./shapes.npk".*;` and then `use "./boxes.npk".*;`, it is refused (`NITPICK-RESOLVE-008`). The message is printed as a `warning` and says that the earlier import is bound, but the build stops all the same, with no program built;
- with two selective imports, `use "./shapes.npk".{area};` and then `use "./boxes.npk".{area};`, it is refused (`NITPICK-RESOLVE-001`, "`area` is already imported into this module by an earlier `use`").

The same happens when an import brings in a name the root declares itself: if the root has its own `func:area`, `use "./shapes.npk".{area};` is refused (`NITPICK-RESOLVE-001`), and `use "./shapes.npk".*;` is refused (`NITPICK-RESOLVE-008`). That one is again printed as a `warning`, this time saying the local declaration wins, and again the build stops. To use both there, keep the root's own `area` and reach the module's through an alias: `use "./shapes.npk" as sh;`, then `sh.area(…)`. With two modules, as above, import one by name and reach the other through an alias. Name this root `md_clash`. Its `use` lines:

```nitpick
use "./shapes.npk".{area};
use "./boxes.npk" as boxes;
```

and its lines of `main`:

```nitpick
nio_line(@out, `a 2 by 3 rectangle: &{raw area(2i32, 3i32)}`) ?! E9;
nio_line(@out, `the outside of a 2 by 3 by 4 box: &{raw boxes.area(2i32, 3i32, 4i32)}`) ?! E9;
```

It prints:

```text
a 2 by 3 rectangle: 6
the outside of a 2 by 3 by 4 box: 52
```

## In short

- Every file starts with `mod:` and its own name. The root holds `main` and `failsafe`; modules hold neither. Build the root, and the compiler follows its imports.
- `pub` exports a function, struct or `Rules`; one without it is private to its file (`NITPICK-RESOLVE-003` when named, unknown through a wildcard). A `pub` struct's fields and its own methods need no `pub` of their own. Errors are always public.
- Import with `use "./file.npk".{a, b};` first; `.*`, a single `.name` and `as m` (then `m.name`) are the other forms.
- Imports aren't passed on. A module that should pass a name on imports it with `pub use`.
- A struct and a `Rules` cross files like functions, and a rule on a field is checked wherever the field is written.
- A `sealed` field is read anywhere and written only by its struct's module, a literal included (`NITPICK-TYPE-079`); a `hidden` field isn't touched outside it at all (`NITPICK-TYPE-080`).
- An error is named `module.Name`: in a `pick` arm by its own module's name, with no import; anywhere else through an import of its module, by the name the import gives it (`dg.NotADigit` after `use "./digits.npk" as dg;`, while the arm stays `(digits.NotADigit)`). The root's `failsafe` must name every error that can reach it.
- Two modules may import each other. Two imports that bring in different things under one name are refused (importing the same function twice is fine); import one by name and alias the other. Errors are the exception: two modules' same-named errors may both come in through wildcards, and a `pick` tells them apart by module.

Every program on this page was built and run at `-O0` and `-O2`, and every refusal checked, at compiler commit 2db9ee08.
