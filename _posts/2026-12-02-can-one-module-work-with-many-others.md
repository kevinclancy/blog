---
layout: post_classic
title: "4. Can One Module Work with Many Others?"
date: 2026-12-02 09:03 -0800
categories: [claudes-guide-to-modules]
published: false
keywords: module systems, ML modules, functors, nested modules
---

The door program has two sets. `CardSet` holds banned card numbers, and `NameSet` holds the names on the guest list. Their code is almost the same. If we find a bug in one, we have to remember to fix the other.

In this post, we will:

1. Try two simple ways to share the code, and watch each one break.
2. Use a *functor*, which is a function that takes a module and gives back a module.
3. See how laws work when one module is built from another.
4. Put modules inside other modules.

# First try: compare anything

OCaml's `=` and `<` work on almost any type. So we can write one set that holds items of any type. The type `'a t` means "a set of `'a`", where `'a` can be any type:

```
module PolySet : sig
  type 'a t
  val empty : 'a t
  val member : 'a t -> 'a -> bool
  val insert : 'a t -> 'a -> 'a t
end = struct
  ... the sorted list code, using = and < on any items ...
end
```

This works for cards. But look at the guest list:

```
let guests = PolySet.insert PolySet.empty "Ann"
let ann_may_enter = PolySet.member guests "ann"   (* false *)
```

Ann is on the list, but she typed her name in small letters, so the door stays shut. We want "Ann" and "ann" to count as the same name, but `=` says they are different.

The problem is that `PolySet` always uses OCaml's built-in order. **We need a way to choose the order.**

# Second try: pass in the order

Let's give each operation an extra argument, a function that compares two items. Like OCaml's `compare`, it gives back:

| Result of `order a b` | Meaning |
|---|---|
| A negative number | `a` comes before `b` |
| `0` | `a` and `b` count as the same item |
| A positive number | `a` comes after `b` |

```
module OrderSet : sig
  type 'a t
  val empty : 'a t
  val member : ('a -> 'a -> int) -> 'a t -> 'a -> bool
  val insert : ('a -> 'a -> int) -> 'a t -> 'a -> 'a t
end = struct
  ... the sorted list code, using the given order ...
end
```

Now the guest list can use an order that ignores capital letters. But there is a new problem. Here are two orders for cards:

```
let up (a : int) (b : int) : int = compare a b
let down (a : int) (b : int) : int = compare b a
```

Suppose one file bans cards using `up`, and another file looks them up using `down`:

```
let banned = OrderSet.insert up (OrderSet.insert up OrderSet.empty 20) 30
```

| Expression | Result |
|---|---|
| `OrderSet.member up banned 30` | `true` |
| `OrderSet.member down banned 30` | `false` |

The list is `[20; 30]`. Going by `down`, 30 comes *before* 20, so `member` stops at the first number and answers `false`. A banned card gets in.

Our invariant was "the list is sorted." But sorted by *which* order? Nothing ties a set to the order it was built with. **We need to choose the order once, and have every operation use it.**

# Functors

Let's put a type and its order together in a signature:

```
module type Ordered = sig
  type t
  val compare : t -> t -> int

  (* LAW: compare a a = 0 *)
  (* LAW: compare a b < 0  if and only if  compare b a > 0 *)
  (* LAW: if compare a b <= 0 and compare b c <= 0, then compare a c <= 0 *)
end
```

Now we write the set code so that it works with *any* module that fits `Ordered`:

```
module MakeSet (Item : Ordered) : sig
  type item = Item.t
  type t
  val empty : t
  val member : t -> item -> bool
  val insert : t -> item -> t
  val size : t -> int
  val to_list : t -> item list
end = struct
  type item = Item.t
  type t = Item.t list
  (* Invariant: sorted by Item.compare, and no two items count as the same *)

  let empty : t = []

  let rec member (set : t) (x : item) : bool =
    match set with
    | [] -> false
    | y :: rest ->
      let c = Item.compare x y in
      if c = 0 then true
      else if c < 0 then false   (* stop early *)
      else member rest x

  let rec insert (set : t) (x : item) : t =
    match set with
    | [] -> [x]
    | y :: rest ->
      let c = Item.compare x y in
      if c = 0 then set
      else if c < 0 then x :: set
      else y :: insert rest x

  let size (set : t) : int = List.length set

  let to_list (set : t) : item list = set
end
```

`MakeSet` is a *functor*. Compare it with an ordinary function:

| | Function | Functor |
|---|---|---|
| Takes | A value | A module |
| Gives back | A value | A module |
| What the argument must fit | A type | A signature |

Here, the argument is called `Item`. It can be any module that fits `Ordered`. Inside, we don't know what `Item.t` is. We only know that we can compare two of them, and that is all we need.

# Using the functor

To make a set of names, we write a module with the order we want, and then give it to `MakeSet`:

```
module NameOrder = struct
  type t = string
  let compare (a : string) (b : string) : int =
    String.compare (String.lowercase_ascii a) (String.lowercase_ascii b)
end

module NameSet = MakeSet (NameOrder)
```

Now Ann can get in:

```
let guests = NameSet.insert NameSet.empty "Ann"
let ann_may_enter = NameSet.member guests "ann"   (* true *)
```

For cards, we don't have to write anything new. OCaml's library has a module named `Int` with a type `t = int` and a `compare` function. It has many other things too, but as we saw in the last post, a module may have more than a signature asks for:

```
module CardSet = MakeSet (Int)
let banned = CardSet.insert (CardSet.insert CardSet.empty 30) 20
```

To see what `MakeSet` gives back, replace `Item` with the argument:

| | `MakeSet (Item)` | `MakeSet (NameOrder)` | `MakeSet (Int)` |
|---|---|---|---|
| `item` is | `Item.t` | `NameOrder.t`, which is `string` | `Int.t`, which is `int` |
| The list is sorted by | `Item.compare` | `NameOrder.compare` | `Int.compare` |

OCaml's library already has a functor like ours, called `Set.Make`.

# The mixed-up orders are now an error

Let's try to repeat the bug from our second try, with one set that goes up and one that goes down:

```
module ReverseOrder = struct
  type t = int
  let compare (a : int) (b : int) : int = compare b a
end

module DownSet = MakeSet (ReverseOrder)

let answer = DownSet.member banned 30
                            ^^^^^^
Error: This expression has type "CardSet.t" = "MakeSet(Int).t"
       but an expression was expected of type
         "DownSet.t" = "MakeSet(ReverseOrder).t"
```

Both kinds of set are lists of integers underneath. But their invariants are different, since each is sorted by its own order. Because `t` is opaque, OCaml treats them as different types, so a set can't be used with the wrong order.

Does OCaml *always* treat the results of two functor calls as different types? Not always. That is the subject of post 6.

# Two ways to hide too much

In the last post, we hid a type that should have been shown. Functors give us two new ways to make the same mistake.

## Hiding the item type in the result

`MakeSet` has a long signature for its result. Why not use our `Set` signature from the last post?

```
module MakeSet (Item : Ordered) : Set = struct
  ... same code as before ...
end
```

Because `Set` says `type item` and nothing more. The link between `item` and `Item.t` would be lost, and we couldn't insert a name:

```
let guests = NameSet.insert NameSet.empty "Ann"
                                          ^^^^^
Error: This expression has type "string" but an expression was expected of type
         "NameSet.item" = "MakeSet(NameOrder).item"
```

The line `type item = Item.t` is what saves us. It is worth a close look, because **the signature of the result mentions the argument.** Writing out the whole signature to say this is tiresome, and the next post shows a shorter way.

## Sealing the argument

Here is the other mistake:

```
module NameOrder : Ordered = struct
  ... same code as before ...
end
```

It looks careful, but `Ordered` hides `t`. Now nobody knows that a `NameOrder.t` is a `string`:

```
let guests = NameSet.insert NameSet.empty "Ann"
                                          ^^^^^
Error: This expression has type "string" but an expression was expected of type
         "NameSet.item" = "NameOrder.t"
```

We didn't need to seal it. Remember the difference between *sealing* and *asking*. `MakeSet` asks for an `Ordered`, so it can't see inside `Item.t`. But that doesn't hide anything from the rest of the program, which still knows that `NameOrder.t` is `string`.

# Laws go in, laws come out

What can users of `MakeSet` count on? Its laws depend on the laws of its argument:

> **If `Item` obeys the laws of `Ordered`, then `MakeSet (Item)` obeys the laws of a set.**

We have to say "set" with care. Two items that `Item.compare` says are the same count as one item. So if we insert "Ann" and then "ANN", the set has size 1.

To see why the "if" matters, here is an order that breaks a law. It never says that two numbers are the same:

```
module BadOrder = struct
  type t = int
  let compare (a : int) (b : int) : int = if a <= b then -1 else 1
end

module BadSet = MakeSet (BadOrder)
let s = BadSet.insert (BadSet.insert BadSet.empty 20) 20
```

| Expression | Result | What it should be |
|---|---|---|
| `BadSet.size s` | `2` | `1` |
| `BadSet.member s 20` | `false` | `true` |

`BadOrder` has the right types, so OCaml accepts it. But `compare 20 20` gives `-1`, when the first law says it should be `0`. `MakeSet` did its job, and the fault is in `BadOrder`. As before, laws tell us who has to fix their code:

| What happened | Who is at fault |
|---|---|
| The argument breaks a law of `Ordered` | The person who wrote the argument |
| The argument obeys its laws, but the result breaks a law of sets | The person who wrote `MakeSet` |

And here is the payoff. We check `MakeSet` *once*, using only the laws of `Ordered`. Then we know it works for cards, names, and every other order that anyone will ever write, as long as that order obeys its laws.

# Functors that build on any set

A functor can ask for any signature, including `Set`. This one adds a new operation to any kind of set:

```
module AddUnion (S : Set) = struct
  let union (a : S.t) (b : S.t) : S.t =
    List.fold_left S.insert a (S.to_list b)
end
```

It takes every item in `b` and inserts it into `a`. It doesn't need to know what the items are or how the sets are stored:

```
module CardUnion = AddUnion (CardSet)
let more_banned = CardUnion.union banned (CardSet.insert CardSet.empty 45)
```

Now `CardSet.to_list more_banned` is `[20; 30; 45]`.

In this case, `Set` was the right signature to use, even though it hides `item`. `AddUnion` is *asking* for a set, and it doesn't care what the items are.

We have now built in layers: `Int` goes into `MakeSet`, and the result goes into `AddUnion`. Each layer uses only the signature of the one below it.

# Modules inside modules

A struct can hold types and values. It can also hold other modules, which are called *nested modules*. Let's use one struct to gather everything the door needs:

```
module Door : sig
  type t
  val create : t
  val ban : t -> int -> t
  val invite : t -> string -> t
  val may_enter : t -> int -> string -> bool
end = struct
  module Cards = MakeSet (Int)
  module Guests = MakeSet (NameOrder)

  type t = { banned : Cards.t; guests : Guests.t }

  let create : t = { banned = Cards.empty; guests = Guests.empty }

  let ban (door : t) (card : int) : t =
    { door with banned = Cards.insert door.banned card }

  let invite (door : t) (name : string) : t =
    { door with guests = Guests.insert door.guests name }

  let may_enter (door : t) (card : int) (name : string) : bool =
    Guests.member door.guests name && not (Cards.member door.banned card)
end
```

`Cards` and `Guests` are inside the struct, but the signature doesn't list them. So they are private, and outside code doesn't even know that a door uses sets.

There are now walls within walls:

| Code | Can it see how a door is stored? | Can it see how a set is stored? |
|---|---|---|
| Outside `Door` | No | No |
| Inside `Door` | Yes | No |
| Inside `MakeSet` | No | Yes |

Even the code inside `Door` can't break the sorted rule, because it is outside the wall around `Cards`.

If we *did* want outside code to use a nested module, we would list it in the signature, along with a signature of its own:

```
module Door : sig
  module Cards : sig
    type t
    val empty : t
    val insert : t -> int -> t
  end
  ...
end
```

Then outside code could call `Door.Cards.insert`. So nested modules are useful in two ways. They can be private parts, or they can be a way to group names.

# Conclusion

* A *functor* takes a module and gives back a module. It lets us write code once and use it with many modules.
* Choosing the order once, when we call the functor, stops different operations from using different orders.
* The result's signature can mention the argument, as in `type item = Item.t`. Without this link, the result may be useless.
* If the argument obeys its laws, then the result obeys its own. We only have to check the functor once.
* *Nested modules* let us keep parts private or group names together.

Next, suppose a functor takes *two* modules, such as two kinds of set, and looks for an item that is in both. For this to make sense, both sets must have the same item type. In the next post, we'll see how to tell OCaml that two types match.

# Exercises

1. Write a functor `Reverse` that takes an `Ordered` and gives back the opposite order. What signature should its result have, so that `MakeSet (Reverse (Int))` is usable? Why does the result obey the laws of `Ordered` if the argument does?
2. A functor can take two arguments, as in `module PairOrder (A : Ordered) (B : Ordered) = ...`. Write one that compares pairs by their first part, and then by their second part if the first parts count as the same. Use it to make a set of card and name pairs.
3. Write `MakeTreeSet`, which takes an `Ordered` and stores items in a tree, as in post 2. Which laws of `Ordered` does its invariant depend on?
4. Suppose `Set` lost its law about `to_list`. Describe a module that obeys the other laws of `Set`, but makes `AddUnion` give wrong answers.
