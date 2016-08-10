## Contents

1. <a href="#The-Goal">The Goal</a>
1. <a href="#Pre-summarized-Dummy-Data">Pre-summarized Dummy Data</a>
1. <a href="#Forest-Only">Forest Only</a>
1. <a href="#Add-Row-Labels">Add Row Labels</a>
1. <a href="#Format-Row-Labels">Format Row Labels</a>
1. <a href="#Add-Banding">Add Banding</a>
1. <a href="#Add-Stats">Add Stats</a>
1. <a href="#Axis-Modifications">Axis Modifications</a>
1. <a href="#Style-Modifications">Style Modifications</a>

The Forest Plot with Subgroups will be developed in several steps. A succinct version of the code is available [here](https://github.com/RhoInc/sas-sgplot/blob/master/src/subgroup_forest.sas). 

<a name="The-Goal"/>
## The Goal

On this page, we walk through the process of creating a forest plot with subgroups, complete with bold group headers, indentations, and alternate group banding. The end goal looks like this:

![subgroup forest the goal](https://github.com/RhoInc/sas-sgplot/blob/master/img/subgroup_forest/the_goal.png)

<a name="Pre-summarized-Dummy-Data"/>
## Pre-summarized Dummy Data

Because I cannot possibly predict the exact set of statistics or derivation methods that you are going to want to use in your forest plot, this example begins with pre-summarized dummy data. 

![subgroup forest pre summarized data](https://github.com/RhoInc/sas-sgplot/blob/master/img/subgroup_forest/pre_summarized_data.png)

<a name="Forest-Only"/>
## Forest Only

We begin by producing a forest plot with nothing but hazard ratio estimates and CIs.

![subgroup forest ](https://github.com/RhoInc/sas-sgplot/blob/master/img/subgroup_forest/forest_only.png)

The estimates appear courtesy of a `scatter` statement and the CIs by way of `highlow`.

```
data stats20;
   set derive.stats10;
run;

proc sgplot data=stats20 noautolegend;
   *--- estimates and CIs ---;
   scatter y=record x=mean / 
      markerattrs=(symbol=squarefilled)
      ;
   highlow y=record low=low high=high;
   *--- primary axes ---;
   yaxis
      reverse
      ;
run;
```

![subgroup forest ](https://github.com/RhoInc/sas-sgplot/blob/master/img/subgroup_forest/forest_only.png)

<a name="Add-Row-Labels"/>
## Add Row Labels

Next we add the row labels for each estimate.

![subgroup forest ](https://github.com/RhoInc/sas-sgplot/blob/master/img/subgroup_forest/add_row_labels.png)

This is accomplished using `yaxistable`. We also throw a couple of options at the `yaxis` statement to help with the cosmetics.

```
proc sgplot data=stats20 noautolegend;
   *--- estimates and CIs ---;
   scatter y=record x=mean / 
      markerattrs=(symbol=squarefilled)
      ;
   highlow y=record low=low high=high;
   *--- adding yaxis table at left ---;
   yaxistable subgroup / 
      location=inside
      position=left
      ;
   *--- primary axes ---;
   yaxis
      reverse
      display=none
      offsetmin=0
      ;
run;
```

![subgroup forest ](https://github.com/RhoInc/sas-sgplot/blob/master/img/subgroup_forest/add_row_labels.png)

<a name="Format-Row-Labels"/>
## Format Row Labels

Next, we make the row labels look a bit nicer.

![subgroup forest ](https://github.com/RhoInc/sas-sgplot/blob/master/img/subgroup_forest/format_row_labels.png)

First we will make the group labels bold using a discrete attribute map (`dattrmap` and `textgroup` and `textgroupid`). Second we will indent the groups (`indentweight`).

```
data attrmap;
   input id $ value textcolor $ textsize textweight $;
   datalines;
text 1 black 7 bold
text 2 black 5 normal
;
run;

data stats25;
   set stats20;
   if level=1 then 
      indentWt = 0;
   else
      indentWt = 1;
run;

proc sgplot data=stats25 dattrmap=attrmap noautolegend;
   *--- squares and CIs ---;
   scatter ...
   highlow ...
   *--- adding yaxis table at left ---;
   yaxistable subgroup / 
      location=inside
      position=left
      textgroup=level
      textgroupid=text
      indentweight=indentWt         /* 9.4m3 */
      ;
   *--- primary axes ---;
   yaxis ...
run;
```

![subgroup forest ](https://github.com/RhoInc/sas-sgplot/blob/master/img/subgroup_forest/format_row_labels.png)

<a name="Add-Banding"/>
## Add Banding

![subgroup forest ](https://github.com/RhoInc/sas-sgplot/blob/master/img/subgroup_forest/.png)

<a name=""/>
## 

![subgroup forest ](https://github.com/RhoInc/sas-sgplot/blob/master/img/subgroup_forest/.png)

<a name=""/>
## 

![subgroup forest ](https://github.com/RhoInc/sas-sgplot/blob/master/img/subgroup_forest/.png)

<a name=""/>
## 

![subgroup forest ](https://github.com/RhoInc/sas-sgplot/blob/master/img/subgroup_forest/.png)

<a name=""/>
## 

![subgroup forest ](https://github.com/RhoInc/sas-sgplot/blob/master/img/subgroup_forest/.png)

<a name=""/>
## 

![subgroup forest ](https://github.com/RhoInc/sas-sgplot/blob/master/img/subgroup_forest/.png)

