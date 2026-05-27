Columinity allows teams to self-diagnose their work process and receive our evidence-based feedback to improve continuously. The data we collect originates from scientifically validated surveys based on [peer-reviewed teamwork models](https://columinity.com/research). Typically, all team members fill in a survey about their team, and teams can optionally invite stakeholders and supporters (i.e. coaches and managers) to provide their perspectives.  The results of the surveys are aggregated at the team level and shared with the teams directly and immediately. Teams can decide to share it further or keep the results to themselves. In Columinity, teams are in control.

The data that we collect with Columinity originates from surveys. People will not be honest when they feel their answers will be used against them in any way. They will tell you what you want to hear ("It's going great (except it isn't)"), they will not participate, or they will provide fake answers.

So we've put many mechanisms in place to ensure the anonymity of participants, at least from the perspective of teams (and their parent organizations) and, in many cases, even from ours. This is explained on this page.

## Our surveys are focused on teams, not individuals
Columinity is there to help teams improve, not to evaluate individuals. In practice, this means:

1. Our surveys consist entirely of Likert-based or category-based questions. We do not ask open questions.
2. Our surveys ask participants to evaluate how work is done in and by a team. We ask questions about goal setting, value focus, collaboration, learning environment, autonomy, etc. We do not ask sensitive personal questions about personal or mental health, personality traits, conflicts, personal preferences, beliefs, or orientations. The few personal questions we ask are about team morale ("I find the work that I do for this team full of meaning and purpose." and "I am enthusiastic about the work that I do for this team.") and a few questions about psychological safety (i.e., "Different personalities in this team often clash or disagree with each other."). 
3. All questions are optional and can be skipped.

## Fully anonymous survey participation
Columinity allows all participants to take a survey fully anonymously. We do not ask for your name, and we don't store IP addresses. We may ask for some descriptives, such as "age cohort" or "role," but this is limited to broad categories and is used only for scientific research. The "Email address"-field in the questionnaire is entirely optional. We use it only for the following functional features:

- Sending a personalized team report after they complete the survey (it also opens directly in the browser)
- Allowing a participant to come back and change their answers later.
- When someone sends you an invite through Columinity to participate, we use the e-mail address as an additional way to determine if the invite is fulfilled.

## Conservative data retention and progressive purging of personal data
Columinity applies a privacy-first principle in its codebase. This means that personal data - or most specifically an email address - is collected only when there is no viable user-friendly alternative and purged as soon as possible. Personal data is always stored in an encrypted form. This strategy protects your privacy and anonymity and also ensures that there is nothing of value to steal in the unlikely event of a security breach.

Below are the rules we follow when purging data:

- Expired subscriptions are removed after 31 days. This includes settings, associated resources and user accounts. Teams are reverted to the free plan, and normal anonymization policy applies there.
- Uncompleted surveys are removed after 14 days.
- Email addresses (stored only in encrypted form) for surveys are removed after 4 months. This effectively means that they are fully anonymized.
- Email addressed (stored only in encrypted form) for teams are removed after 12 months of inactivity (no new snapshots), unless a reminder is set for them in the future or when the team is part of a paid subscription.
- Snapshot invites are removed after 6 months, regardless of whether or not someone is subscribed.

## Only participants can see their answers/factor scores
As a rule, only the person who provides the answers can see them. We never share individual answers with teams, managers, clients, or customers. Any data we show in the Team Report, Teams Dashboard, or Coaching Center is based on aggregated data from teams. We also do not show personal average scores for factors (e.g., "Team Morale") to anyone who provided the answers.

There are three notes about this:

- If a participant explicitly opts out of the "Rule of 3"-protection (see below), the average score for a factor may be based only on their data. While this does not reveal personal answers, it would be possible to determine the score for "Team Morale" this person gave, for example.
- Team members receive a personalized team report at the end of the survey. This personalized report shows their average score for factors offset against the team average. Only they get this report, and nobody else.
- Participants can see their answers when they return to the questionnaire to change answers. Nobody else but they can do this.

## Rule of 3 (with opt-out)

We adhere to a "Rule of 3" in Columinity. We only show scores when at least 3 people have provided data. This applies to the team report (at least 3 respondents needed) and to the scores for segments (team members, stakeholders, or supporters). We've found 3 to be the optimum number because the bar to see team results often gets too high otherwise.

This rule provides anonymity by making it difficult to reverse-engineer the scores of the other participants if you are one of them. Reverse engineering is further complicated by the non-linear algorithm we use to aggregate results and the bias corrections we apply to individual answers, and it would only reveal the rough direction of scores (i.e., higher or lower than the other two).

Participants can opt out of this protection at the end of each survey they fill in. This is useful when a team has only two participants, or you can only invite two stakeholders or supporters and still want to inspect the results. However, this is only possible when the other participants (if fewer than 3) also opt out of this protection. The choice always lies with the participants; there is no technical or functional way to override this.

We recommend that participants not opt out of the "Rule of 3" protection unless safety in and around the team is very high and people trust each other.

## Survey invitations

Columinity works best when at least the majority of a team, along with stakeholders and supporters, participate. We provide two mechanisms to invite others.

- **Distribute participation links**: The most anonymous approach is with the "Invite links" we share in the Team Report and the Teams Dashboard (per snapshot). This link contains a unique key that ties the participant's answers to the proper snapshot and team. This approach does not require email addresses at all. If the participants also don't provide their email addresses as part of the survey, they are entirely anonymous - even to us with full access to the database and logs.
- **Let us send the invites**. The second approach is to let Columinity send personalized invitations. This necessarily requires the email addresses of the people to invite. They receive an email with a unique token that allows Columinity to link their answers to an open invite. For usability, we also report in the Teams Dashboard which invites have been fulfilled. But this is *never* linked to the answers provided for that invite. This approach is entirely anonymous from the perspective of anyone using Columinity. However, with our full access to the database and log files, we can theoretically identify an individual's answers with some effort if we know the full e-mail address used for the invite.

When you choose to let us send invites, it is essential to note that we do not store the actual email addresses you provide. Instead, we store a "hash" of the email address (with SHA256). This is a cryptographically irreversible code that is unique for each e-mail address. So, even we, with full access to the database, cannot reverse a hash back into the original email address. However, we can use the hash to determine whether an email address has participated.

## Low-trust mode
Finally, Columinity features a 'low-trust mode'. Teams can enable it when they have concerns about how the data might be used within the organization. Consult [this guide how to turn this on](https://columinity.com/wiki/Enabling-stronger-anonimity-protections-in-Columinity).


