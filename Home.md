Load Data
=========
- Load any properly formatted csv file or load one of four datasets from agricolae
- Display the data as a segmented table
- Only continuous variables and factors are supported.
- Show the code used to load the data

Types of Data
-------------

1. A pair of continuous variables. (single variate linear regression)
2. A continuous independent variable + any number of factor variables. (general ANOVA, includes t-test)
3. A continuous independent variable + one factor variable that has been randomized (CRD for ANOVA) [example](http://www.r-tutor.com/elementary-statistics/analysis-variance/completely-randomized-design)
4. A continuous independent variable + one factor variable + one factor block variable (RCBD for ANOVA) [example](http://www.r-tutor.com/elementary-statistics/analysis-variance/randomized-block-design)
5. A continuous independent variable + two factor variables and + one factor plot variable (Split Plot CRD)
6. A continuous independent variable + two factor variables + on factor plot variable + one factor block variable (Split Plot RCBD)

Example Code
------------
Custom data:
```r
my_data <- read.csv('path/to/data.csv')
```

```r
library(agricolae)  # load "agricolae" package for the sample data
data("plots")  # plots, corn, cotton, etc
my_data <- plots
```

Analysis
========

Step 1: Experiment Design
-------------------------
1. Generic data
2. CRD
3. RCBD
4. Split Plot CRD
5. Split Plot RCBD

Step 2: Analysis Type
----------------------

If #1 is selected in Step 1, the user can select either "linear regression" or "ANOVA". If #2-5 is selected in step 1, then ANOVA is automatically selected and the user can't change it.

Step 3: Select the dependent variable
-------------------------------------

This is the same for all data types. A list of all the variables available in the data set are shown and the user selects one. This variable should always be continuous.

Step 4: Select the independent variable(s)
------------------------------------------

Linear Regression


- Allow transformations for each column to be set (maybe this should happen on the analysis tab)