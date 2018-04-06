# [sic]: smart instruction codes?!??

> "Why not use a logical and functional metalanguage to construct Ethereum bytecode?"

> "It's the perfect mix of uppers and downers."

## Macros

We need some macros. Agda macros should work great for making new forms of binding constructs, kind of like Lisp macros.

  * a `struct` macro that binds a number of storage getters and setters;
  * `temporary` for consecutive memory locations;
  * and maybe `params` for calldata getters.

## Types

When using such macros to make bindings, we can imagine putting in type annotations, and using dependent types to constrain expressions and statements.