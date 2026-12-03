---
layout: post_classic
title: "3. How Much Should a Signature Reveal?"
date: 2026-12-02 09:02 -0800
categories: [claudes-guide-to-modules]
published: false
keywords: module systems, ML modules, opaque types, transparent types, translucency, signature subsumption
---

In the first post, we hid a type so that outside code couldn't break our module. In this post, we hide too much, and nobody can use the module at all.

We will:

1. Hide a type that should have been shown, and fix it.
2. Find a rule for which types to show and which to hide.
3. See how OCaml decides whether a module fits a signature.
4. See when one signature can stand in for another.
5. Use all of this to give part of a program limited access to a module.

# One signature for many sets

The door program stores card numbers. Now the building also wants a guest list, which is a set of names. A set of names needs the same operations as a set of numbers, so we would like one signature that covers both.

The only thing that differs is the type of the items, so we give that type a name:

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

The laws are like those in the last post, with one change. `Set` says that `to_list` gives each item once, *in any order*.

Next, we add one line to our sorted-list code, to say what an item is. Then we seal it:

```
module CardSet : Set = struct
  type item = int
  type t = int list
  ... same code as before ...
end
```

This compiles. But look what happens when we ban a card:

```
let banned = CardSet.insert CardSet.empty 20
                                          ^^
Error: This expression has type "int" but an expression was expected of type
         "CardSet.item"
```

The signature says that a type named `item` exists, but not what it is. So outside code doesn't know that a `CardSet.item` is an `int`.

It gets worse. To insert something, we need a `CardSet.item`. The only operation that gives any out is `to_list`, and it can only give back items that were already inserted. So **the only set we can ever make is the empty one.** We built a wall with no way in.

# Showing a type

The fix is to say what an item is. Here is our `IntSet` signature with one new type, plus an operation that finds the lowest card:

```
module type IntSet = sig
  type item = int
  type t
  val empty : t
  val member : t -> int -> bool
  val insert : t -> int -> t
  val size : t -> int
  val to_list : t -> int list
  val lowest : t -> int option
end
```

As in the last post, `IntSet` says that `to_list` gives its numbers *smallest first*.

The two type lines are different kinds of promise:

| In the signature | Kind of type | What outside code knows |
|---|---|---|
| `type t` | *Opaque* (hidden) | There is a type named `t` |
| `type item = int` | *Transparent* (shown) | There is a type named `item`, and it is `int` |

A signature can mix both kinds. This mix is called *translucency*, because some light gets through, but not all of it.

If we seal `CardSet` with `IntSet` instead, we can ban cards again:

```
module CardSet : IntSet = struct
  type item = int
  type t = int list
  ... same code as before, plus lowest ...
end

let banned = CardSet.insert (CardSet.insert CardSet.empty 30) 20
```

# Show or hide?

If showing `item` helped, why not show `t` too? Suppose `IntSet` said this:

```
  type t = int list
```

Then this line would compile, and the bug from the first post would be back. Card 20 would be let in again:

```
let banned = 45 :: banned
```

Showing `t` opens a hole in the wall. Showing `item` doesn't, because any `int` at all is a fine item. Here is how to choose:

| Hide the type if | Show the type if |
|---|---|
| Its values must follow an invariant | Any value of the type is fine |
| You may want to store the data another way later | Users need to make the values themselves |

Like a law, **a shown type is a promise.** Once users count on `item` being `int`, changing it will break their code. And as with laws, it is easier to show a type later than to hide one that people already use.

# When does a module fit a signature?

When we write `module M : S = struct ... end`, OCaml checks that the struct fits the signature `S`. It goes line by line:

| If the signature says | Then the struct must have |
|---|---|
| `type t` | A type named `t`. It can be any type. |
| `type item = int` | A type named `item` that is equal to `int` |
| `val size : t -> int` | A value named `size` with this type, or a more general one |
| A law | Operations that obey it (checked by you, not by OCaml) |

The struct may also have extra definitions. Outside code can't see them, which makes them handy as private helpers.

"More general" means that the value works for more types than we asked for. For example, `fun x -> x` works on every type, so it fits `val f : int -> int`.

## Types can depend on earlier types

There is one catch. The line `val insert : t -> item -> t` mentions `t` and `item`, which the signature may hide. How can OCaml compare it with a struct where `insert` works on lists of integers?

OCaml remembers what each type is as it goes. Here is how it checks that our struct fits `Set`:

| Line in `Set` | In our struct | What OCaml does |
|---|---|---|
| `type item` | `type item = int` | Fits. Remember: `item` is `int`. |
| `type t` | `type t = int list` | Fits. Remember: `t` is `int list`. |
| `val insert : t -> item -> t` | `int list -> int -> int list` | Replace `t` and `item`. The types are now the same, so it fits. |

So the checking happens with *both* types known. They become hidden only after the check is done.

# When does one signature fit another?

Sometimes a module is already sealed with one signature, and we need it to fit a different one. For example, this function works on any kind of set:

```
let empty_works (module S : Set) : bool =
  S.size S.empty = 0 && S.to_list S.empty = []
```

It asks for a `Set`, but `CardSet` is sealed with `IntSet`. Can we pass it in? Yes:

```
let ok = empty_works (module CardSet)   (* true *)
```

This works because `IntSet` promises everything that `Set` does, and more. When every module that fits `S` is sure to fit `T`, we say that `S` is *subsumed* by `T`, and we write `S <: T`. You can read it as "an `S` will do wherever a `T` is wanted."

So `IntSet <: Set`. `IntSet` promises more in three ways:

| | `Set` | `IntSet` |
|---|---|---|
| **Shows more** | `type item` | `type item = int` |
| **Has more** | No `lowest` | `lowest` |
| **Stronger laws** | `to_list` is in any order | `to_list` is smallest first |

OCaml checks the first two. Checking the laws is up to you, as always.

The check itself works much like before. OCaml sees that `item` is `int` in `IntSet`, and it remembers this. So when it compares `t -> int -> bool` with `t -> item -> bool`, they match.

## It only goes one way

We can also use a sealed module to *forget* things:

```
module Hidden : Set = CardSet
```

`Hidden` is the same set code, but outside code no longer knows that its items are `int`. Can we get that back?

```
module Back : IntSet = Hidden
```

No. OCaml rejects this line, because `Hidden` doesn't promise what `IntSet` asks for. It has no `lowest`, and nothing says that its items are `int`.

You can always forget a promise, but you can't make one up. Nothing is lost for good, though: `CardSet` itself still shows everything it did before.

## Order doesn't matter

Two signatures that list the same things in a different order fit each other both ways. For example, these two do:

```
module type P = sig
  type s
  type t
end

module type Q = sig
  type t
  type s
end
```

# Hiding has two uses

Here is something odd. We *couldn't* use a module whose `item` was hidden. Yet `empty_works` is *useful* because its `item` is hidden. What changed?

| | Sealing: `module CardSet : Set = ...` | Asking: `(module S : Set)` |
|---|---|---|
| Who hides `item`? | The person making the module | The person asking for one |
| What does it mean? | "You may not know what it is." | "I don't need to know what it is." |
| What does it give you? | Protection | Freedom: any set will do |

Inside `empty_works`, the items could be numbers, names, or anything else. Because the function can't tell which, it has to work for all of them. So `empty_works (module NameSet)` works too, where `NameSet` is our set of names.

When you seal a module, hide what you need to protect. When you ask for one, hide what you don't care about.

# A read-only view

Let's use what we have learned. The building's screen needs to look up banned cards, but it should never be able to ban one. We can give it a module with fewer operations:

```
module Viewer : sig
  type t
  val member : t -> int -> bool
  val size : t -> int
end = CardSet
```

Forgetting `insert` and `empty` is allowed. But this view is useless:

```
let answer = Viewer.member banned 20
                           ^^^^^^
Error: This expression has type "CardSet.t"
       but an expression was expected of type "Viewer.t"
```

We hid too much again. **Sealing with an opaque type makes a brand new type.** Underneath, `Viewer.t` and `CardSet.t` are the same, but nothing outside says so. And since `Viewer` has no operation that gives back a `t`, nobody can ever make a `Viewer.t`.

This time, we don't want to reveal that a set is a list. We only want to say that a `Viewer.t` is a `CardSet.t`:

```
module Viewer : sig
  type t = CardSet.t
  val member : t -> int -> bool
  val size : t -> int
end = CardSet

let answer = Viewer.member banned 20   (* true *)
```

Now it works. A type can be shown as equal to another type *that is itself hidden*. The screen's code can look up cards, but `Viewer.insert` doesn't exist, and nobody has learned that sets are lists.

One warning: the view limits only code that is given `Viewer` and not `CardSet`. Code that can name `CardSet` can still call `CardSet.insert`.

# Conclusion

* An *opaque* type is hidden, and a *transparent* type is shown. A signature can have both.
* Hide a type if its values must follow an invariant. Show it if users need to make its values.
* OCaml checks a module against a signature line by line, and it remembers what each type is as it goes.
* `S <: T` means that an `S` will do wherever a `T` is wanted. `S` may show more, have more, and have stronger laws.
* You can forget a promise, but you can't make one up.
* Sealing with an opaque type makes a brand new type.

One problem is left. `CardSet` and `NameSet` have almost the same code. One uses `int`, and the other uses `string`. In the next post, we'll write that code once and use it for both.

# Exercises

1. Here are three signatures. Which ones are subsumed by which others?

   ```
   module type A = sig type t = int  val x : t end
   module type B = sig type t        val x : t end
   module type C = sig type t        val x : int end
   ```

2. Write a view of `CardSet` that can ban cards but can't look them up or list them.
3. Suppose the first version of `Viewer`, with `type t`, also had `val empty : t`. Would it be useful? Why or why not?
4. OCaml has something between showing and hiding: `type t = private int list`. Outside code can read such a value by writing `(banned :> int list)`, but it can't make one. Is it safe to use this for `CardSet.t`? What would it stop you from changing later?
