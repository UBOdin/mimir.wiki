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

Mimir roughly follows SQL92 standards.  
