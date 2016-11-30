# Algebra

Although Mimir includes a SQL parser, internally all queries are represented through an abstract syntax tree (AST) based on classical relational algebra.  This AST includes two components: Primitive-valued expressions (`mimir.algebra.Expression`), and Table-valued expressions (`mimir.algebra.Operator`).  

## Expressions

A primitive value is any "simple" value: a string, integer, float, date, or one of a handful of other special-purpose types.  Mimir includes a simple AST for defining expressions that can be evaluated down to a primitive value.  As with most ASTs in Scala, Mimir uses [case-class syntax](http://docs.scala-lang.org/tutorials/tour/case-classes.html) for this purpose, making it easy to use the [match primitive](http://docs.scala-lang.org/tutorials/tour/pattern-matching.html) and to define tree structures inline.  

For example, Mimir would express the operation `1+x` as:
```
Arithmetic(Arith.Add, IntPrimitive(1), Var("x"))
```

Similarly, the computation `SQRT((1 + x) * 20.0)` would be: 
```
Function("SQRT", List(
  Arithmetic(Arith.Mult,
    Arithmetic(Arith.Add,
      IntPrimitive(1), Var("x")
    ), FloatPrimitive(20.0)
  )
))
```

Most types of expression elements are defined in `src/main/scala/mimir/algebra/Expression.scala`, including the root type `Expression` that all primitive-valued expressions inherit from.  

A special-case of the `Expression` type is defined in `src/main/scala/mimir/algebra/Primitives.scala`, the `PrimitiveValue` type defines values that can not be evaluated further.  This class is the parent of:
* **StringPrimitive**: A string.
* **IntPrimitive**: A long integer.
* **FloatPrimitive**: A double-length floating point number.
* **BoolPrimitive**: True or False
* **DatePrimitive**: A triple: Year, Month, Date

Another special-case of the `Expression` type is `Var`, which defines a variable (e.g., x in `x+1`).  

#### Evaluating Expressions

The `Eval` object is used to evaluate expressions within Mimir.  It provides several interfaces:
* `Eval.eval()` will evaluate an expression, returning a `PrimitiveValue`.  It optionally takes a `Map[String,PrimitiveValue]` scope parameter that defines primitives to 'plug in' for variables.  A runtime error occurs if the scope parameter is not given, or if the scope does not include a variable that is referenced.
* `Eval.simplify()` will attempt to evaluate as much of an expression as possible, returning either the same expression or a slightly simpler version.  For example `(1+2)*x` will become `3*x`.
* `Eval.inline()` is similar to simplify, but allows variables to be replaced with a new expression.

Eval uses the `FunctionRegistry` object to figure out how to evaluate functions.  

#### Proc Nodes

Rules defined in `Eval` are hardcoded and (intentionally) limited to AST node types given in the `mimir.algebra` package.  However, it is useful for other components of Mimir to be able to define new types of AST nodes and evaluation rules.  It would, in principle, be possible to hack them in as Functions, but this makes match operations and constructors more kludgy.  Instead, alongside `Eval` is a special type of expression called `Proc`.  A `Proc` subclass must include rules for both evaluation and type inference.  A good example of a `Proc` node in action is the `VGTerm` node in `mimir.ctables`.

#### Recursion & AST Traversal

It is frequently useful to be able to traverse an AST, interacting only with certain specific nodes in the tree.  `Expression` objects are designed to interact with Scala's collection operations (`map`, `flatten`, `filter`, etc...) to make this easier.  There are three functions of use here:
* `node.children()` returns a list of all of the AST node's children.
* `node.rebuild(x)` returns a new, identical copy of `node`, except with the list of children replaced by `x`.  Note that the order of the children must be identical to the order returned by `node.children`.
* `node.recur(fn)` is a shorthand for `node.rebuild(node.children.map(fn))`

For example, let's say I wanted to find all of the `Var`iables used in an expression.  I could write
```
def getVars(expr:Expression): Set[String] = 
  expr match {
    case Var(v) => Set(v)
    case _ => expr.children.toSet.flatMap( getVars(_) )
  }
```

Let's say I wanted to add 1 to all integer primitives in an expression.  I would write:
```
def incrementInts(expr: Expression): Expression =
  expr match {
    case IntPrimitive(x) => IntPrimitive(x+1)
    case _ => expr.rebuild( incrementInts(_) )
  }
```

## Operators

## Optimization

# Views



# Models

# CTables

## VTables

## CTables

## Virtual CTables

# Lenses
