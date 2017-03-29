## Pre-Requisites

Much of this writeup won't make sense without having read the [Virtual Instances](https://github.com/dimagi/commcare-core/wiki/Performance:-Virtual-Instances) document and having an understanding of how those instances work.

It is also generally useful to understand what an XPath filter (predicate) expression is (like `/data/weights[@scale = 'kg']`)) at a high level, and specifically understanding the notion of the evaluation context (IE: That inside of the predicate expression you are referring to a relative, nested evaluation frame).

## Overview

In CommCare, data is read and manipulated with XPath.

XPath Expressions can contain functions, operators, and other element to produce a result, like

`min(/data/inputs[@priority > 5][0] + 15, /data/fallback)`

The majority of performance considerations in CommCare come from XPath expressions which reference data models (like `/data/fallback`, especially when referring to potentially large datasets, like cases or fixtures, and most specifically when referring to datasets with filters (like `[@priority > 5][0]`). 

This document will work through the way that those queries are performed, what performance considerations exist in the code, and how our optimizations work.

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

