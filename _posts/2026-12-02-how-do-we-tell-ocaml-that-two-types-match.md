---
layout: post_classic
title: "5. How Do We Tell OCaml That Two Types Match?"
date: 2026-12-02 09:04 -0800
categories: [claudes-guide-to-modules]
published: false
keywords: module systems, ML modules, sharing constraints, with type, functors
---

In the last post, we wrote `MakeSet`, a functor that makes a set from any order. We ended with a functor that takes *two* sets and looks for an item that is in both. In this post, we write it.

We will:

1. Watch OCaml reject the functor, because two types might not match.
2. Fix it with a *sharing constraint*, which says that they do match.
3. Use sharing constraints to shorten code from earlier posts.
4. Find a bug that remains even when the types match.
5. Look at two ways to deal with that bug.

# Two sets that might not match

Here is the `Set` signature again:

```
module type Set = sig
  type item
  type t
  val empty : t
  val member : t -> item -> bool
  val insert : t -> item -> t
  val size : t -> int
  val to_list : t -> item list
end
```

Our new functor takes two sets, `A` and `B`. To see if they overlap, it checks whether any item of `b` is in `a`:

```
module Overlap (A : Set) (B : Set) = struct
  let overlap (a : A.t) (b : B.t) : bool =
    List.exists (A.member a) (B.to_list b)
end
```

OCaml rejects it:

```
    List.exists (A.member a) (B.to_list b)
                             ^^^^^^^^^^^^^
Error: This expression has type "B.item list"
       but an expression was expected of type "A.item list"
       Type "B.item" is not compatible with type "A.item"
```

OCaml is right. `A` could be a set of numbers and `B` a set of names. Nothing says that `A.item` and `B.item` are the same type.

# Sharing constraints

We fix it by adding a few words to the signature of `B`:

```
module Overlap (A : Set) (B : Set with type item = A.item) = struct
  let overlap (a : A.t) (b : B.t) : bool =
    List.exists (A.member a) (B.to_list b)
end
```

`Set with type item = A.item` means "a `Set` whose `item` is the same type as `A.item`." The `with type` part is called a *sharing constraint*.

Now the functor compiles, because it knows that the types match. In return, whoever calls it must give it sets that *do* match:

| Call | Item types | Result |
|---|---|---|
| `Overlap (CardSet) (CardSet)` | `int` and `int` | Compiles |
| `Overlap (CardSet) (NameSet)` | `int` and `string` | Error: `string` is not equal to `int` |

The check moved from the functor to its caller. The caller is the one who knows what the types are.

# What a constraint does

A sharing constraint is a short way to rewrite one line of a signature. These two signatures are the same:

| Short | Long |
|---|---|
| `Set with type item = int` | `Set`, but with the line `type item` changed to `type item = int` |

So it turns an opaque type into a transparent one. There are limits on what you can write:

| If the signature says | Then `with type item = int` is |
|---|---|
| `type item` | Allowed |
| `type item = int` | Allowed, but it changes nothing |
| `type item = string` | An error, because the two disagree |
| Nothing about `item` | An error, because there is nothing to change |

Adding a constraint never takes a promise away. So `(Set with type item = int) <: Set`. Anything that fits the first also fits the second.

# Three places to use them

## A functor's result

In the last post, `MakeSet` had a long signature, because `Set` would have hidden `item`. Now we can shorten it to one line:

```
module MakeSet (Item : Ordered) : (Set with type item = Item.t) = struct
  ... same code as before ...
end
```

## Sealing a module

The same trick works when we seal an ordinary module:

```
module CardSet : (Set with type item = int) = struct
  ... the sorted list code, for numbers ...
end
```

## A function that takes a module

Suppose we want a function that counts the different items in a list, using any set. Our first try doesn't compile:

```
let count_distinct (module S : Set) (items : S.item list) : int =
  S.size (List.fold_left S.insert S.empty items)
```

```
Error: ... The type constructor "S.item" would escape its scope
```

The name `S` has meaning only inside the function. But the type of `items` is part of the function's own type, which the outside world has to understand. So OCaml doesn't let it mention `S`.

The fix is to give the item type a name of its own, `a`. Then we say that `S.item` is the same type:

```
let count_distinct (type a) (module S : Set with type item = a) (items : a list) : int =
  S.size (List.fold_left S.insert S.empty items)
```

| Expression | Result |
|---|---|
| `count_distinct (module CardSet) [20; 30; 20]` | `2` |
| `count_distinct (module NameSet) ["Ann"; "ann"]` | `1` |

# Matching types are not enough

Let's go back to `Overlap`. Say the building has a guest list that ignores capital letters. It also has a staff list that doesn't:

```
module NameSet = MakeSet (NameOrder)   (* "Ann" and "ann" are the same *)
module ExactSet = MakeSet (String)     (* "Ann" and "ann" are different *)

let guests = NameSet.insert NameSet.empty "Ann"
let staff = ExactSet.insert ExactSet.empty "ann"
```

(`String` is in OCaml's library. Its `compare` treats capital and small letters as different.)

Is anyone on both lists? The items are strings in both sets, so we can call `Overlap` either way around:

```
module One = Overlap (NameSet) (ExactSet)
module Two = Overlap (ExactSet) (NameSet)
```

| Expression | Result |
|---|---|
| `One.overlap guests staff` | `true` |
| `Two.overlap staff guests` | `false` |

**We asked the same question twice and got different answers.** In the first, `NameSet` decides whether "Ann" and "ann" are the same. In the second, `ExactSet` does.

The types match. But the two sets disagree about which items *count as the same*. So we need them to share more than a type.

# Sharing a whole module

The trouble is that `Set` doesn't say which order it uses. Let's put the order into the signature, as a nested module:

```
module type Set = sig
  module Item : Ordered
  type t
  val empty : t
  val member : t -> Item.t -> bool
  val insert : t -> Item.t -> t
  val size : t -> int
  val to_list : t -> Item.t list
end
```

Where we used to say `item`, we now say `Item.t`. And there is a kind of constraint for a whole module:

```
module MakeSet (Item : Ordered) : (Set with module Item = Item) = struct
  module Item = Item
  ... same code as before ...
end

module Overlap (A : Set) (B : Set with module Item = A.Item) = struct
  ... same code as before ...
end
```

The constraint `with module Item = A.Item` *reads* as if the two sets must use the same order. So does OCaml now reject our mixed-up call?

```
module One = Overlap (NameSet) (ExactSet)
```

No! It still compiles. **OCaml's module constraints compare only the types inside.** It checks that `B.Item.t` is `A.Item.t`, but it doesn't check that the two `compare` functions are the same.

It couldn't check this in general. No program can always tell whether two functions give the same answers.

# Fix 1: make it a law

When OCaml can't check something, we can write it as a law:

```
module Overlap (A : Set) (B : Set with module Item = A.Item) = struct
  (* CALLER'S LAW: B.Item.compare x y = 0  if and only if  A.Item.compare x y = 0 *)
  ... same code as before ...
end
```

The law says which items count as the same. The nested module is what lets us write it, since without `Item`, we would have no name for the order.

Now the job is split like this:

| Question | Who checks it |
|---|---|
| Do the two sets hold the same type of item? | OCaml |
| Do they agree on which items are the same? | The caller |

So the mixed-up call is the caller's fault, because it breaks the law.

# Fix 2: make it impossible

There is another way. Instead of *asking* for two sets, the functor can ask for the order and *build* the set type itself:

```
module Overlap (Item : Ordered) = struct
  module S = MakeSet (Item)

  let overlap (a : S.t) (b : S.t) : bool =
    List.exists (S.member a) (S.to_list b)
end

module NameOverlap = Overlap (NameOrder)
```

There is only one order, so the two sets can't disagree. The mixed-up call is now an error:

```
let bad = NameOverlap.overlap guests staff
                                     ^^^^^
Error: This expression has type "ExactSet.t" = "MakeSet(String).t"
       but an expression was expected of type
         "NameOverlap.S.t" = "MakeSet(NameOrder).t"
```

Why does this work when the constraint didn't? Because `t` is opaque. As we saw in the last post, sets with different orders have different types. **The type `t` stands for the order, so OCaml can check the order by checking a type.**

Neither fix is always better:

| | Fix 1: ask for the sets | Fix 2: build the sets |
|---|---|---|
| Kinds of set it works with | Any two | Only sets made by `MakeSet` |
| Who prevents mix-ups | The caller, by obeying a law | OCaml |

Use Fix 2 if you can. Use Fix 1 if you need to accept many kinds of set.

# A puzzle

Did you notice something strange about Fix 2? Our guest list came from this line:

```
module NameSet = MakeSet (NameOrder)
```

But `NameOverlap` called `MakeSet` again, on its own:

```
module S = MakeSet (NameOrder)
```

These are two separate calls. In post 3, we said that sealing with an opaque type makes a brand new type. So `NameSet.t` and `S.t` should be different types, and `guests` shouldn't work with `NameOverlap`. Yet this compiles:

```
let more_guests = NameSet.insert NameSet.empty "ann"
let ok = NameOverlap.overlap guests more_guests   (* true *)
```

OCaml decided that the two types are the same. The next post explains why that is safe here, and when it would not be.

# Signatures for functors

One last use for constraints. A functor has a signature too, and here is the one for `MakeSet`:

```
module type MakeSetSig = functor (Item : Ordered) -> (Set with module Item = Item)
```

You can read it as "give me an order, and I'll give you a set that uses it." Without the constraint, it would promise a set of *something*, and nobody could use the result.

With this signature, a functor can even take another functor as its argument:

```
module DoorParts (Make : MakeSetSig) = struct
  module Cards = Make (Int)
  module Guests = Make (NameOrder)
end
```

If we also wrote a `MakeTreeSet`, we could switch every set in the door program from lists to trees by changing one word.

# Conclusion

* A *sharing constraint*, such as `with type item = A.item`, says that two types match.
* It works like rewriting one line of a signature. It never takes a promise away.
* It lets a functor's result stay usable, and it lets a function mention a type from a module argument.
* `with module` shares every type in a module, but not its values. If two modules must *act* the same, write a law.
* When you can, build the shared part once. Then opaque types stop mix-ups for you.

In the next post, we solve the puzzle: when does OCaml treat two opaque types as the same?

# Exercises

1. Write `Union (A : Set) (B : Set ...)`, which inserts every item of a `B` set into an `A` set. What constraint does it need? If `A` and `B` use different orders, can the answer be wrong?
2. Two parts of the program both use cards:

   ```
   module type Door = sig
     module Cards : Set with module Item = Int
     type t
     val banned : t -> Cards.t
   end

   module type Screen = sig
     module Cards : Set with module Item = Int
     val show : Cards.t -> string
   end
   ```

   Write a functor that takes a `Door` and a `Screen` and shows the door's banned cards. Both already use `Int`. Why isn't that enough?
3. Fix 1 uses a law about which items are the same. Suppose `overlap` were faster, and walked through both sorted lists at once. What stronger law would it need?
4. Write `MakeTreeSet`, and check that `DoorParts` accepts it.
