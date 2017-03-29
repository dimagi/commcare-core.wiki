## Pre-Requisites

Much of this writeup won't make sense without having read the [Virtual Instances](https://github.com/dimagi/commcare-core/wiki/Performance:-Virtual-Instances) document and having an understanding of how those instances work.

It is also generally useful to understand what an XPath filter (predicate) expression is (like `/data/weights[@scale = 'kg']`)) at a high level, and specifically understanding the notion of the evaluation context (IE: That inside of the predicate expression you are referring to a relative, nested evaluation frame).

You should almost certainly read the [XPath Query Evaluation Primer](https://github.com/dimagi/commcare-core/wiki/Primer:-XPath-Query-Evaluation) before reading this document.

## Overview

In CommCare, data is read and manipulated with XPath.

XPath Expressions can contain functions, operators, and other element to produce a result, like

`min(/data/inputs[@priority > 5][0] + 15, /data/fallback)`

The majority of performance considerations in CommCare come from XPath expressions which reference data models (like `/data/fallback`, especially when referring to potentially large datasets, like cases or fixtures, and most specifically when referring to datasets with filters (like `[@priority > 5][0]`). 

This document will work through the way that those queries are performed, what performance considerations exist in the code, and how our optimizations work.

## Optimization Overview

There are four primary concerns with XPath query evaluations in practice with CommCare specifically, each of which have their own optimization concerns

1. The reliance on linear scans of potentially long working nodesets while evaluating queries

IE:
`instance('casedb')/casedb/case[@case_id='unique_id']/case_name`

requires a full linear scan of each `<case>` element by default. 

2. The ease with which nested queries can produce highly non-linear runtimes

IE:
```
  count(instance('casedb')/casedb/case
                                        [
                                        index/parent 
                                        = 
                                        instance('casedb')/casedb/case
                                                                      [
                                                                      @case_id
                                                                      =
                                                                      'unique_id'
                                                                      ]
                                                                      /index/parent
                                        ]
        )
```

requires a full scan of the case database for **every case in the database**, despite one set being a reference to a constant.

3. 
4. The high cost of transactional I/O when using Virtual Instances. Ideally large chunks of virtual instances could be read from the database at once (IE: All **patient** cases) rather than once at a time, but the scans are performed in a linear way.


