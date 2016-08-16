**Credit**: the below image were copied with permission from the excellent SGF 2015 paper [Graphing Made Easy with SGPLOT and SGPANEL Procedures](http://support.sas.com/resources/papers/proceedings15/2441-2015.pdf).

## Contents

1. <a href="#High-value-Plot-Statements">High-value Plot Statements</a>
1. <a href="#High-value-Plot-Options">High-value Plot Options</a>
1. <a href="#High-value-Other-Statements">High-value Other Statements</a>

<a name="#High-value-Plot-Statements"/>
## High-value Plot Statements

![scatter](https://github.com/RhoInc/sas-sgplot/blob/master/img/made_easy/scatter.png)
SCATTER X=*variable* Y=*variable* / GROUP=*variable*;

![series](https://github.com/RhoInc/sas-sgplot/blob/master/img/made_easy/series.png)
SERIES X=*variable* Y=*variable* / GROUP=*variable*;

![step](https://github.com/RhoInc/sas-sgplot/blob/master/img/made_easy/step.png)
STEP X=*variable* Y=*variable* / GROUP=*variable*;

<a name="#High-value-Plot-Options"/>
## High-value Plot Options

![markerattrs](https://github.com/RhoInc/sas-sgplot/blob/master/img/made_easy/markerattrs.png)
MARKERATTRS=(COLOR=*color* SYMBOL=*symbol* SIZE=*size*)

![lineattrs](https://github.com/RhoInc/sas-sgplot/blob/master/img/made_easy/lineattrs.png)
LINEATTRS=(COLOR=*color* PATTERN=*pattern* THICKNESS=*thickness*)

![modstyle](https://github.com/RhoInc/sas-sgplot/blob/master/img/made_easy/modstyle.png)
GROUP=*variable*

%modstyle(markers=*list of shapes*, linestyles=*list of patterns*, colors=*list of colors", *etc.*);

<a name="#High-value-Other-Statements"/>
## High-value Other Statements

![axes](https://github.com/RhoInc/sas-sgplot/blob/master/img/made_easy/axes.png)
YAXIS LABEL="text" VALUE=(*values*) TYPE=*type*;

![refline](https://github.com/RhoInc/sas-sgplot/blob/master/img/made_easy/refline.png)
REFLINE *variable*|*value* / AXIS=X|Y;

![keylegend](https://github.com/RhoInc/sas-sgplot/blob/master/img/made_easy/keylegend.png)
KEYLEGEND / NOBORDER TITLE="text" LOCATION=inside|outside POSITION=bottom|bottomleft|...|topright;

**Credit**: the above image were copied with permission from the excellent SGF 2015 paper [Graphing Made Easy with SGPLOT and SGPANEL Procedures](http://support.sas.com/resources/papers/proceedings15/2441-2015.pdf).