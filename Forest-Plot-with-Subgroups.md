## Contents

1. <a href="#The-Goal">The Goal</a>
1. <a href="#Pre-summarized-Dummy-Data">Pre-summarized Dummy Data</a>
1. <a href="#a">a</a>
1. <a href="#b">b</a>
1. <a href="#c">c</a>
1. <a href="#d">d</a>
1. <a href="#e">e</a>
1. <a href="#f">f</a>

The Forest Plot with Subgroups will be developed in several steps. A succinct version of the code is available [here](https://github.com/RhoInc/sas-sgplot/blob/master/src/subgroup_forest.sas). 

<a name="The-Goal"/>
## The Goal

On this page, we walk through the process of creating a forest plot with subgroups, complete with bold group headers, indentations, and alternate group banding. The end goal looks like this:

![subgroup forest the goal](https://github.com/RhoInc/sas-sgplot/blob/master/img/subgroup_forest/the_goal.png)

<a name="Pre-summarized-Dummy-Data"/>
## Pre-summarized Dummy Data

Because I cannot possibly predict the exact set of statistics or derivation methods that you are going to want to use in your forest plot, this example begins with pre-summarized dummy data. 

![subgroup forest pre summarized data](https://github.com/RhoInc/sas-sgplot/blob/master/img/subgroup_forest/pre_summarized_data.png)