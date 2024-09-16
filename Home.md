## Contents

* [Context](https://github.com/ARS-toscana/GenerateTDDataset/wiki#context)
* [Purpose](https://github.com/ARS-toscana/GenerateTDDataset/wiki#purpose)
* [Structure of input data](https://github.com/ARS-toscana/GenerateTDDataset/wiki#structure-of-input-data)
* [Structure of output](https://github.com/ARS-toscana/GenerateTDDataset/wiki#structure-of-output)
* [More details](https://github.com/ARS-toscana/GenerateTDDataset/wiki#more-details)
* [Arguments of the function](https://github.com/ARS-toscana/GenerateTDDataset/wiki#more-details)
* [Examples](https://github.com/ARS-toscana/GenerateTDDataset/wiki#examples)


## Context

Time-dependent variables, in brief, TD variables, are variables storing a state of the unit of observation whose value may change across time. An example may be the address, or the history of covid infections, or ageband.

The concepts of TD variables and TD dataset are described in detail in the page [Datasets of TD variables](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki/Datasets-of-TD-variables). In short, a TD dataset has the following format

|person_id|start_date|end_date|value_of_address|value_of_date_last_vaccination|value_of_number_of_medicines|
|----------|----------|----------|----------|----------|----------|
|P01|1|15|Berlin|15Jan2012|4|
|P01|16|27|Berlin|23Oct2022|4|
|P01|28|720|Rome|23Oct2022|4|
|P01|721|760|Rome|23Oct2022|5|

In this example, P01 is a unique unit of observation (UoO: in this case, person_id), and in the dataset there are 3 TD variables of format character (address), date (last vaccination) and integer (number_of_medicines). The periods of validity of each variable are the intevals of time between start_date and end_date: this means that between day 1 and day 15 P01 lives in Berlin, their most recent vaccination was in 15 January 2012, and their number of medicines was 4. In a TD dataset periods of validity of the same unit of observation cannot overlap, because this would open room for ambiguity in the value of the variables during the overlapping periods. As an option, the dataset may also have time-independent (TI) variables, that is, variables that have the same content across all the record sof the same UoO

TD datasets are used for many purposes when conducting observational studies using databases, for example using the [ConcePTION pipeline](https://github.com/IMI-ConcePTION/ConceptionTools/wiki): this is the format of input datasets for many functions developed in that pipeline, including [CountPersonTime](https://github.com/IMI-ConcePTION/CountPersonTime) and [GenerateMatchedDataset](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki).

If a second TD dataset is available on the same units of observations, merging the two datasets is non-trivial: they cannot be simply bound, because the periods of validity of the TD variables of the second dataset may overlap the periods of validity of the first dataset, and periods observed in one dataset may not be observed in the other. This function supports the management of this situation.

## Purpose

GenerateTDDataset takes as input two TD datasets and generates a third TD dataset where all the variables are listed with updated, non-overlapping periods of validity. If the periods of observations of the two datasets are different, i.e., the period from the start of the first validity period to the end of the last validity period are not the same, and/or there are different gaps between those dates, the function provides options to assign the value of the TD variables during the unobserved periods.

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateTDDataset/wiki#contents)

## Structure of input data

The input is a pair TD data.table objects, each having 
- a unique variable storing the unit of observation (UoO), 
- two variables storing the start and end of validity period (can be of format integer, Date or IDate, and must be the same across the two datasets); 
- a list of TD variables; supported formats are: integer, numeric, character, factor, Date, IDate, and logical 
- as an option, the dataset may have other variables as well, but is so, they must have the same value across all the records with the same UoO, that is, they must be TI variables

Note that the intervals of validity periods cannot overlap, but they may have 'holes', that is, there may be internal periods of time when the TD variables are unobserved. Moreover, the list of TD variables of the first dataset cannot have names in common with the list of TD variables of the second dataset. 
 
[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateTDDataset/wiki#contents)

## Structure of output

The output is a data.table object having

- a unique variable storing the unit of observation, the name is the same as in the first input dataset
- two variables storing the start and end of validity period, the name are the same as in the first input dataset
- a list of TD variables, which is the union of the two lists in the input datasets
- if the input datasets had TI variables, they are also included in the output
- as an option, the output may also have 6 auxiliary variables calculated by the function (<i>i</i> is 1 or 2): 
   - observed_<i>i</i> (binary): stores whether the value of variables originating from the <i>i</i>-th input dataset were observed or not in the records' period
   - first_day_observed_<i>i</i> and last_day_observed_<i>i</i>: this stores the start of the first period of validity and the end of the last period of validity of the UoO in the <i>i</i>-th input dataset.

The user, indeed, may decide to retain in the output datasets also periods of time when one of the two dataset is not observed. The option <i>keep_observed_by</i> determines which records are retained in the output datasets: with option <i>both</i> only periods of times that are valid for both datasets are retained, but with other options unobserved periods may be included in the output. The auxiliary variables can be used during postprocessing if to decide which values must be assigned to the TD variables during the periods when they were not observed in their original input dataset, if any. The function offers some options to assign such values during the execution, but, by default, variables are left NA during unobserved periods. In the following section the options are described in morer detail.

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateTDDataset/wiki#contents)

## More details

...

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateTDDataset/wiki#contents)

## Arguments of the function


```
output <- GenerateTDDataset(datasets,
                              UoO_vars, 
                              start_d_vars,
                              end_d_vars,
                              TD_variables,
                              keep_periods_observed_by = "either",
                              keep_UoOs_observed_by = "either",
                              keep_auxiliary_variables = F,
                              default_value_for_unobserved = list(),
                              baseline_value = list(),
                              TD_variables_with_definite_value = c()
                    ) 
```

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateTDDataset/wiki#contents)

<b>Arguments describing the input</b>

<i>datasets</i>

Pair of data.table objects entering the function

<i>UoO_vars</i>

Pair of variable names: variable in either dataset where the identifier of the unit of observation is stored

<i>start_d_vars</i>

Pair of variable names: variables in either dataset where the start of validity of the record is stored

<i>end_d_vars</i>

Pair of variable names: variable in either dataset where the end of validity of the record is stored

<i>TD_variables</i>

Pair of lists of variable names: groups of time-dependent variables in either dataset

<b>Arguments describing the options for the output</b>

<i>keep_periods_observed_by (default: 'either')</i>

This character argument has the following admitted values

- either: it means that all periods observed in at least one of the input datasets are retained (default)
- first: it means that all periods observed in the first input dataset are retained, irrespective of whether they are observed in the second
- second: it means that all periods observed in the second input dataset are retained, irrespective of whether they are observed in the first
- both: it means only periods observed in both input datasets are retained
- none: it means also periods unobserved by either input datasets are retained (for example, if there is a period that is a gap in both datasets, with this option it is retained)

<i>keep_UoO_observed_by</i> 

This character argument has the following admitted values 
- either: it means that all UoOs observed in at least one of the input datasets are retained (default) 
- first: it means that all UoOs observed in the first input dataset are retained, irrespective of whether they are observed in the second 
- second: it means that all UoOs observed in the second input dataset are retained, irrespective of whether they are observed in the first 
- both: it means only UoOs observed in both input datasets are retained 

<i>keep_auxiliary_variables (default: F)</i>

Boolean. Determines whether 6 auxiliary variables calculated by the function are included in the output dataset

<i>default_value_for_unobserved</i>

This list of lists has as arguments elements of the argument TD_variables. The element of the list corresponding to a TD variable must be of the same type as the variable, and contains the default value for that TD variable during unobserved periods. See [Example 3](https://github.com/ARS-toscana/GenerateTDDataset/wiki#example-3) below for an example of a function call with this argument.

<i>baseline_value</i>

This list of lists has as arguments elements of the argument TD_variables. The element of the list corresponding to a TD variable must be of the same type as the variable, and contains the baseline value for that TD variable. See [Example 3](https://github.com/ARS-toscana/GenerateTDDataset/wiki#example-3) below for an example of a function call with this argument.

<i>TD_variables_with_definite_value</i>

This list contains elements of the argument TD_variables. The TD variables listed here extend the last observed value to the future until a new observed value is encountered

<i>TD_variables_with_definite_value_until_unobserved</i>

This is the list of variables that extend the last observed value to the future, until either there is a new observed value, or the UoO becomes unobserved by the input dataset in which the variable is observed: the difference with TD_variables_with_definite_value are that, on the one hand, missing values in observed periods are also replaced, but on the other, unobserved periods are not replaced. if a variable is listed here, then it cannot have a value in default_value_for_unobserved nor in TD_variables_with_definite_value. note that missing values in observed periods are considered observed values and are never replaced

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateTDDataset/wiki#contents)

## Examples
Examples are available [at this link](https://github.com/ARS-toscana/GenerateTDDataset/tree/main/Examples). Clone the repository on your comuter to run them. Below are the explanations of each example.

### Example 1

Example 1 is available [at this link](https://github.com/ARS-toscana/GenerateTDDataset/tree/main/Examples/Example%201). In this Example 1, the GenerateTDDataset function is used to merge a cohort dataset with individual periods (cohort) and a variable dataset containing varying values over time. The functionalities displayed in this example include handling incomplete periods, filling missing values with NA, merging datasets based on unique identifiers, specifying time-dependent variables, and retaining auxiliary variables in the output dataset.

Cohort Dataset (cohort.csv):

| person_id | study_entry | study_exit | in_study |
|-----------|-------------|------------|----------|
| P01       | 1           | 500        | 1        |
| P02       | 1           | 500        | 1        |
| P03       | 1           | 500        | 1        |

Variable Dataset (variable.csv):

| person_id | st_d | end_d | var |
|-----------|------|-------|-----|
| P02       | 10   | 300   | A   |
| P03       | 200  | 300   | B   |
| P03       | 400  | 500   |     |

Function Call

```
outputTD <- GenerateTDDataset(datasets = list(cohort, vardataset),
                              UoO_vars = c("person_id", "person_id"),
                              start_d_vars = c("study_entry", "st_d"),
                              end_d_vars = c("study_exit", "end_d"),
                              TD_variables = list(list("in_study"), list("var")),
                              keep_auxiliary_variables = TRUE
                              )

```

Output Dataset (output.csv):


| person_id | study_entry | study_exit | in_study | var | observed_1 | st_d | observed_2 | first_day_observed_1 | last_day_observed_1 | first_day_observed_2 | last_day_observed_2 |
|-----------|-------------|------------|----------|-----|------------|------|------------|----------------------|---------------------|----------------------|---------------------|
| P01       | 1           | 500        | 1        |     | 1          |      | 0          | 1                    | 500                 |                      |                     |
| P02       | 1           | 9          | 1        |     | 1          |      | 0          | 1                    | 500                 | 10                   | 300                 |
| P02       | 10          | 300        | 1        | A   | 1          | 10   | 1          | 1                    | 500                 | 10                   | 300                 |
| P02       | 301         | 500        | 1        |     | 1          | 301  | 0          | 1                    | 500                 | 10                   | 300                 |
| P03       | 1           | 199        | 1        |     | 1          |      | 0          | 1                    | 500                 | 200                  | 500                 |
| P03       | 200         | 399        | 1        | B   | 1          | 200  | 1          | 1                    | 500                 | 200                  | 500                 |
| P03       | 400         | 500        | 1        |     | 1          | 400  | 1          | 1                    | 500                 | 200                  | 500                 |

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateTDDataset/wiki#contents)

### Example 2

[Example 2](https://github.com/ARS-toscana/GenerateTDDataset/tree/main/Examples/Example%202) showcases a slightly more complex scenario where a cohort dataset with additional variables is merged with another dataset containing partially unobserved variables. The functionalities demonstrated in this example include dealing with missing values in variables, handling completely missing unique identifiers, retaining auxiliary variables, specifying time-dependent variables, and managing unobserved periods for variables in the output dataset.

Cohort and Variables Dataset (cohort_and_vars.csv):

| person_id | study_entry | study_exit | st_d | end_d | in_study | city         |
|-----------|-------------|------------|------|-------|----------|--------------|
| P01       | 1           | 500        | 1    | 200   | 1        | Rome         |
| P01       | 1           | 500        | 201  | 300   | 1        | Nairobi      |
| P01       | 1           | 500        | 301  | 500   | 1        | Vancouver    |
| P02       | 1           | 500        | 1    | 150   | 1        | Sidney       |
| P02       | 1           | 500        | 151  | 500   | 1        | Rio de Janeiro |
| P03       | 1           | 500        | 1    | 500   | 1        | Shanghai     |
| P04       | 1           | 500        | 1    | 500   | 1        | Lahore       |

Other Variables Dataset (other_vars.csv):

| person_id | st_d | end_d | diabetes | most_recent_vaccine | use_of_aspirin |
|-----------|------|-------|----------|---------------------|----------------|
| P01       | 10   | 200   | 1        |                     | 1              |
| P01       | 201  | 250   | 1        | 201                 | 0              |
| P02       | 200  | 500   | 1        |                     | 1              |
| P03       | 400  | 500   |          | 400                 | 1              |

Function Call

```
outputTD <- GenerateTDDataset(datasets = list(cohort_and_vars, other_vars),
                              UoO_vars = c("person_id", "person_id"),
                              start_d_vars = c("st_d", "st_d"),
                              end_d_vars = c("end_d", " end_d"),
                              TD_variables = list(list("in_study", "city"), list("diabetes", "most_recent_vaccine", "use_of_aspirin")),
                              keep_auxiliary_variables = TRUE,
                              keep_periods_observed_by = "none",
                              keep_UoOs_observed_by = "first"
                              #,
                              )
```

Output (output.csv):


| person_id | study_entry | study_exit | st_d | end_d | in_study | city         | diabetes | most_recent_vaccine | use_of_aspirin | observed_1 | observed_2 | first_day_observed_1 | last_day_observed_1 | first_day_observed_2 | last_day_observed_2 |
|-----------|-------------|------------|------|-------|----------|--------------|---------|---------------------|----------------|------------|------------|----------------------|---------------------|----------------------|---------------------|
| P01       | 1           | 500        | 1    | 9     | 1        | Rome         |         |                     | 1              | 1          | 0          | 1                    | 500                 | 10                   | 250                 |
| P01       | 1           | 500        | 10   | 200   | 1        | Rome         | 1       |                     | 1              | 1          | 1          | 1                    | 500                 | 10                   | 250                 |
| P01       | 1           | 500        | 201  | 250   | 1        | Nairobi      | 1       | 201                 | 0              | 1          | 1          | 1                    | 500                 | 10                   | 250                 |
| P01       | 1           | 500        | 251  | 300   | 1        | Nairobi      |         |                     | 1              | 1          | 0          | 1                    | 500                 | 10                   | 250                 |
| P01       | 1           | 500        | 301  | 500   | 1        | Vancouver    |         |                     | 1              | 1          | 0          | 1                    | 500                 | 10                   | 250                 |
| P02       | 1           | 500        | 1    | 150   | 1        | Sidney       |         |                     | 1              | 1          | 0          | 1                    | 500                 | 200                  | 500                 |
| P02       | 1           | 500        | 151  | 199   | 1        | Rio de Janeiro |         |                     | 1              | 1          | 0          | 1                    | 500                 | 200                  | 500                 |
| P02       | 1           | 500        | 200  | 500   | 1        | Rio de Janeiro | 1       |                     | 1              | 1          | 1          | 1                    | 500                 | 200                  | 500                 |
| P03       | 1           | 500        | 1    | 399   | 1        | Shanghai     |         |                     | 1              | 1          | 0          | 1                    | 500                 | 400                  | 500                 |
| P03       | 1           | 500        | 400  | 500   | 1        | Shanghai     |         | 400                 | 1              | 1          | 0          | 1                    | 500                 | 400                  | 500                 |
| P04       | 1           | 500        | 1    | 500   | 1        | Lahore       |         |                     | 1              | 1          | 0          | 1                    | 500                 |                      |                     |


[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateTDDataset/wiki#contents)

### Example 3

In [Example 3](https://github.com/ARS-toscana/GenerateTDDataset/tree/main/Examples/Example%203) we revisit the scenario similar to Example 2 but with different assumptions regarding the handling of unobserved periods for the variables in the second dataset. The assumptions include diabetes being assumed chronic with a baseline value, most_recent_vaccine assumed observed when administered, and periods of use_of_aspirin assumed observed with an assumption of 0 for unobserved periods. This example displays the functionality of assigning baseline values, handling unobserved periods with specific assumptions, defining default values for unobserved periods, and specifying certain variables as having definite values.


Cohort and Variables Dataset (cohort_and_vars.csv):

| person_id | study_entry | study_exit | st_d | end_d | in_study | city         |
|-----------|-------------|------------|------|-------|----------|--------------|
| P01       | 1           | 500        | 1    | 200   | 1        | Rome         |
| P01       | 1           | 500        | 201  | 300   | 1        | Nairobi      |
| P01       | 1           | 500        | 301  | 500   | 1        | Vancouver    |
| P02       | 1           | 500        | 1    | 150   | 1        | Sidney       |
| P02       | 1           | 500        | 151  | 500   | 1        | Rio de Janeiro |
| P03       | 1           | 500        | 1    | 500   | 1        | Shanghai     |
| P04       | 1           | 500        | 1    | 500   | 1        | Lahore       |

Other Variables Dataset (other_vars.csv):

| person_id | st_d | end_d | diabetes | most_recent_vaccine | use_of_aspirin |
|-----------|------|-------|----------|---------------------|----------------|
| P01       | 10   | 200   | 1        |                     | 1              |
| P01       | 201  | 250   | 1        | 201                 | 0              |
| P02       | 200  | 500   | 1        |                     | 1              |
| P03       | 400  | 500   |          | 400                 | 1              |

Function Call

```

outputTD <- GenerateTDDataset(datasets = list(cohort_and_vars,other_vars),
                              UoO_vars = c("person_id","person_id"),
                              start_d_vars = c("st_d","st_d"),
                              end_d_vars = c("end_d","end_d"),
                              TD_variables = list(list("in_study","city"),list("diabetes","most_recent_vaccine","use_of_aspirin")),
                              keep_auxiliary_variables = T,
                              keep_periods_observed_by = "first",
                              baseline_value = list(
                                "diabetes" = 0
                              ),
                              default_value_for_unobserved = list(
                                "use_of_aspirin" = 0
                              ),
                              TD_variables_with_definite_value = c("diabetes","most_recent_vaccine"),
                              keep_UoOs_observed_by = "first"
                              )
                              
```

Output (output.csv):

| person_id | study_entry | study_exit | st_d | end_d | in_study | city            | diabetes | most_recent_vaccine | use_of_aspirin | observed_1 | observed_2 | first_day_observed_1 | last_day_observed_1 | first_day_observed_2 | last_day_observed_2 |
|-----------|-------------|------------|------|-------|----------|-----------------|----------|---------------------|----------------|------------|------------|----------------------|---------------------|----------------------|---------------------|
| P01       | 1           | 500        | 1    | 9     | 1        | Rome            | 0        |                     | 0              | 1          | 0          | 1                    | 500                 | 10                   | 250                 |
| P01       | 1           | 500        | 10   | 200   | 1        | Rome            | 1        |                     | 1              | 1          | 1          | 1                    | 500                 | 10                   | 250                 |
| P01       | 1           | 500        | 201  | 250   | 1        | Nairobi         | 1        | 201                 | 0              | 1          | 1          | 1                    | 500                 | 10                   | 250                 |
| P01       | 1           | 500        | 251  | 300   | 1        | Nairobi         | 1        | 201                 | 0              | 1          | 0          | 1                    | 500                 | 10                   | 250                 |
| P01       | 1           | 500        | 301  | 500   | 1        | Vancouver       | 1        | 201                 | 0              | 1          | 0          | 1                    | 500                 | 10                   | 250                 |
| P02       | 1           | 500        | 1    | 150   | 1        | Sidney          | 0        |                     | 0              | 1          | 0          | 1                    | 500                 | 200                  | 500                 |
| P02       | 1           | 500        | 151  | 199   | 1        | Rio de Janeiro  | 0        |                     | 0              | 1          | 0          | 1                    | 500                 | 200                  | 500                 |
| P02       | 1           | 500        | 200  | 500   | 1        | Rio de Janeiro  | 1        |                     | 1              | 1          | 1          | 1                    | 500                 | 200                  | 500                 |
| P03       | 1           | 500        | 1    | 399   | 1        | Shanghai        | 0        |                     | 0              | 1          | 0          | 1                    | 500                 | 400                  | 500                 |
| P03       | 1           | 500        | 400  | 500   | 1        | Shanghai        | 0        | 400                 | 1              | 1          | 1          | 1                    | 500                 | 400                  | 500                 |




[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateTDDataset/wiki#contents)