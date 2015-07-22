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

Analysis
========

- Allow transformations for each column to be set (maybe this should happen on the analysis tab)