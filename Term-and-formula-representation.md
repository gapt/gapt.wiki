# Introduction

The main aim of GAPT is to provide a framework for the implementation of proof-theoretic algorithms, i.e. algorithms that transform formal proofs/formulas into other formal proofs/formulas. Standard examples for such algorithms from the logical and proof-theoretic literature are cut-elimination and the extraction of Herbrand disjunctions.

An important aspect of formal logic is that there exist different languages in which formulas and proofs can be phrased: e.g. there are first-order logic, higher-order logic, and first-order arithmetic.

We want to exploit the fact that many logical languages can be considered as sub-languages of one another, and often an algorithm that works on a fundamental language (e.g. substitution on lambda-terms) already *is* an algorithm which does the same thing on a less fundamental language (e.g. substitution on first-order terms).  We want to allow reuse of code in this scenario to avoid code duplication.

The fundamental language in gapt is the *simply-typed lambda calculus* (with base types i and o).  Every other language is encoded as a lambda term (LambdaExpression).

These other languages form subsets of lambda expression, and these subsets are encoded as traits in the Scala implementation.  For example, a lambda expression that is a first-order term will always have the trait FOLTerm.

The concrete encoding and decoding happens with the objects defined in constructors.scala.  For a list of available traits, see traits.scala.

# Implementing HOL via lambda calculus

As a concrete example, we discuss the implementation of *higher-order logic* on top of typed lambda calculus. In theory, higher-order logic is typed lambda calculus with two distinguished types i (individuals) and o (booleans) and some distinguished logical constants "and", "or", etc. Formulas are defined as expressions of type o.

HOL formulas, i.e. lambda expressions of type o, always have the trait HOLFormula.

# An example

As an example, we show how to create the first-order atomic formula R(x, f(x)) in two ways, first using the constructs for FOL formulas:

```scala
val constructedUsingFOL = FOLAtom("R", FOLVar("x"), FOLFunction("f", FOLVar("x")))
// => constructedUsingFOL: at.logic.gapt.expr.FOLFormula = R(x,f(x))
```

And then as a lambda term by hand:

```scala
val constructedAsLambdaTerm = App(App(Const("R", Ti->(Ti->To)), Var("x", Ti)),
                                  App(Const("f", Ti->Ti), Var("x", Ti)))
// => constructedAsLambdaTerm: at.logic.gapt.expr.App = R(x,f(x))
```

Both formulas are equal and have the FOLFormula trait:

```scala
constructedUsingFOL == constructedAsLambdaTerm && constructedAsLambdaTerm.isInstanceOf[FOLFormula]
// => true
```