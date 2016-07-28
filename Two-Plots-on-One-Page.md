## Contents

1. <a href="#Setup">Setup</a>
1. <a href="#RhoTables-Version">RhoTables Version</a>
1. <a href="#GREPLAY-Version">GREPLAY Version</a>
1. <a href="#GTL-Version">GTL Version</a>

![the goal](https://github.com/RhoInc/sas-sgplot/blob/master/img/one_by_two/the_goal.png)

There are a couple of different ways to fit two plots side-by-side on one page.

<a name="Setup"/>
## Setup

We begin by defining some macro variables and creating a dataset, just to keep things simple below. 

```
%let pgmdir = H:\D2G\OutputCapture\OneByTwo;
%let tbl = FIG_TAB;

proc sort data=sashelp.cars out=cars;
   by cylinders;
   where n(cylinders);
run;
```

<a name="RhoTables-Version"/>
## RhoTables Version

We begin by creating two separate RTF files, one with a linear scale y-axis and the other with a log scale y-axis. 

```
options 
   nodate 
   nonumber
   orientation=landscape
   ;
ods graphics /
   imagefmt=png
   height=4in
   width=4in
   noborder
   ;

ods results off;
ods listing close;

*---------- begin left plot ----------;
ods rtf file="&pgmdir\rt4_&tbl._left.rtf";

proc sgplot data=cars;
   scatter y=enginesize x=horsepower;
run;

ods rtf close;
*---------- end left plot ----------;

*---------- begin right plot ----------;
ods rtf file="&pgmdir\rt4_&tbl._right.rtf";

proc sgplot data=cars;
   scatter y=enginesize x=horsepower;
   yaxis type=log;
run;

ods rtf close;
*---------- end right plot ----------;

ods listing;
ods results on;
```

Linear Scale <br>
![rt4 left](https://github.com/RhoInc/sas-sgplot/blob/master/img/one_by_two/rt4_left.png)

Log Scale <br>
![rt4 right](https://github.com/RhoInc/sas-sgplot/blob/master/img/one_by_two/rt4_right.png)

We now use RhoTables and with two column definitions: `Def1` for the left/linear plot and `Def2` for the right/log plot.

```
*---------- create a one-record dataset ----------;
data dummy;
   x = " ";
run;

*---------- put plots in columns 1 and 2 using rt4pic ----------;
%let Def1 = COL|1|C|%rt4pic(&pgmdir\rt4_&tbl._left.rtf)|wid(67);
%let Def2 = COL|2|C|%rt4pic(&pgmdir\rt4_&tbl._right.rtf)|wid(67);

*---------- RhoTables call ----------;
%RhoTables4
   (Data=dummy
   ,Out=&pgmdir\rt4_&tbl..rtf
   ,Style=Table
   );
```

![rt4 combined](https://github.com/RhoInc/sas-sgplot/blob/master/img/one_by_two/the_goal.png)

<a name="GREPLAY-Version"/>
## GREPLAY Version

The above RhoTables method is nice and compact. But it has certain limitations. For instance, if you want to arrange the plots top and bottom (instead of left and right), you would not be able to do so with the RhoTables method.

A more generic method for arranging multiple plots on a page is to use GREPLAY. An outline of the process is:

1. Create separate PNGs for each individual plot.
1. Create separate GSLIDEs for each individual plot using the above PNG files as background images.
1. Use GREPLAY to combine the GSLIDEs into a single graphic.

We begin by creating PNG files for each individual plot.

```
```

Linear Scale <br>
![greplay left](https://github.com/RhoInc/sas-sgplot/blob/master/img/one_by_two/greplay_left.png)

Log Scale <br>
![greplay right](https://github.com/RhoInc/sas-sgplot/blob/master/img/one_by_two/greplay_right.png)

Next we create GSLIDE output for each individual plot. Note that this output is not a PNG or RTF or any other external file type. It is a catalog entry within SAS. There are ways to get at it and look at it, but we don't really care about that. It is enough for us to simply create the GSLIDE output in the catalog and know that it's there. Embrace the mystery!

```
```

Next we combine the GSLIE output into a single graphic using GREPLAY. We will be using the SAS-supplied template H2 (H=horizontal). This template splits the available space evenly left-to-right. Other common SAS-supplied templates are V2 (two plots top-to-bottom) and L2R2 (a two-by-two grid). There are ways to create custom templates, but this is beyond the scope of what we are trying to accomplish.

```
```

![greplay combined](https://github.com/RhoInc/sas-sgplot/blob/master/img/one_by_two/greplay_combined.png)

We will leave the final RhoTables step as an exercise for the reader.

<a name="GTL-Version"/>
## GTL Version

Text...

```
```