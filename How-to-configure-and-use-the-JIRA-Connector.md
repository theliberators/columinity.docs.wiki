_ℹ️ This feature is currently in our alpha phase. This means we are testing it with a few select customers. The user experience may also not be ideal yet. If you are using this feature and run into issues, please let us know at support@columinity.com_

Columinity allows teams to collect flow metrics from Atlassian JIRA through, specifically **cycle time**, **work-in-progress** and **throughput**. This provides a useful additional source of data to include when analyzing overall team effectiveness. Process metrics are available under "Insights" in the Team Report, Teams Dashboard and Coaching Center:

![integrations](https://github.com/user-attachments/assets/9e9f58bc-a06f-4a2c-ba88-99d6704220b5)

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

<img width="900" height="653" alt="addintegration" src="https://github.com/user-attachments/assets/94f48eff-237b-45b1-942c-8a5093ca5380" />

Once the plugin is active, it will push metadata about work issues to Columinity every 24 hours. A green checkmark will appear in front of the integration in Columinity (see above) to indicate successful communication. If communication has not yet happened, or there was a failure, a yellow warning sign will appear. However, one final step is required to see flow metrics though, which is to map teams from Azure DevOps to teams in Columinity.

### 3. Mapping teams from Azure DevOps to Columinity
Although this integration pulls metrics from all teams in an Azure DevOps instance, it only stores those that have been mapped to teams in Columinity. This mapping has to be created manually for each team.

![teammappings-jira](https://github.com/user-attachments/assets/ade446e9-18f2-4379-ad34-da02d1246cd4)

1. In the "Integrations" page (see previous step), click the bullets behind the Azure DevOps integration you wish to map teams for.
2. Click "Team mappings"
3. Under "Add mapping", select the remote board from the remote source based on its ID in JIRA. You can determine the board ID by opening the board in JIRA and looking at the URL. For example, the board ID is 45 in 'https://yourcompany.atlassian.net/jira/software/c/projects/PROJ/boards/45', or 36 in 'https://christiaanverwijs.atlassian.net/jira/software/projects/TP/boards/36'. If there is no list, all boards are either already assigned, or Columinity has not yet interacted with JIRA to retrieve the list. Return at a later time, and once a green checkbox shows for the JIRA integration (see above), to see available boards in JIRA. 
4. Under "Team to map to", select the team in Columinity to map the remote team or board to. If there is no list, all teams in Columinity are already assigned. It is not possible to assign multiple teams from JIRA to the same team in Columinity. However, you can remove an existing mapping for that team to make it available again.

Once you're done mapping teams, it can now take up to 24 hours for Columinity to retrieve flow metrics from Azure DevOps. A team report will show the most recent process metrics from at most 1 month back from the start date of the snapshot. This allows you to see changes over time in process metrics.

## Data privacy and security

- This integration runs on JIRAs ecosystem. No credentials or security tokens are needed. The app only posts metadata from work issues (ID, start- and end date) to Columinity. This meta data is only used to calculate process metrics and is then discarded.

## Related resources
- [How we calculate flow metrics](https://columinity.com/wiki/How-we-calculate-flow-metrics)
- [How to configure and use the Azure DevOps Connector](https://www.columinity.com/wiki/How-to-configure-and-use-the-Azure-DevOps-Connector)
