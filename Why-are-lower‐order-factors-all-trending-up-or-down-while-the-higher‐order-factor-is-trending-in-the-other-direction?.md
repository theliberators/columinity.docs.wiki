In rare instances, you may encounter a scenario like this:

<img src="https://user-images.githubusercontent.com/39433533/233637935-e5362af7-e416-43e2-ba6b-540a2007f3cc.png" alt="drawing" width="100%"/>

Why does this happen? This results from how we calculate factor scores for lower-order and core factors. Consult [this topic](https://github.com/theliberators/scrumteamsurvey.docs/wiki/How-we-calculate-factor-scores#why-is-the-score-for-a-core-factor-not-the-mean-of-its-lower-order-factors) for more detail. One caveat of our approach is that its increased accuracy comes at the cost of less intuitive results in some scenarios like the abovementioned picture.

In some teams, one set of members may rate a factor very high, whereas another set rates it very low (e.g., three scores of 10 and four scores of 90). Averages, like means and medians, lose meaning in such cases because there isn't an actual "average." In such teams, the results for lower-order factors that rely on 2, 3, or 4 questions will be much more prone to statistical bias than the higher-order factors that depend on many more data points (12 in the case of **Stakeholder Concern**). This statistical bias can lead to the erratic results shown above.

We could resolve this issue superficially by simplifying our calculation of scores for core factors. Instead of using the full information, we could calculate the average of the lower-order factors. This would make the picture more intuitive. However, it would also hide the complex nature of the data underneath it. It would fix the visual issue but obscure a real problem (disagreement & different perspectives) in a team.

A more detailed statistical explanation of why this happens is available [here](Why-is-the-score-for-a-core-factor-not-the-mean-of-its-lower%E2%80%90order-factors%3F#statistical-example)

## How to know if this is happening to your team
To diagnose this in your team, go to the Team Report and toggle "Show range of scores in my team." Generally speaking, if the range of scores for a factor is very wide (most or two-thirds of the full bar), you should interpret the average score with caution. It is more helpful in such cases to first discuss with your team why the scores vary so wildly. The members' experiences can differ, or people interpret the questions differently.

## Practical recommendations

- If a factor has a wide distribution of scores and is flagged for it, interpret the other factors first.
- A wide distribution indicates disagreement or at least very different views on the same team. Addressing this is essential.
- You may notice that different subgroups (e.g., team members and stakeholders) have different perspectives. This is useful information.
- The conversation is ultimately more important than the actual number. Do the members in the team recognize the results? Why is it what it is? What can be done to improve it?