Columinity provides many powerful ways to aggregate, analyze, and interpret the data collected from your teams. The "Insights"-page in the Team Report, Teams Dashboard, or Coaching Center brings many of these together. However, you can modify how these insights are generated with the "Statistical Settings"-dialog ("Settings"):

![image](https://github.com/user-attachments/assets/56d8702f-05ac-4bdb-b418-bf5c658e47c3)

We want to encourage teams and organizations to "play with the settings" to see what gives them the most valuable insights. The combination of settings most beneficial for noticing patterns will vary by organization, team, and purpose. To this end, the settings are set at the user level. This means that each user can use different settings if they wish.

## 1. Action status filter
The first dropdown allows you to show or hide how many actions (from "Actions") are associated with each factor in the model. The screenshot below shows action counts per factor (black circle with numbers, top right). Impeded actions (orange circle, top left) are always shown as they indicate requests for help by teams:

![image](https://github.com/user-attachments/assets/1812a03e-09b8-4a52-9569-33f60de34518)

You can choose between four options in the action status filter:

- **Show both open vs completed actions**: show both the number of uncompleted and completed actions per factor for the selected period.
- **Show only open actions**: only show the number of uncompleted actions per factor for the selected period.
- **Show only completed actions**: only show the number of completed actions per factor for the selected period.
- **Hide actions**: effectively turns off the overlay with action counts.

These settings allow you to identify patterns to better support teams. For example, improvement actions may center around a part of a part model or specific factors. This may indicate that teams need more support here. It could also indicate that other areas are ignored, perhaps because improvements are more challenging there. If impeded actions cluster in part of the model, teams need the most help there.

## 2. Comparison mode
The second dropdown instructs Columinity how to compare and color results.

![image](https://github.com/user-attachments/assets/c37fd5b1-2516-48e2-8412-4703e0aa9e94)

The following options are available:

- **Against benchmark**: the results are compared to the selected benchmark (dropdown #3)
- **Against previous period**: the results are compared with a previous period of your data (dropdown #4)
- **No comparison**: don't compare the results at all.

When results are compared against the benchmark or a previous period, Columinity colors the bar in each factor according to the result:

- **Green**: the current factor score is higher than the benchmark or the previous period
- **Orange**: the current factor score is similar to the benchmark or the previous period
- **Red**: the current factor score is lower than the benchmark or the previous period

These settings allow you to notice patterns in the results. For example, if factors color red in a particular area of the model, this indicates potential issues that teams face. It can also be a cause for celebration when certain regions are improving over time. We encourage users to avoid the "No comparison"-option as much as possible, as this effectively removes this powerful opportunity for pattern identification.

## 3. Comparison benchmark
The third dropdown allows you to select a benchmark for comparison. When you click a factor, the benchmark score is shown in the breakdown. If you picked "Against benchmark" for the comparison mode (dropdown #2), the factors will be colored red, green, or orange according to their difference from the benchmark. 

![image](https://github.com/user-attachments/assets/23bb9d76-597a-4040-a7f1-a437fb55eaf1)

Several benchmarks are available and resampled daily to remain actual. The various "Top 100" benchmarks are drawn from the 1.000 most recent teams for the selected model. Other benchmarks (e.g., by region and industry) are drawn from a sample of the 1.000 most recent teams for the selected model.

These settings allow you to compare the results against something else, which helps highlight differences, challenging areas, and areas of improvement. It can also draw attention to otherwise ignored areas or highlight where things are going well. The most realistic benchmark is always your historical data, so we encourage using "Against previous period" where possible. However, comparison against benchmarks can highlight blind spots.

## 4. Sampling window
The fourth dropdown allows you to specify the "sampling window" for the calculation:

![image](https://github.com/user-attachments/assets/f61c8336-adff-4711-a82e-6fcb66c8834b)

The sampling window is used to aggregate the results from teams so that there is a "current period" (of 1, 3, 6, or 12 months) and a "previous period" (also of 1, 3, 6, or 12 months) against which the changes (deltas) can be calculated. If data is available for both periods, the change is shown in each factor with an arrow going up (score improved) or going down (score decreased).

Why are sampling windows important? Columinity is built on the principle that teams are in the driver's seat. Some teams may use Columinity to run partial scans every week, while others may opt for a bi-monthly full scan. Because there is no forced rhythm to the scans (which rarely benefits teams), we instead intelligently aggregate all the scans in a particular window to allow you to base analysis and decisions on fresh (not outdated) data.

The diagram below shows different snapshots for four teams (A, B, C, D) over a period. The dotted squares represent the previous and current periods, which can be 1, 3, 6, or 12 months. The most recent snapshots from teams A, C, and D are aggregated in the current period, but those of teams A, B, and D are aggregated in the previous period. The two snapshots for Team D in the current period are intelligently "merged" to retain the most recent measure for each factor.

![image](https://github.com/user-attachments/assets/2c301963-e743-4daa-8162-aac93b9286bf)

The decision of what sampling window to pick depends on how often teams take scans in Columinity. A shorter window results in fresher data but requires frequent measurements (full or partial) by most teams. Aggregating results into more extensive periods tends to result in more stable scores—as more data is included—but may be less accurate if it includes snapshots from 6 or 12 months back.

## 5. Factors for overview (Teams Dashboard & Coaching Center only)
The fifth dropdown allows you to select which factors to show in the Teams Dashboard or Coaching Center dashboard. This setting does not impact the results shown under "Insights":

![image](https://github.com/user-attachments/assets/847f6684-793a-408b-afca-f06d210b1cd0)

## 6. Combine snapshots (Team Report only)
The Team Report shows the results of a single team. Under "Statistical Settings," you can specify if the results shown in the report should just be from the most recent scan ("No, only show most recent snapshot") or if they should reflect the most recent measure for each factor as measured in the past 12 months ("Yes, and use the most recent measure (max 12 months back"). This is useful when teams often use partial scans of different factors, but still want to see the overall results.

# Important: Don't attempt to standardized settings
