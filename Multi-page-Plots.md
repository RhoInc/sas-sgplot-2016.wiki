## Contents

1. <a href="#Setup">Setup</a>
1. <a href="#Prep-for-Macro-Looping">Prep for Macro Looping</a>
1. <a href="#Produce-Individual-Pages">Produce Individual Pages</a>
1. <a href="#Combine-Pages">Combine Pages</a>

Producing multi-page plots with RhoTables is a bit tedious. First we must produce each page as a standalone RT4 output. We then combine the standalone outputs into one large RT4 output.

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

We are going to produce a set of scatter plots of `enginesize` by `horsepower` with one plot/page per `origin` (USA, Europe, Asia). We begin by creating a suite of macro variables corresponding to each value of `origin`. PROC SQL is quite handy for this purpose.

```
proc sql noprint;
   select   distinct origin
   into     :origin1-
   from     cars
   ;
quit;

%let origin_n = &sqlobs;
```

The macro variable `origin_n` tells us how many `origin` values there were. The macro variables `origin1`, `origin2`, and `origin3` contain the actual values.

<a name="Produce-Individual-Pages"/>
## Produce Individual Pages

Next we us a macro loop to cycle over the origins. Within the macro loop we first create a plain RTF file. We then use RT4 to create an item part.

```
ods graphics / reset=all;

options 
   nodate 
   nonumber
   orientation=landscape
   ;
ods graphics /
   outputfmt=png
   height=4in
   width=8in
   noborder
   ;

%macro page();

   %do i = 1 %to &origin_n;

      *---------- capture plot in preliminary RTF file ----------;

      ods results off;
      ods listing close;
      ods rtf file="&pgmdir\&tbl._Part&i._pre.rtf";

      proc sgplot data=cars;
         scatter y=enginesize x=horsepower;
         where origin = "&&origin&i";
      run;

      ods rtf close;
      ods listing;
      ods results on;

      *---------- use RT4 ItemPart feature ----------;

      data dummy;
         x = " ";
      run;

      %let Def1 = COL|1|C|%rt4pic(&pgmdir\&tbl._Part&i._pre.rtf)|wid(135);

      %RhoTables4
         (Data=dummy
         ,Out=&pgmdir/&tbl._Part&i..rtf
         ,Style=Table
         ,ItemName=&tbl
         ,ItemPart=&i
         );

   %end;

%mend page;

%page();
```

This macro loop will yield three separate RT4 outputs: FIG_TAC_Part1.rtf, FIG_TAC_Part2.rtf, and FIG_TAC_Part3.rtf.

![multipage parts individual ](https://github.com/RhoInc/sas-sgplot/blob/master/img/multipage/parts_individual.png)

<a name="Combine-Pages"/>
## Combine Pages

Our last step is to combine these parts into one item. This is a one-liner in RT4.

```
%rt4CombineParts(Out=&pgmdir/&tbl..rtf);
```

![multipage parts individual ](https://github.com/RhoInc/sas-sgplot/blob/master/img/multipage/parts_combined.png)

Gotcha: It should be mentioned that the %rt4CombineParts macro call must occur in the same program in which the parts were created. Do not attempt to split up the creation of the parts and the combining of the parts into separate programs. 

Documentation: Assuming you are connected to the Rho network, the RhoTables4 documentation can be found [here](http://sharepoint.vpn.rhoworld.com/kb/Pages/RhoTables4_User_Guide.docx). 
