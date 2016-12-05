## Views

Because of the need to support Virtual C-Tables (discussed below), Mimir completely subverts the underlying database's view functionality.  In later revisions it would be nice to mirror Mimir views back onto the backend database, but for now that's not feasible.  

The `mimir.views.ViewManager` class (aka `db.views`) is responsible for creating, destroying, and persisting views and associated metadata.  Views are persisted in the backend database in a table called `MIMIR_VIEWS`, and the view definition is stored as an Operator AST serialized and encoded in Base64.  We tried using `toString` and `OperatorParser` in the past, but these are **incredibly** slow.
