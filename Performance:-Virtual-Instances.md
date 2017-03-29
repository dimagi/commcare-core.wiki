"Virtual Instances" are CommCare's way of providing structure for data which is not contained entirely within an XForm. They are the foundation of dynamic "user level" data in the system, like access to cases, ledgers, fixtures, and the current session details.

By exposing this data through an "Instance" structure, the system allows the re-use of the XPath engine to build complex queries and transformations of that data, but the document format of an XML instance becomes quite challenging to scale within the limited memory space of a CommCare runtime. The case "database" on many mobile apps contains tens of thousands of elements, and a location tree could need to support an entire nation or region.

To ensure performance, CommCare exposes these instance "documents" through a "virtual instance" interface which provides the ability to navigate the space of the document as if it were in memory while dynamically building it.

## Example for analysis

For the rest of this document we'll refer to this sample virtual instance, which is an example casedb instance

```
<casedb>
  <case case_id="2kfk23432mf24tt" case_type="example" status="open">
    <value_one>10</value_one>
    <index>
      <parent type="child">992ffk23432mf24tt</parent>
    </index>
  </case>
...
</casedb>
```

## Structure

Virtual instances appear to the engine using the same interfaces as a normal "XML" instance element (represented by an `AbstractTreeElement` in code). Each virtual instance is broken down into three elements

* Root - The root of the instance tree (example: `<casedb>`)
* Child - The element one step down from a root (example: `<case case_id="2kfk23432mf24tt...>`)
* Body - Any children of the child element (IE: `<value_one>`, or the `<index>` subtree)

Each of these three elements is handled by the system in a different way. The root and child elements are special implementations of tree elements which handle custom code. The body elements are generally expected to be native `TreeElement` implementations which represent a vanilla XML element implementation, but are loaded dynamically by the other elements.

In practice the general current structure for optimized virtual instances is that each **child** node represents one unit of storage (one row in a DB generally, but it can be split up a bit).

## Process

From a performance standpoint there are three "steps" involved in a virtual instance
1. **Connect** - This is when an instance connector is declared (IE: `<instance id="casedb" src="jr://instance/casedb"`). At this time the virtual instance is requested and brought into the session, but no storage is requested. At this stage the **root** element exists, but **children** are not loaded.
1. **Prime** - The first time data is requested from the instance, the **root** of the instance is responsible for priming any data it needs from storage to begin servicing requests. 
    * Generally speaking this step involves creating one **child** element per row in the database and connecting it with the data it will need to load itself. The way in which that is executed is often platform specific.
1. **Query** - Any time a property of a child element is requested from the DB, that child element may need to dynamically fetch data from storage to make itself ready to process requests. This generally involves building out *body* elements and then responding to requests normally. 

