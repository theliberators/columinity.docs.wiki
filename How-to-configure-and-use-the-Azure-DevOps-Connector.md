_ℹ️ This feature is currently in our alpha phase. This means we are testing it with a few select customers. The user experience may also not be ideal yet. If you are using this feature and run into issues, please let us know at support@columinity.com_

Columinity allows teams to collect flow metrics from Azure DevOps through, specifically **cycle time**, **work-in-progress** and **throughput**. This provides a useful additional source of data to include when analyzing overall team effectiveness. Process metrics are available under "Insights" in the Team Report, Teams Dashboard and Coaching Center:

<img width="900" height="181" alt="metrics" src="https://github.com/user-attachments/assets/aa5db237-4306-4f24-a1aa-5dab82b8b6cf" />

## Requirements

- A "Professional"- or "Enterprise"-plan.
- A cloud-based instance of Azure DevOps, with an API endpoint accessible for us to query.
- A Personal Access Token (PAT) for Azure DevOps with "Read" scope for "Project and Team" and "Work Items". Adding more scopes is unnecessary and insecure. [Read how to set up a PAT](https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate?view=azure-devops&tabs=Windows).
- A user account in Columinity with administrative permissions in at least 1 Teams Dashboard.

## How to configure

<img width="1480" height="1132" alt="image" src="https://github.com/user-attachments/assets/d6643e0e-0219-4730-a177-06d6dd293f41" />

![integrations](https://github.com/user-attachments/assets/cb6ac349-7e21-44d4-9cd4-717e26fc9b3c)

1. Go to a Teams Dashboard. If you have multiple Teams Dashboard, you can repeat this process if you wish to import metrics from the same or another Azure DevOps instance into other Teams Dashboards.
2. Click "My account".
3. Click "Integrations".
4. Click "New".
5. For "Platform", choose "Azure DevOps".
6. For "Platform URL", enter the URL of the Azure Dev Ops instance. This is typically https://dev.azure.com/[yourcompany], but it can be a custom domain. A url with https:// is required.
7. For "Platform secret", enter the Personal Access Token (PAT) you [created for Azure DevOps](https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate?view=azure-devops&tabs=Windows). For best security, please select only the "Read" scope for "Project and Team" and "Work Items".
8. For "Enabled", choose "Enabled", unless you wish to create an inactive integration first.
9. Click "Save" to create the integration.

<img width="900" height="653" alt="addintegration" src="https://github.com/user-attachments/assets/94f48eff-237b-45b1-942c-8a5093ca5380" />

Once the integration is created, it will pull metrics from all teams in your Azure DevOps every few hours. A green checkmark will appear in front of the integration (see above) to indicate successful communication. If communication has not yet happened, or there was a failure, a yellow warning sign will appear. However, one final step is required to see flow metrics though, which is to map teams from Azure DevOps to teams in Columinity.

## Mapping teams from Azure DevOps to Columinity
Although this integration pulls metrics from all teams in an Azure DevOps instance, it only stores those that have been mapped to teams in Columinity. This mapping has to be created manually for each team.

<img width="1480" height="1132" alt="image" src="https://github.com/user-attachments/assets/c5c2ab95-b7c4-4b35-a6ca-265878b0f115" />

To do so:
1. In the "Integrations" page (see above), click the bullets behind the Azure DevOps integration you wish to map teams for.
2. Click "Team Mappings"
3. Under "Add mapping", select the remote team or board from the remote source. If there is no list, all teams are either already assigned, or Columinity has not yet interacted with Azure DevOps to retrieve the list. Return at a later time, and once a green checkbox shows for the Azure DevOps integration (see above), to see available teams in Azure DevOps.
4. Under "Team to map to", select the team in Columinity to map the remote team or board to. If there is no list, all teams in Columinity are already assigned. It is not possible to assign multiple teams from Azure DevOps to the same team in Columinity. However, you can remove an existing mapping for that team to make it available again.

Once you're done mapping teams, it can now take up to 24 hours for Columinity to retrieve flow metrics from Azure DevOps. A team report will show the most recent process metrics from at most 1 month back from the start date of the snapshot. This allows you to see changes over time in process metrics.

<img width="900" height="863" alt="mapadteams" src="https://github.com/user-attachments/assets/dbe06722-26e1-4c02-85dd-2b696c2737f9" />

## Data privacy and security

- The Personal Access Token (PAT) is stored in an encrypted form (with row-level salt) in a separate, isolated service. The token is removed when the integration is removed.
- Our integration queries work items from the past 28 days, and only uses their ID, start date and completion date. We calculate process metrics from this metadata, and only store the metrics themselves.
- No personal information is queried by our integration (i.e. creator, email addresses, etc).

## Limitations

- Personal Access Tokens (PAT) are valid for up to a year. You have to renew the PAT manually and update it in Columinity to ensure that the integration continues working.

## Related resources
- [How we calculate flow metrics](https://columinity.com/wiki/How-we-calculate-flow-metrics)
- [How to configure and use the JIRA Connector](https://www.columinity.com/wiki/How-to-configure-and-use-the-JIRA-Connector)
