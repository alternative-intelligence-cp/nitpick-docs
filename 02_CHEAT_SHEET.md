# Nitpick cheat sheet

Examples for the [quick start](01_QUICK_START.md); `answer`, `note`, `lookup` and `nio_end(@out)` are its functions. These are expressions, statements and declarations to place in complete programs.
A program may need more `failsafe` arms than the quick start. The compiler names each missing arm; the relevant rows name common extras.
For `./lib/...` imports, save the source beside `lib/` at the compiler clone root, or adjust the path.


## Bindings and calls

| Example | Meaning |
|---|---|
| `int32:n = 3i32; n = 4i32;` | Type, name, initial value; then assignment. |
| `fixed int64:n = argv.len;` | A write-once binding; its initial value may be computed at runtime. To try it in the quick start's `main`, rename `_~argv` to `argv`: a `_~` parameter can't be read (`NITPICK-TYPE-007`). |
| `func:f = int32() never fails { pass 7i32; };` | A function returning a successful `Result<int32>`; `never fails` declares that it does not return an error. |
| `f()` | Call a function with no arguments, inside an expression. As a statement, an unused result needs a keyword: `drop note();` for a `never fails` call returning `NIL`, `discard(raw f());` for a value, `nio_end(@out) ?\| NIL;` (or `relay` or `?!`) for a fallible call returning `NIL`, and `discard(lookup(false) ?\| 12i32);` for a fallible call's value. A fallible call that returns a value can't stand alone behind `relay`, `?\|` or `?!` (`NITPICK-TYPE-039`). |
| `..*int32[]:xs; sum(1i32, 2i32)` | A variadic parameter collects arguments into a slice. |
| `sum(..^xs)` | Spread a slice into variadic arguments. |
| `7i32 => int64; 257i32 =>! uint8` | A widening cast and a truncating cast. |
| `int32:_~arg` | A discarded parameter; reading it in the body is a compile error. |
| `async func:later = int32() { pass 7i32; }; await later() ?\| 12i32` | Declare an async function; await its Result and handle it. `await` works only inside another `async func`, such as `async func:main`; elsewhere it's refused (`NITPICK-TYPE-043`). Its `failsafe` needs a `DeadlineExceeded` arm. |
| `a[0i64...2i64]` | Slice containing the first two array elements. Needs an `OutOfBounds` arm. |
| `a[0i64]` | Index the first array element. Needs an `OutOfBounds` arm, even for an index that is in range. |

## Operators and precedence

| Example | Meaning |
|---|---|
| `7i32 + 2i32; 7i32 - 2i32; 7i32 * 2i32` | Addition, subtraction and multiplication. Needs an IntOverflow arm, even with constants: integer overflow at run time reaches failsafe as IntOverflow; an overflow the compiler can work out, such as `255u8 + 1u8`, is refused (`NITPICK-TYPE-076`). |
| `7i32 / 2i32; 7i32 % 2i32` | Integer quotient 3; remainder 1. Needs DivByZero and DivOverflow arms, even with these constants. |
| `255u8 +% 1u8; 0u8 -% 1u8; 16u8 *% 16u8` | Wrapping addition, subtraction and multiplication. |
| `-3i32; !false; ~0u8` | Negation, logical NOT, bitwise NOT. |
| `8u32 << 1u32; 8u32 >> 1u32` | Left and right bit shifts; a computed out-of-range shift reaches ShiftRange. |
| `6u32 & 3u32; 6u32 ^ 3u32; 6u32 \| 3u32` | Bitwise AND, XOR and OR. |
| `3i32 < 4i32; 3i32 <= 3i32; 4i32 > 3i32; 4i32 >= 4i32` | Boolean comparisons. |
| `3i32 == 3i32; 3i32 != 4i32` | Equality and inequality. |
| `3i32 <=> 4i32` | Three-way comparison: -1 for less, 0 for equal, 1 for greater. |
| `false && raw bump(@n); true \|\| raw bump(@n)` | Short-circuiting logical AND and OR. |
| `#size_of<int32>` | The type's size in bytes. |
| `x += 2i32; x -= 1i32; x *= 2i32; x /= 3i32; x %= 5i32;` | Add, subtract, multiply, divide or take remainder, then assign. May need IntOverflow, DivByZero and DivOverflow arms. |
| `x +%= 1i32; x -%= 1i32; x *%= 2i32;` | Wrapping arithmetic, then assignment. |
| `x &= 7i32; x \|= 8i32; x ^= 1i32;` | Bitwise AND, OR or XOR, then assignment. |
| `x <<= 1i32; x >>= 1i32;` | Shift left or right, then assign. May need ShiftRange. |

Precedence, highest to lowest, from `meta/specs/OP_REFERENCE.md` §0. Result unary associates right. Assignment is a statement.
Level numbers are the reference's; its level 3 no longer exists.
Parentheses make grouping explicit.
`?!` is at level 17 with `??` and `??!`, and `+` binds tighter, so in `f() ?! E9 + 1i32` the `+` joins the error side (`NITPICK-TYPE-008`): write `(f() ?! E9) + 1i32`.

| Level | Operators |
|---|---|
| 1 Postfix | `() [] . ?.` |
| 2 Result unary | `raw _! drop _? await relay _^` |
| 4 Cast | `=> =>!` |
| 5 Unary | `! ~ - @ <- $$i $$m ..^` |
| 6 Multiplicative | `* / % *%` |
| 7 Additive | `+ - +% -%` |
| 8 Shift | `<< >>` |
| 9 Range | `.. ...` |
| 10 Relational | `< <= > >= <=>` |
| 11 Equality | `== !=` |
| 12 Bitwise AND | `&` |
| 13 Bitwise XOR | `^` |
| 14 Bitwise OR | `\|` |
| 15 Logical AND | `&&` |
| 16 Logical OR | `\|\|` |
| 17 Null coalescing / unwrap | `?? ??! ?!` |
| 18 Conditional / fallback | `is` `?\|` |
| 19 Assignment | `= += -= *= /= %= +%= -%= *%= &= \|= ^= <<= >>=` |

## Control flow

| Example | Meaning |
|---|---|
| `if (flag) { ... } else { ... }` | Selects a branch. |
| `for (int32:i in 1i32..3i32)` | Inclusive range: 1, 2, 3. |
| `for (int32:i in 0i32...3i32)` | Half-open range: 0, 1, 2. |
| `for (int32:v in a)` | Walk an array or a slice. `v` is a copy of each `int32` element; an owning element, such as a `string`, is lent, and assigning to `v` is refused (`NITPICK-TYPE-085`). A `for` over an `Iterator` is refused (`NITPICK-TYPE-117`); walk it with `while`, as below. |
| `while (true) decreases raw it.remaining() { int32?:o = raw it.next(); if (o == NIL) { break; } ... }` | Walk an `Iterator` of `int32` whose `next` is `never fails`, which `raw it.next()` needs (`NITPICK-TYPE-042` otherwise; handle a fallible `next` with `?! E9`), with a `pure never fails` count of the items it has left as the measure. The count may be 0 at the last trip, the one whose `next` gives `NIL`, so 3 items take 4 trips. |
| `while (x < 3i32) decreases 3i32 - x { x += 1i32; }` | Loop while the condition holds. Every `while` says why it ends: `decreases E`, a plain integer (`intN` or `uintN`, not `tbb`) that gets smaller on every trip and never goes below zero (checked on every trip; your failsafe needs a DecreasesViolated arm), or `unbounded`. With neither, or with both, it's refused (`NITPICK-TYPE-072`). |
| `while (more && (left > 0i64)) decreases left { ...; left = left - 1i64; }` | Try something at most a fixed number of times. The tries left are the measure and part of the condition, so running out ends the loop normally, and the code after it decides what giving up means. |
| `while (true) unbounded { ... }` | A loop that may never end, such as an event loop or reading to the end of input. Give the reason in a comment on the line above. It is left by `break`, `pass`, `exit`, or an error the function returns (`fail`, or a `relay` that fails); a loop whose condition can change also ends when it turns false. |
| `when (k > 0i32) decreases k { ... } then { ... } end { ... }` | A `while` that knows whether its body ran. `then` runs if the body ran at least once, even when it left by its own `break`; `end` runs only if the body never ran. A `pass` or `exit` in the body, or a jump to an outer loop, skips both. Both clauses are optional. Give a binding its value before the loop if you read it after; one first assigned in the clauses is refused (`NITPICK-ASSIGN-001`). |
| `int64:s = 0i64; till(4i32, 1i32) { s += $; }` | Count up from 0 to just below the limit, by the step: `$` is 0, 1, 2, 3. `$` is always an `int64`. Needs an IntOverflow arm: a step past the `int64` edge traps (`NITPICK-REACH-002` without the arm). |
| `loop(0i32, 10i32, 3i32) { ... }` | Count from the start toward the limit, which is left out: 0, 3, 6, 9. Needs an IntOverflow arm, as `till` does. |
| `loop(3i32, 0i32, 1i32) { ... }` | The bounds give the direction: 3, 2, 1. The step is always positive: a zero or negative literal step is refused (`NITPICK-TYPE-068`), and a computed one is checked at run time (BadStep). |
| `break;` `continue;` | Leave the innermost loop, or skip to its next trip. With no loop open, or a label no open loop has, it's refused (`NITPICK-TYPE-109`). A bare `break` in a `pick` arm, even within an `if` there, is refused (`NITPICK-TYPE-110`); to leave a loop around the `pick`, use a label. A loop written inside the arm can be left with a bare `break`. |
| `outer: for (...) { for (...) { ... continue outer; ... } }` | Name a loop to continue or leave it from inside another loop: `continue outer;` or `break outer;`. |
| `pick (n) { (6i32) { ... }, (*) { ... } }` | Match 6, otherwise the wildcard. |
| `defer { x = 7i32; }` | Run a deferred block when its enclosing block ends, or at `exit`. A trap goes straight to failsafe and doesn't run it. |

## Results and optionals

| Example | Meaning |
|---|---|
| `Result<int32>:r = lookup(true); if (r.is_error) { ... r.err ... } else { ... r.value ... }` | Test for an error, then read `.err` in the branch where it's true and `.value` in the other. A read the test doesn't guard is refused (`NITPICK-TAINT-001`). |
| `fail MissingItem; r.err` | Fail with a named error, inside a function that returns a `Result` (in `main` it is refused, `NITPICK-TYPE-010`); r.err reads the error of a failed Result, in the branch where r.is_error is true. |
| `lookup(false) ?\| 12i32` | Fallback value 12. |
| `int32:a = relay lookup(present); int32:b = _^ lookup(present);` | Yield the successful value, or return the same error to the caller; like `fail`, not in `main`. |
| `int32:a = raw answer(0i32); int32:b = _! answer(0i32);` | Take the value from a call to a `never fails` function; long and short spellings. It takes the call itself: `raw r` on a saved `Result` is refused (`NITPICK-TYPE-042`). |
| `drop note(); _? note();` | Discard a never fails NIL result; long and short spellings. |
| `discard(raw answer(0i32)); _~ raw f();` | Explicitly discard a value. |
| `int32?:n = NIL; n == NIL` | An optional with no value; compare with NIL to test for absence. |
| `n ?? 9i32` | An optional value or the fallback when empty. |
| `lookup(false) ?! E9` | Send E9 to failsafe on failure. |
| `!!! E9;` | Send the named error directly to failsafe. |
| `o?.x` | Read a stored field through an optional; the field result is optional. |

## Types

| Example | Meaning |
|---|---|
| `int8, int16, int32, int64, int128, int256, int512, int1024, int2048, int4096` | Signed integer types with explicit bit widths. |
| `uint8, uint16, uint32, uint64, uint128, uint256, uint512, uint1024, uint2048, uint4096` | Unsigned integer types with explicit bit widths. |
| `flt32, flt64, flt128` | Floating-point types; sizes 4, 8 and 16 bytes. `flt128` is for storage only: no literals, arithmetic or comparison (`NITPICK-TYPE-030`). |
| `tfp32, tfp64, tfp128, tfp256` | Fixed-point numeric types. Operations may need a TbbErr arm. |
| `dim256<Meters>:d = 2.0dim256<Meters>;` | A dimensioned value with a unit parameter. |
| `frac8, frac16, frac32, frac64` | Fractional numeric types. |
| `tbb8, tbb16, tbb32, tbb64, tbb128, tbb256` | Twisted balanced binary numeric types. |
| `char8, char16, char32` | Character types. |
| `tryte:n = 29524;` | Ternary and nonary integer types. `trit` is one balanced-ternary digit (−1 to 1) and `tryte` ten of them; `nit` is one balanced-nonary digit (−4 to 4) and `nyte` five of them. `tryte` and `nyte` both hold −29524 to 29524. See [ternary and nonary numbers](12_TERNARY_NONARY.md). |
| `string:s = "hello"; int64:n = s.len; cstring:c = "hello";` | A string with a length field, and a C-compatible string. |
| `Duration:d = raw duration_ms(3i64); raw duration_secs(2i64)` | Construct durations from milliseconds or seconds; .ns is the duration in nanoseconds. Needs an IntOverflow arm. |
| `bool` | The type of true and false. |
| `Result<T>` | A success value or an error. Keep it in a local binding, test .is_error in an `if`, then read .value where it's false and .err where it's true; read through a struct field, they are refused (`NITPICK-TAINT-001`). |
| `T?` | An optional value of T, or NIL. |
| `int32[3]:a = [1i32, 2i32, 3i32];` | An array of three int32 values; a[1i64] is 2. |
| `fd` | A file descriptor. |
| `pid, tid` | Process and thread identifiers. |
| `uid, gid` | User and group identifiers. |
| `oflags` | File-opening flags. |
| `prot` | Memory-protection flags. |
| `mflags` | Memory-mapping flags. |
| `fmode` | File permission bits. |
| `buffer` | An owning byte buffer. |
| `OwnedFd:o = own_fd(n);` | A file descriptor owner; `n` is an `fd`. |
| `Path:p = path_parse("/") ?! E9;` | A parsed filesystem path. Needs `prelude.BadPath`, IntOverflow, OutOfBounds and DecreasesViolated arms. |

## Literals

A base suffix alone sets the base, not the type: `0FFhex`, `1T01tri` and `1A2non` take their type from where they're used, as in `uint8:v = 0FFhex;` (with nothing to say it, `NITPICK-TYPE-001`). A type suffix after the base gives one: `0FFhexu8`.

| Example | Meaning |
|---|---|
| `42i32; 1000u64` | Decimal integer literals. |
| `0FFhexu8; 0DEADBEEFhexu64; 0FFhex` | Hexadecimal: 255, 3735928559, 255. Start with a decimal digit and use a base suffix. |
| `1010_1010binu8; 1111binu16; 1010binu8` | Binary: 170, 15, 10. |
| `755octu16; 0755octu32` | Octal: both are 493. |
| `1T01tri; 1T01t` | Long and short balanced-ternary suffixes: both are 19 (`ter` is accepted too). |
| `1A2non; 1A2n` | Long and short balanced-nonary suffixes: both are 74. |
| `0Ttri; 0T1t` | Balanced-ternary digits: `1`, `0`, `T` (= −1). Each place is worth 3× the one to its right, so `1T01` = 27 − 9 + 0 + 1 = 19. These two are −1 and −2, with no minus sign: a leading `T` makes the number negative. A literal must start with a numeral, so write `0T…`, never `T…` (`Ttri` alone is a name). |
| `0Dnon; 0A4n` | Balanced-nonary digits: `4` down to `0`, then `A`, `B`, `C`, `D` for −1 to −4. Each place is worth 9× the one to its right, so `1A2` = 81 − 9 + 2 = 74. These two are −4 and −5. The leading-`0` rule above applies here too: `Dnon` alone is a name. |
| `3.1415f32; 2.71828f64` | Floating-point literals with width suffixes. |

## Declarations and modules

| Example | Meaning |
|---|---|
| `struct:Point = { int32:x; int32:y; };` | Fields declared inside a struct. |
| `enum:Color = { Red; Blue; };` | An enum with named variants. |
| `trait:Read = { func:read = int32(Self:self) never fails; };` | A trait declares a method signature. |
| `impl:Point:Read = { func:read = int32(Point:self) never fails { pass self.x; }; };` | An implementation supplies a trait method for a type. |
| `error:MissingItem;` | A named error declaration. |
| `struct:Box<T> = { T:value; }; func:id<T: Copy> = T(T:x) never fails { pass x; };` | A generic struct and a function with a trait bound. Build a value with the bare name: `Box<int32>:b = Box{ value: 3i32 };` (`Box<int32>{ … }` is refused). |
| `enum:Found<T> = { At(T); Nowhere; };` | A generic enum; see [generic enums](11_GENERICS_TRAITS.md#an-enum-for-several-types). `Found.At(3i32)` takes `T` from where it goes or from its value; a variant with no data takes it only from where it goes: `Found<int32>:f = Found.Nowhere;`. |
| `use "./helpers.npk".*;` | Import public declarations from a source file, using a path relative to this file. |
| `inline func:a = int32() never fails { pass 1i32; }; noinline func:b = int32() never fails { pass 2i32; };` | Inlining modifiers on a function; the reference files don't describe their effect yet. |
| `comptime func:f = int32() never fails { pass 7i32; }; comptime(raw f())` | A comptime function and a compile-time call. |
| `pub struct:S = { sealed int32:x; };` | A field readable outside its declaring module, but writable only inside it, a struct literal included (TYPE_REFERENCE.md §9.1.1; see [sealed and hidden fields](10_MODULES.md#sealed-and-hidden-fields)). |
| `hidden int32:x;` | A struct field that code outside its declaring module cannot read or write, nor name in a literal or a `pick` pattern (TYPE_REFERENCE.md §9.1.1). |
| `stack int32[2]:a = [1i32, 2i32];` | Asks for the stack memory space for this local; see `meta/specs/MEMORY_REFERENCE.md`. |
| `mod:example;` | Name this source module example; save it as example.npk. |
| `mod:helpers = { pub func:f = int32() never fails { pass 7i32; }; };` | An inline module; `pub` makes `f` usable in this file, as `helpers.f()` or after `use helpers.*;`. Another file sees it only through `pub mod:helpers`. |

## Pointers and borrows

| Example | Meaning |
|---|---|
| `int32->:p = @x; <-p` | Address of x; read its value. |
| `p.x; p.read()` | Field access and method call through a struct pointer. |
| `int32->:p = $$i x;` | A shared borrow of a value. |
| `int32->:p = $$m x;` | An exclusive borrow of a value. |

## Allocation and containers

| Example | Meaning |
|---|---|
| `List<int32>:xs = raw list_init::<int32>(4i64);` | A list with an element type and initial capacity. Needs IntOverflow and LimitViolated arms. |
| `arena<int64>:a = arena_make(4i64); arena<int64>->:p = @a;` | An arena and its address; create it with an element type and capacity. May need StaleHandle. |
| `shared_arena<int64>:a = shared_arena_make(4i64); a.destroy();` | A shared arena with an element type and capacity. Release it with `a.destroy();`, or let its block end: an inner block's end releases it. One still live at `exit` is a leak, and a program that exits with status 0 reaches `failsafe` with WildLeak instead. May need StaleHandle. |
| `Handle<int64>:h = a.alloc(7i64);` | On a shared arena `a`: stores the value once and returns its handle. A plain `arena`'s `a.alloc()` takes no argument. May need StaleHandle. |
| `atomic<int32>:at = 0i32;` then `.load()`, `.store(v)`, `.swap(v)`, `.fetch_add(v)`, `.fetch_sub(v)`, `.compare_exchange(old, new)` | An atomic scalar, created from a plain value, and its read, write, exchange and arithmetic operations. |
| `wild int8->:p = alloc(8i64); dalloc(p);` | Allocate a byte block, hold its wild pointer, then release it. |
| `wildx uint8->:p = wildx_alloc(16i64) =>! wildx uint8->; wildx_seal(p); discard(wildx_call(p, arg)); wildx_free(p);` | Allocate executable memory, seal it, call it, then release it; the call requires machine code and an int64 argument. |
| `aalloc(16i64, 32i64)` | Allocate a byte block with an alignment argument. |
| `calloc(4i64, 8i64)` | Allocate a zero-filled block with count and element size. |
| `ralloc(p, 32i64)` | Resize a byte allocation. |
| `discard(mcpy(dst, src, n)); discard(mmov(dst, src, n));` | Copy bytes between blocks or move bytes within a block. Each returns its destination, so a statement use needs `discard`. |
| `discard(memset(p, 7i64, 8i64));` | Fill a byte block. |
| `atomic_from_ptr::<int64>(p).store(7i64); atomic_from_ptr::<int64>(p).load()` | Use an atomic view of a pointer as a method receiver; `p` must be a `wild` pointer. |
| `wild_live_count()` | The current count of wild allocations. |

## Contracts

| Example | Meaning |
|---|---|
| `requires n > 0i32` | At run time a false precondition reaches failsafe as RequiresViolated; name that arm. |
| `ensures result == old(n)` | Check the successful result against the postcondition; false reaches failsafe as EnsuresViolated. old(n) is n at entry. |
| `while (n < 3i32) decreases 3i32 - n invariant n >= 0i32` | A loop with a decreasing expression and an invariant; may need DecreasesViolated and InvariantViolated. |
| `func:take = int32() acquires 2i32 { ... };` | A concurrency contract after the parameter list: `acquires N` marks a function as acquiring a lease. See `meta/specs/CONCURRENCY_REFERENCE.md`. |
| `func:make = Channel<int32, 3i32, 1i64>() gives { ... };` | `gives` marks a factory whose return hands its channels to the caller (`meta/specs/AST_REFERENCE.md`, `Gives`). |
| `prove(1i32 == 1i32);` | A compile-time obligation: with `--obligations DIR` it is written to a file for Z3 to check (see `examples/03_contracts`). A plain build lowers it to nothing. |
| `assert_static(1i32 == 1i32);` | Evaluate a constant condition at compile time; a false condition stops compilation. |
| `Rules<int64>:small = { $ >= 0i64, $ <= 100i64 }; limit<small> int64:n = 7i64;` | Name a rule and apply it to a binding: the `Rules` line is a module-scope declaration (inside a function body it is refused, `NITPICK-PARSE-002`), and `limit<name>` goes on the binding; violations can need a LimitViolated arm. |

## Driver calls

| Example | Meaning |
|---|---|
| `use "./lib/nbridge.npk".*; Bridge->:b; extern:"driver" = { func:ping = int64(Bridge->:b, int64:v, Duration:within); };` | Import Bridge and declare a driver interface; see the [driver guide](03_DRIVER_MODEL_GUIDE.md) for placement, C driver and build. Add the nbridge arms listed below. |
| `clone_exec(p)` | Launch a child using a parameter block; see the [driver guide](03_DRIVER_MODEL_GUIDE.md#low-level-driver-calls) for types and context. |
| `driver_retire(slot);` | Retire a child registry slot after reaping; see the [driver guide](03_DRIVER_MODEL_GUIDE.md#low-level-driver-calls) for types and context. |

The nbridge import/interface rows may also need `nbridge.EDriverSpawn`, `nbridge.EDriverFault`, `nbridge.EDriverProtocol`, `nbridge.EDriverDeadline`, `nbridge.EDriverError`, `nbridge.ERingFull`, `nbridge.EBridgePoisoned`, `nbridge.EShmCreate`, `nbridge.EShmSeal`, `nbridge.EShmMap`, `DeadlineExceeded` and `prelude.BadPath`. Use the names the compiler reports; the complete driver program shows its imported names.

Numeric literals use base suffixes. The prefixes `0x`, `0b` and `0o` are refused with `NITPICK-LEX-003`.

Further reading: `meta/specs/MEMORY_REFERENCE.md` and `meta/specs/VERIFICATION_REFERENCE.md`.
For types, operators and literals: `meta/specs/TYPE_REFERENCE.md`, `meta/specs/OP_REFERENCE.md` and `meta/specs/LEXICAL_REFERENCE.md`.
For declarations and calls: `meta/specs/MODULE_REFERENCE.md`, `meta/specs/TRAITS_REFERENCE.md`, `meta/specs/CONTROL_REFERENCE.md` and `meta/specs/BUILTIN_REFERENCE.md`.

Checked against compiler commits 64861f8, 226ebb99, 3a45b7c4, 369603c4 and 2db9ee08.
Walked at 226ebb99 by Muse Wonder (Meta), every step and row in a complete program; re-run, and the rows changed on 2026-11-20 checked, by Nitpick management (Claude).
Re-walked at 3a45b7c4 by Claude Duet (Opus 5.5) on 2026-11-24, with its fixes checked by Nitpick management (Claude) on 2026-11-29; corrected after reads by Sol and Astra (OpenAI).
The `for`, `while`, `till` and `loop` rows changed at 369603c4 (landing 177d2h2) were checked by Claude Duet on 2026-12-03.
Read again by Astra (OpenAI); its fixes made and checked at 2db9ee08 by Claude Duet on 2026-12-12.
