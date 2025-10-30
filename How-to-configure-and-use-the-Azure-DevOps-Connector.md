_This feature is currently in our alpha phase. This means we are testing it with a few select customers. The user experience may also not be ideal yet. If you are using this feature and run into issues, please let us know at support@columinity.com_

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

## Data privacy



## How to analyze


## Limitations

- We do not show breakdowns by teams in the Teams Dashboard or Coaching Center. Many teams and customers have expressed concerns about potential abuse.

## How to interpret
