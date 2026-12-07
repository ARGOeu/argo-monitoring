---
title: "Metrics Monitoring"
sidebar_position: 28
---

Monitoring the health and performance of services is essential for maintaining reliable infrastructure. ARGO Monitoring provides a dedicated Metrics Monitoring Dashboard, allowing users to inspect the latest monitoring results, identify problematic metrics, and quickly navigate to the corresponding status information.

The Metrics Monitoring Dashboard provides an overview of the latest evaluation results for the metrics associated with a tenant and a selected report. It brings together metric statuses, affected endpoints, service types, and monitoring groups, helping users identify potential problems and investigate them efficiently.

By combining summary information with filtering and search capabilities, users can focus on metrics that require attention without having to navigate through the entire monitoring dataset.

## What is Metrics Monitoring?

Metrics Monitoring provides a consolidated view of the latest evaluation results for each monitored metric within a tenant.

Each metric represents a specific monitoring check associated with a service endpoint. Its latest evaluation indicates whether the monitored functionality is operating as expected or requires investigation.

The dashboard organizes these results according to their status and provides direct access to the corresponding status timeline for further investigation.

## Core Concepts

### Why Use Metrics Monitoring?

1. **Identify problems quickly** – The dashboard highlights metrics with Critical or Warning results, allowing users to identify services that may require attention.
2. **Monitor service health** – Users can review the latest evaluation results across the metrics included in a selected report.
3. **Focus on relevant information** – Filtering and search capabilities make it easier to locate specific metrics, endpoints, or monitoring groups.
4. **Investigate monitoring results** – Users can navigate directly from a metric to its corresponding status timeline to examine its monitoring history.
5. **Inspect monitoring output** – Additional output from individual metric executions can be expanded to provide more details about the evaluation.

## View in the UI

The **Metrics Monitoring Dashboard** is accessible from the **Metrics** section of the tenant navigation menu.

At the top of the page, the dashboard displays the latest check results for the selected tenant and report. Users can select a monitoring report from the report selector located in the upper-right corner of the page.

Different reports may contain different sets of metrics.

The dashboard consists of the following main sections:

* **Report Selector**: Allows users to select the report whose metric evaluation results they want to inspect.
* **Active Metrics**: Displays the number of metrics reporting problems, including a breakdown by Critical and Warning severity.
* **Metrics Evaluated**: Displays the total number of metrics evaluated, together with the number of metrics having an OK result.

![](/img/ui/metrics-dashboard.png)

## Metrics Overview and Filters

The dashboard provides several filtering options to help users narrow down the displayed metrics.

### Filter by Metric

The **Metrics** filter allows users to select specific metrics from the available list. By default, all metrics are included.

### Filter by Status

Users can filter the results according to their monitoring status. The available filters are:

* **Problems** – Displays metrics reporting problems, including Critical and Warning results.
* **Critical** – Displays metrics with Critical results.
* **Warning** – Displays metrics with Warning results.
* **Unknown** – Displays metrics that could not be evaluated.
* **OK** – Displays metrics with an OK result.
* **All Metrics** – Displays all evaluated metrics, regardless of their status.

Each filter also displays the corresponding number of metrics, helping users understand the distribution of monitoring results.

### Search Metrics

The search field allows users to locate specific monitoring results by entering a metric name, endpoint, or group.

This is particularly useful when investigating a specific service or when looking for a metric associated with a particular monitoring group.

![](/img/ui/metrics-filters.png)

## List of Metrics

The metrics list displays the evaluation results matching the selected report and applied filters.

By default, the results are sorted by **severity and timestamp**, allowing the most relevant problems to be identified first.

For each metric, the following information is displayed:

* **Severity**: Indicates the result of the metric evaluation. Possible values include Critical, Warning, Unknown, and OK.
* **Service Type**: Identifies the type of service associated with the monitored endpoint.
* **Endpoint**: The hostname or address of the monitored service endpoint.
* **Group**: The monitoring group to which the endpoint belongs.
* **Timestamp**: The date and time of the latest metric evaluation.
* **Metric Name**: The name identifying the specific monitoring check.

![](/img/ui/metrics-list.png)

### View Metric Output

Each metric provides a **Show output** option, allowing users to expand the corresponding entry and inspect the output produced during the metric execution.

The output may contain execution information, debug logs, error messages, or the result returned by the monitoring check. For example, when a metric execution times out, the output may display an execution timeout message together with the available execution logs.

This information helps users understand the outcome of a metric evaluation and investigate the reason behind a particular monitoring result.

![](/img/ui/metrics-output.png)

### Navigate to the Status Timeline

The metric name is clickable and provides direct navigation to the corresponding entry in the **Status** section.

By selecting a metric, users are redirected to its status timeline, where they can investigate the monitoring history and examine the evolution of the metric's results.

This provides a convenient way to move from the overview of current metric results to a more detailed investigation of a specific monitoring check.
