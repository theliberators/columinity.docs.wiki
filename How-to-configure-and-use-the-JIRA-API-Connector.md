_ℹ️ This feature is currently in our beta phase. This means we are testing it with our customers. The user experience may also not be ideal yet. If you are running into issues, please let us know at support@columinity.com_

Columinity allows teams to collect flow metrics from Atlassian JIRA, specifically **cycle time**, **work-in-progress** and **throughput**. This provides a useful additional source of data to include when analyzing overall team effectiveness. Process metrics are available under "Insights" in the Team Report, Teams Dashboard and Coaching Center:

![integrations](https://github.com/user-attachments/assets/9e9f58bc-a06f-4a2c-ba88-99d6704220b5)

## Two options for integrations

- This API Integration, which connects directly to JIRA's API. We need an API token to access your instance's API. This integration can work with self-hosted instances, provided their API is accessible.
- The [Marketplace App](https://columinity.com/wiki/How-to-configure-and-use-the-JIRA-Marketplace-App), which relies on a JIRA Marketplace App. This is the most secure option because it runs entirely in Atlassian's ecosystem, but it requires a cloud instance.

## Requirements

- A "Professional"- or "Enterprise"-plan.
- An instance of JIRA of which the API is accessible with a valid API token.
- An API Token (without scopes) to access JIRA's API. [Read how to set up a token](https://support.atlassian.com/atlassian-account/docs/manage-api-tokens-for-your-atlassian-account/). The token has to be entered into Columinity as '[yourjiraemail]:[apitoken]'.
- A user account in Columinity with administrative permissions in at least 1 Teams Dashboard.

## How to configure
Configuring the integration with JIRA requires three steps:
1. Go to a Teams Dashboard. If you have multiple Teams Dashboard, you can repeat this process if you wish to import metrics from the same or another Azure DevOps instance into other Teams Dashboards.
2. Click "My account".
3. Click "Integrations".
4. Click "New".
5. For "Platform", choose "JIRA (Api)".
6. For "Platform URL", enter the URL of the Azure Dev Ops instance. This is typically https://[yourcompany].atlassian.net, but it can be a custom domain. A url with https:// is required.
7. For "Platform secret", enter the API Token you [created](https://support.atlassian.com/atlassian-account/docs/manage-api-tokens-for-your-atlassian-account/). The token has to be entered as '[yourjiraemail]:[apitoken]', so for example 'info@columinity.com:oursecrettoken'.
8. For "Enabled", choose "Enabled", unless you wish to create an inactive integration first.
9. Click "Save" to create the integration.

Once the plugin is active, it will push metadata about work issues to Columinity every 24 hours. A green checkmark will appear in front of the integration in Columinity (see above) to indicate successful communication. If communication has not yet happened, or there was a failure, a yellow warning sign will appear. However, one final step is required to see flow metrics though, which is to map teams from Azure DevOps to teams in Columinity.

### 3. Mapping teams from JIRA to Columinity
Although this integration pulls metrics from all teams in an Azure DevOps instance, it only stores those that have been mapped to teams in Columinity. This mapping has to be created manually for each team.

![teammappings](https://github.com/user-attachments/assets/c3535c1b-2eb9-4578-aab3-2b0d3cf1f255)

1. In the "Integrations" page (see previous step), click the bullets behind the JIRA integration you wish to map teams for.
2. Click "Team mappings"
3. If there are boards or teams available that can be mapped, you have the option to add a new one. Otherwise you either have to create more teams in Columinity, or wait up to 24 hours for new boards from JIRA to be imported into Columinity.
4. Under "Remote source", select the remote board from JIRA.
5. Under "Team to map to", select the team in Columinity to map the remote board to.
6. Under "Workflow state indicating 'To Do'", enter the name of the state, column or swim lane that indicates work items that are planned, but not yet started. This can also be states like 'Ready' or 'Backlog', as long as a work item leaving this state for any of the other states except 'Done' and excluded states indicates that this team starts actively working on it.
7. Under "Workflow state indicating 'Done'", enter the name of the state, column or swim lane that indicates work items that are completed by this team. This can also be states like 'Completed' or 'Finished', as long as a work item entering this state indicates that this team has finished all work on it.
8. Under "Workflow states indicating 'In Progress'", you can manually provide the names of states, columns or swim lanes that indicate that a work item should be considered in progress for this team. If left empty, Columinity will treat any state other than what is provided under 'To Do' and 'Done' as 'In Progress'. This is useful when there are certain pre-work states that should not be counted, or when there are strong reasons to exclude certain states.

Once you're done mapping teams, it can now take up to 24 hours for Columinity to retrieve flow metrics from JIRA. A team report will show the most recent process metrics from at most 1 month back from the start date of the snapshot. This allows you to see changes over time in process metrics.

## How is the score calculated?

The score is sampled from 28-day leading averages of process metrics. Consult [this page](https://columinity.com/wiki/How-we-calculate-flow-metrics) for more details.

## Data privacy and security

- The API Token is stored in an encrypted form (with row-level salt) in a separate, isolated service. The token is removed when the integration is removed.
- Our integration queries work items from the past 28 days, and only uses their ID, start date and completion date. We calculate process metrics from this metadata, and only store the metrics themselves.
- No personal information is queried by our integration (i.e. creator, email addresses, etc).

## Limitations

- API Tokens generated by JIRA are valid for up to a year. You have to renew the PAT manually and update it in Columinity to ensure that the integration continues working.

## Related resources
- [How to receive flow metrics from JIRA Marketplace App](https://www.columinity.com/wiki/How-to-configure-and-use-the-JIRA-Marketplace-App)
- [How to receive feedback from users with Star Ratings](https://www.columinity.com/wiki/How-to-configure-and-use-star-ratings)
- [How we calculate flow metrics](https://github.com/theliberators/columinity.docs/wiki/How-we-calculate-flow-metrics)