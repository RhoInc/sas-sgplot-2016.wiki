## Contents

1. <a href="#Overview">Overview</a>
1. <a href="#Plot-Statements">Plot Statements</a>
1. <a href="#Marker-Customization">Marker Customization</a>
1. <a href="#Axis-Customization">Axis Customization</a>
1. <a href="#Legend-Customization">Legend Customization</a>
1. <a href="#Saving-Output">Saving Output</a>
1. <a href="#Compatible-Plot-Types">Compatible Plot Types</a>

<a name="Overview"/>

## Overview

SGPLOT is the sliver of ODS Graphics technology that provides the right balance between ease of use and customizability. The majority of the content discussed in this wiki revolves around SGPLOT. Once you master this content, then you can step up to GTL and really get serious (we're talking PIE charts!!!). But, for now, we will content ourselves with SGPLOT.

If you're fond of conference papers, there is an excellent paper from 2015 titled [Graphing Made Easy with SGPLOT and SGPANEL Procedures](http://support.sas.com/resources/papers/proceedings15/2441-2015.pdf). But, this is a wiki, so we will be briefer than a conference paper. Maybe you can read the paper after you've read the wiki.

<a name="Plot-Statements"/>

## Plot Statements

The SGPLOT procedure is capable of producing scatter plots, series plots, bar charts, and many other chart types. A gallery of SGPLOT examples is available [here](https://support.sas.com/sassamples/graphgallery/PROC_SGPLOT.html). A list of the complete set of SGPLOT plot types for v9.4 is available [here](http://support.sas.com/documentation/cdl/en/grstatproc/67909/HTML/default/viewer.htm#n0yjdd910dh59zn1toodgupaj4v9.htm). 

The pseudo-syntax for producing a plot is:

```
proc sgplot data=mydata;
   plot_name required_args / optional_args;
run;
```

Moving from the theoretical to the concrete, here is the code and output for a basic `scatter` plot:

```
proc sgplot data=sashelp.cars;
   scatter y=enginesize x=horsepower;
run;
```

![sgplot scatter](https://github.com/RhoInc/sas-sgplot/blob/master/img/sgplot_scatter.png)

<a name="Marker-Customization"/>

## Marker Customization

Basic customization can be performed using options on the plot statements. For instance, the appearance of the markers is controlled by the `markerattrs=` option. In this example we use the `color=` sub-option to make the markers purple.

```
proc sgplot data=sashelp.cars;
   scatter y=enginesize x=horsepower / markerattrs=(color=purple);
run;
```

![sgplot markerattrs](https://github.com/RhoInc/sas-sgplot/blob/master/img/sgplot_markerattrs.png)

<a name="Axis-Customization"/>

## Axis Customization

Use the `yaxis` and `xaxis` statements to customize the appearance of axes. Note that there is no slash on an axis statement. 

```
proc sgplot data=sashelp.cars;
   scatter y=enginesize x=horsepower / markerattrs=(color=purple);
   yaxis label="Log Engine Size (L)" type=log;
run;
```

![sgplot yaxis](https://github.com/RhoInc/sas-sgplot/blob/master/img/sgplot_yaxis.png)

<a name="Legend-Customization"/>

## Legend Customization

If you add the `group=` option to your `scatter` statement, you will get a legend under your plot. 

```
proc sort data=sashelp.cars out=cars;
   by cylinders;
   where n(cylinders);
run;

proc sgplot data=cars;
   scatter y=enginesize x=horsepower / group=cylinders;
run;
```

![sgplot group](https://github.com/RhoInc/sas-sgplot/blob/master/img/sgplot_group.png)

Use the `keylegend` statement to customize the appearance of the legend. 

```
proc sort data=sashelp.cars out=cars;
   by cylinders;
   where n(cylinders);
run;

proc sgplot data=cars;
   scatter y=enginesize x=horsepower / group=cylinders;
   keylegend / down=2;
run;
```

![sgplot keylegend](https://github.com/RhoInc/sas-sgplot/blob/master/img/sgplot_keylegend.png)

<a name="Saving-Output"/>

## Saving Output

There are a couple of different ways to save your output. If you want to create a PDF, RTF, or HTML file, then you just need to make yourself an ODS sandwich.

```
%let path = _your_path_here_;
ods pdf file="&path\sgplot_scatter.pdf";

proc sgplot data=sashelp.cars;
   scatter y=enginesize x=horsepower;
run;

ods pdf close;
```

![sgplot pdf](https://github.com/RhoInc/sas-sgplot/blob/master/img/sgplot_pdf.png)

On the other hand, if you want to create a PNG file, you need to use a combination of the `ods listing` and `ods graphics` statements.

```
ods listing gpath="_your_path_here_";
ods graphics / imagename="sgplot_png";

proc sgplot data=sashelp.cars;
   scatter y=enginesize x=horsepower;
run;
```

![sgplot png](https://github.com/RhoInc/sas-sgplot/blob/master/img/sgplot_png.png)

<a name="Compatible-Plot-Types"/>

## Compatible Plot Types

Certain plot types can be combined in a single plot. For instance, `histogram` plots can be combined with `density` plots.

```
proc sgplot data=sashelp.cars;
   histogram horsepower;
   density horsepower;
run;
```

![sgplot compatible](https://github.com/RhoInc/sas-sgplot/blob/master/img/sgplot_compatible.png)

Not that you often have occasion to combine these two plot types, but it's an example.

Next page: [High-value Statements and Options](https://github.com/RhoInc/sas-sgplot/wiki/High-value-Statements-and-Options)