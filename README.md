hypothesis testing -> is this relationship due to chance?

null hypothesis ($H_0$) and alternative hypothesis ($H_1$)

test statistic used to compute p-value (conditional probability)

## Project basics
**Null hypothesis**
HRV trends over 7 days can not predict the onset of symptomatic illness.

**Alternative hypothesis** 
HRV trends over 7 days are associated with the onset of symptomatic illness.

**approach 1**
- get a slope for hrv over each week
	- use simple linear logistic regression
- try to find slope vs. isWeekBeforeOnset
	- does a steeper downwards slope mean a higher probability of being the week before illness onset?




## The dataset contains the following information:

| `calendarDate`               | `hr`          | `hrv`                          | `respiration`                             | `spo2`                                     | `sleepScore`                                                                                                        | `isSickDay`                           | `isFirstSickDay`                                                            |
| ---------------------------- | ------------- | ------------------------------ | ----------------------------------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------- | --------------------------------------------------------------------------- |
| `str`                        | `int`         | `int`                          | `float`                                   | `float`                                    | `int`                                                                                                               | binary `int`                          | binary `int`                                                                |
| The row's date in ISO format | Average heart | Average heart rate variability | Average respiratory rate (breaths/minute) | Average blood oxygen saturation percentage | Sleep score, on a scale of 0-100, given for that night. Factors include length of sleep, amount of deep sleep, etc. | Whether or not this day is a sick day | Whether or not this day is the first sick day of a given period of sickness |


Also, here's the raw sickness data from my notes app

| onset    | peak     | last day, inclusive | type     |
| -------- | -------- | ------------------- | -------- |
| 6/5/25   | 6/8/25   | 6/13/25             | cold     |
| 6/30/25  | 7/1/25   | 7/6/25              | covid-19 |
| 9/26/25  | 9/28/25  | 10/8/25             | cold     |
| 12/15/25 | 12/16/25 | 12/17/25            | cold     |
| 2/5/26   | 2/9/26   | 2/15/26             | cold     |
| 10/25/26 | 10/26/26 | 10/31/26            | cold     |