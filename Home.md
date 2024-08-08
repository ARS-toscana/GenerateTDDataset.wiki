## Contents

* Context
* Purpose
* Structure of input data
* Structure of output
* More details
* Arguments of the function
* Examples


## Context

Time-dependent variables, in brief, TD variables, are variables storing a state of the unit of observation whose value may change across time. An example may be the address, or the history of covid infections, or ageband.

The concepts of TD variables, TD-variable dataset, TD-single-variable dataset and TD-multi-variable dataset are described in the page [Datasets of TD variables](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki/Datasets-of-TD-variables). In short, a TD-variable dataset has the following format

|person_id|start_date|end_date|value_of_address|value_of_date_last_vaccination|value_of_number_of_medicines|
|----------|----------|----------|----------|----------|----------|
|P01|1|15|Berlin|15Jan2012|4|
|P01|16|27|Berlin|23Oct2022|4|
|P01|28|720|Rome|23Oct2022|4|
|P01|721|760|Rome|23Oct2022|5|

In this example, P01 is a unique unit of observation (person_id), and in the dataset there are 3 TD variables of format character (address), date (last vaccination) and integer (number_of_medicines). The periods of validity of each variable are the intevals of time between start_date and end_date: this means that between day 1 and day 15 P01 lives in Berlin, their most recent vaccination was in 15 January 2012, and their number of medicines was 4. In a TD dataset periods of validity of the same unit of observation cannot overlap, because this would open room for ambiguity in the value of the variables during the overlapping periods. 

TD datasets are used for many purposes when conducting observational studies using databases, for example using the [ConcePTION pipeline](https://github.com/IMI-ConcePTION/ConceptionTools/wiki). For example this is the format of input datasets for many functions, including [CountPersonTime](https://github.com/IMI-ConcePTION/CountPersonTime) and [GenerateMatchedDataset](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki).

If a second TD dataset is available on the same units of observations, merging the two datasets is non-trivial: they cannot be simply bound, because the periods of validity of the TD variables of the second dataset may overlap the periods of validity of the first dataset.

## Purpose

GenerateTDDataset takes as input two TD datasets and generates a third TD dataset where all the variables are listed with updated, non-overlapping periods of validity. If the periods of observations of the two datasets are different, the function provides options to assign the value of the TD variables during the unobserved periods.

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateTDDataset/wiki#contents)

## Structure of input data

Input are two TD data.table objects, each having 
- a unique variable storing the unit of observation (UoO), 
- two variables storing the start and end of validity period (can be of format integer, Date or IDate); 
- a list of TD variables
- as an option, they may have other variables as well, but is so, they must have the same value across all the records with the same UoO

Note that the intervals of validity periods cannot overlapè, but they may have 'holes', that is, there may be internal periods of time when the TD variables are unobserved.
 
[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateTDDataset/wiki#contents)

## Structure of output

 

...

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
                              default_value_for_unobserved = list(),
                              baseline_value = list(),
                              TD_variables_with_definite_value = c(),
                              keep_auxiliary_variables = F,
                              keep_observed_by = "either"
                    ) 
```

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateTDDataset/wiki#contents)


<i>...</i>

...


[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateTDDataset/wiki#contents)



## Subfunctions

...

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateTDDataset/wiki#contents)



## Flow of the function

...

[Back to the Wiki Contents](https://github.com/ARS-toscana/GenerateTDDataset/wiki#contents)



## Examples

### Example 1

...


