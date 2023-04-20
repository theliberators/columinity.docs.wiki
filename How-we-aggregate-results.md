A strength of the Scrum Team Survey is its ability to aggregate from participants to snapshots, from snapshots to teams, from teams to organizations, and even to multiple organizations. This aggregation allows you to identify patterns, opportunities, and impediments across different systemic levels. 

Aggregation is the statistical process of summarizing complex, detailed lower-level data into courser, less-detailed higher-level data. The aim is to reduce unnecessary details and retain important patterns. There are many techniques to aggregate data, from very simple ones (like a mean average) to very complex ones. On this page, we explain how we aggregate data at various levels in the Scrum Team Survey. We don't want our tool to be a black box.

# Principles

- We want to balance the simplicity of calculation with the accuracy of results
- We want to use as much recent information as possible in our aggregation

# From participants to snapshots

At the most detailed level in our tool, participants fill in questionnaires for their team. We call these "snapshots". Teams can have one or more over time. Each participant provides answers to one or more of the 20+ factors that we can measure with our tool, ranging from "Team Morale" to "Release Automation". Factors are measured with sets of 2 or more questions, called "Scales". 

How do we aggregate the individual answers to scores for a factor? The table below shows demo answers from three participants to a 3-question scale. We derive a score for the factor by calculating the median average of all provided answers for that scale in the snapshot.

|testcase-team1-snapshot1 | Scale 1 Question 1 | Scale 1 Question 2 | Scale 1 Question 3 |
|--- | --- | --- | --- |
|participant 1 | 4 | 4 | 4 |
|participant 2 | 3 | 5 | 1 |
|participant 3 | 3 | 2 | 3 |
|**Average (Median)** | **3.00** | | |
|**Occurances** | **3** | | |
|**Normalized Median** | **33.33** | | |

## A few considerations
- Note that we do not use a mean average here. Mean averages are very sensitive to a few extreme answers in relatively small samples. For example, if all answers would be 7 except for one answer with a score of 1, the mean average would already drop to 6.33, and 5.67 with two scores of 1. Medians are less prone to this. Both techniques are statistically proper, but we prefer one that doesn't cause worry where it isn't necessary yet.
- Empty answers are ignored