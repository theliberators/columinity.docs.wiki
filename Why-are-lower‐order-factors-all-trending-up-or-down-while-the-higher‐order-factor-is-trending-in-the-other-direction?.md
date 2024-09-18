In rare instances, you may encounter a scenario like this:

<img src="https://user-images.githubusercontent.com/39433533/233637935-e5362af7-e416-43e2-ba6b-540a2007f3cc.png" alt="drawing" width="100%"/>

Why does this happen? This results from how we calculate factor scores for lower-order and core factors. Consult [this topic](https://github.com/theliberators/scrumteamsurvey.docs/wiki/How-we-calculate-factor-scores#why-is-the-score-for-a-core-factor-not-the-mean-of-its-lower-order-factors) for more detail. One caveat of our approach is that its increased accuracy comes at the cost of less intuitive results in some scenarios like the abovementioned picture.

In some teams, one set of members may rate a factor very high, whereas another set rates it very low (e.g., three scores of 10 and four scores of 90). Averages, like means and medians, lose meaning in such cases because there isn't an actual "average." In such teams, the results for lower-order factors that rely on 2, 3, or 4 questions will be much more prone to statistical bias than the higher-order factors that depend on many more data points (12 in the case of **Stakeholder Concern**). This statistical bias can lead to the erratic results shown above.

We could resolve this issue superficially by simplifying our calculation of scores for core factors. Instead of using the full information, we could calculate the average of the lower-order factors. This would make the picture more intuitive. However, it would also hide the complex nature of the data underneath it. It would fix the visual issue but obscure a real problem in a team.

## Statistical example
The histogram below shows the scores for 3 participants on five sub-factors of Stakeholder Concern. It is based on a real team.

![unnamed](https://github.com/user-attachments/assets/c96a9ba3-1c61-4cc4-9d43-f93d8a042721)

The histogram clearly shows substantial disagreement among participants or at least very different perspectives. More of the scores either fall on the left or the right than in the middle. With this distribution, what is the most accurate single number to summarize the "Stakeholder Concern" score?

- Our current algorithm offers 3.15
- The median average of all scores is 3.67
- The mean average of all scores is 2.71
- If we calculate median averages for each sub-factor first and then take the median average of those 5 values, we get 4.1

Each strategy gives a slightly different number. Which is the most accurate? The most straightforward approach is the fourth option. You could take a calculator and average the values from the five sub-factors. However, this approach takes averages of averages and loses a lot of information about the underlying distribution in the process. The resulting 4.1 also gives more weight to the six higher scores than the nine lower scores and is thus biased. Similarly, the mean average (third approach) is too biased toward the other end. The 3.15 of our current approach is most reflective of the true "middle" of the scores, although it is less intuitive to calculate manually.

## How to know if this is happening to your team
To diagnose this in your team, go to the Team Report and toggle "Show range of scores in my team." Generally speaking, if the range of scores for a factor is very wide (most or two-thirds of the full bar), you should interpret the average score with caution. It is more helpful in such cases to first discuss with your team why the scores vary so wildly. The members' experiences can differ, or people interpret the questions differently.