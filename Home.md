# API Reference#
##Introduction
D3 is very good at ingesting data. For example:
* [d3.csv()](https://github.com/mbostock/d3/wiki/CSV) to ingest .csv via a webserver and
* [d3.json()](https://github.com/mbostock/d3/wiki/Requests#d3_json) to injest a JSON file locally

Then d3 and javascript can be used to arbitrarily manipulate the data that has just been ingested. Fantastic.

The challenge is that I then spend a lot of time doing that data manipulation. It gets worse if I'm at the data-play stage where I'm testing out various calculations and flows of data so columns get added/removed, data gets filtered and grouped, etc, etc. And all this is before I get to the really fun part of d3-ing the data graphically. Which often means changing the shape of the data from table/row to hierarchical or having multiple shapes so a dendrogram can be also have a table of its underlying data on the same page. With some nice sub-charts as well.

Excel is the solution I hear you say. Sometimes it is, but often it's as much trouble as coded manipulation. A simple extract of a pivot table actually takes time. And if you change your mind, you have to do it again.

I needed a way to:
* Easily ingest data ==> d3! Easy, effective, and brilliant
* Create new data elements based on whatever calculations seemed appropriate
* Filter rows arbitrarily
* Structure multiple sets of arbitrary columns from an initial population of columns
* Easily format the data in those columns
* Output the data in d3 form such as row/column array, key/value[] hierarchical, or name/children[] hierarchical
* Draw neat charts ==> d3! Easy, effective, and brilliant

## What does .dz() do? 
.dz() adopts the Mike Bostock closure/chaining model to try and simplify the data preparation phase in a consistent and reusable manner. The emphasis is on simple. The conceptual flow is:
* data is read in using a separate processes such as d3.csv()
* and is passed in (.dz().basedata(data)). This data is not changed and can always be requested back as dz().basedata().
* An array of columns is passed in (.dz().datacolumns(columns)) which describe the columns that should be extracted from the basedata plus any default formats and any calculations that are needed. Column calculators are just like in d3 (function (d,i) {}) and all columns (basedata and earlier calculations) are available. 
* An array of row groupings and filters is passed in (.dz().rows(rows)) 