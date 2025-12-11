Columinity uses advanced predictive algorithms and evidence-based scientific models to predict where improvements are most likely to yield increased team effectiveness. Click "Tips" in the Team Report and Teams Dashboard to view these recommendations. Recommendations are sorted by their expected "impact".

<img alt="image" src="https://github.com/user-attachments/assets/3fea1ded-129c-44d0-8b18-6d0a1ca39c27" />

## What is the purpose of the "Impact" score?
Where do you start improving? We created our platform to help teams to make this easier based on data and great conversations. However, even our models provide many potential areas for improvement. Particularly when teams are only just getting started, there may be many areas of the model where improvement is useful and relevant. To not overwhelm teams, we order feedback under "Tips" based on their expected impact on a range from 100 (maximum effect) to (close to) 0.

So "Impact" is important for the ordering of feedback. Two things are important here:

1. The "Impact" score is just a rough approximation based on the data provided. If you feel you should improve elsewhere, definitely do so. However, there is a reasoning behind how we calculate the "Impact" score that may help find overlooked areas (see below).
2. We are still learning how to improve and tweak the calculations behind this score. So the algorithm may change over time.

## How is "Impact" calculated in principle?
The simplest way to calculate the impact would be to identify the area with the lowest relative score and assign that a score of 100. While that would allow prioritization, it is also quite one-dimensional. Take this example of a Team Report:

![image](https://github.com/theliberators/scrumteamsurvey.docs/assets/39433533/2b324e96-b1c9-4a48-ae6d-d58e212f7dac)

This team clearly has a lot of work to do. Many areas are red and indicate that things are getting worse. A team may be inclined to start improving in "Stakeholder Concern" or "Responsiveness" because both those factors are very recognizable. However, our model proposes that there is a structure in these processes. While "Stakeholder Concern" and "Responsiveness" are top-level factors that shape team effectiveness, they need a solid foundation of "Continuous Improvement" and "Team Autonomy" to prosper. In turn, "Management Support" creates the foundation for all of it. This is why the first tip for this team (with impact > 80) is to work on management support first. Our model predicts that if teams are able to increase management support, it is probable that team autonomy and continuous improvement can improve, and in turn can boost the ability of teams to work with stakeholders and be responsive. This reveals that our algorithm looks below the initial symptoms and tries to pinpoint a deeper "cause". This is also why factors such as "Management Support", "Team Autonomy" and "Continuous Improvement" tend to have high impact scores; they really are foundational.

## How is "Impact" calculated?

1. We begin with the top-level factor "Team Effectiveness", which is the outcome variable we aim to improve.
2. From our dataset of teams, we calculate to what extent the factors in the model predict each other. For example, if "Responsiveness" increases by 1 point, what increase do we typically see in "Team Effectiveness"? These calculations are done with Structural Equation Modelling (SEM) and maximum likelihood estimation (ML), which are advanced forms of multivariate regression analyses often also used in artificial intelligence algorithms. For example, we know that "Team Effectiveness" goes up by 0.53 points if "Stakeholder Concern" goes up by 1 point.
3. We calculate the total (statical) effect of all factors in our model on "Team Effectiveness". For some, like "Responsiveness", this is a direct effect. But other factors, like "Psychological Safety", "Continuous Improvement" and "Team Autonomy" this works indirectly through other factors. This tells us how much "Team Effectiveness" increases when any factor in the model increases by 1 point. The total effect for each factor is calculated as the sum of all its direct and indirect (standardized) effects on "Team Effectiveness".
4. Because we want to rank tips based on their relative impact, we need to establish which factors have a good result and which require work. We use the highest scoring core factor as the baseline, and calculate the difference (delta) for each other factor in the model. This assumes that bringing the factors to a similar level is the most feasible overarching improvement strategy. For each factor, we then calculate what would happen to "Team Effectiveness" if we close the gap (delta) between their current score and the baseline. So if the gap is 2 points, we use the total standardized effect we calculated at the previous step (say 0.5) and multiply it with the gap to get an estimate of the increase in "Team Effectiveness", 1 in this case. These reflect the raw impact scores.
5. The scale of the raw impact scores is hard to interpret if you're not a statistician. So we apply a logarithmic transform to map it to a 1-100 scale. The log transform is useful because creates a stronger contrast between high-impact and lower-impact tips than a linear transform.
6. The resulting tips are sorted by their impact score.

The above is a rough description of the algorithm. What it allows is:

- A prediction of expected impact that is based on empirically observed effects from ~2.000 other teams
- A prediction that takes into account the areas where you need the most work

We are still figuring out how to improve and tweak this algorithm. But we hope it already offers some helpful guidance on where to start.