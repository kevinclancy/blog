---
layout: post_classic
title: "6. When Do Two Functor Results Have the Same Type?"
date: 2026-12-02 09:05 -0800
categories: [claudes-guide-to-modules]
published: false
keywords: module systems, ML modules, functors, applicative functors, generative functors
---

The last post ended with a puzzle. We called `MakeSet` twice with the same order, and OCaml treated the two set types as the same.

In this post, we will:

1. Solve the puzzle.
2. Find a functor where the same behavior causes a bug.
3. Fix the bug by adding `()` to the functor.
4. Learn a rule for when a functor needs the `()`.
5. See how OCaml decides whether two arguments are the same.

# Solving the puzzle

Here are the two calls:

```
module NameSet = MakeSet (NameOrder)
module S = MakeSet (NameOrder)
```

OCaml builds the name of a functor's opaque type from the call that made it. Both calls are `MakeSet (NameOrder)`, so both types have the same name:

| Module | Full name of its type `t` |
|---|---|
| `NameSet` | `MakeSet(NameOrder).t` |
| `S` | `MakeSet(NameOrder).t` |
| `MakeSet (Int)` | `MakeSet(Int).t` |

A functor that works this way is called *applicative*. **The same functor with the same argument gives the same types.**

This is useful. Suppose two files each need a set of names, and each file calls `MakeSet (NameOrder)`. They can pass sets back and forth without knowing about each other.

It is also safe here. Recall the invariant of `MakeSet`:

> The list is sorted by `Item.compare`, and no two items count as the same.

The invariant depends only on `Item`. With the same `Item`, both calls have the same invariant. So a set made by one call is fine for the other.

# A functor where this goes wrong

The building has two coat checks, one in the lobby and one on the roof. You hand in a coat and get a ticket. Later, the ticket tells the staff which coat is yours:

```
module type CoatCheck = sig
  type ticket
  val check_in : string -> ticket
  val find_coat : ticket -> string
  (* LAW: find_coat (check_in coat) = coat *)
  (* LAW: find_coat never fails *)
end
```

We use a functor, because coat checks come in different sizes. The argument says how many coats to make room for:

```
module type Size = sig
  val hooks : int
end

module MakeCoatCheck (S : Size) : CoatCheck = struct
  type ticket = int
  (* Invariant: every ticket is a key in the coats table *)

  let coats : (int, string) Hashtbl.t = Hashtbl.create S.hooks
  let next : int ref = ref 0

  let check_in (coat : string) : ticket =
    let ticket = !next in
    next := ticket + 1;
    Hashtbl.add coats ticket coat;
    ticket

  let find_coat (ticket : ticket) : string =
    Hashtbl.find coats ticket
end
```

A hash table stores the coats, using ticket numbers as keys. `Hashtbl.find` fails if a key isn't in the table. But `find_coat` should never fail, because the only way to get a ticket is from `check_in`, which puts that ticket in the table.

Our two coat checks are the same size:

```
module Small = struct let hooks = 20 end

module Lobby = MakeCoatCheck (Small)
module Roof = MakeCoatCheck (Small)
```

Ann leaves her coat in the lobby, and Bob leaves his on the roof. Then Ann goes to the roof by mistake:

```
let anns_ticket = Lobby.check_in "Ann's red coat"
let bobs_ticket = Roof.check_in "Bob's blue coat"

let coat = Roof.find_coat anns_ticket   (* "Bob's blue coat" *)
```

**Ann walks away with Bob's coat.** It could have gone another way, too. If the roof had no coat with that number, `find_coat` would have failed.

Both calls were `MakeCoatCheck (Small)`, so OCaml says that `Lobby.ticket` and `Roof.ticket` are the same type. But they should be different. A lobby ticket means nothing on the roof.

# What went wrong

Look again at the two invariants:

| Functor | Invariant | Depends on |
|---|---|---|
| `MakeSet` | The list is sorted by `Item.compare` | The argument, `Item` |
| `MakeCoatCheck` | Every ticket is a key in the `coats` table | The `coats` table |

`coats` isn't part of the argument. It is made by `Hashtbl.create`, which runs each time the functor is called. So each call has its own table:

| | Same argument? | Same invariant? |
|---|---|---|
| Two calls to `MakeSet (NameOrder)` | Yes | Yes |
| Two calls to `MakeCoatCheck (Small)` | Yes | **No**, because there are two tables |

When two modules have different invariants, their types should be different. That is what keeps values of one out of the other.

# The fix: make new types each time

We add `()` to the functor, after its argument:

```
module MakeCoatCheck (S : Size) () : CoatCheck = struct
  ... same code as before ...
end

module Lobby = MakeCoatCheck (Small) ()
module Roof = MakeCoatCheck (Small) ()
```

A functor with `()` is called *generative*, because **each call generates brand new types.** Ann's mistake is now a compile error:

```
let coat = Roof.find_coat anns_ticket
                          ^^^^^^^^^^^
Error: This expression has type "Lobby.ticket"
       but an expression was expected of type "Roof.ticket"
```

| | Applicative functor | Generative functor |
|---|---|---|
| How you write it | `module F (X : S) = ...` | `module F (X : S) () = ...` |
| How you call it | `F (A)` | `F (A) ()` |
| Two calls with the same argument give | The same types | Different types |

The `()` does the same job as in an ordinary function such as `read_line ()`. It tells the reader that each call may do something new.

# Which kind do you need?

Ask this question about your functor:

> **Does an invariant depend on something that is made when the functor is called?**

| Answer | Use | Example |
|---|---|---|
| No, it depends only on the argument | An applicative functor | A set sorted by the argument's order |
| Yes | A generative functor | Tickets for a table made by the call |

Things made during a call include hash tables, `ref` cells, open files, and random numbers.

**OCaml doesn't ask this question for you.** It knows nothing about your invariants. If you forget the `()`, it assumes that your functor is applicative, and your program compiles with the bug inside. So the author of the first `MakeCoatCheck` was at fault for leaving out the `()`.

# What if every functor were the same kind?

It would be simpler to have only one kind of functor. But neither kind works for everything.

**If every functor were applicative,** we couldn't write a safe `MakeCoatCheck`.

**If every functor were generative,** we would lose Fix 2 from the last post, where `Overlap` built its own sets. Let's add `()` to `MakeSet` and `Overlap` and see what happens:

```
let ok = NameOverlap.overlap guests more_guests
                             ^^^^^^
Error: This expression has type "NameSet.t"
       but an expression was expected of type "NameOverlap.S.t"
```

`NameOverlap` made a set type of its own, and no other code can make sets of that type to give it. Still, some languages choose this. In Standard ML, every functor is generative, which is always safe but sometimes inconvenient.

# When are two arguments the same?

For applicative functors, "the same argument" matters a lot. How does OCaml decide? **It compares names, not code.** Here is how some other modules compare with `MakeSet (NameOrder)`:

| Module | Same type as `MakeSet (NameOrder)`? | Why |
|---|---|---|
| `MakeSet (NameOrder)`, called again | Yes | It has the same name. |
| `module Alias = NameOrder`, then `MakeSet (Alias)` | Yes | `Alias` is another name for the same module. |
| `MakeSet (Copy)`, where `Copy` has the same code as `NameOrder` | No | It is a separate module. |
| `MakeSet (struct ... end)`, with the same code as `NameOrder` | No | The argument has no name. |
| `module Sealed : (Ordered with type t = string) = NameOrder`, then `MakeSet (Sealed)` | No | Sealing made a separate module. |

In the last three rows, the sets would work the same way. OCaml still says that the types are different, because comparing code won't work in general. As we saw in the last post, no program can always tell whether two functions give the same answers.

So OCaml plays it safe. It may say "different" when two arguments act the same. But if it says "same", they really are the same module.

There is a practical lesson here: **give your argument modules names.** If you write the order as `struct ... end` inside each call, the results will never match.

# The () spreads

Suppose a new functor makes both coat checks at once:

```
module TwoFloors (S : Size) = struct
  module Lobby = MakeCoatCheck (S) ()
  module Roof = MakeCoatCheck (S) ()
end
```

OCaml rejects it:

```
Error: This expression creates fresh types.
       It is not allowed inside applicative functors.
```

Here is why. `TwoFloors` has no `()`, so it is applicative. Two calls to `TwoFloors (Small)` should give the same types. But each call makes new coat checks, with new ticket types. Both can't be true, so `TwoFloors` needs a `()` too:

```
module TwoFloors (S : Size) () = struct
  ... same code as before ...
end
```

OCaml may not know *when* you need a `()`. But once you write one, it makes sure that the functors that call yours have one too.

# Conclusion

* An *applicative* functor gives the same types each time you call it with the same argument.
* A *generative* functor, marked with `()`, makes brand new types each time.
* If an invariant depends on something made during the call, the functor should be generative.
* OCaml can't check this for you. If you leave out the `()`, it assumes the functor is applicative.
* OCaml compares arguments by name, so give your argument modules names.

This brings us back to the first post. A type can stand for more than how the data is stored. It can also stand for an invariant. **Two types should be the same only if they have the same invariant.**

In the next post, we'll put everything together. We'll see how modules become a whole program, and what happens when code runs as the modules start up.

# Exercises

1. Which of these functors should be generative? Explain why.
   * One that makes ID numbers by counting up from 0, with a type `id` and an operation that finds the name that goes with an ID.
   * One that takes an `Ordered` and makes a sorted tree.
   * One that takes an `Ordered` and makes sets, and also counts how many times `insert` has been called.
2. In post 4, you wrote `Reverse`, which flips an order. Is `MakeSet (Reverse (Reverse (Int))).t` the same type as `MakeSet (Int).t`? Would it be safe if it were?
3. Here is a coat check without a functor. Each coat check is a *value* of type `t`:

   ```
   module type CoatChecks = sig
     type t
     type ticket
     val create : unit -> t
     val check_in : t -> string -> ticket
     val find_coat : t -> ticket -> string
   end
   ```

   Show that Ann can still get Bob's coat. Why can't OCaml's types stop it here? When might you choose this design anyway?
4. Suppose `MakeSet` had a `()`. Explain, step by step, why `NameOverlap.overlap guests more_guests` would no longer compile.
