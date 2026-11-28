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
