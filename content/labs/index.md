# Labs

Labs are in-class, hands-on sessions — mostly working directly in `ghci`, with the occasional file to edit. They're meant to be done live, ideally with a partner or grutor nearby to ask questions.

- [**Lab 1: Getting Connected and Running Haskell**](lab01.md) — connect to the CS 131 server from a terminal and through VS Code, open a terminal on the server, start `ghci`, and create and load your first `.hs` file.
- [**Lab 2: GHCi Basics**](lab02.md) — your first real time in `ghci`: run expressions, read what Haskell tells you, and practice predicting an output before you run it. Uses functions from Module 02.1 and 02.2 plus a few new ones (`filter`, `reverse`, `show`, `sort`).
- [**Lab 3: Tuples, Stacks, and Currying**](lab03.md) — a `ghci` session on pairs, list-based stacks, and currying/uncurrying — mostly comparing multiple correct implementations of the same idea.
- [**Lab 4: Boolean Expressions**](lab04.md) — completing `eval` and `prettyPrint` functions for a small boolean-expression datatype, the same evaluator/formatter pattern that shows up again in Module 04.1/04.2.
- [**Lab 5: Two Ways to Draw: Plotter Python and piq**](lab05.md) — writing and comparing two levels of a pen-plotter drawing language: raw five-command plotter Python, and `piq`, a small language with loops and procedures that compiles down to it.
- [**Lab 6: A First Look at Parsing piq**](lab06.md) — practicing the course's parser combinator library directly in `ghci`, then writing a small, deliberately restricted slice of real `piq` parsing before HW6 asks for the whole grammar.
- [**Lab 7: From Higher-Order Functions to Monads**](lab07.md) — a staircase from higher-order functions and pointfree style through composition and `fmap` to `>>=`, then one stack-calculator program rewritten three ways until the homemade combinator turns out to be a monad.
- [**Lab 8: Lambda Calculus Encodings**](lab08.md) — writing `IsNil`, `Head`, and `Tail` for tagged lists and `Plus`, `Times`, and Kleene's predecessor for Church numerals in the `lc` interpreter, with the encodings HW 08 builds on.
- [**Lab 9: Exploring Raskell**](lab09.md) — running the Raskell interpreter next to Racket, tracing a program through its parser and evaluator, and implementing `rest`.
- [**Lab 10: Programs as Proofs, a Short Haskell Warmup**](lab10.md) — using typed holes and GHC's error messages to write four small functions over `And`, `Or`, and `Not`, the same types HW 10 uses to prove theorems.

!!! note "Coming soon"
    Labs will be posted here as the semester develops. Each one will be linked from the [schedule](../schedule.md) on the day it runs.
