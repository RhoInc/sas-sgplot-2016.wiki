## Contents

1. <a href="#Setup">Setup</a>
1. <a href="#Prep-for-Macro-Looping">Prep for Macro Looping</a>
1. <a href="#Produce-Individual-Pages">Produce Individual Pages</a>
1. <a href="#Combine-Pages">Combine Pages</a>

Producing multi-page plots with RhoTables is a bit tedious. First we must produce each page as a standalone RTF file. We then combine the standalone pages into one large RTF file.

<a name="Setup"/>
## Setup

We begin by defining some macro variables and creating a dataset, just to keep things simple below. 

```
%let pgmdir = H:\D2G\OutputCapture;
%let tbl = FIG_TAA;

proc sort data=sashelp.cars out=cars;
   by cylinders;
   where n(cylinders);
run;
```
<a name="Prep-for-Macro-Looping"/>
## Prep for Macro Looping

Let's suppose that we want to generate one plot/page per origin (USA, Europe, Asia). We would begin by creating a suite of macro variables corresponding to each of these origins.


