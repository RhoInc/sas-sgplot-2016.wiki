**Under construction...**

1. <a href="#The-Goal">The Goal</a>
1. <a href="#Dummy-Data">Dummy Data</a>
1. <a href="#Vbox-Only">Vbox Only</a>
1. <a href="#Add-Panels">Add Panels</a>
1. <a href="#Make-Panels-Nice">Make Panels Nice</a>
1. <a href="#Make-Axes-Nice">Make Axes Nice</a>
1. <a href="#Style-Modifications">Style Modifications</a>
1. <a href="#Fix-Colaxis">Fix Colaxis</a>

The Paneled Box Plot will be developed in several steps. A succinct version of the code is available [here](https://github.com/RhoInc/sas-sgplot/blob/master/src/paneled_box_plot.sas).

<a name="The-Goal"/>
## The Goal

On this page, we walk through the process of creating a paneled box plot, paneled by visit, with treatment comparisons within each panel. 

![paneled box plot the goal](https://github.com/RhoInc/sas-sgplot/blob/master/img/paneled_box_plot/the_goal.png)

<a name="Dummy-Data"/>
## Dummy Data

The dummy data used to produce this plot was created with the following data step. This data step is only included for the sake of completeness. Do **not** read, study, or obsess over this data step!

```
proc format;
   value trtp
      1 = 'One'
      2 = 'Two'
      3 = 'Three'
      4 = 'Four'
      ;
run;

data derive.adlb;
   length paramcd $8 param $100;
   do paramcd = "ALT", "AST";
      if paramcd = "ALT" then 
         param = "Alanine Aminotransferase (IU/L)";
      else if paramcd = "AST" then
         param = "Aspartate Transaminase (IU/L)";
      do trtpn = 1 to 4;
         trtp = put(trtpn,trtp.);
         do subjid = 1 to 40;
            do avisitn = 0, 1, 2, 4, 6, 8 to 24 by 4;
               length avisit $20;
               if avisitn = 0 then avisit = "B/L";
               else avisit = 'Week ' || strip(put(avisitn,best.));
               aval = 45 + rannor(1)*(1+avisitn/24)*(trtpn/4);
               if ranuni(1) < (50-avisitn)/50 then output;
            end;
         end;
      end;
   end;
run;
```

![paneled box plot dummy data](https://github.com/RhoInc/sas-sgplot/blob/master/img/paneled_box_plot/dummy_data.png)

<a name="Vbox-Only"/>
## Vbox Only

In this step, we learn how to produce a "vbox only" plot.

![paneled box plot vbox only](https://github.com/RhoInc/sas-sgplot/blob/master/img/paneled_box_plot/vbox_only.png)

In order to create a vbox (vertical box) plot, we first subset our data. We sort it by `avisitn` to order the panels. We sort by `trtpn` to order the treatments within each panel.

```
proc sort data=derive.adlb out=pbp00;
   by avisitn trtpn;
   where paramcd = "ALT";
run;
```

If we are going to produce a figure for a commercial study, it is probably going to need to be saved as an RTF file. The typical `options`, `ods graphics`, and `ods rtf` statements that surround the `sgplot` code are as follows:

```
options 
   nonumber 
   nodate 
   orientation=landscape
   ;

ods graphics / 
   noborder 
   height=4in 
   width=8in
   outputfmt=png
   ;

ods rtf file="&PgmDir\vbox_only.rtf";

   <<sgplot portion>>

ods rtf close;
```

The `<<sgplot portion>>` contains a `vbox` statement along with a couple of basic options.

```
proc sgplot data=pbp00;
   *--- draw box plots ---;
   vbox aval /
      category=trtpn
      fillattrs=(color=ltgray)
      ;
run;
```

![paneled box plot vbox only](https://github.com/RhoInc/sas-sgplot/blob/master/img/paneled_box_plot/vbox_only.png)

<a name="Add-Panels"/>
## Add Panels

![paneled box plot add panels](https://github.com/RhoInc/sas-sgplot/blob/master/img/paneled_box_plot/add_panels.png)

<a name="Make-Panels-Nice"/>
## Make Panels Nice

![paneled box plot make panels nice](https://github.com/RhoInc/sas-sgplot/blob/master/img/paneled_box_plot/make_panels_nice.png)

<a name="Make-Axes-Nice"/>
## Make Axes Nice

![paneled box plot make axes nice](https://github.com/RhoInc/sas-sgplot/blob/master/img/paneled_box_plot/make_axes_nice.png)

<a name="Style-Modifications"/>
## Style Modifications

![paneled box plot style modifications](https://github.com/RhoInc/sas-sgplot/blob/master/img/paneled_box_plot/style_modifications.png)

<a name="Fix-Colaxis"/>
## Fix Colaxis

![paneled box plot fix colaxis](https://github.com/RhoInc/sas-sgplot/blob/master/img/paneled_box_plot/fix_colaxis.png)

Next page: [Forest Plot with Subgroups](https://github.com/RhoInc/sas-sgplot/wiki/Forest%20Plot%20with%20Subgroups)