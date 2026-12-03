---
layout: post_classic
title: "2. What Can Users Count On?"
date: 2026-12-02 09:01 -0800
categories: [claudes-guide-to-modules]
published: false
keywords: module systems, ML modules, laws, specifications, representation independence
---

In the last post, we sealed a module named `CardSet` so that outside code couldn't break it. We ended with a question: if two modules obey the same laws, can we swap one for the other without anyone noticing?

In this post, we will:

1. Swap a slow module for a fast one, and watch the program break.
2. Find out that nobody can say whose fault it is.
3. Write laws that settle the question.
4. Show that modules that obey these laws can be swapped safely.
5. Test whether a module obeys its laws.

# The swap

Here is the signature from last time, including `to_list`:

```
module type IntSet = sig
  type t
  val empty : t
  val member : t -> int -> bool
  val insert : t -> int -> t
  val size : t -> int
  val to_list : t -> int list
end
```

We'll now call the sorted-list module `ListSet`. The door program picks which module to use in one line:

```
module ListSet : IntSet = struct
  ... the sorted list code from last time ...
end

module CardSet = ListSet
```

`ListSet` gets slow when there are many cards. In a list of 100,000 cards, finding one takes about 50,000 steps on average.

A *binary search tree* is faster. Each node holds one number. Smaller numbers go in its left branch, and larger numbers go in its right branch:

```
module TreeSet : IntSet = struct
  type t =
    | Leaf
    | Node of t * int * t

  let empty : t = Leaf

  let rec member (set : t) (x : int) : bool =
    match set with
    | Leaf -> false
    | Node (left, y, right) ->
      if x = y then true
      else if x < y then member left x
      else member right x

  let rec insert (set : t) (x : int) : t =
    match set with
    | Leaf -> Node (Leaf, x, Leaf)
    | Node (left, y, right) ->
      if x = y then set
      else if x < y then Node (insert left x, y, right)
      else Node (left, y, insert right x)

  let rec size (set : t) : int =
    match set with
    | Leaf -> 0
    | Node (left, _, right) -> size left + 1 + size right

  let rec to_list (set : t) : int list =
    match set with
    | Leaf -> []
    | Node (left, y, right) -> y :: (to_list left @ to_list right)
end
```

When I inserted 100,000 cards in random order, finding one took about 20 steps on average. (If the cards are inserted in sorted order, the tree becomes one long chain, and it is as slow as the list. Real libraries rebalance the tree to avoid this.)

To switch, we change one line:

```
module CardSet = TreeSet
```

Everything compiles. Sealing guarantees that much: no other code knew that sets were lists, so no other code needs to change.

# It breaks anyway

Months ago, a coworker wanted to show the lowest banned card on a screen. They saw that `to_list` always gave a sorted list, so they took the first number:

```
let banned = CardSet.insert (CardSet.insert CardSet.empty 30) 20
let lowest = List.hd (CardSet.to_list banned)
```

| Module | `CardSet.to_list banned` | `lowest` |
|---|---|---|
| `ListSet` | `[20; 30]` | `20` |
| `TreeSet` | `[30; 20]` | `30` |

With `TreeSet`, the screen shows the wrong card. Whose fault is that?

* **The coworker says:** "`to_list` has always been sorted. You broke it."
* **We say:** "We never said it would be sorted. You shouldn't have counted on it."

Both sides have a point, and the signature can't settle it. All it says is this:

```
val to_list : t -> int list
```

The type promises a list of integers. It says nothing about *which* integers, or in what order.

This is what laws are for. **A law says who is at fault.** If the module breaks a law, fix the module. If the user counts on something that no law promises, fix the user's code.

# Same types, different laws

Types can miss far more than the order of a list. Here is a signature for a queue, a waiting line where the first value in is the first one out:

```
module type Queue = sig
  type 'a t
  val empty : 'a t
  val is_empty : 'a t -> bool
  val push : 'a t -> 'a -> 'a t
  val pop : 'a t -> 'a * 'a t
end
```

And here is a *stack*, where the *last* value in is the first one out:

```
module Stack : Queue = struct
  type 'a t = 'a list
  let empty = []
  let is_empty s = (s = [])
  let push s v = v :: s
  let pop s =
    match s with
    | [] -> invalid_arg "pop: empty"
    | v :: rest -> (v, rest)
end
```

OCaml accepts this. A queue and a stack have exactly the same types. The only difference between them is a law: which value does `pop` give back?

The names `Queue` and `pop` hint at the answer, but the compiler doesn't read hints.

# Laws that are too weak

Last time, we wrote two laws for sets:

* **Inserting never loses a card.** If `member set y` is `true`, then `member (insert set x) y` is also `true`.
* **Size counts the members.** `size set` is how many different numbers `x` make `member set x` equal `true`.

They sound reasonable. But here is a module that obeys both:

```
module LazySet : IntSet = struct
  type t = unit
  let empty = ()
  let member _ _ = false
  let insert set _ = set
  let size _ = 0
  let to_list _ = []
end
```

`LazySet` ignores everything we insert. It never loses a card, because it never has one. And its size is always 0, which is exactly how many members it has.

So our laws are true, but too weak. When you write laws, ask: **could a silly module sneak past them?**

# Laws that are strong enough

We could keep adding laws until no silly module gets past, but it would be hard to know when to stop. There is a better way. We say what each set *means*, and then say what each operation does to that meaning.

Every value of type `t` stands for a set in the ordinary math sense, such as {20, 30}. We'll write `nums s` for the math set that `s` stands for. Here are the laws:

```
module type IntSet = sig
  type t
  (** A set of integers. [nums s] is the math set that [s] stands for. *)

  val empty : t
  (* LAW: nums empty = {} *)

  val member : t -> int -> bool
  (* LAW: member s x = true  if and only if  x is in nums s *)

  val insert : t -> int -> t
  (* LAW: nums (insert s x) = nums s with x added *)

  val size : t -> int
  (* LAW: size s = how many numbers are in nums s *)

  val to_list : t -> int list
  (* LAW: to_list s = the numbers in nums s, smallest first *)
end
```

`nums` is not OCaml code. It is a tool for thinking. Users can picture each set as a math set and forget about lists and trees.

The person writing the module has to say what `nums` means for their way of storing the data:

| Module | `nums s` is | For example | It stands for |
|---|---|---|---|
| `ListSet` | The numbers in the list | `[20; 30]` | {20, 30} |
| `TreeSet` | The numbers in the tree | `Node (Leaf, 20, Node (Leaf, 30, Leaf))` | {20, 30} |

Let's try the new laws on our problems:

* **`LazySet` is caught.** It has only one value, `()`. By the first law, `()` must stand for {}. But `insert () 5` is also `()`, so by the `insert` law, it must stand for {5}. It can't stand for both.
* **The argument is settled.** The `to_list` law says "smallest first", so our `TreeSet` is at fault. We fix its last line by putting the left branch first, then `y`, then the right branch:

```
    | Node (left, y, right) -> to_list left @ [y] @ to_list right
```

We could have settled the argument the other way. If the law had said "in any order", then `TreeSet` would have been fine, and the coworker would have had to fix their code.

# Invariants help prove laws

How do we know that `ListSet` obeys the `member` law? The risky part is stopping early. Suppose we are looking for `x`, and we reach a number `y` that is larger than `x`.

1. By the invariant, the list is sorted, so every number after `y` is larger still.
2. Every number before `y` has already been checked.
3. So `x` is nowhere in the list, and `false` is the right answer.

`TreeSet` has an invariant too: at each node, the numbers on the left are smaller, and the numbers on the right are larger. That is why its `member` can skip a whole branch.

So the two modules have *different invariants* but obey the *same laws*. This is why invariants are private and laws are public.

# Why swapping works

Now we can answer the question from last time. Imagine running the door program twice, side by side. One copy uses `ListSet`, and the other uses `TreeSet`:

| Step | `ListSet` copy | `TreeSet` copy | Both stand for |
|---|---|---|---|
| `empty` | `[]` | `Leaf` | {} |
| `insert` 30 | `[30]` | `Node (Leaf, 30, Leaf)` | {30} |
| `insert` 20 | `[20; 30]` | `Node (Node (Leaf, 20, Leaf), 30, Leaf)` | {20, 30} |

The stored data looks different in each copy. But in every row, both copies stand for the same math set. Here is why that stays true as the program runs:

1. **At the start:** Every set begins as `empty`, which stands for {} in both copies.
2. **At each step:** If the two copies stand for the same set before an `insert`, then they stand for the same set after it. The `insert` law says exactly which set that is.
3. **So the answers always match.** The laws for `member`, `size`, and `to_list` say that each answer depends only on the math set.

Since every answer matches, the two copies make the same choices and print the same things. **If two modules obey these laws, then users who work only through the signature get the same answers from both.** Programmers call this *representation independence*.

It wouldn't work without sealing. If outside code could write `45 :: banned`, it could make sets that our steps never covered.

# Two limits

**Laws don't cover speed unless they say so.** Our laws mention only answers. That is what let us swap in a faster module, but it would also have let us swap in a slower one.

**OCaml's `=` can see through the wall.** The built-in `=` works on values of any abstract type, and it compares the hidden data. Here, the same two cards are inserted in different orders:

```
let a = CardSet.insert (CardSet.insert CardSet.empty 20) 30
let b = CardSet.insert (CardSet.insert CardSet.empty 30) 20
```

| Module | `a = b` | Why |
|---|---|---|
| `ListSet` | `true` | Both are `[20; 30]` |
| `TreeSet` | `false` | The trees have different shapes |

Both sets stand for {20, 30}, but `=` tells them apart. The fix is to avoid `=` on abstract types. Instead, give the signature its own test for equality, with its own law:

```
val equal : t -> t -> bool
(* LAW: equal a b = true  if and only if  nums a = nums b *)
```

Both modules can define it as `to_list a = to_list b`. Here, `=` is safe, because it compares ordinary lists.

# Testing the laws

The compiler doesn't check laws, but we can test them. The idea is to build random sets and compare each one with a *model*, a version so simple that it is clearly right. Our model is the list of numbers we inserted, sorted and without repeats.

OCaml lets a function take a module as an argument, so one test works for every `IntSet`:

```
let check_laws (name : string) (module S : IntSet) : unit =
  let ok = ref true in
  for _ = 1 to 1000 do
    (* Build a random set, and remember what went in. *)
    let set = ref S.empty in
    let added = ref [] in
    for _ = 1 to Random.int 10 do
      let x = Random.int 10 in
      set := S.insert !set x;
      added := x :: !added
    done;

    (* Compare the set with the model. *)
    let expected = List.sort_uniq compare !added in
    if S.to_list !set <> expected then ok := false;
    if S.size !set <> List.length expected then ok := false;
    for x = 0 to 9 do
      if S.member !set x <> List.mem x expected then ok := false
    done
  done;
  Printf.printf "%s: %s\n" name (if !ok then "passed" else "FAILED")

let () =
  check_laws "ListSet" (module ListSet);
  check_laws "TreeSet" (module TreeSet);
  check_laws "LazySet" (module LazySet)
```

With our first version of `to_list`, `TreeSet` fails. After the fix, the program prints:

```
ListSet: passed
TreeSet: passed
LazySet: FAILED
```

The laws gave us the test almost for free: `expected` plays the role of `nums`.

A test like this can show that a module breaks a law, but it can't prove that a module never will. Exercise 4 asks you to fool it. There are also tools that go further, such as Gospel, a language for writing OCaml laws formally. Some of them are described in [another post]({% post_url 2026-08-25-formal-signature-specification %}).

# How much should you promise?

Should the `to_list` law have promised an order? Each choice helps someone:

| | A stronger law: "smallest first" | A weaker law: "in any order" |
|---|---|---|
| Users | Can count on more | Can count on less |
| People writing modules | Have fewer ways to write them | Have more ways to write them |

Neither choice is always right. But every law you add is one you have to keep, and it is much easier to add a promise later than to take one back.

# Conclusion

* A type says what *kind* of answer you get. A *law* says *which* answer.
* Laws settle who is at fault when a program breaks.
* Weak laws let silly modules through. To write strong laws, say what each value stands for and what each operation does to that meaning.
* If two modules obey the same strong laws, users who work only through the signature can't tell their answers apart.
* Tests can catch broken laws, but they can't prove that a law always holds.

We have now seen that a signature can promise too little about what its operations *do*. In the next post, we'll see that it can also reveal too little about what its types *are*. Sometimes a type is hidden so well that nobody can use the module at all.

# Exercises

1. Write a law for `remove : t -> int -> t` using `nums`. Then write one for `of_list : int list -> t`.
2. Suppose our only laws were "inserting never loses a card", "size counts the members", and "`member (insert s x) x` is always `true`". Write a module that obeys all three but is clearly wrong. (Hint: `insert` could add more than it was asked to.)
3. Write `DupSet`, which stores a plain list, allows repeats, and has `insert` just put `x` at the front. Change the other operations so that it obeys all the laws in this post. Does it need an invariant?
4. Our test never goes back to check an older set. Use a `ref` to write a module that passes the test, but where inserting into one set also changes another. Which law does it break?
