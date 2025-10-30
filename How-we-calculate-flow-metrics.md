_This feature is currently in our alpha phase. This means we are testing it with a few select customers. The user experience may also not be ideal yet. If you are using this feature and run into issues, please let us know at support@columinity.com_

Columinity allows teams to integrate with platforms like JIRA or [Azure DevOps](https://www.columinity.docs/wiki/How-to-configure-and-use-the-Azure-DevOps-Connector) to calculate metrics based on how their work flows through their team. These metrics are typically used by Kanban teams to improve their collaboration, responsiveness and refinement. These metrics provide a useful source of data for teams to analyze and reflect upon. On this page, we explain how these metrics are calculated.

<img width="900" height="181" alt="metrics" src="https://github.com/user-attachments/assets/aa5db237-4306-4f24-a1aa-5dab82b8b6cf" />


## A 28-day Sampling Window
All flow metrics are calculated from a 28-day sampling window. All items started (but not necessarily completed) within that window are included. 

## Cycle Time
Cycle Time is "the average time it takes to complete one item, from start to finish". It indicates how long it typically takes to complete a work item, and can be used for forecasting. We calculate this metrics according to the Kanban definition:

1. Collect all work items that (first) started and (last) completed in the past 28 days. We consider an item "in progress" when it leaves the "To Do" state, and "done" when it hits the "Done" state.
2. For each work item, calculate the number of days between start and completion.
3. Calculate the time (in days) it takes to finish 85% of the work items. This is the SLA 85, or 85th percentile of the Service Level Agreement (SLA).
4. Calculate a 95% confidence interval with a 3.000 bootstrap sample.

## Work-in-Progress
Work-in-Progress (WIP) is "The time-weighted average number of work items in progress during the measured period". It indicates how many work items are typically in progress at the same time. Kanban shows that a lower WIP is generally better, as higher WIP can indicate dependency issues, low collaboration and lacking cross-functionality. We calculate this as follows:

1. Collect all work items that (first) started and (last) completed in the past 28 days. We consider an item "in progress" when it leaves the "To Do" state, and "done" when it hits the "Done" state.
2. For each work item, calculate the number of days between start and completion.
3. Calculate the time (in days) it takes to finish 85% of the work items. This is the SLA 85, or 85th percentile of the Service Level Agreement (SLA).
4. Calculate a 95% confidence interval with a 3.000 bootstrap sample.

## Throughput

## Little's Law





