_ℹ️ This feature is currently in our alpha phase. This means we are testing it with a few select customers. The user experience may also not be ideal yet. If you are using this feature and run into issues, please let us know at support@columinity.com_

Columinity allows teams to collect flow metrics from Azure DevOps through, specifically **cycle time**, **work-in-progress** and **throughput**. This provides a useful additional source of data to include when analyzing overall team effectiveness. Process metrics are available under "Insights" in the Team Report, Teams Dashboard and Coaching Center:

<img width="900" height="181" alt="metrics" src="https://github.com/user-attachments/assets/aa5db237-4306-4f24-a1aa-5dab82b8b6cf" />

## Requirements

- A "Professional"- or "Enterprise"-plan.
- A cloud-based instance of Azure DevOps, with an API endpoint accessible for us to query.
- A Personal Access Token (PAT) for Azure DevOps with "Read" scope for "Project and Team" and "Work Items". Adding more scopes is unnecessary and insecure. [Read how to set up a PAT](https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate?view=azure-devops&tabs=Windows).
- A user account in Columinity with administrative permissions in at least 1 Teams Dashboard.

## How to configure

1. Go to a Teams Dashboard. If you have multiple Teams Dashboard, you can repeat this process if you wish to import metrics from the same or another Azure DevOps instance into other Teams Dashboards.
2. Click "My account".
3. Click "Integrations".
4. Click "New".
5. For "Platform", choose "Azure DevOps".
6. For "Platform URL", enter the URL of the Azure Dev Ops instance. This is typically https://dev.azure.com/[yourcompany], but it can be a custom domain. A url with https:// is required.
7. For "Platform secret", enter the Personal Access Token (PAT) you [created for Azure DevOps](https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate?view=azure-devops&tabs=Windows). For best security, please select only the "Read" scope for "Project and Team" and "Work Items".
8. For "Enabled", choose "Enabled", unless you wish to create an inactive integration first.

<img width="900" height="653" alt="addintegration" src="https://github.com/user-attachments/assets/94f48eff-237b-45b1-942c-8a5093ca5380" />

Once the integration is created, it will pull metrics from all teams in your Azure DevOps every few hours. To actually map the metrics to the proper teams, you have to first create mappings.

## Mapping teams from Azure DevOps to Columinity
_The process below will be optimized after our alpha phase, as we learn more about the best way to support mapping. We also add support for a heartbeat to indicate that an integration is actively collecting metrics_

Although this integration pulls metrics from all teams in an Azure DevOps instance, it only stores those that have been mapped to teams in Columinity. This mapping has to be created manually for each team:

1. In the Teams Dashboard, locate a team you wish to map to a team in Azure Devops.
2. Click the bullets and then "Edit".
3. Scroll down and expand the "Advanced options".
4. Add a new meta data property called "ad_teamname". Its value should be the team name in Azure DevOps, but "slugified". You can use [this free online tool](https://slugify.online/) for this.
5. Click "Save" to persist the changes.
6. Repeat for all other teams from Azure DevOps you wish to map. Any measures from unmapped teams will be ignored.

Once you're done mapping teams, you can check if metrics are received for each team by viewing a recent Team Report for that team (within the past month). A team report will show the most recent process metrics from at most 1 month back from the start date of the snapshot. This allows you to see changes over time in process metrics.

<img width="900" height="863" alt="mapadteams" src="https://github.com/user-attachments/assets/dbe06722-26e1-4c02-85dd-2b696c2737f9" />

## Data privacy and security

- The Personal Access Token (PAT) is stored in an encrypted form (with row-level salt) in a separate, isolated service. The token is removed when the integration is removed.
- Our integration queries work items from the past 28 days, and only uses their ID, start date and completion date. We calculate process metrics from this metadata, and only store the metrics themselves.
- No personal information is queried by our integration (i.e. creator, email addresses, etc).

## Limitations

- Metrics don't have a breakdown by team in the Teams Dashboard or Coaching Center. Many teams and customers have expressed concerns that this could be abused by management to single out with lower results, even when the causes are outside their control. Breakdowns will only be made available when we can find an ethical, safe way to present such data.
- Personal Access Tokens (PAT) are valid for up to a year. You have to renew the PAT manually and update it in Columinity to ensure that the integration continues working.
- Columinity measures flow metrics from work items at the team-level. It is recommended to measure flow metrics at higher levels too, for example in value chains, departments or product portfolios, but this is beyond the scope of Columinity.

## Related resources
- [How we calculate flow metrics](https://columinity.com/wiki/How-we-calculate-flow-metrics)
- [How to configure and use the JIRA Connector](https://www.columinity.com/wiki/How-to-configure-and-use-the-JIRA-Connector)
