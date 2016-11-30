The goal of this document is to provide a more conceptual overview of Mimir than simple code documentation can accomplish.  Topics covered include Mimir's internal algebraic query representation, Mimir's C-Tables-based data model for ambiguous, incomplete, and probabilistic data, and the two main constructs in Mimir: Models and Lenses.

You may find it convenient to follow along with the documentation for the class `mimir.Database`.  This class serves as the central exchange for everything that happens in Mimir.  Different components of Mimir are modularized and farmed out to different sub-packages, but `Database` includes references to all of them and convenience methods for interacting with multiple components at once.  Database also includes the two main methods for running queries in Mimir:
* `db.query(q)`: Compile, optimize, and run a query through the Mimir wrapper.
* `db.backend.execute(q)`: Run a query directly on the backend database, without invoking the Mimir wrapper.

Below, when we refer to components defined in the database class, we'll mention how they are referenced.  By convention, the `Database` class appears throughout the Mimir codebase with the name `db`, so for example, the view manager would typically be referenced as `db.views`

# Algebra

Although Mimir includes a SQL parser, internally all queries are represented through an abstract syntax tree (AST) based on classical relational algebra.  This AST includes two components: Primitive-valued expressions (`mimir.algebra.Expression`), and Table-valued expressions (`mimir.algebra.Operator`).  Note that parsers exist for both ASTs (See the `mimir.parsers` package), but use Scala's parser combinators, which are known to be incredibly slow.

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

Because of the need to support Virtual C-Tables (discussed below), Mimir completely subverts the underlying database's view functionality.  In later revisions it would be nice to mirror Mimir views back onto the backend database, but for now that's not feasible.  

The `mimir.views.ViewManager` class (aka `db.views`) is responsible for creating, destroying, and persisting views and associated metadata.  Views are persisted in the backend database in a table called `MIMIR_VIEWS`, and the view definition is stored as an Operator AST serialized and encoded in Base64.  We tried using `toString` and `OperatorParser` in the past, but these are **incredibly** slow.

# CTables

Mimir's data model is based on an abstraction by Imielinski and Lipski called [C-Tables](http://dl.acm.org/citation.cfm?id=1886) (Other overviews can be found [here](http://odin.cse.buffalo.edu/papers/2010/ICDE-pip.pdf), [here](http://repository.upenn.edu/cgi/viewcontent.cgi?article=1022&context=db_research), and [here](http://odin.cse.buffalo.edu/papers/2015/VLDB-lenses-final.pdf)).  The representation has quite a few nice theoretical properties, but the main point of interest for us is that it's closed under relational algebra (the output of an RA expression on a C-Table can also be represented as a C-Table).  

The basic challenge that the data model is trying to address is uncertainty about the exact values that the data is trying to encode.  Let's say you don't know whether a column called "Evaluation" maps to one called "Rating" or one called "Value".  There are two possible values for every row of Evaluation... and that's something that classical databases don't really know how to handle.  The goal of C-Tables is to encode this uncertainty in a way that allows us to throw a classical deterministic database at a query and get a reasonable result.

## Possible Worlds Semantics

Before defining a data model, we first need to settle on semantics.  That is, if we run a query on our above example table with an "Evaluation" column, what do we expect it to return?  Most folks working on incomplete/probabilistic databases have now settled on a set of rules called "Possible Worlds Semantics".

Let's be a little more precise: We can think of an ambiguous database (**D**) as a Set of classical deterministic databases ({ D }), each representing one "possible world" or interpretation.  

Let's say we have a normal, ordinary, deterministic query Q that we want to run on **D** (that is, we want Q(**D**)).  Under possible worlds semantics, this query will produce a Set of possible results: { Q(D) | D in **D**}, one from evaluating the query on each and every possible world.

This may be a little abstract, so let's go through an example based on [Schrödinger](https://en.wikipedia.org/wiki/Erwin_Schr%C3%B6dinger)'s famous [thought experiment](https://en.wikipedia.org/wiki/Schr%C3%B6dinger%27s_cat).  There are two possibilities for the contents of the box:
```
 Cat     | Status                  Cat     | Status
---------+---------      OR       ---------+---------
 Fluffy  | Alive                   Fluffy  | Dead
```
These are the **possible worlds**, the possible states of the database that in this case consists of just one table.  Let's say he runs a query on this table, like for example `SELECT COUNT(*) AS cats FROM box WHERE status = 'Alive'`.  Under possible worlds semantics, this produces 2 possible results:
```
 cats              cats
------     OR     ------
 1                 0
```
Let's expand his thought experiment a little and say that we actually have two (statistically independent) cats.  Now, we have four possible worlds:
```
 Cat     | Status                  Cat     | Status
---------+---------      OR       ---------+---------
 Fluffy  | Alive                   Fluffy  | Dead
 Rover   | Alive                   Rover   | Alive

                         OR

 Cat     | Status                  Cat     | Status
---------+---------      OR       ---------+---------
 Fluffy  | Alive                   Fluffy  | Dead
 Rover   | Dead                    Rover   | Dead
```
Just like before, we can run the same query, but observe that now we actually end up with *three* and not four possible results:
```
 cats              cats              cats
------     OR     ------     OR     ------
 2                 1                 0
```

This has some nice properties.  For one, if we have a probability distribution over **D**, that translates naturally into a probability distribution over query results.  For example, the probability that Q(**D**) is some relation (R) is the sum of the probabilities of all possible worlds (D in **D**) in which Q(D) evaluates to R.  

Let's see how this works on the cat example above:
* With just the one cat and a 50% chance of either possible world, we have a 50% chance of counting 1 living cat, and a 50% chance of counting 0 living cats.  
* Once we introduce 2 cats, there are now possibilities and a 25% chance of each possible world.  However, note that 2 of the possible worlds produce exactly the same result on the query, so the end result is an uneven distribution.  There's a 25% chance of getting a result of `2` or `0`, and a 50% chance of getting the result `1`.  In other words, the result is the distribution:
```
  p(X = 0) = 0.25
  p(X = 1) = 0.5
  p(X = 2) = 0.25
```
* There's another possibility... let's say both cats are in the same cage.  In other words, if one cat lives, the other cat lives (and visa versa).  Now, we have 2 worlds with probability 50%, and 2 worlds with probability 0%.  The resulting distribution is:
```
  p(X = 0) = 0.5
  p(X = 1) = 0.0
  p(X = 2) = 0.5
```

Possible worlds semantics are also agnostic to how we model or store our ambiguous database, as long as we can think of it as a set of possible worlds (even an infinite set).  They're also agnostic to query semantics, as long as we can define how to evaluate a query on one specific possible world.  Note, that doesn't mean that these rules have to be efficient, just that they're a self-consistent way of thinking about queries on ambiguous data.

## C-Tables

So let's make things more efficient.  Can we store ambiguous data in a way that allows us to re-use an existing database engine.  C-Tables are a step in this direction.  A C-Table adds two things to a normal relational table: Labeled Nulls and Condition Columns.

First, we're going to add a construct called a labeled null, which looks at first glance a bit like a SQL NULL value, except with an extra 'label' attached to it (e.g., NULL1, NULL2, NULL3, etc...).  

NULL values in SQL serve one of two purposes: (1) They indicate that a value simply doesn't exist (e.g., Spock's last name), or (2) They indicate that we don't know what a specific value should be (e.g., the air speed of an unladen swallow).  A labeled null is specifically meant to serve in the latter role: It's a placeholder that says that a value *does* exist, but we don't know specifically what that value is.  Each distinct label refers to one unknown value.  This already gives us some added versatility.  For example, we can state that NULL1 == NULL1, whereas under classical SQL semantics NULL ≠ NULL.  

This also gives us a way to start thinking about some types of ambiguity (what we call attribute-level uncertainty).  As an example, consider the CTable (we use {{double curly braces}} for labeled nulls):
```
  Product   | Name     | Brand    
 -----------+----------+----------
  P123      | Apple 6s | {{NULL1}}
  P124      | Note2    | Samsung  
  P125      | iPhone 7 | Apple
```
Depending on the value we "plug in" for `NULL1`, we get a different table.  For example, we could plug in "Microsoft" and get the (classical, deterministic) table:
```
  Product   | Name     | Brand    
 -----------+----------+----------
  P123      | Apple 6s | Microsoft
  P124      | Note2    | Samsung  
  P125      | iPhone 7 | Apple
```
Or we could plug in "Apple" and get a different (still deterministic, but probably more accurate) table:
```
  Product   | Name     | Brand    
 -----------+----------+----------
  P123      | Apple 6s | Apple
  P124      | Note2    | Samsung  
  P125      | iPhone 7 | Apple
```
We're going to leave open exactly how these values get "plugged in" for now (we'll discuss that when we get to Models), but for now you should take away that if I give you a C-Table and values to plug in for all of the labeled nulls, you can give me a normal, deterministic table.  In other words, the table with labeled nulls defines an ambiguous relation, and the value assignment defines one specific "possible world".  

As an aside, if you're following along with the Imielinski/Lipski paper, a table with just labeled nulls is called a V-Table.  To make it a full C-Table, we're going to add one more thing: a condition column.

The condition column is an annotation on each row of the table that tells you under what conditions the row is part of a possible world.  For example, let's run the query `SELECT * FROM PRODUCTS WHERE Brand = 'Apple'` on the above example table.  P124 is clearly not in the output, while P125 is clearly in the input.  However, we don't really know whether P123 should be part of the output (at least not until we plug a value in for `{{NULL1}}`).  We can capture this unknown through the condition column
```
  Product   | Name     | Brand     | [[Condition]]
 -----------+----------+-----------+---------------------
  P123      | Apple 6s | {{NULL1}} | {{NULL1}} = 'Apple'
  P125      | iPhone 7 | Apple     | True
```
Remember that any assignment of values to labeled nulls defines a possible world (and a deterministic version of the table).  So, if we plug in 'Microsoft', we get 
```
  Product   | Name     | Brand     | [[Condition]]
 -----------+----------+-----------+---------------------
  P123      | Apple 6s | Microsoft | False
  P125      | iPhone 7 | Apple     | True
```
And then we remove any rows for which the condition is false (and discard the condition column).  So, the deterministic table represented by the assignment `{{NULL1}} -> 'Microsoft'` is actually:
```
  Product   | Name     | Brand
 -----------+----------+----------
  P125      | iPhone 7 | Apple   
```
Similarly, the assignment `{{NULL1}} -> 'Apple'` would produce the (deterministic) table:
```
  Product   | Name     | Brand
 -----------+----------+----------
  P123      | Apple 6s | Apple   
  P125      | iPhone 7 | Apple   
```

Admittedly, there are a few caveats, but ultimately, it's possible to evaluate classical RA (Select, Project, Join, Union) without too much difficulty on a C-Table.  Aggregation poses a bit of a challenge, but it's feasible to overcome.

## Virtual CTables

## Models

Everything in Mimir exists in service to subclasses of `mimir.models.Model`.   

# Lenses
