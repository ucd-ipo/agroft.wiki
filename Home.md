The main headings are tabs on the top bar.

# Tab 1: Load Data

This tab has a file loader button and a button for selecting sample data.

- Load any properly formatted csv file or load one of four datasets from
  agricolae.
- Display the data as a segmented table.
- Only continuous variables and factors are supported.
- Data with missing values is not supported.
- Show the code used to load the data.

## Types of Data

These are the types of data we will support for analyses:

1. A continuous independent variable and a continuous dependent variable.
   (single variate linear regression)
2. A continuous independent variable + one dependent factor variable from a
   completely randomized experiment design (CRD).
   [example](http://www.r-tutor.com/elementary-statistics/analysis-variance/completely-randomized-design)
3. A continuous independent variable + two dependent factor variables from a
   completely randomized experiment design (CRD).
   [example](http://www.unh.edu/halelab/BIOL933/lectures/lect_13_reading.pdf)
4. A continuous independent variable + one dependent "treatment" factor
   variable + one dependent factor block variable from a randomized complete
   block design (RCBD).
   [example](http://www.r-tutor.com/elementary-statistics/analysis-variance/randomized-block-design)
5. A continuous independent variable + two dependent "treatment" factor
   variables + one dependent factor block variable from a randomized complete
   block design (RCBD).
   [example](http://www.unh.edu/halelab/BIOL933/lectures/lect_13_reading.pdf)
6. A continuous independent variable + two "treatment" factor variables + one
   plot rep factor variable from a split plot completely randomized design.
   [example](http://www.unh.edu/halelab/BIOL933/labs/lab9.pdf)
7. A continuous independent variable + two "treatment" factor variables + one
   block factor variable from a split plot randomized complete block design.
   [example](http://www.unh.edu/halelab/BIOL933/labs/lab9.pdf)
8. (MIXED EFFECT MODEL) A continuous independent variable + one dependent
   factor variable + one factor block + one RANDOM factor variable (e.g.
   location or year) (RCBD for mixed-effects ANOVA) [concept
   example](http://www.unh.edu/halelab/BIOL933/lectures/lect_15.pdf)
9. (MIXED EFFECT MODEL) A continuous independent variable + one dependent
   factor variable + one factor block + two RANDOM factor variable (e.g.
   location and year) (RCBD for mixed-effects ANOVA) [concept
   example](http://www.unh.edu/halelab/BIOL933/lectures/lect_15.pdf)

## Example Code

Custom data:

```r
my_data <- read.csv('path/to/data.csv')
```

Sample data:

```r
library(agricolae)  # load "agricolae" package for the sample data
data("plots")  # either plots, corn, cotton, etc
my_data <- plots
```
# Tab 2: Analysis

Each sub-heading here represents a section in the side panel.

## Side Panel Step 1: Experiment Design

The user will select from a drop down the type of experiment design they used:

1. Continuous variables (Linear Regression, `LR`)
2. One Treatment Completely Randomized Design (`CRD1`)
3. Two Treatment Completely Randomized Design (`CRD2`)
4. One Treatment Randomized Complete Block Design (`RCBD1`)
5. Two Treatment Randomized Complete Block Design (`RCBD2`)
6. Two Treatment Split Plot Completely Randomized Design (`SPCRD2`)
7. Two Treatment Split Plot Randomized Complete Block Design (`SPRCBD2`)
8. One Treatment Randomized Complete Block Design with One Random Effect (`RCBDM1`)
9. One Treatment Randomized Complete Block Design with Two Random Effects (`RCBDM2`)

## Side Panel Step 2: Select the dependent variable

This is the same for all data types, i.e. the user selects a single dependent
variable. A list of all the variables available in `my.data` are shown and the
user selects one. This variable should always be continuous but there will be
not check that it is, the correct choice is up to the user.

## Side Panel Step 3: Select the independent variable(s)

### LR

The user can select any one of the remaining columns in the data set from a
list. This column should be a continuous variable and there is no check for
this.

This will create a base formula like:

```r
Y ~ X
```

### CRD1

The user can select one variable from the remaining columns for the treatment.
This should be a factor (it will be coerced into one).

This will create a base formula like:

```r
Y ~ X
```

### CRD2

The user can select two variable from the remaining columns for the treatment.
These should both be factors (they will be coerced into factors).

This will create a base formula like:

```r
Y ~ X + Z + X:Z
```

### RCBD1

The user can select one variable from the remaining columns for the treatment
and select one variable for the block. Both should be factors (they will be
coerced into factors if not).

This will create a base formula like:

```r
Y ~ X + BLK
```

### RCBD2

The user can select two variables from the remaining columns for the treatments
and select one variable for the block. All should be factors (they will be
coerced into factors if not).

This will create a base formula like:

```r
Y ~ X + Z + X:Z + BLK
```

### SPCRD2

There are three drop downs for variable selection: main plot treatment (A), sub
plot treatment (B), and replication (R). Each of these variables will be
coerced into factors.

This will create a base formula like:

```r
Y ~ A + B + A:B + Error(A:R)
```

### SPRCBD2

There are three drop downs for factor variable selection: main plot treatment
(X), sub plot treatment (Z), block (BLK). Each of these variables will be
coerced into factors.

This will create a base formula like:

```r
Y ~ X + Z + X:Z + BLK + Error(X:BLK)
```

### RCBDM1

The user can select one variable from the remaining columns for the treatment,
select one variable for the block and one variable as a random effect. All
should be factors (they will be coerced into factors if not).

```r
Y ~ X + Z + (1|W/BLK)
```

### RCBDM2

The user can select two variables from the remaining columns for the
treatments, select one variable for the block and one variable as a random
effect. All should be factors (they will be coerced into factors if not).

This will create a base formula like:

```r
Y ~ X + Z + X:Z + BLK + (1|V/W/BLK)
```

**TODO : Make sure this formula is correct.**

## Side Panel Step 4: Transformations

This will allow the user to apply transformations to the dependent variable in
the model. There will be a drop down to select between None, log10, sqrt, and
power. This will effectively add a new column to `my.data` with one of the
three transformations and adjust the formula's used in the analysis to:

```r
y.pow ~ ...
```

or

```r
y.log10 ~ ...
```

or

```r
y.sqrt ~ ...
```

For sqrt and log the transformation is simply:

```r
my.data$y.log10 <- log10(my.data$y)
```

and:

```r
my.data$y.sqrt <- sqrt(my.data$y)
```

For the power transformation, an exponent is automatically computed with the
following code:

```r
# For one independent variable.
mean.data <- aggregate(Y ~ A, data = my.data, function(x)
                       c(logmean=log10(mean(x)), logvar=log10(var(x))))
# For two independent variables.
mean.data <- aggregate(Y ~ A + B, data = my.data, function(x)
                       c(logmean=log10(mean(x)), logvar=log10(var(x))))
power.fit <- lm(logvar ~ logmean, data = as.data.frame(mean.data$Y))
power <- 1 - summary(power.fit)$coefficients[2, 1] / 2
my.data$Y.pow <- my.data$Y^power
```

## Side Panel Step 5: Run Analysis

The user presses the "Run Analysis" button which then displays the code needed
to run the analyses and the assumptions tests. The results from running the
analyses code will be displayed in the main window, i.e. text results
interspersed with graphs.

### LR

The linear regression will find the model fit, show the fit summary, show the
results of the Shapiro-Wilks test, and make three plots: fitted vs residuals,
Q-Q, and scatter plot with best fit line.

The code produced follows this form:

```r
fit <- lm(formula = Y ~ X, data = my.data)
summary(fit)
shapiro.test(residuals(fit))
plot(fit, c(1, 2))
plot(formula = Y ~ X, data = my.data)
abline(fit)
```

### CRD1

The CRD analyses will run a one-way ANOVA, show the ANOVA table, show the
results of two assumptions tests (Shapiro-Wilk, Levene) and plots a box plot
showing the effect of the levels of the independent variable on the dependent
variable.

The code produced follows this form:

```r
fit <- aov(formula = Y ~ X, data = my.data)
summary(fit)
boxplot(Y ~ X, data = my.data, main = "Effect of X on Y",
        xlab = "X", ylab = "Y")
plot(fit, which = c(1, 2))
shapiro.test(residuals(fit))
library('car')
leveneTest(Y ~ X, data = my.data)
```

### CRD2

The CRD analyses will run a two-way ANOVA, show the ANOVA table, show the
results of three assumptions tests (Shapiro-Wilk, Levene, Tukey) and plots a
box plot showing the effect of the levels of the independent variables on the
dependent variable along with interaction plots.

The code produced follows this form:

```r
fit <- aov(formula = Y ~ X + Z + X:Z, data = my.data)
summary(fit)
boxplot(Y ~ X, data = my.data, main = "Effect of X on Y",
        xlab = "X", ylab = "Y")
boxplot(Y ~ Z, data = my.data, main = "Effect of Z on Y",
        xlab = "Z", ylab = "Y")
plot(fit, which = c(1, 2))
shapiro.test(residuals(fit))
library('car')
leveneTest(Y ~ X, data = my.data)
leveneTest(Y ~ Z, data = my.data)
my.data$YP.SQ <- predict(fit)^2
tukey.one.df.fit <- lm(formula = Y ~ X + Z + X:Z + YP.SQ,
                         data = my.data)
summary(tukey.one.df.fit)
library('HH')
intxplot(Y ~ X, groups = Z, data = my.data, se = TRUE,
         ylim = range(my.data$Y), offset.scale = 500)
intxplot(Y ~ Z, groups = X, data = my.data, se = TRUE,
         ylim = range(my.data$Y), offset.scale = 500)
```

### RCBD1

A one-way ANOVA is fit to the RCBD data and three assumptions tests are run
(Shapiro-Wilk, Levene, Tukey). The ANOVA table is shown for the fit and three
plots are produced: fitted vs residuals, Q-Q, box plot showing the effect of
the levels on the dependent variables.

```r
fit <- aov(formula = Y ~ X + BLK, data = my.data)
summary(fit)
plot(fit, which = c(1, 2))
boxplot(Y ~ X, data = my.data, main = "Effect of X on Y",
        xlab = "X", ylab = "Y")
shapiro.test(residuals(fit))
library('car')
leveneTest(Y ~ X, data = my.data)
my.data$YP.SQ <- predict(fit)^2
tukey.one.dof.mod <- lm(formula = Y ~ X + BLK + YP.SQ, data = my.data)
summary(tukey.one.dof.mod)
```

### RCBD2

A three-way ANOVA is fit to the RCBD data and three assumptions tests are run
(Shapiro-Wilk, Levene, Tukey). The ANOVA table is shown for the fit and six
plots are produced: fitted vs residuals, Q-Q, box plots showing the effect of
the levels on the dependent variables, and two interaction plots.

```r
fit <- aov(formula = Y ~ BLK + X + Z + X:Z, data = my.data)
summary(fit)
boxplot(Y ~ X, data = my.data, main = "Effect of X on Y",
        xlab = "X", ylab = "Y")
boxplot(Y ~ Z, data = my.data, main = "Effect of Z on Y",
        xlab = "Z", ylab = "Y")
plot(fit, which = c(1, 2))
shapiro.test(residuals(fit))
library('car')
leveneTest(Y ~ X, data = my.data)
leveneTest(Y ~ Z, data = my.data)
my.data$YP.SQ <- predict(fit)^2
tukey.one.df.fit <- lm(formula = Y ~ BLK + X + Z + X:Z + YP.SQ,
                         data = my.data)
summary(tukey.one.df.fit)
library('HH')
intxplot(Y ~ X, groups = Z, data = my.data, se = TRUE,
         ylim = range(my.data$Y), offset.scale = 500)
intxplot(Y ~ Z, groups = X, data = my.data, se = TRUE,
         ylim = range(my.data$Y), offset.scale = 500)
```

### SPCRD2

The Split Plot CRD analyses will run a two-way ANOVA, show the ANOVA table,
show the results of three assumptions tests (Shapiro-Wilk, Levene, Tukey) and
plots the residauls vs fitted, Q-Q, and two interaction plots.

```r
fit <- aov(formula = A + B + A:B + Error(A:R), data = my.data)
summary(fit)
fit.no.error <- aov(formula = A + B + A:B, data = my.data)
plot(fit.no.error, which = c(1, 2))
library('car')
leveneTest(Y ~ A, data = my.data)
leveneTest(Y ~ B, data = my.data)
my.data$YP.SQ <- predict(fit.no.error)^2
tukey.one.df.fit <- lm(formula = A + B + A:B + YP.SQ, data = my.data)
summary(tukey.one.df.fit)
library('HH')
intxplot(Y ~ A, groups = B, data = my.data, se = TRUE,
         ylim = range(my.data$Y), offset.scale = 500)
intxplot(Y ~ B, groups = A, data = my.data, se = TRUE,
         ylim = range(my.data$Y), offset.scale = 500)
```

### SPRCBD2

A three-way ANOVA is fit to the RCBD data and three assumptions tests are run
(Shapiro-Wilk, Levene, Tukey). The ANOVA table is shown for the fit and six
plots are produced: fitted vs residuals, Q-Q, box plots showing the effect of
the levels on the dependent variables, and two interaction plots.

```r
fit <- aov(formula = BLK + A + B + A:B + Error(A:BLK), data = my.data)
summary(fit)
fit.no.error <- aov(formula = BLK + A + B + A:B, data = my.data)
plot(fit.no.error, which = c(1, 2))
library('car')
leveneTest(Y ~ A, data = my.data)
leveneTest(Y ~ B, data = my.data)
my.data$YP.SQ <- predict(fit.no.error)^2
tukey.one.df.fit <- lm(formula = BLK + A + B + A:B + YP.SQ, data = my.data)
summary(tukey.one.df.fit)
library('HH')
intxplot(Y ~ A, groups = B, data = my.data, se = TRUE,
         ylim = range(my.data$Y), offset.scale = 500)
intxplot(Y ~ B, groups = A, data = my.data, se = TRUE,
         ylim = range(my.data$Y), offset.scale = 500)
```

### RCBDM1

**TODO : Waiting on the complete example.**

### RCBDM2

**TODO : Waiting on the complete example.**

# Tab 3: Post Hoc Analysis

The post hoc analyses allows the user to run Least Significant Difference tests
on any significant dependent variables to determine if the levels are
significant with respect to each other. Whether or not LSD tests are run for
different variables or different interactions of variables depends on these
things:

1. If there are one or two independent variables.
2. If there are two variables, whether the interaction is significant.
3. If all or some of the independent variables are significant.
4. If it is a split plot design or not.

This pseudo-code shows what needs to happen to decide how to run the LSD tests:

```
if LR
  do not run LSD test
  do not make LSD car chart
else if CRD1 or RCBD1
  if independent variable is significant
    run LSD test
    make LSD bar chart
  else
    do not run LSD test
    do not make LSD car chart
else if CRD2 or RCBD2
  if interaction is significant
    if all independent variables are significant
      run single LSD test with both variables
      make single LSD bar chart
    else one independent variable is significant
      run LSD test on the single significant variable
      make single LSD bar chart
    else
      do not run LSD test
      do not make LSD car chart
  else interaction is not significant
      TODO : What happens here?
else if SPCRD2 or SPRCBD2
  if interaction is significant
    if mainplot is significant
      LSD of main plot
    else if subplot is significant
      LSD of subplot
    else
      do not do LSD
  else interaction is not significant
    for level in main plot
      if subplot treatment is significant
        LSD of subset of data
      else
        do not do LSD
    for level in split plot
      if mainplot treatment is significant
        LSD of subset of data
      else
        do not do LSD
    TODO : Compare between subplot levels across  main plot levels
else if RCBDM1 or RCBDM2
  TODO : TBD
```

**NOTE : We could force the user to make these decisions instead of the app.
This would mean that th euser selects either specific variables to run LSD on
or pairs of variables.**

For any LSD results a bar graph should be created showing the results
graphically. The code for a bar graph from a single variable LSD results looks
like:

```r
library('agricolae')
lsd.results <- LSD.Test(fit, X)
library('Rmisc')
summary.stats <- summarySE(data = my.data, Y, groupvars = X)
merged.table <- merge(summary.stats, lsd.results$groups,
                      by.x = X, by.y = trt)
library('ggplot2')
ggplot(merged.table, aes(x = X, y = means)) +
  geom_bar(stat = "identity", fill = "gray50", colour = "black", width = 0.7) +
  geom_errorbar(aes(ymax = means + se, ymin = means - se), width = 0.0,
                size = 0.5, color = "black") +
  geom_text(aes(label = M, y = means + se / 1.8, vjust = -2.5), size = 6) +
  labs(x = "X", y = "Y") +
  )
```

and from one with two variables:

```r
library('agricolae')
lsd.results <- LSD.test(model, c('X', 'Z'), console = TRUE)
library('Rmisc')
summary.stats <- summarySE(data = my.data, "Y",
                           groupvars = c("X", "Z"))
summary.stats$trt <- apply(summary.stats[ , c("X", "Z")], 1, paste,
                           collapse = ":")
merged.table <- merge(summary.stats, lsd.results$groups, by = 'trt')
library('ggplot2')
ggplot(merged.table, aes(x = trt, y = means, ymax = 1.5)) +
  geom_bar(stat = "identity", fill = "gray50", colour = "black", width = 0.7) +
  geom_errorbar(aes(ymax = means + se, ymin = means - se), width = 0.0,
                size = 0.5, color = "black") +
  geom_text(aes(label = M, y = means + se / 1.8, vjust = -2.5), size = 6) +
  labs(x = "X:Z", y = "Y") +
  )
```

**NOTE : This ggplot code should be switched out for some "simpler" basic R
code if it will be shown to the user.**

# Tab 4: Downloads

1. A button to download a pdf report that includes R code and graphs.
2. A button to download an R script that will execute the analyses created by
   the GUI.

# Tab 5: Help

Help text for all the functionality.

# Tab 6: About

Image and link to USAID plus a disclaimer.
