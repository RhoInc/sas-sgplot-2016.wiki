## Contents

1. <a href="#High-value-Plot-Statements">High-value Plot Statements</a>
1. <a href="#High-value-Plot-Options">High-value Plot Options</a>
1. <a href="#High-value-Other-Statements">High-value Other Statements</a>

There are over 30 different plot statements in SGPLOT, each with as many as 40 different options per plot type. Not to mention the non-plot statements and their options. The volume of information can be overwhelming. This page attempts to identify the high-value statements and options. Familiarize yourself with this content first, and once you've got your head wrapped around this, then you can start poking around in the [online documentation](http://support.sas.com/documentation/cdl/en/grstatproc/67909/HTML/default/viewer.htm#n0yjdd910dh59zn1toodgupaj4v9.htm). 

**Credit**: the below image were copied with permission from the excellent SGF 2015 paper [Graphing Made Easy with SGPLOT and SGPANEL Procedures](http://support.sas.com/resources/papers/proceedings15/2441-2015.pdf).

<a name="High-value-Plot-Statements"/>
## High-value Plot Statements

![scatter](https://github.com/RhoInc/sas-sgplot/blob/master/img/made_easy/scatter.png)
SCATTER X=*variable* Y=*variable* / GROUP=*variable*;

![series](https://github.com/RhoInc/sas-sgplot/blob/master/img/made_easy/series.png)
SERIES X=*variable* Y=*variable* / GROUP=*variable*;

![step](https://github.com/RhoInc/sas-sgplot/blob/master/img/made_easy/step.png)
STEP X=*variable* Y=*variable* / GROUP=*variable*;

<a name="High-value-Plot-Options"/>
## High-value Plot Options

To modify marker and line attributes for non-grouped data, use these options:

![markerattrs](https://github.com/RhoInc/sas-sgplot/blob/master/img/made_easy/markerattrs.png)
MARKERATTRS=(COLOR=*color* SYMBOL=*symbol* SIZE=*size*)

![lineattrs](https://github.com/RhoInc/sas-sgplot/blob/master/img/made_easy/lineattrs.png)
LINEATTRS=(COLOR=*color* PATTERN=*pattern* THICKNESS=*thickness*)

On the other hand, if you wish to group your data:

![modstyle](https://github.com/RhoInc/sas-sgplot/blob/master/img/made_easy/modstyle.png)
GROUP=*variable*

Then use the `%modstyle` macro to change your marker and line attributes. 

%modstyle(markers=*list of shapes*, linestyles=*list of patterns*, colors=*list of colors", *etc.*);

<a name="High-value-Other-Statements"/>
## High-value Other Statements

![axes](https://github.com/RhoInc/sas-sgplot/blob/master/img/made_easy/axes.png)
YAXIS LABEL="text" VALUE=(*values*) TYPE=*type*;

![refline](https://github.com/RhoInc/sas-sgplot/blob/master/img/made_easy/refline.png)
REFLINE *variable*|*value* / AXIS=X|Y;

![keylegend](https://github.com/RhoInc/sas-sgplot/blob/master/img/made_easy/keylegend.png)
KEYLEGEND / NOBORDER TITLE="text" LOCATION=inside|outside POSITION=bottom|bottomleft|...|topright;

**Credit**: the above image were copied with permission from the excellent SGF 2015 paper [Graphing Made Easy with SGPLOT and SGPANEL Procedures](http://support.sas.com/resources/papers/proceedings15/2441-2015.pdf).