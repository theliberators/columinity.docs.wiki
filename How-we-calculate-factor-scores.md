
![image](https://user-images.githubusercontent.com/39433533/189679123-3a4cea99-d4e8-48c5-88ff-4a0bc33c17ff.png)
Below is a screenshot of one core factor (**Team Effectiveness**) and three of its lower-order factors. Although we use this area of the model as an example, the same principle applies to all factors and core factors. Only **Management Support** is calculated slightly differently (see further down).

The Scrum Team Survey is based on psychometric scales. Each scale consists of two or more questions that are designed to measure a concept. Examples of such concepts are **Team Morale**, **Team Effectiveness**, and so on.

## How do we calculate the scores per participant?

Below is a breakdown of scores for two participants of a team, one team member, and one stakeholder. We will use this table to explain how we calculate scores for participants, which are then used to calculate team-level scores and even organization-level scores.

| Question                   | Team Member 1 | Stakeholder 1 |
|----------------------------|---------------|---------------|
| Team Morale 1              | 4.5           |               |
| Team Morale 2              | 5.4           |               |
| Team Morale 3              | 5.4           |               |
| Stakeholder Happiness 1    | 5.5           |               |
| Stakeholder Happiness 2    | 6.5           |               |
| Stakeholder Happiness 3    | 6.5           |               |
| Stakeholders: Team Value 1 |               | 6             |
| Stakeholders: Team Value 2 |               | 5             |

This table shows the questions and results for three lower-order factors, **Team Morale**, **Stakeholder Happiness**, and **Stakeholders: Team Value**. The core factor **Team Effectiveness** is not measured with separate questions, but is based on all the questions of the lower-order factors together. Note that team members and stakeholders receive different questions, hence the empty cells.

The grouping of questions into lower-order factors and a core factor is not arbitrary. We use Exploratory Factor Analysis (EFA), Confirmatory Factor Analysis (CFA), and Statistical Equation Modelling (SEM) to identify clusters of questions and factors in the data. [See our research paper](https://arxiv.org/pdf/1801.06475.pdf) for all excruciating technical details.

So how we do we calculate the score for **Team Morale** for a member of your team? We:

- Take all the answers that were given for questions that load on a factor
- Perform a bias correction to adjust for social desirability (measured separately). We already applied this correction to the scores in the table above.
- Calculate the mean average of the available answers
- Transform the mean average from a 7-point Likert scale to a 100-point scale, with `((mean - 1) / 6) * 100`.

We follow this approach for all lower-order factors. For the core factor **Team Effectiveness**, we take all answers to all questions of the lower-order factors. So this is theoretically 8 for this core factor (3+3+2), but in practice 6 questions for team members and 2 questions for stakeholders. This approach results in the following outcomes:

| *Factor**            | Team Member 1       | Stakeholder 1  |
|----------------------------|---------------|---------------|
| **Team Morale**            |               |               |
| Mean (1-7 scale)           | 5.1           |               |
| Transformed (1-100 scale)   | 68.5          |               |
| **Stakeholder Happiness**  |               |               |
| Mean (1-7 scale)           | 6.2           |               |
| Transformed (1-100 scale)   | 86.2          |               |
| **Stakeholders: Team Value**|               |               |
| Mean (1-7 scale)           |               | 5.5           |
| Transformed (1-100 scale)   |               | 75.0          |
| **Team Effectiveness**     |               |               |
| Mean (1-7 scale)           | 5.6           | 5.5           |
| Transformed (1-100 scale)   | 77.3          | 75.0          |

We round the scores to the nearest integer for easier readability. So Team Member 1 scores 69 for **Team Morale**, 86 for **Stakeholder Happiness** and 77 for **Team Effectiveness**. Stakeholder 1 scored a 75 on **Stakeholders: Team Value** and **Team Effectiveness**.

## How do we calculate the scores per participant?

So now that we have individual-level scores for the factors, we can aggregate this to the team level. Below is a table of individual-level scores from 7 team members and 4 stakeholders from our demo team.


The participant-level data behind these scores is shown in the table below:

| Participant    | Team Effectiveness | Team Morale | Stakeholder Experience | Stakeholder Happiness |
|----------------|--------------------|-------------|------------------------|-----------------------|
| Questions in scale  | 7 (2+2+3)               | 2        | 2                       | 3                  |
|                |                    |             |                        |                       |
| Team Member 1  | 77,3               | 68,5        |                        | 86,2                  |
| Team Member 2  | 77,7               | 74,7        |                        | 80,5                  |
| Team Member 3  | 75,0               | 83,3        |                        | 66,7                  |
| Team Member 4  | 75,0               | 77,8        |                        | 72,2                  |
| Team Member 5  | 66,5               | 69,2        |                        | 63,8                  |
| Team Member 6  | 63,7               | 63,5        |                        | 63,8                  |
| Team Member 7  | 72,2               | 72,2        |                        | 72,2                  |
| Stakeholder 1 | 75,0               |             | 75,0                   |                       |
| Stakeholder 2 | 50,0               |             | 50,0                   |                       |
| Stakeholder 3 | 58,3               |             | 58,3                   |                       |
| Stakeholder 4 | 66,7               |             | 66,7                   |                       |
|                |                    |             |                        |                       |
| **Factor Score (Median)**         | **72,2**               | **72,2**        | **62,5**                   | **72,2**                  |

This is a breakdown of the scores for two participants, Team Member 1 and Stakeholder 1:

| Question                   | Team Member 1 | Stakeholder 1 |
|----------------------------|---------------|---------------|
| Team Morale 1              | 4.5           |               |
| Team Morale 2              | 5.4           |               |
| Team Morale 3              | 5.4           |               |
| Stakeholder Happiness 1    | 5.5           |               |
| Stakeholder Happiness 2    | 6.5           |               |
| Stakeholder Happiness 3    | 6.5           |               |
| Stakeholders: Team Value 1 |               | 6             |
| Stakeholders: Team Value 2 |               | 5             |
|                            |               |               |
| Team Morale                |               |               |
| Mean (1-7 scale)           | 5.1           |               |
| Normalized (1-100 scale)   | 68.5          |               |
|                            |               |               |
| Stakeholder Happiness      |               |               |
| Mean (1-7 scale)           | 6.2           |               |
| Normalized (1-100 scale)   | 86.2          |               |
|                            |               |               |
| Stakeholders: Team Value   |               |               |
| Mean (1-7 scale)           |               | 5.5           |
| Normalized (1-100 scale)   |               | 75.0          |


We arrive at the team-level score for **Team Effectiveness** by:

1. Load all participants of a team for a particular measurement moment (or 'snapshot'). This includes team members, stakeholders, and supporters.
2. For each participant:
   1. Load all the answers to questions from the survey that load on the factors. For this example, team members answer 2 questions about **Team Morale** and 3 about **Stakeholder Happiness**. Stakeholders answer 2 questions about **Stakeholder Experience**. Because **Team Effectiveness** is a higher-order factor, we take all the answers to all questions of lower-order factors that were answered. So 2 for stakeholders and 5 for team members.
   2. Calculate the mean for the lower-order factors and the higher-order factors.



## Why is the score for a core factor not the mean of its lower-order factors?

Sharp users have wondered why it is that the scores of the various core factors are different from the means of their lower-order factors. The screenshot provides a nice example of this. The scores for the lower-order factors of **Team Effectiveness** are 72, 72, and 62 respectively. The mean of this is 68.6, which is indeed different from the score of 72 that is reported. This isn't a bug. 

You will find the correct result if you calculate the *median* of 72, 72, and 62. The reason for this is that we used medians to calculate the individual 

b0983c9c-39f3-47df-9fd9-b807146e1256





































## How we calculate period scores

















