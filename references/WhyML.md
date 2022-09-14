# WhyML

WhyML is an ML-style language
(mostly OCaml-inspired)
that has been instrumented with
terms, formulas, theories, and proof tasks
that can be sent to solvers and proof assistants.

## Syntax

The syntax is generally just ML with no big surprises.

Be aware:

- Strings can have indented multiline by ending a line with `\`.
- Integers and reals have arbitrary precision.
- Identifiers:
    - `lower_case`: Variables/Bindings
    - `UpperCase`: Types
    - `'prime`: Type variables
    - `mixed'prime`: Reserved for symbols introduced by Why3.
- Scopes example: `Map.S.(get m i)`. TODO: This seems weird.
- Make something a mutable reference with `ref <type>`. Dereference with `!`.
- Mutation is done with `x <- value`.

### Logic

- Logical expressions are called _terms_.
- Boolean terms are called _formulas_.
- Brackets `[]` can be user-defined, as well as `[]'`.
- Function literals are expressed as `[|t1 => u1; ...; tn => un; _ => default|]`
  where `t1, ..., tn` have some type `t`
  and `u1, ..., un, default` some type `u`.
- `old t` refers to the value of `t` at some previous program point.
- `t at L`: refers to the value of `t` at program point `L`.

Defines three kinds of "function": `function`, `predicate`, `lemma`.
They can be accompanied by various specifications

    requires { <term> }
    ensures { <term> }
    returns { | <pattern> -> <term> | <pattern> -> <term> }
    raises { | <pattern> -> <term> | <pattern> -> <term> }
    reads { ... }
    writes { ... }
    alias { ... }
    diverges
    variant { ... }

### Auto-dereference

Dereferencing can be written more succinctly
by putting the keyword `ref` (or sometimes `&`?) before the variable name:

    let ref x =
    f x
    x <- ...

## Ghost code

The keyword `ghost` marks an expression as "ghost code".
This code cannot be used in execution.
It's similar to phantom types as far as I can tell.

## Loops

Loops can be (and are generally) annotated with an _invariant_.

    while e1 do
        invariant { i}
        e2
    done

    for v = e1 to e2 do
        invariant { i }
        e3
    done

Can also have a variant?

## Any

`any x` evaluates _non-deterministically_ to
any value satisfying its constraints.


## MLCFG

MLCFG is an extension to WhyML
that allows you to define functions as control flow graphs.
It requires declarations of mutable variables up-front,
and then lets you define many labelled code blocks,
each of which terminates with one of:

- A `goto LABEL`
- A `switch`, that is,
  a case expression that matches patterns to different terminators.
- A `return` statement.
- An `absurd` statement, ie. a panic/abort.

Note: Such a CFG representation may be practical in the future
when it comes to proving properties of eBPF programs.
