## Goals

#### Stage 1: The presence of uncertainty

The interface must be able to convey to the user the presence of uncertainty in an output:
* A cell is uncertain
* A row has < 100% confidence
* There are omitted rows in the output

Ronny's asterisk notation is ideal here, and the current design annotates cells, rows, and tables with an asterisk if any uncertainty is present.

#### Stage 2: Drilling down into the hows and whys

The level of uncertainty in the query result can be captured by any of the following:
* Uncertain/Missing rows
   * Confidence level.  
   * Confidence entropy.
* Attributes
   * Absolute Bounds
   * epsilon-delta Bounds
   * Variance

These values are harder to compute, and it may be wise to defer actually trying to compute them until the analyst explicitly asks.  How then, on a command-line interface, does a user actually explicitly ask about a specific row?  How about we put in row IDs and the user can ask about specific RowID+Column pairs?

