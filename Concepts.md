# The Database Class

The class `mimir.Database` is the central exchange for everything that happens in.  Different components of Mimir are modularized and farmed out to different sub-packages, but `Database` includes references to all of them, as well as convenience methods for interacting with multiple components at once.  Of note are the two methods used to run queries:
* `db.query(q)`: Compile, optimize, and run a query through the Mimir wrapper.
* `db.backend.execute(q)`: Run a query directly on the backend database, without invoking the Mimir wrapper.

The database class itself is reasonably well documented, and serves as an overview of the different components of Mimir.  Thus, rather than breaking things down by how the code is organized, this document will focus more on concepts (which are correlated with the package breakdown).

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

#### ExpressionUtils

For your convenience, a few common transformations and pattern constructors are defined in the `ExpressionUtils` object.  A few of the useful operations are:
* `makeAnd`, `makeOr`: A slightly enhanced version of the constructors for conjunction and disjunction that attempts to simplify its return value (e.g., if either argument is a BoolPrimitive).  An overloaded variant of these also exists that constructs the Con/Disjunction of a list of expressions.
* `makeNot`: As above, attempt to simplify the returned expression if possible (e.g., apply DeMorgan's law to push the Not down).
* `getConjuncts`, `getDisjuncts`: Flatten out a set of nested Con/Disjunctions into a list.
* `makeSum`: List version of the binary constructor
* `makeCaseExpression`: Mimir uses an IfThenElse-style construct instead of SQL's case types.  This handy method allows for quick conversions to a sequence of nested If/Then/Else operations if needed.
* `foldConditionalsToCase`: Converts from Mimir's IfThenElse operations to SQL's case formatting
* `getColumns`: Get all of the `Var` terms in an Expression.

## Operators

The second type of AST in Mimir defines tables/relations, or equivalently, expresses queries.  As such it is based on [Relational Algebra](https://en.wikipedia.org/wiki/Relational_algebra) with a few extensions.  Nodes in this tree are subclasses of `Operator`, defined in `src/main/mimir/algebra/Operator.scala`.  Unlike primitive-valued expressions, queries draw on a much simpler set of operators

* `Project(List[ProjectArg], input)` remaps its input.  Each ProjectArg defines one column of output, obtained by evaluating the provided expression on the input table.
* `Select(condition, input)` filters the input.  The output includes only rows of the input table that satisfy the provided condition.
* `Join(lhs, rhs)` combines two tables horizontally.  A small misnomer here that stuck: Join is actually a cartesian product of its inputs.  The output includes every row of lhs paired with every row of rhs.
* `Union(lhs, rhs)` combines two tables vertically.  The output includes every row from lhs and every row from rhs.  Note that this is a Bag union (i.e., UNION ALL).
* `Aggregate(List[AggregateArg], groupByColumns, input)` aggregates its input.  Rows of the input are grouped by the groupByColumns, and for each group we compute summary statistics given by the AggregateArgs.
* `Table(name, schema, metadata)` identifies a table or view in the database.  To simplify type-checking, the Table must be defined with its schema (a list of Name/Type pairs).  

#### Metadata

Tables may also include metadata columns that extract implicit attributes of the table.  For example, most databases define an implicit `ROWID` attribute for each table.  Every metadata element includes
* The name of the attribute as far as Mimir is concerned.
* An expression defining how the attribute is to be extracted on the backend database.
* The type of the attribute.

#### SQL Conversions

MimirSQL is based on [JSQLParser](https://github.com/UBOdin/jsqlparser) (or rather UB's fork of it).  Mimir actually needs to fork the grammar file (`src/main/java/mimir/parser/JSqlParserCC.jj`), because we add a few things to the grammar (e.g., `CREATE VIEW`, `CREATE LENS`).  However, JSQLParser is still a dependency, because we re-use many of the AST node classes from the original.  New node types are defined in `src/main/java/mimir/sql`.

Mimir defines two classes to perform conversions between JSQLParser SQL ASTs and Mimir's internal Relational Algebra AST (where `db` is a reference to your local `Database` object):
* SQLToRA (aka `db.sql`) includes methods for converting JSQLParser queries and expressions to Mimir's internal representation.  Generally, the method to use is one of the overloaded variants of `db.sql.convert`.
* RAToSQL (aka `db.ra`) includes methods for converting Mimir's internal representation to a JSQLParser query (which you can then stringify).  Generally, the method to use is `db.ra.convert`.

## Optimization

In general, code that manipulates operator trees (intentionally) creates sub-optimal tree structures.  For example, a sequence of data transformations might be represented as a set of nested `Project` operators.  Similarly, `SQLToRA` creates a large number of redundant projections to simplify bookkeeping.

Code that generates and manipulates operators is already going to be super complex.  Don't try to make it more complex by optimizing it.  Instead, Mimir includes a reasonably robust optimization pipeline (`mimir.optimizer`, which is invoked by `mimir.exec.Compiler`) to remove redundancies.  For example, `mimir.optimizer.InlineProjections` will collapse multiple nested `Project` operators.  In our experience, it's preferable to use simpler code to create a more complex operator tree and then write an optimization rule to simplify it later.  A good example of this policy being ignored (by Oliver) is `mimir.CTables.Percolator.percolateLite`, which could be made *much* simpler for what it does.

## OperatorUtils

As with the primitive-valued expressions, we have a set of convenience methods for common use cases called `OperatorUtils`.  Most of these are constructor wrappers.  It should be noted that several of these methods (e.g., `applyFilter`) exist primarily for interoperability with Java, as Java code doesn't play nicely with Scala case constructors.

# Views



# Models

# CTables

## VTables

## CTables

## Virtual CTables

# Lenses
