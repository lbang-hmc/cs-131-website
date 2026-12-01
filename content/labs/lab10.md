# Lab 10: Programs as Proofs, a Short Haskell Warmup

In [HW 10](../assignments/hw10.md), you'll be given Haskell type signatures and asked to write function bodies that have those types. The idea comes from the **Curry–Howard correspondence**, from [Module 10.2](../modules/10.2-curry-howard-programs-as-proofs.md):

- A **type** can stand for a logical proposition.
- A **value or function of that type** can stand for a proof of the proposition.
- A **type checker** can check whether your function has the type that the proposition requires.

This lab needs very little formal logic. You'll practice using Haskell types as instructions for what code to write, with four short functions, and you'll let GHC's error messages help. If some of Modules 10.1 and 10.2 still feels unfamiliar, this lab is meant to be a practical way in.

You won't really care what these functions compute. The goal is to see that the types work as logic. Each type signature is a proposition, and it tells you what you need to write. Think of the function body as instructions for a proof that ends with the proposition you want. Once GHC accepts the function, you've proved that proposition. Running a function in ghci only shows that it behaves the way you expect. The proof itself is already done.

## Objectives

- Read a type like `p -> q -> And p q` as a description of what evidence you have and what you need to build.
- Use typed holes (`_`) to ask GHC what type belongs at a spot in your code.
- Build, apply, and pattern match on the `And`, `Or`, and `Not` types that HW 10 uses.

!!! note "How you'll get the starter code"
    The starter code is a small public repository, [`hmc-cs-131-fa-2026/curry-howard-lab`](https://github.com/hmc-cs-131-fa-2026/curry-howard-lab). On the course server, clone it directly. You don't need to make your own copy first:

    ```bash
    cd cs131
    git clone https://github.com/hmc-cs-131-fa-2026/curry-howard-lab.git
    cd curry-howard-lab
    ```

    See [Connecting to the Server with VS Code](../how-to/connecting-with-vscode.md) if you haven't gotten to a terminal on the server yet.

!!! note "Gradescope"
    At the end of the lab, upload your `Lab10.hs` to the **Lab 10** assignment on Gradescope. Lab credit is for completion, not correctness, but give every function a real try.

    You can work with a partner. Each of you uploads your own `Lab10.hs`.

---

## Your Logic Toolkit

Open `Lab10.hs`. At the top are these definitions:

```haskell
data And p q = And p q
data Or p q = OrL p | OrR q

data F
type Not p = p -> F
```

They encode four ideas:

| Logic | Haskell | How to make or use it |
| --- | --- | --- |
| **p AND q** | `And p q` | Build `And p q` if you have both `p` and `q`; pattern match to take it apart. |
| **p OR q** | `Or p q` | Build `OrL p` or `OrR q`; pattern match on both possibilities to use it. |
| **NOT p** | `Not p` | This is an abbreviation for `p -> F`. |
| **Falsehood** | `F` | No constructors exist, so a total program cannot make an `F` from nothing. |

The lowercase type variables `p`, `q`, and `r` mean **arbitrary types**, not particular values or Booleans.

Here is a fully worked example from the starter:

```haskell
wrapLeft :: p -> Or p q
wrapLeft p = OrL p
```

The function must produce an `Or p q`, and its input gives it a `p`. The constructor `OrL` turns that `p` into the required `Or p q`.

A useful rule of thumb: look at the type after the final `->`. That's what your function must produce. Then look at its parameters to see what evidence you already have.

!!! tip "Why is the variable `p` of type `p`?"
    In `wrapLeft p = OrL p`, the parameter is named `p`, and its type is also `p`. Haskell keeps type names and value names separate, so this is allowed. The starter names each piece of evidence after its type so you can always tell what you're holding: the value `p` is evidence for the proposition `p`. You'll see GHC report this as `p :: p`.

---

## Ask GHC What Belongs in the Hole

The starter contains definitions like:

```haskell
makeBoth :: p -> q -> And p q
makeBoth p q = _
```

The underscore is a **typed hole**. Instead of guessing, you can ask GHC what expression belongs there.

From the `curry-howard-lab` folder, start GHCi with:

```bash
ghci -fdefer-typed-holes Lab10.hs
```

GHCi prints a message about each hole. For the first hole, look for these lines:

```text
• Found hole: _ :: And p q
  ...
• Relevant bindings include
    q :: q (bound at Lab10.hs:47:12)
    p :: p (bound at Lab10.hs:47:10)
```

The first line is the type the hole needs. The "Relevant bindings" are the values you have available to fill it. Some versions of GHC also list "Valid hole fits", which are expressions that would already work. The exact format depends on your GHC version, so don't worry if yours looks a little different.

!!! tip "Don't forget the flag"
    If you start plain `ghci Lab10.hs`, GHCi treats every hole as an error and refuses to load the file. The `-fdefer-typed-holes` flag turns the holes into warnings so the rest of the file still loads.

In GHCi, you can also investigate constructors directly:

```text
:t And
:t OrL
:t OrR
:t wrapLeft
```

After editing the file, enter `:reload` (or `:r`) to load your changes. The flag stays on when you reload.

!!! warning "Holes are for exploring"
    Deferred holes are for exploration, not submission. Evaluating an expression that reaches a hole will fail. Your completed program must have no holes.

---

## Four Short Exercises

Edit `Lab10.hs` and complete the following functions in order. You do **not** need to write any natural deduction proof trees.

### Exercise 1: Make a conjunction

```haskell
makeBoth :: p -> q -> And p q
makeBoth p q = _
```

You have one `p` and one `q`. Which constructor takes those two values and makes `And p q`?

!!! example "Optional: run it in ghci"
    Once `makeBoth` type-checks, you've proved that from `p` and `q` you can get `p AND q`. Running it is just a way to see the evidence you built. After `:r`, run:

    ```haskell
    makeBoth 7 True
    -- Expected: And 7 True
    ```

### Exercise 2: Use a function, then remember what you started with

```haskell
applyAndRemember :: (p -> q) -> p -> And p q
applyAndRemember pToQ p = _
```

You already have `p`. You also have `pToQ`, which is a function that can turn a `p` into a `q`. Your result needs **both** pieces of evidence.

Ordinary function application is already a logical inference rule: if you have a function `p -> q` and a value `p`, you can construct a `q`.

!!! tip "Fill in part of the hole"
    You can fill a hole a little at a time. Try writing `And p _` and reloading. GHC now reports a smaller hole, and tells you exactly what type is still missing.

!!! example "Optional: run it in ghci"
    ```haskell
    applyAndRemember length "cat"
    -- Expected: And "cat" 3
    ```

    Here `p` is `String`, `q` is `Int`, and `length` is the function that turns one into the other.

### Exercise 3: Handle either possibility

```haskell
sameEither :: Or p p -> p
sameEither (OrL p) = _
sameEither (OrR p) = _
```

An `Or p p` contains either a left `p` or a right `p`. Because both sides have the same type, you can return evidence of `p` in either case.

Don't delete either pattern. A function that handles only one constructor is incomplete.

!!! example "Optional: run it in ghci"
    Try **both** of these:

    ```haskell
    sameEither (OrL 4 :: Or Int Int)
    -- Expected: 4

    sameEither (OrR 9 :: Or Int Int)
    -- Expected: 9
    ```

    The `:: Or Int Int` tells GHC what the other side of the `Or` is. Without it, GHC only knows one side's type.

### Exercise 4: Negation is a function

```haskell
reachFalse :: p -> Not p -> F
reachFalse p notP = _
```

Expand `Not p`, in your head, on paper, or by writing the expanded type as a comment in `Lab10.hs`. Your second parameter is really a function of type `p -> F`. You have a value of type `p` as the first parameter.

You don't need to construct `F` yourself. Use the evidence you're given to get there.

There's no concrete example to run for this one. A total program can't supply both a genuine value of an arbitrary proposition `p` and a genuine proof of `Not p`. That's fine: just like the other three, the type check is the proof.

!!! tip "Write the type out in full"
    GHC keeps the name `Not` in its messages, so the hole tells you `notP :: Not p`. Written out in full, the type you're implementing is:

    ```haskell
    reachFalse :: p -> (p -> F) -> F
    ```

    So `notP` is a function, and it needs exactly one argument. Which of your parameters fits?

---

## Check Your Completed File

After you've replaced every `_` and reloaded in GHCi, quit GHCi with `:q` and run:

```bash
ghc -fno-code -fno-defer-typed-holes -Werror=incomplete-patterns Lab10.hs
```

This checks the file without building a program. When everything is right, the only output is one line:

```text
[1 of 1] Compiling Lab10            ( Lab10.hs, nothing )
```

That line is all you need. GHC has accepted every function, which means you've proved every proposition in the file.

If a hole is left, you'll see a `Found hole` error, and if a pattern is missing, you'll see an error about non-exhaustive patterns. The check covers types and missing patterns. It does not check whether arbitrary Haskell code terminates.

For this lab and HW 10, **don't use** `undefined`, `error`, infinite recursion, exceptions, or other ways to fake a value of the requested type. Build your solutions only from the arguments, constructors, pattern matching, function application, and similar pure, terminating expressions. That restriction is what makes these small Haskell functions genuine constructive proofs.

- [ ] Every `_` in `Lab10.hs` is filled in.
- [ ] The `ghc` check above finishes with no errors.
- [ ] I uploaded `Lab10.hs` to **Lab 10** on Gradescope.

There's no separate writeup or handwritten logic to turn in.

---

## Optional Stretch: Eliminating a General Disjunction

If you finish early, the starter has one commented-out function at the bottom:

```haskell
caseSplit :: (p -> r) -> (q -> r) -> Or p q -> r
caseSplit fromP fromQ choice = _
```

This time the two sides of the `Or` may have **different** types. You're given a function to turn either kind of evidence into an `r`. Pattern match on `choice`, then choose the appropriate function in each case. Uncomment both lines only when you're ready to complete the function, and rerun the `ghc` check before you upload.

The idea to notice: to use evidence for an OR, you must be ready for either case.

!!! example "Optional: run it in ghci"
    Both functions have to produce the same type `r`. Here both produce an `Int`:

    ```haskell
    caseSplit length (\n -> n * 2) (OrL "abc" :: Or String Int)
    -- Expected: 3

    caseSplit length (\n -> n * 2) (OrR 5 :: Or String Int)
    -- Expected: 10
    ```

---

## Before HW 10

[HW 10](../assignments/hw10.md) uses the **same** `And`, `Or`, `Not`, and `F` types, but combines them in more involved ways. You won't need a new programming language or a new proof notation. Start each function by looking at its input and output types, and build the result out of the evidence available to you.

If the homework feels abstract, come back to the four moves from this lab: construct a value, apply a function, pattern match on a constructor, or apply a `Not` to reach `F`.
