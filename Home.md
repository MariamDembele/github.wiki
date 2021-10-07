# Deal with missing values, outliers and duplicates

## Missing values

When the sample contains missing values, unfortunately we cannot work miracles to find them! However, several attitudes are possible.

1. ### Do nothing and work with a Gruyère

For a given variable, if the proportion of missing values is low, then we can forget them and do nothing: we leave the sample intact. We will then work with a data set which will contain "holes", as in a Swiss cheese. : shame: Depending on the statistical treatment you apply, this solution may or may not be acceptable.

2. ### Forget a variable
However, if for this same variable, the proportion of missing values is much too large, it is better to forget it, provided that the variable is not too important for the analysis.

3. ### Forget about individuals

If the variable that contains missing data is crucial in the analysis, then it is better to create a sub-sample and remove from it the individuals for which this variable is missing. For example, if you analyze your bank account statements by looking at the amounts of money you earn / spend, the variable "transaction amount" will be very important. If it happens that the amount of the transaction is unknown for some lines of your statement, then it is better to create a sub-sample and delete all of these lines.

The latter method, however, contains risks. Indeed, you may end up with a number of individuals (a number of rows) too small for your analysis to still make sense. In addition, your sample may no longer be representative of the overall population.

4. ### guess the values

A slightly more adventurous method is to fill in the gaps with values to guess. Of course, these values will not correspond to the actual value, but there are some methods that allow you not to be very wrong. Guessing a missing value is called imputation.

For example, we can replace the missing values of the variable size by the average size of the individuals in this sample.

5. ### Guess from other variables

To replace a given variable, we can look at the other variables around. There are several methods that use this principle.

Other methods are also based on inferring one variable from others. We can cite the Hot-deck methods, or the methods based on linear regressions.

 ## NB: 
Guessing (imputing) values changes your sample because the imputed values are wrong. In particular, your variance or correlation calculations will be skewed. They should therefore be used with a grain of salt, as shown in this document (pages 4 and 5).

A good practice can be to observe the distribution of the variable (or at least its quantiles) before and after the imputation, to see if its shape has not been affected too much.

# Outliers

In a given sample, the size of an individual may be larger compared to other sizes, for example:
Mariam is 3.45 m tall. Don't you find it very big? It is. It is very tall compared to the sizes of other human beings.
so this value is outlier

But be careful, an outlier is not necessarily a false value! Indeed, Mariam may actually be 3.45m tall. Ok, it's hard to imagine, but it is possible.


Ideally, one should check if the outliers are wrong or not. For example, a thermometer that measures temperatures at MALI may read 50 ° C, but it could either be a failure of the temperature sensor or an actual reading.

So what to do with the outliers? If we are sure that the value is wrong (entry error or faulty sensor for example), then we must delete it if it is not possible to know the true value. In other cases, we have the choice between:

* Delete the value.We then end up with a missing value, to which we can impute a value as we have seen previously. Imputation is not mandatory.
* Retain value.

How to choose between these two options? It all depends on the treatments you will apply afterwards. Some methods are said to be "robust" because they are not destabilized by outliers.

## NB:
An outlier can be:

* an outlier: it is a value that is manifestly false

* an atypical value: it is a value which "stands out", but not necessarily false.

# Duplicates

The duplicate (also called "duplicate data") distorts the analyzes: in particular the average size of the sample.

Duplicates must be eliminated. However, there is no precise rule to detect them: only you can detect them, starting from the structure of your data and knowing how it was collected. But sometimes it will be impossible.

An example: if your sample contains an “identifier” variable, then it is easy to detect duplicates. These are the ones who will have the same identifier.









