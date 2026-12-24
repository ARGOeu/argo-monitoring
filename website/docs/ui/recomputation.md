---
title: "Recomputations"
sidebar_position: 28
---

The availability and reliability results of a service are calculated based on the monitoring data collected over a specific period. In some cases, these results may be affected by issues such as incorrect monitoring results, unexpected monitoring behaviour, or other circumstances that require previously calculated results to be reviewed and recalculated.

**Recomputations allow previously calculated availability and reliability results to be recalculated for a past period when the original results need to be corrected.** This provides a way to address issues affecting historical monitoring data without changing the monitoring configuration or the results collected during the original period.

The recomputation process involves two distinct stages: **Requests** and **Recomputations**. These stages serve different purposes and are handled by different user roles.

A **Request** is submitted by a tenant administrator (`tenant_admin`) who identifies an issue affecting the calculated results and provides the relevant information, such as the affected reporting period, reports, and monitoring elements. The request describes the problem and explains why a recomputation is needed.

A **Recomputation**, on the other hand, is managed by a super administrator (`super_admin`). After reviewing a request, the super administrator defines the recalculation actions that determine how the monitoring data will be treated during the calculation. These actions may include changing monitoring result statuses, excluding specific metrics or groups, or ignoring data from specific monitoring sources.

A recomputation request can be associated with one or more recomputations, allowing a super administrator to define multiple corrections to address the same reported issue.

This separation ensures that **tenant administrators can report problems and request corrections, while super administrators retain control over the actual changes applied during the recomputation process**.

By providing a structured workflow for requesting, reviewing, and applying corrections, ARGO Monitoring Service makes it possible to address problems with historical availability and reliability results in a controlled and traceable way.

## Core Concepts

### Why Use Recomputations?

1. **Correct historical results** — Recalculate availability and reliability results when previously calculated values are affected by incorrect or problematic monitoring data.
2. **Report issues affecting calculations** — Allow tenant administrators to identify problems and submit requests for corrections to specific reporting periods.
3. **Define the required corrections** — Allow super administrators to specify how monitoring results should be treated during recalculation.
4. **Separate responsibilities** — Distinguish between users who report problems and administrators who define the actual recalculation actions.
5. **Maintain control and traceability** — Ensure that corrections to historical calculations are managed by authorized administrators.

## View in the UI

The Recomputations page provides access to the recomputation functionality for the selected tenant. It is divided into two main tabs: **Recomputations** and **Requests**.
If no recomputations have been defined for the selected tenant, the page displays the message *No recomputations found*.

Users can switch between these tabs to view the recomputations that have been defined and the requests submitted for the tenant.

### Recomputations

The **Recomputations** tab displays the recomputations defined for the selected tenant.

A recomputation defines the actual changes to be applied to monitoring data when recalculating availability and reliability results for a past period. Unlike a recomputation request, which describes an issue, a recomputation specifies the monitoring elements and recalculation actions that need to be considered during the calculation.

Super administrators use this section to manage recomputations and define the required corrections.

### Requests

The **Requests** tab displays the recomputation requests submitted by tenant administrators.

A request describes an issue affecting previously calculated availability and reliability results and provides the information needed by a super administrator to investigate the problem and determine whether a recomputation is required.

Tenant administrators use this section to access and follow the requests they have submitted, while super administrators use it to review and manage incoming requests.

Requests and recomputations are related but represent different stages of the process: a request describes the problem that needs to be addressed, whereas a recomputation defines the actual changes required to correct the results.


## Recomputations and Requests

The distinction between recomputation requests and recomputations is important when working with historical results.

| | Recomputation Request | Recomputation |
| :---- | :---- | :---- |
| **Purpose** | Reports an issue affecting calculated results. | Defines the corrections to be applied. |
| **Created by** | Tenant administrator (`tenant_admin`). | Super administrator (`super_admin`). |
| **Contains** | Information describing the issue, affected period, reports, and monitoring elements. | The actual monitoring elements and recalculation actions required. |
| **Role in the process** | Initiates the recomputation workflow. | Defines the recalculation that addresses the issue. |

A recomputation request does not itself modify monitoring results or define the exact corrections to be applied. It provides the information needed for the super administrator to investigate the reported issue and define one or more appropriate recomputations.

Similarly, a recomputation is not simply a record of the reported problem. It contains the actual instructions that determine how the affected results are handled during recalculation.

A single recomputation request can be associated with multiple recomputations, allowing different recalculation actions to address different aspects of the same reported issue.

## User Roles and Responsibilities

The recomputation workflow involves two administrative roles.

**Tenant Administrator (`tenant_admin`)**

Tenant administrators are responsible for identifying and reporting problems affecting the availability and reliability results of their tenant.

They can:

- Submit a recomputation request.
- Describe the issue affecting the calculated results.
- Specify the affected reporting period and relevant reports.
- Identify the monitoring elements related to the problem.
- Provide the information required for the super administrator to investigate the issue.

**Super Administrator (`super_admin`)**

Super administrators are responsible for reviewing recomputation requests and defining the actual corrections.

They can:

- Review requests submitted by tenant administrators.
- Investigate the reported issues.
- Determine which monitoring results need to be excluded or modified.
- Define one or more recomputations to address a request.
- Manage recomputation definitions and their execution.

This division of responsibilities ensures that the reported issue and the technical correction are handled separately, with the actual changes controlled by super administrators.

## Recomputations Workflow

The recomputation process follows a sequence of steps, starting with the identification of an issue and ending with the recalculation of the affected results.

1. **Report an issue** — A tenant administrator identifies incorrect or problematic availability and reliability results and submits a recomputation request.
2. **Review the request** — A super administrator examines the request and investigates the reported issue.
3. **Define recomputations** — The super administrator determines the monitoring elements and recalculation actions required to address the reported issue. One or more recomputations can be associated with the same request.
4. **Manage recomputation status** — The super administrator manages the status of each recomputation throughout the review and processing stages.
5. **Complete the recomputation** — Once the recalculation has been performed, the recomputation status is updated to `done`.

## Manage Recomputations

### Create a Recomputation

A recomputation allows availability and reliability results to be recalculated for a previously selected period. Depending on the issue being addressed, a recomputation can be defined to change monitoring result statuses, exclude specific metrics or groups, or ignore monitoring sources.

#### 1. Open the Declaration Form

Navigate to **Recomputations** from the tenant menu and select **Declare recomputation**.

#### 2. Configure Recomputation Details

The following fields are available in the **Recomputation details** section:

| Field | Description |
|---|---|
| **Report** | Select the report whose results need to be recalculated. |
| **Period start (UTC)** | Define the beginning of the period to be recalculated. |
| **Period end (UTC)** | Define the end of the period to be recalculated. |
| **Reason** | Explain why the recomputation is needed. |
| **Requester name** | Enter the name of the person requesting the recomputation. |
| **Requester email** | Enter the requester's email address. |
| **Associated request** | Optionally associate the recomputation with an existing recomputation request. |

The report, period, reason, requester name, and requester email are required.

**Important:** The period start and end are specified in UTC.

#### 3. Select a Recalculation Action

The **Recalculation action** section allows the selection of the action that describes how the results should be recalculated.

A recomputation can have **only one action**. The available actions are described below.

##### 3.1 Change Statuses

This action assigns a specific status to selected metrics for the entire recomputation period.

For each status change, the following fields are available:

| Field | Description |
|---|---|
| **Metric** | Select the metric whose status should be changed. Defaults to *Any metric*. |
| **Group** | Optionally restrict the change to a specific group. |
| **Service** | Optionally restrict the change to a specific service. |
| **Hostname** | Optionally restrict the change to a specific hostname. |
| **Status** | Select the status that should be assigned. This field is required. |

Multiple status changes can be added to the same recomputation.

**Example:** Assign the status *OK* to a particular metric for a selected service throughout the recomputation period.

##### 3.2 Exclude Metrics

This action excludes selected metrics from the recalculation. A metric can be excluded globally or restricted to specific groups, services, or hosts.

For each metric exclusion, the following fields are available:

| Field | Description |
|---|---|
| **Metric** | Select the metric to exclude. This field is required. |
| **Group** | Optionally restrict the exclusion to a specific group. Defaults to *Any group*. |
| **Service** | Optionally restrict the exclusion to a specific service. Defaults to *Any service*. |
| **Hostname** | Optionally restrict the exclusion to a specific hostname. Defaults to *Any hostname*. |

Multiple metric exclusions can be added to the same recomputation.

**Example:** Exclude a particular metric only for a specific service and hostname, while leaving the metric included for other services and hosts.

##### 3.3 Exclude Groups

This action excludes selected groups from the recalculation. The results associated with the selected groups are skipped when the recomputation is performed.

To configure this action:

1. Select **Exclude groups** from the **Action** dropdown.
2. In the **Groups** field, select one or more groups to exclude from the recalculation.

The selected groups are skipped when the results are recalculated.

##### 3.4 Ignore Monitoring Sources

This action excludes data from one or more monitoring sources for the entire recomputation period.

For each monitoring source, the following fields are available:

| Field | Description |
|---|---|
| **Monitoring host** | Enter the hostname of the monitoring source whose data should be ignored. This field is required. |
| **From (UTC)** | The beginning of the recomputation period. Automatically populated. |
| **To (UTC)** | The end of the recomputation period. Automatically populated. |

The **From** and **To** fields are automatically populated from the recomputation period and cannot be edited separately.

The **Add monitoring source** action allows additional monitoring hosts to be included.

**Example:** Ignore data from a monitoring host that was reporting incorrect measurements during the selected period.

#### 4. Declare the Recomputation

Before submission, the following information should be verified:

- The correct report is selected.
- The period covers the dates and times that need to be recalculated.
- The reason and requester details are provided.
- The appropriate recalculation action is selected.
- The action-specific configuration is correct.

Select **Declare recomputation** to submit the definition.

The newly declared recomputation appears in the **Recomputations** list.

### View a Recomputation

An existing recomputation can be viewed from the **Recomputations** page.

1. Navigate to **Recomputations** from the tenant menu.
2. Locate the recomputation in the list. The report filter can be used to narrow down the list.
3. Select the **View** icon in the **Actions** column.

The recomputation details page displays the information provided when it was declared, including its report, period, reason, requester details, configured action, and current status.

### Edit a Recomputation

An existing recomputation can be edited from the **Recomputations** page.

1. Navigate to **Recomputations** from the tenant menu.
2. Locate the recomputation to be updated. The report filter can be used to narrow down the list.
3. Select **Edit** in the **Actions** column.
4. The **Edit recomputation** page opens, displaying the existing values.

#### Update Recomputation Details

The following fields can be updated in the **Recomputation details** section:

- **Report** — Select the report whose results should be recalculated.
- **Period start (UTC)** — Set the beginning of the recalculation period.
- **Period end (UTC)** — Set the end of the recalculation period.
- **Reason** — Explain why the results need to be recalculated.
- **Requester name** — Update the requester's name.
- **Requester email** — Update the requester's email address.
- **Associated request** — Associate the recomputation with an existing request or select **No request** to remove the association.

Fields marked with an asterisk (*) are required.

#### Update the Recalculation Action

The existing action can be modified in the **Recalculation action** section.

- Each recomputation supports only one recalculation action.
- The configuration fields of the selected action can be updated.
- For actions that support multiple entries, additional entries can be added or existing entries removed.
- For **Ignore monitoring sources**, monitoring hosts can be added or removed. The **From (UTC)** and **To (UTC)** values are automatically determined by the recomputation period and cannot be edited separately.

#### Save Changes

1. Review the updated information.
2. Select **Save changes** to submit the modifications.
3. The updated recomputation is saved.

The page also displays a **Request body** panel with a live preview of the data that will be sent to the server.

**Note:** The current recomputation status is displayed next to the page title (for example, **Pending**). Status changes are managed separately through the **Change status** action on the Recomputations page.

### Change the Status of a Recomputation

The status of an existing recomputation can be updated directly from the **Recomputations** list.

1. Navigate to **Recomputations**.
2. Locate the recomputation whose status needs to be changed.
3. Select the **Change status** icon in the **Actions** column.
4. In the **Change Recomputation Status** dialog, select the desired status.
5. Select **Change status** to apply the update.

The available statuses are:

| Status | Description |
|---|---|
| `pending` | The recomputation is awaiting approval or further processing. |
| `approved` | The recomputation has been approved. |
| `rejected` | The recomputation has been rejected. |
| `done` | The recomputation has been completed. |

The dialog displays the current status. The **Change status** button is enabled when a status different from the current one is selected.

### Delete a Recomputation

An existing recomputation can be deleted from the **Recomputations** page.

1. Navigate to **Recomputations**.
2. Locate the recomputation to be deleted.
3. Select the **Delete** icon in the **Actions** column.
4. Confirm the deletion if prompted.

**Important:** Deleting a recomputation removes it. The selected entry should be verified before confirming the deletion.

## Manage Requests

The **Requests** tab provides access to the recomputation requests submitted by tenant administrators.

A recomputation request describes an issue affecting previously calculated availability and reliability results and contains the information needed for its investigation.

A request can be associated with one or more recomputations. This allows a super administrator to define multiple recalculation actions to address the same reported issue.


## Manage Recombination Requests

The **Requests** tab displays the recomputation requests submitted for the selected tenant. It provides actions for creating, viewing, editing, changing the status of, and deleting requests.

### Create a recomputation request

A new recomputation request can be submitted using the **New request** action.

<!-- Add the creation steps and form fields. -->

### View a recomputation request

The details of an existing request can be accessed from the **Requests** tab.

1. Open the **Requests** tab.
2. Find the request to be viewed.
3. Select **View** in the **Actions** column.

<!-- Add details about the View request page. -->

### Edit a recomputation request

An existing recomputation request can be updated from the **Requests** tab.

1. Open the **Requests** tab.
2. Find the request to be updated and select **Edit** in the **Actions** column.
3. The **Edit request** page opens with the existing request details pre-filled.
4. Update the required information in the relevant sections:
   - **The problem** — Update the **Problem description** to explain the issue that requires recalculation.
   - **Period and reports** — Update the **Period start (UTC)** and **Period end (UTC)**, and select the **Reports to recalculate**.
   - **Affected services and hostnames** — Select the services and hostnames affected by the reported problem.
   - **Contact details** — Update the requester's **Name** and **Email**, if necessary.
5. Select **Save changes** to submit the updates.

All fields marked with an asterisk (*) are required.

The **Back to requests** link returns to the Requests page without saving the changes.

### Change the status of a recomputation request

The status of an existing recomputation request can be updated from the **Requests** tab.

1. Open the **Requests** tab.
2. Find the request to be updated and select **Change status** in the **Actions** column.
3. The **Change Request Status** dialog opens, displaying the available status options. The current status is indicated with the **(current)** label.
4. Select the new status:
   - **Submitted**
   - **Under review**
   - **Approved**
   - **In progress**
   - **Completed**
   - **Rejected**
   - **Cancelled**
5. Optionally, enter an explanation in the **Reason for the change** field.
6. Select **Change status** to apply the update.

Select **Cancel** or close the dialog to exit without applying the change.

The **Reason for the change** field can be used to document why the request status was updated.

### Delete a recomputation request

An existing recomputation request can be deleted from the **Requests** tab.

1. Open the **Requests** tab.
2. Find the request to be deleted.
3. Select **Delete** in the **Actions** column.




