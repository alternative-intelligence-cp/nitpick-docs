# Generics and traits

Drafted by Claude Duet (Opus 5.5); read by Muse Wonder (Meta); corrected after reads by Sol and Astra (OpenAI); generic enums added.

So far each parameter of a function you wrote, and each field of a struct, has had its type fixed where it was declared. This page shows how to let the caller choose the type instead, and so write one function for several types, one struct that can hold several types, and one enum that can carry them, with a type parameter `T`. It then shows how to say what a type can do, with a trait, and how a generic function asks for that, with a bound.
Read the [quick start](01_QUICK_START.md) first; this page builds and runs programs the same way. The [numbers page](04_NUMBERS.md) explains the number types and their suffixes, the [errors page](05_ERRORS.md) explains `?! E9`, `raw`, `never fails` and `failsafe`, the [structs and enums page](07_STRUCTS_ENUMS.md) explains structs, and the [arrays and lists page](09_ARRAYS_LISTS.md) first used the `::<int64>` in `list_init::<int64>(4i64)`, which this page explains.

## How to run the examples

The first example is a complete program, and the later ones are pieces to put into a copy of it, as described below. Save each program at the root of the compiler clone, beside `lib/`, under the file name its `mod:` line gives, then build and run it as in the quick start:

```sh
npkbuild gt_choose
./gt_choose
```

The first program is shown in full. Later sections show the declarations they add above `main`, and the lines of `main` between `NioW:out = raw nio_stdout();` and `nio_end(@out) ?! E9;`. Put them in place in a copy of the first program, and change the `mod:` line and the file name to the section's name.

Every example ends with the same `failsafe` as the [structs and enums page](07_STRUCTS_ENUMS.md). Every program on this page exits with status 0.

The types on this page are plain data: numbers, and plain structs and enums built from them. Generics over strings, lists and other types that own memory follow further rules and are left for a later page.

## One function for several types

Save this as `gt_choose.npk`:

```nitpick
mod:gt_choose;
use "./lib/nio.npk".*;
error:E9;

func:choose<T: Copy> = T(bool:first, T:a, T:b) never fails {
    if (first) { pass a; }
    pass b;
};

func:main = int32(cstring[]:_~argv) {
    NioW:out = raw nio_stdout();

    int32:small = raw choose(true, 3i32, 9i32);
    int64:big = raw choose(false, 3i64, 9000000000i64);
    flt64:half = raw choose(true, 0.5f64, 1.5f64);
    nio_line(@out, `choose gave &{small}, &{big} and &{half}`) ?! E9;

    int64:n = raw choose::<int64>(false, 10, 20);
    nio_line(@out, `with ::<int64> it gave &{n}`) ?! E9;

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

```
choose gave 3, 9000000000 and 0.5
with ::<int64> it gave 20
```

- `func:choose<T: Copy>` declares a **type parameter** `T`, in angle brackets after the function's name. Inside `choose`, `T` stands for whatever type the caller uses; the parameters `a` and `b` and the result are all `T`.
- The compiler makes one copy of `choose` for each type it is called with: here `int32`, `int64` and `flt64`. The body itself is checked only once, against its bounds, as the section on bounds below explains.
- `: Copy` is a **bound**, which the section on bounds below explains. This one says that a `T` can be copied, so `pass a;` hands out a copy of `a`. Every number type has it. A struct doesn't unless you give it `Copy`, even one of plain numbers that `=` copies, like the `Point` on the [arrays and lists page](09_ARRAYS_LISTS.md): `choose` with two of them is refused (`NITPICK-TYPE-017`, "`Point` does not implement `Copy`"). Writing `#[derive(Copy)]` on the line before a plain struct's `struct:` gives it `Copy`, once every struct among its fields has `Copy` too (`NITPICK-TYPE-087` otherwise). Without the bound, `func:choose<T>` is refused (`NITPICK-TYPE-047`, "this parameter was lent, not given"), because `a` and `b` are lent to `choose`, not given, so `pass a;` would hand out something `choose` doesn't own (the [strings and moves page](08_STRINGS_MOVES.md) has the lent and given rules). The body is refused as written, whatever types it is called with. With `T: Copy`, `pass a;` hands out a copy instead.
- Usually the compiler works `T` out from the arguments, and you write nothing: `choose(true, 3i32, 9i32)` is `choose` at `int32`. Both values must be the same `T`, so `choose(true, 3i32, 9i64)` is refused (`NITPICK-TYPE-007`, "expected `int32`, found `int64`").
- When the arguments don't settle `T`, write it yourself with the **turbofish**, `::<…>` after the function's name: `choose::<int64>(false, 10, 20)`. The literals `10` and `20` have no suffix, so they take `T`'s type, `int64`. Without the turbofish, `choose(false, 10, 20)` is refused (`NITPICK-TYPE-022`, "`T` cannot be inferred from this call to `choose`; write it with the turbofish").
- This is why the [arrays and lists page](09_ARRAYS_LISTS.md) writes `list_init::<int64>(4i64)`: the only argument is the room to make, so nothing in the call says what the list holds.

## A struct for several types

A struct can take a type parameter too. Name this one `gt_pair`. It adds:

```nitpick
struct:Pair<T> = {
    T:first;
    T:second;
};

func:first_of<T: Copy> = T(Pair<T>:p) never fails {
    pass p.first;
};
```

and its `main` runs:

```nitpick
Pair<int32>:size = Pair{first: 640i32, second: 480i32};
Pair<flt64>:span = Pair{first: -1.5f64, second: 2.25f64};
nio_line(@out, `size is &{size.first} by &{size.second}`) ?! E9;
nio_line(@out, `span runs from &{span.first} to &{span.second}`) ?! E9;

size.second = 360i32;
nio_line(@out, `size is now &{size.first} by &{size.second}`) ?! E9;
nio_line(@out, `the first of each: &{raw first_of(size)} and &{raw first_of(span)}`) ?! E9;
```

It prints:

```
size is 640 by 480
span runs from -1.5 to 2.25
size is now 640 by 360
the first of each: 640 and -1.5
```

- `struct:Pair<T>` has two fields of type `T`. `Pair<int32>` is a pair of `int32`s and `Pair<flt64>` a pair of `flt64`s: two different types made from one declaration.
- In a type, the type argument goes in plain angle brackets: `Pair<int32>:size`. The literal names the struct alone, `Pair{first: 640i32, second: 480i32}`, and the binding's type says what `T` is. Writing `Pair<int32>{first: 640i32, …}` is refused (`NITPICK-PARSE-002`, "expected an expression").
- Fields are read and written as in any struct.
- `first_of` takes a `Pair<T>` and gives its first field. It is called at `Pair<int32>` and at `Pair<flt64>`, and the compiler works out `T` from the pair each time.

## An enum for several types

An enum can take a type parameter too, so that one declaration carries a value of whichever type you choose. Name this one `gt_enum`. It declares `Found`, which either holds the value that was found or says that nothing was, a plain struct to put in it, and two functions that use it:

```nitpick
enum:Found<T> = {
    At(T);
    Nowhere;
};

struct:Point = {
    int32:x;
    int32:y;
};

func:first_over = Found<int32>(int32[5]:xs, int32:bar) never fails {
    for (int32:x in xs) {
        if (x > bar) { pass Found.At(x); }
    }
    pass Found.Nowhere;
};

func:or_else<T: Copy> = T(Found<T>:f, T:fallback) never fails {
    T:r = pick (f) {
        (Found.At(v))   { give v; },
        (Found.Nowhere) { give fallback; }
    };
    pass r;
};
```

and its `main` runs:

```nitpick
int32[5]:xs = [4i32, 9i32, 2i32, 15i32, 7i32];
Found<int32>:a = raw first_over(xs, 8i32);
pick (a) {
    (Found.At(x))   { nio_line(@out, `the first number over 8 is &{x}`) ?! E9; },
    (Found.Nowhere) { nio_line(@out, "no number is over 8") ?! E9; }
}

Found<int32>:b = raw first_over(xs, 20i32);
Found<int32>:none = Found.Nowhere;
nio_line(@out, `or_else gives &{raw or_else(b, 0i32)}, &{raw or_else(Found.At(5000000000i64), 0i64)} and &{raw or_else(none, 7i32)}`) ?! E9;

Found<Point>:p = Found.At(Point{x: 3i32, y: 4i32});
pick (p) {
    (Found.At(q))   { nio_line(@out, `found a point at (&{q.x}, &{q.y})`) ?! E9; },
    (Found.Nowhere) { nio_line(@out, "found no point") ?! E9; }
}
```

It prints:

```
the first number over 8 is 9
or_else gives 0, 5000000000 and 7
found a point at (3, 4)
```

- `enum:Found<T> = { At(T); Nowhere; };` declares a generic enum: `At` carries one `T`, and `Nowhere` carries nothing. As with `Pair`, the compiler makes one enum for each type it is used with, so `Found<int32>`, `Found<int64>` and `Found<Point>` here are three different types.
- `Found.At(x)` makes a value, as a variant with data always does. The compiler takes `T` from where the value goes, such as `first_over`'s result type `Found<int32>` or a binding's type, and otherwise from the value inside: passed to `or_else`, `Found.At(5000000000i64)` is a `Found<int64>`. Without an expected `Found<T>` type, the value inside must already fix `T`, as `3i32` does: `or_else(Found.At(3), 7i32)` is refused (`NITPICK-TYPE-022`). A value that doesn't fit where it goes is refused: `Found<int32>:c = Found.At(5i64);` gets `NITPICK-TYPE-007`, "expected `int32`, found `int64`".
- `Found.Nowhere` carries nothing to learn `T` from, so it needs a type where it goes: `first_over`'s result type, or the binding's type in `Found<int32>:none = Found.Nowhere;`. Passed straight to the generic `or_else`, as `or_else(Found.Nowhere, 7i32)`, it is refused (`NITPICK-TYPE-022`, "`T` cannot be inferred for `Found.Nowhere`"). Today's compiler refuses `or_else::<int32>(Found.Nowhere, 7i32)` the same way, though the turbofish should settle `T`, so for now give it a binding with its type first, as `none` is here.
- `pick` takes a `Found` apart as it does any enum with data: `(Found.At(x))` names the value it holds for that arm. A `pick` must still cover every variant, so leaving out the `(Found.Nowhere)` arm is refused (`NITPICK-PICK-001`, "this `pick` does not cover Nowhere"), unless a `(*)` arm takes the rest.
- `or_else` is a generic function that takes a generic enum: a `Found<T>` for any `T` with the bound `Copy`, which lets its `pick` hand out the `T` it found. A `Found<Point>` can be made and taken apart with `pick`, as `main` does, but `or_else(p, …)` with one is refused (`NITPICK-TYPE-017`, "`Point` does not implement `Copy`, which `or_else`'s parameter `T` requires"), as `choose` with two `Point`s is.
- The prelude declares no generic enum of its own. `Result<T>`, which every function you write returns except `main` and `failsafe`, is a built-in struct, not an enum, and the [errors page](05_ERRORS.md) covers it.

## Saying what a type can do: traits

A **trait** names methods that a type promises to have. An **`impl`** supplies them for one type. Name this one `gt_trait`. It adds:

```nitpick
trait:Shape = {
    func:area = int64(Self:self) never fails;
    func:sides = int32(Self:self) never fails;
};

struct:Rect = {
    int64:w;
    int64:h;
};

impl:Rect:Shape = {
    func:area = int64(Rect:self) never fails {
        pass self.w * self.h;
    };
    func:sides = int32(Rect:self) never fails {
        pass 4i32;
    };
};
```

and its `main` runs:

```nitpick
Rect:r = Rect{w: 3i64, h: 5i64};
nio_line(@out, `r has &{raw r.sides()} sides and an area of &{raw r.area()}`) ?! E9;
nio_line(@out, `Shape.area(r) is the same call: &{raw Shape.area(r)}`) ?! E9;
```

It prints:

```
r has 4 sides and an area of 15
Shape.area(r) is the same call: 15
```

- `trait:Shape` declares two methods, `area` and `sides`, with their signatures and no bodies. In a trait, `Self` stands for the type that implements it, and `self` is the value the method is called on.
- `impl:Rect:Shape` says that `Rect` implements `Shape`: the type comes first, then the trait. It gives each method a body, with `Rect` in place of `Self`.
- `r.area()` calls `Rect`'s `area` with `r` as `self`. `Shape.area(r)` is the same call with the trait named, and it always reaches the trait's method. You need that form when two traits a type implements have a method of the same name, and when the type also has a method of that name of its own, outside any trait: then `r.area()` calls the type's own method, and only `Shape.area(r)` calls the trait's.
- The trait declares both methods `never fails`, so the impl's methods are `never fails` too, and callers use `raw`.

The impl has to match the trait:

- An impl that leaves out a method that has no body in the trait is refused (`NITPICK-TYPE-014`, "`Shape` requires method `sides`, and this impl does not supply it"). The calls to the missing method are refused as well (`NITPICK-TYPE-019`).
- A method with a different signature from the trait's is refused (`NITPICK-TYPE-014`, "`area` does not have the signature `Shape` declares for it"); here, `area` written as `int32(Rect:self)` where the trait says `int64(Self:self)`.
- An impl method that leaves out the trait's `never fails` is refused (`NITPICK-TYPE-041`, "`sides` drops the `never fails` its trait declares"). The other way round is fine: an impl method may add `never fails` where the trait's has none. And a trait method that has a body in the trait is a default, which an impl may leave out and inherit.
- A type has at most one impl of a trait written for it. A second `impl:Rect:Shape` is refused (`NITPICK-TYPE-013`, "`Shape` is already implemented for `Rect` …; a trait has at most one implementation per type"). The compiler also reports the calls `r.area()` and `r.sides()` as ambiguous (`NITPICK-TYPE-020`), naming `Shape` twice, though not `Shape.area(r)`; the first error is the one to fix. A *blanket* impl, which covers every type that meets a bound, can sit beside such an impl; this page doesn't use one, and the compiler's `meta/specs/TRAITS_REFERENCE.md` §2.6 has the rule.

## Asking for a trait: bounds

A bound `T: Shape` on a generic function says that it takes only types that implement `Shape`, and lets its body call `Shape`'s methods on a `T`. Name this one `gt_bound`. It adds the same `Shape` and `Rect` as `gt_trait`, a second shape, and two generic functions:

```nitpick
trait:Shape = {
    func:area = int64(Self:self) never fails;
    func:sides = int32(Self:self) never fails;
};

struct:Rect = {
    int64:w;
    int64:h;
};

impl:Rect:Shape = {
    func:area = int64(Rect:self) never fails {
        pass self.w * self.h;
    };
    func:sides = int32(Rect:self) never fails {
        pass 4i32;
    };
};

struct:Square = {
    int64:side;
};

impl:Square:Shape = {
    func:area = int64(Square:self) never fails {
        pass self.side * self.side;
    };
    func:sides = int32(Square:self) never fails {
        pass 4i32;
    };
};

func:is_large<T: Shape> = bool(T:s) never fails {
    pass raw s.area() > 20i64;
};

func:edges<T: Shape> = int32(T:s, int32:count) never fails {
    pass raw s.sides() * count;
};
```

and its `main` runs:

```nitpick
Rect:r = Rect{w: 3i64, h: 5i64};
Square:q = Square{side: 6i64};
nio_line(@out, `is r large? &{raw is_large(r)}`) ?! E9;
nio_line(@out, `is q large? &{raw is_large(q)}`) ?! E9;
nio_line(@out, `three of each have &{raw edges(r, 3i32) + raw edges(q, 3i32)} edges`) ?! E9;
```

It prints:

```
is r large? false
is q large? true
three of each have 24 edges
```

- `is_large` and `edges` are each written once and called with a `Rect` and with a `Square`. Inside them, `s.area()` and `s.sides()` call the impl of whatever type `T` is.
- Passing a type that doesn't implement `Shape` is refused at the call (`NITPICK-TYPE-017`, "`Circle` does not implement `Shape`, which `is_large`'s parameter `T` requires").
- A generic body may use only what its bounds give. If `Rect` also implements a second trait with a method `code`, `s.code()` inside `is_large` is still refused (`NITPICK-TYPE-019`, "`T` has no method `code`; its bounds are `Shape`"), because `is_large` must work for every `Shape`, not just `Rect`. For the same reason a field is out of reach: `s.w` is refused (`NITPICK-TYPE-019`, "`T` has no member `w`").
- The compiler checks a generic body once, against its bounds, and not again for each type it is called with. A mistake in it is reported where you wrote it, not at some later call. One check waits for the type: a body that fills an array of `T` with zeros, `T[1]:a = [];`, is refused at a call whose type has no zero value, such as page 10's `Span` with its `sealed` fields (`NITPICK-TYPE-118`).
- No bound gives an operator. In a generic body, `a > b` on two `T` values is refused (`NITPICK-TYPE-008`, "`T` has no ordering: only integers, floats and characters have one"), even with the prelude's `Ord` as a bound. That's why `choose` takes a `bool` to pick with. To compare two `T` values, call a method that the bound declares. For `Ord` that's `a.cmp(b)`, which isn't `never fails`, so `raw a.cmp(b)` is refused (`NITPICK-TYPE-042`). Write `pass relay a.cmp(b);` in a function that can fail, handle its `Result` in the caller, and add a `(TbbErr)` arm to `failsafe`: the compiler asks for it (`NITPICK-REACH-002`) even when only plain integers are compared.

## A trait from the prelude: walking an `Iterator`

The prelude, which every program gets, declares a trait `Iterator` for a type that hands out values one at a time. Its one method, `next`, gives the next value, or `NIL` when there are none left. Name this one `gt_iter`. It adds a counter that hands out 1, 2, 3 and so on up to `last`:

```nitpick
struct:Counter = {
    int32:at;
    int32:last;
};

impl:Counter:Iterator = {
    assoc:Item = int32;
    func:next = int32?(Counter->:self) never fails {
        if (self.at >= self.last) { pass NIL; }
        self.at = self.at + 1i32;
        pass self.at;
    };
};

impl:Counter = {
    func:remaining = int64(Counter->:self) pure never fails {
        pass (self.last - self.at) => int64;
    };
};
```

and its `main` runs:

```nitpick
int32[2]:lasts = [3i32, 0i32];
for (int32:n in lasts) {
    Counter:c = Counter{ at: 0i32, last: n };
    int32:s = 0i32;
    int32:trips = 0i32;
    while (true) decreases raw c.remaining() {
        trips += 1i32;
        int32?:o = raw c.next();
        if (o == NIL) { break; }
        s = s + (o ?? 0i32);
    }
    nio_line(@out, `counting to &{n}: sum &{s}, trips &{trips}`) ?! E9;
}
```

It prints:

```
counting to 3: sum 6, trips 4
counting to 0: sum 0, trips 1
```

- `assoc:Item = int32;` says what kind of value this iterator hands out. `next` gives an `int32?`, an optional `int32`: a value, or `NIL` for none. `o ?? 0i32` is the value, or 0 when it's `NIL`. The [cheat sheet](02_CHEAT_SHEET.md) lists both.
- `next` takes `Counter->:self`, a pointer to the counter, because it changes `at`. `c.next()` hands it a pointer to `c` itself, so the call moves `c` on. The trait leaves `next` free to fail, and this impl adds `never fails`, so the call takes `raw`.
- `impl:Counter = { … };`, with no trait named, gives `Counter` a method of its own: `remaining`, the count of values left. It counts from `at` up to `last`, so it suits a counter whose `at` starts no higher than `last`; otherwise it starts below 0 and the loop stops with `DecreasesViolated`. It is `pure`, because it changes nothing, and `never fails`, so it can be a loop's measure, as the [control flow page](06_CONTROL.md) explains.
- A `for` can't walk an `Iterator` (`NITPICK-TYPE-117`). A `for` walks only a range, a slice or an array, and nothing promises that an iterator ever gives `NIL`. A `while` walks it, with `remaining` as its measure.
- The count is checked at the top of every trip, and 0 passes, so the last trip, at count 0, is the one whose `next` gives `NIL` and leaves by `break`. That's why 3 values take 4 trips and none takes 1. A `remaining` that doesn't fall from one trip to the next stops the program with `DecreasesViolated`.

## In short

- `func:name<T> = …`, `struct:Name<T> = { … }` and `enum:Name<T> = { … }` take a type parameter `T`. The compiler makes one copy for each type they are used with.
- A generic enum's variant takes its type from where it goes or from the value it carries: `Found.At(5i64)` passed to a generic function is a `Found<int64>`. A variant with no data, such as `Found.Nowhere`, needs the type written where it goes, `Found<int32>:none = Found.Nowhere;`.
- The compiler usually works `T` out from the arguments. When it can't, write it with the turbofish: `choose::<int64>(…)`, `list_init::<int64>(…)`. In a type, write plain brackets: `Pair<int32>`.
- A `T` can be copied only under the bound `T: Copy`, which every number type has.
- `trait:Name = { … };` lists methods with `Self`; `impl:Type:Trait = { … };` gives them bodies for one type, once per type, with the trait's signatures; it may add `never fails`, and leave out a method that has a body in the trait.
- `T: Trait` on a generic function lets its body call the trait's methods, and those of the traits `Trait` itself requires, and nothing else, and refuses a type without the impl at the call.
- `Counter` is walked with `while (true) decreases raw c.remaining()`, its own count, calling `next` until it gives `NIL`; an `Iterator` with no such method needs a measure of its own. A `for` over one is refused.

Every program on this page was built and run at `-O0` and `-O2`, and every refusal checked, at compiler commit 2db9ee08.
