## How we calculate factor scores

## How we calculate scores for core factors for individual teams

Below is a screenshot of one core factor - team effectiveness - and three of its lower-order factors. How do we calculate these scores? First, we calculate the scores for the individual factors by taking all the questions that load on them. ''Team Morale'' has two questions

1. Pull all the individual answers to all the individual questions that load on a factor
2. Apply a bias correction to reduce social desirability bias
3. For each participant, calculate their score on each factor by calculating the mean of the individual questions
4. 

![image](https://user-images.githubusercontent.com/39433533/189679123-3a4cea99-d4e8-48c5-88ff-4a0bc33c17ff.png)

| Participant    | Team Effectiveness | Team Morale | Stakeholder Experience | Stakeholder Happiness |
|----------------|--------------------|-------------|------------------------|-----------------------|
| Questions in scale  | 7 (2+2+3)               | 2        | 2                       | 3                  |
|                |                    |             |                        |                       |
| TeamMember 1  | 77,3               | 68,5        |                        | 86,2                  |
| TeamMember 2  | 77,7               | 74,7        |                        | 80,5                  |
| TeamMember 3  | 75,0               | 83,3        |                        | 66,7                  |
| TeamMember 4  | 75,0               | 77,8        |                        | 72,2                  |
| TeamMember 5  | 66,5               | 69,2        |                        | 63,8                  |
| TeamMember 6  | 63,7               | 63,5        |                        | 63,8                  |
| TeamMember 7  | 72,2               | 72,2        |                        | 72,2                  |
| Stakeholder 1 | 75,0               |             | 75,0                   |                       |
| Stakeholder 2 | 50,0               |             | 50,0                   |                       |
| Stakeholder 3 | 58,3               |             | 58,3                   |                       |
| Stakeholder 4 | 66,7               |             | 66,7                   |                       |
|                |                    |             |                        |                       |
| **Factor Score (Median)**         | **72,2**               | **72,2**        | **62,5**                   | **72,2**                  |



## Why is the score for a core factor not the mean of its lower-order factors?

Sharp users have wondered why it is that the scores of the various core factors are different from the means of their lower-order factors. The screenshot provides a nice example of this. The scores for the lower-order factors of **Team Effectiveness** are 72, 72, and 62 respectively. The mean of this is 68.6, which is indeed different from the score of 72 that is reported. This isn't a bug. 

You will find the correct result if you calculate the *median* of 72, 72, and 62. The reason for this is that we used medians to calculate the individual 







































## How we calculate period scores

















