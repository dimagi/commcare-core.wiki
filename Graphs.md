# Graphs

In a [[suite|Suite20]], an individual detail field may be in the form of a graph.

## Overarching Placement

Graphs are defined in suite.xml, inside `<detail>` blocks, inside `<template>` blocks, similarly to text templates. To display a graph in case selection or details, add a new `<field>` to the appropriate `<detail>` block. The field's header text will be displayed as the graph's title.

Note that the template's "form" attribute must be set to "graph," and the graph must have a type. Supported types:
* "xy" may be configured to display as a line or scatter chart
* "time" for xy charts where the x axis uses date or datetime values
* "bubble" for [bubble charts](http://en.wikipedia.org/wiki/Bubble_chart)
```xml
  <detail id="m0_case_long">
    <title>
      <text>
        <locale id="case_lists.m0.title"/>
      </text>
    </title>
    <field>
      <header>
        <text>
          <locale id="case_lists.m0.header"/>
        </text>
      </header>
      <template form="graph">
          <graph type="line">
			  <!-- see below -->
		  </graph>
	  </template>
    </field>
  </detail>
```

## Graph

A graph should contain a <series> element for every series to be drawn.

It may contain a configuration element to define the graph's look and feel.

It may contain any number of annotations, which are strings to be drawn at specific points on the graph.
