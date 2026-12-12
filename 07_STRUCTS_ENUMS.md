# Structs and enums

Drafted by a Claude Code seat (Opus 5.5) and Claude Duet (Opus 5.5), merged by Claude Duet; read by Muse Wonder (Meta); corrected after reads by Sol and Astra (OpenAI).

So far the types have mostly been ones that Nitpick gives you. This page shows how to make types of your own: a **struct**, which groups several named values into one, and an **enum**, which is one of a fixed list of choices, where each choice can carry data of its own.
Read the [quick start](01_QUICK_START.md) first; this page builds and runs programs the same way. The [errors page](05_ERRORS.md) explains `?! E9` and `failsafe`, and the [control flow page](06_CONTROL.md) explains `pick`, which this page uses with enums.

## How to run the examples

The first example is a complete program, and the later ones are pieces to put into a copy of it, as described below. Save each program at the root of the compiler clone, beside `lib/`, under the file name its `mod:` line gives, then build and run it as in the quick start:

```sh
npkbuild se_point
./se_point
```

The first program is shown in full. Later sections show the declarations they add above `main`, and the lines of `main` between `NioW:out = raw nio_stdout();` and `nio_end(@out) ?! E9;`. Put them in place in a copy of the first program, and change the `mod:` line and the file name to the section's name.

Every example ends with the same `failsafe`. When a program stops early, its exit status tells you why: `8` means a field's rule was broken (below), `9` that `nio_line` returned an error while writing to the screen.

## Declaring a struct and making one

Save this as `se_point.npk`:

```nitpick
mod:se_point;
use "./lib/nio.npk".*;
error:E9;

struct:Point = {
    int32:x;
    int32:y;
};

func:main = int32(cstring[]:_~argv) {
    NioW:out = raw nio_stdout();

    Point:p = Point{ x: 3i32, y: 4i32 };
    nio_line(@out, `p is (&{p.x}, &{p.y})`) ?! E9;

    p.x = 10i32;
    p.y += 1i32;
    nio_line(@out, `now p is (&{p.x}, &{p.y})`) ?! E9;

    Point:q = Point{ x: 1i32, y: 2i32 };
    Point:r = q;
    r.x = 99i32;
    nio_line(@out, `q is (&{q.x}, &{q.y}), r is (&{r.x}, &{r.y})`) ?! E9;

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
p is (3, 4)
now p is (10, 5)
q is (1, 2), r is (99, 2)
```

- `struct:Point = { … };` declares a new type named `Point`. Each field is written like a binding, type first: `int32:x;`. The declaration ends with `};` like a function's.
- `Point{ x: 3i32, y: 4i32 }` is a struct literal: the type's name, then a value for each field by name.
- A literal must give **every** field a value. There is no default, so `Point{ x: 3i32 }` is refused (`NITPICK-TYPE-027`: "this literal does not give it a value"). A name the struct doesn't have, such as `z: 5i32`, is refused too.
- `p.x` reads a field, and `p.x = 10i32;` writes one. The other assignment forms work on a field as well, as `p.y += 1i32;` shows. A form that can fail in a new way, such as `p.y /= 2i32;`, needs that error in `failsafe` too, here `DivByZero` and `DivOverflow` (`NITPICK-REACH-002` without them; the [errors page](05_ERRORS.md) explains).
- `Point:r = q;` copies `q`. `r` is a separate value, so changing `r.x` leaves `q` as it was. That holds for a struct whose fields are plain data, like these numbers. (A struct that owns memory, such as one with a `string` field, follows the ownership rules instead, which [page 8](08_STRINGS_MOVES.md) covers.)

A field can itself be a struct; the next section's `Box` holds two `Point`s, and `b.low.x` reads through both.

## Structs as parameters and results

Name this one `se_params`. It puts these declarations above `main`, in place of the first program's `Point`:

```nitpick
struct:Point = {
    int32:x;
    int32:y;
};

struct:Box = {
    Point:low;
    Point:high;
};

func:shifted = Point(Point:p, int32:dx, int32:dy) never fails {
    p.x += dx;
    p.y += dy;
    pass p;
};

func:area = int32(Box:b) never fails {
    pass (b.high.x - b.low.x) * (b.high.y - b.low.y);
};

func:make_box = Box(Point:corner, int32:w, int32:h) never fails {
    pass Box{ low: corner, high: raw shifted(corner, w, h) };
};
```

and its `main` runs:

```nitpick
Point:start = Point{ x: 1i32, y: 2i32 };
Point:moved = raw shifted(start, 5i32, -1i32);
nio_line(@out, `start is still (&{start.x}, &{start.y})`) ?! E9;
nio_line(@out, `moved is (&{moved.x}, &{moved.y})`) ?! E9;

Box:b = raw make_box(start, 4i32, 3i32);
nio_line(@out, `the box runs from (&{b.low.x}, &{b.low.y}) to (&{b.high.x}, &{b.high.y})`) ?! E9;
nio_line(@out, `its area is &{raw area(b)}`) ?! E9;
```

It prints:

```text
start is still (1, 2)
moved is (6, 1)
the box runs from (1, 2) to (5, 5)
its area is 12
```

- A struct is a type like any other: a parameter can take one, and a function can return one with `pass`.
- `shifted` gets its own copy of `p`. It changes the copy and passes it back, so the caller's `start` is still `(1, 2)` afterwards. To get the changed value, use the result.
- `make_box` builds its result with a struct literal and passes it out directly.
- These functions are `never fails`, so `raw` takes the value out of their `Result`, as in the quick start.

## A struct that never changes: `fixed`

`fixed` works on a struct binding just as it does on a number: the value is written once and never again. The one write is usually where it is declared, as here; a local can also be declared without a value, `fixed Point:p;`, and get its whole value from one later assignment. Name this one `se_fixed`; it declares the same `Point` as `se_point`:

```nitpick
fixed Point:origin = Point{ x: 0i32, y: 0i32 };
Point:p = origin;
p.x = 4i32;
nio_line(@out, `origin is (&{origin.x}, &{origin.y}), p is (&{p.x}, &{p.y})`) ?! E9;
```

It prints:

```text
origin is (0, 0), p is (4, 0)
```

- Reading `origin`, and copying it into a plain binding, is fine. The copy `p` is not `fixed`, so it can change.
- `fixed` covers every part of the value. Writing one field, `origin.x = 1i32;`, is refused (`NITPICK-TYPE-086`), and so is assigning the whole binding again, `origin = Point{ x: 1i32, y: 1i32 };` (`NITPICK-ASSIGN-002`).

## A field with a rule: `limit<Rules>`

Some fields only make sense within a range: a percentage from 0 to 100, say. A field can carry a rule that is checked every time the field is written. Name this one `se_limit`:

```nitpick
Rules<int32>:r_percent = { $ >= 0i32, $ <= 100i32 };

struct:Gauge = {
    int32:id;
    limit<r_percent> int32:level;
};
```

and its `main` runs:

```nitpick
Gauge:g = Gauge{ id: 7i32, level: 40i32 };
nio_line(@out, `gauge &{g.id} reads &{g.level}`) ?! E9;
g.level += 50i32;
nio_line(@out, `gauge &{g.id} reads &{g.level}`) ?! E9;
g.level += 20i32;
nio_line(@out, `gauge &{g.id} reads &{g.level}`) ?! E9;
```

It prints:

```text
gauge 7 reads 40
gauge 7 reads 90
```

and exits with status 8.

- `Rules<int32>:r_percent = { … };` declares a rule about one `int32` value. Inside it, `$` stands for that value, and every clause between the braces must hold.
- `limit<r_percent> int32:level;` attaches the rule to the field.
- A rule talks about its own field and nothing else: `$` is the only field value its clauses can name. A bound can be a module constant, such as `{ $ <= top }` after `fixed int32:top = 4i32;`, but not another field (`NITPICK-RESOLVE-002`).
- The rule is checked at every write to the field: the value in a struct literal, an assignment and a compound assignment like `+=`. It holds in every build: the check runs at -O0 and -O2 alike, and only a verified build leaves out a check it has proved can't fail.
- Here `40` and `90` are fine. Adding `20` gives `110`, so the program stops with `LimitViolated`, and `failsafe` exits 8. The last line is never printed.
- The rule must also hold for `0`. A number field can end up holding that "empty" value without any write that the check sees, so a rule like `{ $ >= 1i32 }` is refused where it is attached (`NITPICK-TYPE-077`). For the same reason a rule can be attached only to a plain integer, `bool`, `char8`, `char16` or `char32` field; on a `flt64` or `tbb8` field it is refused too.

Fields can also be marked `sealed`, so that only the module that declares the struct may write them, or `hidden`, so that only that module may touch them at all. Those belong with modules, and the [modules page](10_MODULES.md#sealed-and-hidden-fields) covers them.

## Enums: one of a fixed list

An enum lists every choice a value of its type can be. Name this one `se_enum`:

```nitpick
enum:Dir = { North; East; South; West; };

func:turn_right = Dir(Dir:d) never fails {
    Dir:next = pick (d) {
        (Dir.North) { give Dir.East; },
        (Dir.East)  { give Dir.South; },
        (Dir.South) { give Dir.West; },
        (Dir.West)  { give Dir.North; }
    };
    pass next;
};

func:name = string(Dir:d) never fails {
    string:s = pick (d) {
        (Dir.North) { give "north"; },
        (Dir.East)  { give "east"; },
        (Dir.South) { give "south"; },
        (Dir.West)  { give "west"; }
    };
    pass s;
};

enum:Coin = {
    Penny = 1i32;
    Nickel = 5i32;
    Dime = 10i32;
    Quarter = 25i32;
};

func:coin_name = string(Coin:c) never fails {
    string:s = pick (c) {
        (Coin.Penny)   { give "penny"; },
        (Coin.Nickel)  { give "nickel"; },
        (Coin.Dime)    { give "dime"; },
        (Coin.Quarter) { give "quarter"; }
    };
    pass s;
};
```

and its `main` runs:

```nitpick
Dir:facing = Dir.North;
till(5i32, 1i32) {
    nio_line(@out, `facing &{raw name(facing)}`) ?! E9;
    facing = raw turn_right(facing);
}
if (facing == Dir.East) {
    nio_line(@out, "five right turns leave you facing east") ?! E9;
}

nio_line(@out, `North is &{Dir.North =>! int32} and West is &{Dir.West =>! int32}`) ?! E9;

Coin[4]:pocket = [Coin.Penny, Coin.Dime, Coin.Quarter, Coin.Dime];
int32:total = 0i32;
for (Coin:c in pocket) {
    int32:cents = c =>! int32;
    nio_line(@out, `&{raw coin_name(c)}: &{cents}`) ?! E9;
    total += cents;
}
nio_line(@out, `together: &{total} cents`) ?! E9;
```

It prints:

```text
facing north
facing east
facing south
facing west
facing north
five right turns leave you facing east
North is 0 and West is 3
penny: 1
dime: 10
quarter: 25
dime: 10
together: 46 cents
```

- `enum:Dir = { North; East; South; West; };` declares the type `Dir` with four **variants**. You name one with the type in front: `Dir.North`.
- `==` compares two values of the same enum when its variants carry no data. An enum whose variants carry data, like the next section's `Shape`, has no built-in `==` (`NITPICK-TYPE-034`); write `#[derive(Eq)]` on the line before its `enum:`, and compare with `a.eq(b) ?| false`. That works for `Shape`; where a variant carries something with no `==` of its own, such as an array, the derive is refused (`NITPICK-DERIVE-006`), and you implement `Eq` yourself (the [generics and traits page](11_GENERICS_TRAITS.md) shows how).
- `pick` is how you act on an enum. `turn_right` and `name` use `pick` as a value: each arm hands its result out with `give`, as on the control flow page.
- Behind each variant is a whole number, its **tag**, and `=>! int32` reads it as a number. `Dir` gives no numbers, so its tags are the positions, 0, 1, 2 and 3. `Coin` gives its own instead: `Penny = 1i32;`, and the loop adds them up.
- An enum gives every variant a value or none of them, and a variant that carries data can't have one. A mix such as `{ Ok = 200i32; NotFound; }` is refused (`NITPICK-TYPE-093`), because a reader could easily guess the wrong number for `NotFound`. The same code refuses a value that is not a plain number written out, such as `-3i32`, a value too big for the tag's type, `int32`, and two variants with the same value.
- There is a way back too: for an `int32:n` holding a stored tag, `n =>! Coin` gives the `Coin` with that tag (the compiler takes your word that `n` is one of them), but an enum whose variants carry data, like the next section's `Shape`, refuses it (`NITPICK-TYPE-032`).

## Enums that carry data

A variant can carry values of its own. Name this one `se_shape`:

```nitpick
enum:Shape = {
    Square(int64);
    Rect(int64, int64);
    Dot;
};

func:area = int64(Shape:s) never fails {
    int64:a = pick (s) {
        (Shape.Square(side)) { give side * side; },
        (Shape.Rect(w, h))   { give w * h; },
        (Shape.Dot)          { give 0i64; }
    };
    pass a;
};

func:has_corners = bool(Shape:s) never fails {
    bool:b = pick (s) {
        (Shape.Dot) { give false; },
        (*)         { give true; }
    };
    pass b;
};
```

and its `main` runs:

```nitpick
Shape[3]:shapes = [Shape.Square(3i64), Shape.Rect(2i64, 5i64), Shape.Dot];
for (Shape:s in shapes) {
    pick (s) {
        (Shape.Square(side)) { nio_line(@out, `a square with side &{side}`) ?! E9; },
        (Shape.Rect(w, h))   { nio_line(@out, `a &{w} by &{h} rectangle`) ?! E9; },
        (Shape.Dot)          { nio_line(@out, "a dot") ?! E9; }
    }
    nio_line(@out, `  area &{raw area(s)}, corners &{raw has_corners(s)}`) ?! E9;
}
```

It prints:

```text
a square with side 3
  area 9, corners true
a 2 by 5 rectangle
  area 10, corners true
a dot
  area 0, corners false
```

- `Square(int64);` says that a `Square` carries one `int64`; `Rect(int64, int64);` carries two; `Dot;` carries nothing. A `Shape` is exactly one of the three, together with that variant's data.
- `Shape.Rect(2i64, 5i64)` makes a value, much as a function call would.
- The only way to reach the data is through `pick`. An arm such as `(Shape.Rect(w, h))` matches a `Rect` and gives its two values the read-only names `w` and `h` for that arm: `w = 3i64;` is refused (`NITPICK-TYPE-066`). To change one, copy it into a local first, `int64:wide = w;`. You can only read the data of the variant the value actually holds.
- Variants of different kinds can sit in one array, because they are all `Shape`s.
- `has_corners` uses `(*)`, which matches every value the arms before it don't take. Here that is the right answer: anything that isn't a `Dot` has corners.

### Why a `pick` must cover every variant

The compiler refuses a `pick` over an enum that leaves out a variant. Drop the `(Shape.Dot)` arm from the `pick` above and the program no longer builds: `NITPICK-PICK-001`, "this `pick` does not cover Dot".

This is what makes enums safe to grow. If you later add a `Circle` variant to `Shape`, every `pick` that doesn't handle it stops compiling, and the compiler shows you each place to update. Nothing can slip past every arm unseen.

`(*)` changes that. `has_corners` would still compile after you add `Circle`, because its `(*)` arm takes `Circle` too, and it would say a circle has corners. So use `(*)` only where "everything else" really is the right answer for variants that don't exist yet, and name each variant everywhere else, as `area` does.

Structs and enums can also take type parameters, such as an enum that holds a value of any one type. The [generics and traits page](11_GENERICS_TRAITS.md) covers generic structs and functions, and [generic enums](11_GENERICS_TRAITS.md#an-enum-for-several-types) too.

## In short

- `struct:Name = { type:field; … };` declares a struct; `Name{ field: value, … }` makes one, and must give every field.
- `s.field` reads and writes a field. A struct of plain data is copied by `=` and when passed to a function.
- A `fixed` struct binding can't be changed at all, whole or field by field.
- `limit<Rules>` on a field holds at every write to it, in every build, and stops the program with `LimitViolated` if the rule breaks. The rule goes on a plain integer, `bool`, `char8`, `char16` or `char32` field and must allow its empty value: `0` for a number, `false` for a `bool` (`NITPICK-TYPE-077`).
- `enum:Name = { A; B; };` lists the variants; each has a whole-number tag, its position or one you give to every variant.
- A variant can carry data, `V(type, …)`, and `pick` with `(Name.V(a, …))` is how you read it.
- A `pick` over an enum must cover every variant, so adding a variant shows you every place that needs it. `(*)` gives that up for the variants it takes.

Every program on this page was built and run at `-O0` and `-O2`, and every refusal checked, at compiler commit 2db9ee08.
