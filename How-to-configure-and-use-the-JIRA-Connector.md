_ℹ️ This feature is currently in our alpha phase. This means we are testing it with a few select customers. The user experience may also not be ideal yet. If you are using this feature and run into issues, please let us know at support@columinity.com_

Columinity allows teams to collect flow metrics from Atlassian JIRA through, specifically **cycle time**, **work-in-progress** and **throughput**. This provides a useful additional source of data to include when analyzing overall team effectiveness. Process metrics are available under "Insights" in the Team Report, Teams Dashboard and Coaching Center:

<img width="900" height="181" alt="metrics" src="https://github.com/user-attachments/assets/aa5db237-4306-4f24-a1aa-5dab82b8b6cf" />

## Requirements

- A "Professional"- or "Enterprise"-plan.
- A cloud-based instance of JIRA, with the ability to install apps from JIRA's marketplace
- A user account in Columinity with administrative permissions in at least 1 Teams Dashboard.

## How to configure
Configuring the integration with JIRA requires three steps:

1. The integration needs to be created in Columinity.
1. The Columinity app needs to installed on your JIRA instance from JIRA's marketplace.
2. The boards from JIRA need to be mapped to teams in Columinity.

### 1. Creating the JIRA integration in Columinity
1. Go to a Teams Dashboard. If you have multiple Teams Dashboard, you can repeat this process if you wish to import metrics from the same or another Azure DevOps instance into other Teams Dashboards.
2. Click "My account".
3. Click "Integrations".
4. Click "New".
5. For "Platform", choose "JIRA".
6. For "Enabled", choose "Enabled", unless you wish to create an inactive integration first.
7. Click "Save" to create the integration
8. Once the integration is created, copy the "Webhook Key" that is shown. You will need this to configure the Columinity app in JIRA.

![addjira](https://github.com/user-attachments/assets/fe9a35be-5554-429c-baee-72148e9799d1)

Once the integration is created, you can configure the Columinity app in JIRA to start sending data to Columinity for metric calculation.

### 2. Installing the Columinity app in JIRA
The Columinity app can be installed from JIRA's marketplace.

_ℹ️ At this time, this app is only available to select customers and isn't published on the public marketplace yet. However, we can invite you to install an alpha version with a secure link through JIRA's ecosystem. Contact us at support@columinity.com_

Once the app is installed, you need to set the webhook key:

1. Log in to JIRA.
2. In the sidebar, click "Apps".
3. Click the bullets and choose "Manage apps".
4. Click the Columinity app in the sidebar.
5. Enter the Webhook Key provided by Columinity for your integration with JIRA.
6. Click "Save".

![addjira](https://github.com/user-attachments/assets/7f0b5289-ffcc-4991-a216-4e5f73f2c91c)

The plugin will now send metadata about work issues from all boards in JIRA to Columinity every 24 hours.

### 3. Mapping teams from Azure DevOps to Columinity
_The process below will be optimized after our alpha phase, as we learn more about the best way to support mapping. We also add support for a heartbeat to indicate that an integration is actively collecting metrics_

Although this integration receives data from all boards in your JIRA instance, it only calculates metrics for boards that have been mapped to teams in Columinity. This mapping has to be created manually for each team:

1. In the Teams Dashboard, locate a team you wish to map to a team in Azure Devops.
2. Click the bullets and then "Edit".
3. Scroll down and expand the "Advanced options".
4. Add a new meta data property called "jira_boardid". Its value should be the ID of the board in JIRA. You can determine the board ID by opening the board in JIRA and looking at the URL. For example, the board ID is 45 in 'https://yourcompany.atlassian.net/jira/software/c/projects/PROJ/boards/45', or 36 in 'https://christiaanverwijs.atlassian.net/jira/software/projects/TP/boards/36'.
5. Click "Save" to persist the changes.
6. Repeat for all other teams from Azure DevOps you wish to map. Any measures from unmapped teams will be ignored.

Once you're done mapping teams, you can check if metrics are received for each team by viewing a recent Team Report for that team (within the past month). A team report will show the most recent process metrics from at most 1 month back from the start date of the snapshot. This allows you to see changes over time in process metrics.

<img width="900" height="863" alt="mapadteams" src="https://github.com/user-attachments/assets/dbe06722-26e1-4c02-85dd-2b696c2737f9" />

## Data privacy and security

- This integration runs on JIRAs ecosystem. No credentials or security tokens are needed. The app only posts metadata from work issues (ID, start- and end date) to Columinity. This meta data is only used to calculate process metrics and is then discarded.

## Related resources
- [How we calculate flow metrics](https://columinity.com/wiki/How-we-calculate-flow-metrics)
- [How to configure and use the Azure DevOps Connector](https://www.columinity.com/wiki/How-to-configure-and-use-the-Azure-DevOps-Connector)
