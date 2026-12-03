---
layout: post_classic
title: "1. Who Can Break Your Code?"
date: 2026-12-02 09:00 -0800
categories: [claudes-guide-to-modules]
published: false
keywords: module systems, ML modules, abstract types, sealing, invariants
---

A building has a card reader on its front door. Some cards are banned. The program that runs the door must store the banned card numbers and check them quickly.

In this post, we will:

1. Write a small OCaml module that stores a set of card numbers.
2. Watch one line of code, far away from that module, break it.
3. Use a *signature* to make that kind of break a compile error.

You only need to know basic OCaml: lists, functions, and `match`.

# A set of card numbers

We'll store the set as a list of numbers, such as `[20; 30; 45]`. The list will always follow one rule:

> **The sorted rule:** The numbers go from smallest to largest, with no repeats.

The rule lets a search stop early. Suppose we are looking for 25 in `[20; 30; 45]`. Once we reach 30, we can stop, because every number after 30 is even larger.

Here is the code:

```
module CardSet = struct
  type t = int list

  let empty : t = []

  let rec member (set : t) (x : int) : bool =
    match set with
    | [] -> false
    | y :: rest ->
      if x = y then true
      else if x < y then false   (* stop early *)
      else member rest x

  let rec insert (set : t) (x : int) : t =
    match set with
    | [] -> [x]
    | y :: rest ->
      if x = y then set
      else if x < y then x :: set
      else y :: insert rest x

  let size (set : t) : int = List.length set
end
```

A *module* is a named group of definitions. This one is named `CardSet`, so the rest of the program calls its functions `CardSet.member`, `CardSet.insert`, and so on. The part from `struct` to `end` is called a *struct*. It holds the definitions themselves.

The line `type t = int list` makes `CardSet.t` another name for `int list`.

Two of the functions need the sorted rule:

* `member` needs it to stop early.
* `size` needs it because a repeated card would be counted twice.

A rule like this, about how data is stored, is called an *invariant*. Our invariant isn't written anywhere in the code. The code just trusts it.

# One line breaks it

We ban cards 20 and 30:

```
let banned = CardSet.insert (CardSet.insert CardSet.empty 20) 30
```

Later, in a different file, a coworker bans card 45:

```
let banned = 45 :: banned
```

The coworker added 45 to the front of the list instead of calling `CardSet.insert`. OCaml allows it, because a `CardSet.t` *is* an `int list`. The list is now `[45; 20; 30]`, which is out of order.

Here is what the module says about it:

| Expression | Result |
|---|---|
| `CardSet.size banned` | `3` |
| `CardSet.member banned 45` | `true` |
| `CardSet.member banned 20` | `false` |
| `CardSet.member banned 30` | `false` |

**Banning one card let two banned cards back in.** When `member` looks for 20, it sees 45 first. Since 20 is less than 45, it stops early and answers `false`.

Look through `CardSet` for the bug, and you won't find one. Every function in it is fine. The bug is in another file.

That is the real problem. Any code that holds a set can break the sorted rule. To be sure the rule holds, you would have to read *the whole program*, and read it again after every change.

# Building a wall

We want outside code to use sets only through our functions. First, we list what outside code may use:

```
module type IntSet = sig
  type t
  val empty : t
  val member : t -> int -> bool
  val insert : t -> int -> t
  val size : t -> int
end
```

This list is called a *signature*. Each `val` line gives the name and type of something outside code may use.

The important line is `type t`. It says that a type named `t` exists, but it doesn't say what `t` is. A type whose definition is hidden like this is called an *abstract type*.

Next, we change only the first line of the module:

```
module CardSet : IntSet = struct
  ... same code as before ...
end
```

Adding `: IntSet` is called *sealing* the module with the signature. Sealing does two jobs:

1. **It checks the inside.** The struct must define everything the signature lists, with matching types.
2. **It blocks the outside.** Other code can use only what the signature lists. It can no longer tell that `CardSet.t` is a list.

Now the coworker's line doesn't compile:

```
let banned = 45 :: banned
                   ^^^^^^
Error: This expression has type "CardSet.t"
       but an expression was expected of type "int list"
```

Inside the struct, `t` is still `int list`. Outside, it is just `CardSet.t`. The same type looks different depending on which side of the wall you stand on.

# What the wall buys us

We can now show that *every* set in the program follows the sorted rule. It takes three steps:

1. **Where do sets come from?** Outside code can't build a `CardSet.t` by hand. It has to come from the module. In the signature, only `empty` and `insert` give back a `t`.
2. **Does `empty` follow the rule?** Yes. An empty list is sorted and has no repeats.
3. **Does `insert` keep the rule?** Yes. Given a sorted list, it puts `x` just before the first larger number, or at the end. If `x` is already there, it returns the same list.

So the first set follows the rule, and each new set is made from one that already does. Like a row of falling dominoes, the rule carries through to every set. And since an OCaml list can't be changed after it is made, no set can break the rule later.

Compare what we had to read:

| | To trust the rule, you must read |
|---|---|
| Before sealing | The whole program |
| After sealing | One struct |

This is the main idea of the post: **sealing turns a question about the whole program into a question about one struct.** It makes no difference whether the program has a hundred lines or a million.

(There is some fine print. OCaml has a few unsafe features, such as `Obj.magic`, that can smash through any wall. Our argument assumes nobody uses them.)

# Every operation is a door

A wall needs doors, or the module would be useless. Each `val` in the signature is a door, and some doors are riskier than others. Suppose we want to add two more:

```
val to_list : t -> int list
val of_list : int list -> t
```

The lazy way to write both is to return the argument unchanged:

```
let to_list (set : t) : int list = set
let of_list (list : int list) : t = list
```

`to_list` is safe. It lets outside code *look* at a set's numbers, but the result is an ordinary list. There is no way to pass it off as a `CardSet.t`.

`of_list` is not safe. It gives back a `t`, so it is a new place sets can come from. `CardSet.of_list [45; 20; 30]` would bring our bug right back. A safe version inserts the numbers one at a time:

```
let of_list (list : int list) : t =
  List.fold_left insert empty list
```

So when you add an operation, ask: **does it give back a `t`?** If it does, check that the result follows the invariant.

# What the compiler doesn't check

Suppose we had written `insert` like this:

```
let insert (set : t) (x : int) : t = x :: set
```

This is the coworker's mistake, moved inside the wall. It has the right type, so the compiler accepts it. Banning 45 would once again let card 20 back in.

Sealing protects your code from *other people's* mistakes. It doesn't protect it from your own. The work is split like this:

| Question | Who checks it |
|---|---|
| Does the struct have everything the signature lists? | The compiler |
| Does outside code use only what the signature lists? | The compiler |
| Does each operation keep the invariant? | You |

Your part of the job is small, because you only have to check one struct. That part is only small because the compiler does the rest.

# Two kinds of promises

The sorted rule is a *private* promise. It talks about lists, and outside code doesn't know there are any lists. The people who use `CardSet` need promises about the things they can see, such as these two:

* **Inserting never loses a card.** If `member set y` is `true`, then `member (insert set x) y` is also `true`.
* **Size counts the members.** `size set` is how many different numbers `x` make `member set x` equal `true`.

A public promise like this is called a *law*. It mentions only names from the signature.

| | Invariant | Law |
|---|---|---|
| Who it is for | The person writing the struct | The person using the module |
| What it talks about | How the data is stored | What the operations do |
| Example | The list is sorted, with no repeats | `size` counts the members |

The two kinds of promises are connected: **invariants are often the reason that laws are true.** Take the law about `size`. In a sorted list with no repeats, `member` can find every number, and each number appears once. So the length of the list is exactly the number of members. But in `[45; 20; 30]`, `size` says 3, while `member` can find only one.

So here is how the pieces fit together:

1. Sealing protects the invariant.
2. The invariant helps make the laws true.
3. The laws are what users of the module rely on.

# Conclusion

* A *struct* holds definitions. A *signature* lists what outside code may use.
* *Sealing* a struct with a signature hides everything else, including what its abstract types really are.
* Because of sealing, you can check an *invariant* by reading one struct instead of the whole program.
* The compiler guards the wall. Keeping the invariant inside the wall is up to you.

In the next post, we'll look at the module from the user's side. If two modules obey the same laws, can we swap one for the other without anyone noticing?

# Exercises

1. Write `remove : t -> int -> t`, which takes a number out of a set. Does it give back a `t`? If so, explain why its result follows the sorted rule.
2. Suppose `t` is a sorted `int array` instead of a list, and `to_array : t -> int array` returns the array unchanged. Unlike a list, an array *can* be changed after it is made. Show how outside code can break the sorted rule, even though `to_array` doesn't give back a `t`. How would you fix it?
3. Delete `empty` from the signature but keep it in the struct. The module still compiles. Why can't outside code do anything useful with it?
