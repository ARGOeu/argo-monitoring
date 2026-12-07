---
title: "Topology Configuration & Management"
sidebar_position: 16
sidebar_label: "Topology"
---

The Topology section allows tenant administrators to define and manage a set of monitored items for their tenant. This is the foundation of the monitoring system: before any status results, health reports, or alerts can be produced, the service must know what to monitor.

This document covers the concepts behind topology management, the recommended configuration workflow, and a full walkthrough of the corresponding topology section in our UI.

| 🔑 Access requirement: You must have the `tenant_admin` or `super_admin` role to create, edit, or delete topology items. |
| :---- |

## Core Concepts

### Why topology is required

Monitoring a system means knowing what is being observed and how those things are identified. Without this knowledge, the service has no foundation from which to produce meaningful results. Before the monitoring engine can track status, surface alerts, or report on the health of your environment, it needs a structured description of that environment: the items it should watch and how they are organized. This description is what you declare as a topology.

Think of the topology as the map your monitoring system reads from. Every result the service surfaces is correlated to an item on that map. If an item has not been declared, the system has no record of its existence and cannot monitor it. For this reason, topology declaration is the required first step before any monitoring results become available.

### Endpoints

An endpoint is the fundamental unit of the topology. It represents a single monitored item (a service/resource/host) identified by a unique service name and a URL. When an endpoint is declared, the service begins tracking its availability and health at the specified address.

Each endpoint has the following properties:

* **Type:** The category or type of the service being monitored. It is selected from a predefined dropdown list, for example, a webpage or a web API.
* **URL:** The address the service checks when monitoring this endpoint.
* **Labels:** Optional free-text tags for filtering and organizing endpoints.
* **Group:** Endpoints are organized in groups. Every endpoint must be assigned to at least one group. You can select an existing group or create a new one.
* **Friendly Name:** A human-readable name used to easily identify the endpoint in the interface. It can describe the monitored service in a more recognizable way than its URL, for example, "Helpdesk Web Portal".
* **Monitored:** Whether active monitoring is enabled for this endpoint. This can be toggled on or off.
* **Notifications:** Whether email notifications are sent when this endpoint's status changes.
* **Metadata:** Optional custom key-value pairs for storing additional information about the endpoint (e.g. `service_name: Helpdesk`).

### Groups

A group is a logical container that organizes related endpoints together. Groups make it easier to manage large topologies and to configure shared notification settings for a set of related services. They can also represent larger abstractions, such as service offerings that consist of different components.

Each group has a name and an optional list of contact email addresses. When notifications are enabled at the group level, the service sends alerts to those addresses when any endpoint in the group changes status.

Groups can be created either before endpoints or inline during the endpoint creation process.

### Topology Feed

A topology feed is the data source the service uses to populate the topology. It determines whether endpoints and groups are managed manually or synchronized automatically from an external source.

Topology feeds are divided into two categories: **Generic** and **Specific**.

#### Generic Feeds

Generic feeds provide general-purpose ways to manage or import topology information.

##### Internal

The Internal feed allows tenant administrators to manage endpoints and groups manually through the Topology UI.

This option provides full control over the topology. Administrators can create, edit, and delete groups and endpoints directly through the interface.

**Best for:** Tenants that want to manage their topology manually.

##### External

The External feed allows topology information to be retrieved from an external source.

The integration depends on the external source and its interface. The required configuration details should be discussed with the monitoring team.

**Best for:** Tenants that already maintain their topology in an external system and want to integrate it with the monitoring service.

##### CSV

The CSV feed imports topology information from a CSV file hosted at a URL accessible to the monitoring service.

The file must follow the expected topology structure so that the service can retrieve and process the endpoint and group information.

**Best for:** Tenants that maintain their topology in a CSV file and want to import it into the monitoring service.

#### Specific Feeds

Specific feeds are connectors developed for particular service catalogues or infrastructures. They retrieve service information from the corresponding source and make it available for monitoring.

##### DESY Marketplace

The DESY Marketplace exposes service information in a predefined format, making it easier to integrate with external monitoring systems.

If you use the same software or a similar catalogue solution, you can provide the relevant connector or API endpoint to the monitoring team. This allows the required information to be retrieved and your services to be monitored.

**Best for:** Teams using the DESY Marketplace software or another compatible service catalogue that exposes information in a standardized format.

##### Node Registry

The Node Registry connector retrieves information about the services provided by EOSC-Beyond Nodes.

The Node Registry is a service offered within the EOSC-Beyond project and used by the pilot Nodes to publish and expose their service information in a predefined format.

**Best for:** The EOSC-Beyond environment and Nodes publishing their service information through the Node Registry.

##### EOSC Beyond Service Catalogue

The EOSC Beyond Service Catalogue connector retrieves service information from Nodes that support the [EOSC-Beyond Resource Catalogue specification](https://providers.sandbox.eosc-beyond.eu/api/api-docs/resource-catalogue), making it available for monitoring purposes.

**Best for:** The EOSC-Beyond environment and Nodes that support the Resource Catalogue specification.

### Configuration Workflow

The recommended workflow for setting up a topology is:

1. **Configure the feed:** Open the Feed Configuration tab and select the appropriate feed type.
2. **Configure the selected feed:** Follow the configuration instructions for the selected feed. Some feeds require manual configuration, while others require coordination with the monitoring team.
3. **Create groups:** If you are using the Internal feed, open the Groups tab and create the groups that will organize your endpoints. You can also create a group inline when adding an endpoint.
4. **Add endpoints:** If you are using the Internal feed, open the Endpoints tab and add each monitored item, assigning it to a group and configuring its monitoring and notification settings.

When an external feed is used, endpoints and groups are imported from the configured source. Their information is therefore managed through that source rather than manually through the Groups and Endpoints tabs.

## User Interface

The Topology page is accessed from the tenant administration area by clicking the **Topology** menu item from the sidebar.

It contains four tabs: **Endpoints**, **Groups**, **Feed Configuration**, and **Documentation**.

![](/img/ui/image16.png)

*Selecting the Topology menu item from the sidebar on a new tenant.*

## Feed Configuration Tab

The Feed Configuration tab allows tenant administrators to select and configure the source from which the topology is obtained.

Open the **Feed Configuration** tab and select one of the available feed types. The configuration steps depend on the selected feed.

### Configuring the Internal Feed

1. Select **Internal** from the Generic feed options.
2. Click **Save** to apply the selection.
3. Open the **Groups** tab and create the groups required to organize your services.
4. Open the **Endpoints** tab and add the services you want to monitor.

Once configured, endpoints and groups can be managed manually through the Topology UI.

### Configuring the External Feed

1. Select **External** from the Generic feed options.
2. Contact the monitoring team to discuss the external topology source and the required integration.
3. Provide the information requested about the external source and its integration interface.
4. Follow the configuration instructions agreed with the monitoring team.
5. Click **Save** once the configuration is ready.

The required configuration parameters depend on the external source.

### Configuring the CSV Feed

1. Prepare a CSV file containing your topology information, following the structure illustrated in the [example topology file](https://docs.google.com/spreadsheets/d/1dJf535KY2QN0T6ZbR3b1rlvCIil1DSR5T0_NSLa7CQw).
2. Host the CSV file online so that the monitoring service can access it.
3. Select **CSV** from the Generic feed options.
4. Enter the URL of the hosted CSV file.
5. Click **Save** to apply the configuration.

The monitoring service reads the CSV file and builds the tenant topology from its contents.

### Configuring the DESY Marketplace Feed

1. Select **DESY Marketplace** from the Specific feed options.
2. Enter the URL of the DESY Marketplace feed in the required **URL** field.
3. If you use the DESY Marketplace software or a compatible catalogue solution, provide the relevant connector or API endpoint information to the monitoring team, if required.
4. Click **Save** to apply the configuration.

The monitoring service uses the provided feed URL to retrieve service information from the DESY Marketplace or a compatible service catalogue and make the services available for monitoring.

### Configuring the Node Registry Feed

1. Ensure that the relevant Node publishes its service information through the EOSC-Beyond Node Registry.
2. Select **Node Registry** from the Specific feed options.
3. Contact the monitoring team to confirm that the relevant integration is available and can be associated with your tenant.
4. Click **Save** to apply the selected feed.

The interface does not request a URL or other connection parameters when selecting this option. Any required integration details should be confirmed with the monitoring team.

### Configuring the EOSC Beyond Service Catalogue Feed

This connector retrieves service information from Nodes that support the [EOSC-Beyond Resource Catalogue specification](https://providers.sandbox.eosc-beyond.eu/api/api-docs/resource-catalogue), making it available for monitoring purposes.

To configure the feed:

1. Select **EOSC Beyond Service Catalogue** from the Specific feed options.
2. Enter the URL for each of the following resources:
   - **Service Groups URL**
   - **Service Endpoints URL**
   - **Service Endpoint Extensions URL**
3. Click **Save** to apply the configuration.

The connector uses these URLs to retrieve the service groups, service endpoints, and their associated extension data.
![](/img/ui/topology-feeds.png)

*Selecting the Feed Configuration tab and choosing a topology feed type from the available options.*

## Groups Tab

The Groups tab lists all groups defined in the tenant's topology. Each row displays the group **name**, the associated **contact emails** (if any), and action controls to **edit** or **delete** the group.

The tab includes a search field for filtering groups by name and a date selector. The date selector allows you to view changes captured in the topology day by day. Today's date (Latest) is always preselected by default, but you can go back in time.

![](/img/ui/image47.png)

*Viewing the topology groups of the tenant (example).*

### Adding a Group

Click **Add Group** in the top-right corner of the tab to open the Add Topology Group form.

![](/img/ui/image37.png)

*Selecting the Add Group button to add a new group.*

The form contains two sections:

* **Group Details:** Enter a Group name. This is the only required field and serves as the unique identifier for the group within the tenant's topology.
* **Notifications:** Toggle notifications on or off for this group. When notifications are enabled, a Contact Emails field appears. Enter one or more email addresses that will receive alerts when the status of any endpoint in this group changes. Additional addresses can be added by clicking **Add another email**.

Click **Add Group** to save the new group. Click **Back to Topology** to return to the Groups tab without saving.

![](/img/ui/image8.png)

*Filling in the group details and notification information and clicking Add Group to add a new group to the tenant.*

### Editing or Deleting a Group

Each group row in the list has two actions:

* **![](/img/ui/image20.png) Edit:** Opens the group form pre-filled with the existing values, allowing you to update the name or notification settings.
* **![](/img/ui/image40.png) Delete:** Permanently removes the group. Ensure no endpoints are assigned to the group before deleting it.

## Endpoints Tab

The Endpoints tab lists all endpoints in the tenant's topology. Each row displays the service name, URL, assigned group, monitoring status, and action controls.

The tab includes a search field for filtering endpoints by service name, URL, or group, as well as a dropdown to filter by group and a date selector. The date selector allows you to view changes captured in the topology day by day. Today's date (Latest) is always preselected by default, but you can go back in time.

![](/img/ui/image34.png)

*Viewing the tenant's available topology endpoints through the Endpoints tab.*

### Exporting Endpoints

The Endpoints tab provides an **Export as CSV** option above the endpoints table, alongside the search field. Select this option to export endpoint information in CSV format for further inspection or use in external tools.

This export option is separate from the **CSV** topology feed type described in the Feed Configuration section. The feed type imports topology data from a CSV file hosted at a URL, whereas **Export as CSV** exports endpoint information from the topology UI.

### Adding an Endpoint

Click **Add Endpoint** in the top-right corner of the tab to open the Add Topology Endpoint form.

![](/img/ui/image12.png)

*Selecting the Add Endpoint button to add a new endpoint in the topology.*

![](/img/ui/image41.png)

*Filling in information about a new endpoint.*

The form contains the following sections:

* **Endpoint Details:**
  * **Service Type:** Select a service type that correctly represents the type of endpoint, for example, a simple webpage (`webportal`), a JSON API (`api`), or an identity management service (`iam`).

    ![](/img/ui/image38.png)

    *Dropdown showing available service types. These are the default ones, but the system can configure more per tenant.*

  * **URL:** The URL where the endpoint resides.
  * **Friendly Name:** The human-readable name of the endpoint.
  * **Labels:** A comma-separated list of words that can be used to categorize endpoints when filtering, like tags.
* **Group:** Select an existing group from the Group dropdown to assign the endpoint to it. If no suitable group exists yet, click **Create new group** to create one without leaving the form.
* **Monitoring:** Toggle the Monitored switch to enable or disable active monitoring for this endpoint. Monitoring is enabled by default. When disabled, the service does not check the endpoint and no results are generated for it.
* **Notifications:** Toggle the Notifications switch to enable or disable email alerts for this endpoint. When enabled, notifications are sent according to the contact settings defined on the assigned group.
* **Metadata:** Attach custom key-value pairs to the endpoint. Metadata is optional and can be used to store additional context for the specific endpoint.

Click **Add Endpoint** to save. Click **Back to Topology** to return to the list without saving.

### Viewing, Editing or Deleting an Endpoint

Each endpoint row has three actions:

* **![](/img/ui/image30.png) View:** Views the endpoint form pre-filled with the existing values.
* **![](/img/ui/image20.png) Edit:** Opens the endpoint form pre-filled with the existing values.
* **![](/img/ui/image40.png) Delete:** Permanently removes the endpoint from the topology. The service will stop monitoring it immediately.

## Documentation Tab

The Documentation tab is meant to provide quick reference material for the Topology Management features directly within the interface.
