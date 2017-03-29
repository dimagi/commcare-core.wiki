This document is a primer on XPath evaluation basics to help understand how they are implemented and optimized in CommCare.

## XPath Query Evaluation 

At a fundamental and native level an XPath query follows a straightforward pattern.

The expression we're concerned with starts with a **reference** to data somewhere in the session, which is an expression which refers to one of the session's data models.

`/data/child/node[@value = 'filtered']/output`

A reference doesn't necessarily refer to **a** value. A reference is conceptually a way to refer to **any number** of instance elements named `output` which follow the path to get there. 

For clarity in the evaluation process it is helpful to distinguish between a reference which refers to an abstract set of nodes (like the one above), and "fully qualified" reference to a single node, like

`/data[1]/child[1]/node[4]/output[1]`

The process by which the value of "unqualified" reference is requested and is covered to a usable value is what we're referring to here as evaluating a query. 

Query evaluation takes an input tree reference like

`/data/child/node[@value = 'filtered']/output`

and converts it to a **nodeset**, which is a set of fully qualified references that match that query, like

```
/data[1]/child[1]/node[1]/output[1]
/data[1]/child[1]/node[4]/output[1]
```

Often only a single node is a member of the nodeset, in which case the result of a query is the contents of the requested node. In other cases the nodeset will have multiple elements, and are only useful as inputs to functions like `count()`, `sum()`, or `join()`.

## Query Evaluation Process

The native process for performing a query is to walk each "step" of the provided query depth-first against the live instance, and including a fully qualified reference to each element which matches.

