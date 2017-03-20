# SELECT

```
query := 
   'SELECT'  expression ['AS' alias][, expression ['AS' alias][, ...]]
     'FROM' source
    'WHERE' condition
 'GROUP BY' column[, column[, ...]]
 'ORDER BY' expression [asc | desc][, column [asc | desc][, ...]]
    'LIMIT' number

expression := 
   | '(' expression ')'
   | value
   | expression ('+'|'-'|'*'|'/') expression
   | '-' expression
   | function '(' [expression[, expression[, ...]] ')'
   | 'CASE' 'WHEN' condition 'THEN' expression ['WHEN' condition 'THEN' expression ['WHEN'...]] 'ELSE' expression 'END'
   | 'CASE' expression 'WHEN' expression 'THEN' expression ['WHEN' expression 'THEN' expression ['WHEN'...]] 'ELSE' expression 'END'

condition := 
   | '(' condition ')'
   | condition ('+'|'-'|'*'|'/'|'AND'|'OR'|'>'|'>='|'='|'<'|'<='|'<>') condition
   | 'NOT' expression
   | function '(' [expression[, expression[, ...]] ')'

source := 
   | '(' query ')' ['AS'] alias
   | [schema_name '.'] table_name [['AS'] alias]
```

Mimir generally supports most SQL92 features in `SELECT` queries.  Mimir's support for aggregate and non-aggregate functions is still a work in progress.  See the [Functions](Functions) documentation for more details.

# ANALYZE
```
'ANALYZE' [[column 'IN'] rowid 'OF'] query
```
Explain an uncertainty annotation for the specified relation, row, or cell.  
* **neither rowid or column**: List all sources of uncertainty that might affect the table.
* **rowid but not column**: List all sources of uncertainty that affect the presence of the specified row in the table.
* **rowid + column**: List all sources of uncertainty that might affect the value of the specified cell.

To obtain the `rowid` for a given row of a query, add the `ROWID()` function to the query's outermost `SELECT`.  

# FEEDBACK
```
'FEEDBACK' variable_expression 'IS' value
```
Provide feedback, repairing a given source of uncertainty.  To obtain the variable expression needed to repair a source of uncertainty, use `ANALYZE`.

# EXPLAIN
```
'EXPLAIN' query
```
Document the Mimir rewriting engine's decisions in executing a specified query.  Analogous to EXPLAIN in many database engines.
