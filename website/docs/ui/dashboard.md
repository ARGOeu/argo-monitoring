---
title: "Tenant Dashboard"
sidebar_position: 3
sidebar_label: "Dashboard"
---

The Tenant Dashboard serves as the primary operational interface for monitoring service status, identifying underlying infrastructure issues, and reviewing availability trends.

By default, the dashboard is restricted to authenticated Tenant Administrators and Viewers, unless explicitly configured to be public. It is designed for hands-on operational use, incident investigation, and proactive troubleshooting.

It provides:

* A detailed operational view of all monitored services within a tenant. 	  
* Current Service(s) visibility. 	  
* Early detection of service degradation or missing monitoring data. 	

## Dashboard Layout & Structure

The dashboard interface is divided into a top-level alert banner followed by three distinct functional areas:

![](/img/ui/image17.png)

### Top Alert Banner

Displays immediate, high-priority notifications regarding severe infrastructure or service disturbances. For example, if critical problems occur, a prominent red alert bar flags the total number of critical services and specifies the names of the affected services. 	

![](/img/ui/image36.png)

If the failing checks is clicked on the right , there are displayed the latest failing checks in details 

![](/img/ui/image31.png)

![](/img/ui/image19.png)

The Dashboard includes a **Downtimes** banner that provides an overview of all ongoing and upcoming downtimes for the tenant, as shown in the image below. For more details, see the **Downtimes** section.

![](/img/ui/image13.png)

Hover over the banner to view the services currently affected by downtime, along with the scheduled start and end times for each downtime period.


The Dashboard also includes an **Incidents** banner that provides an overview of the tenant's active incidents.
The banner displays the total number of incidents and groups them  according to their current status, such as **New** and **In Progress**.Each incident is presented as a clickable entry showing its title and how long ago it was created or updated.
 Hover over an incident entry to view additional information, including:
* **Incident Title:** The name identifying the incident.
* **Creation Information:** The date and time the incident was created and the user who created it.
* **Last Updated:** The date and time of the latest incident update and, where available, the user who made the update.
* **Affected Service Groups:** The service groups associated with the incident.
Selecting an incident opens its corresponding entry in the **Incidents** section, where users can access further information and manage the incident.
![](/img/ui/image33.png)
For more details about incident management, see the **Incidents** section.

### Real-time Operational Summary

Directly below the banner, three dedicated widgets provide a snapshot of the tenant's current execution state:

![](/img/ui/image14a.png)

* **Tenant Status:** An indicator reflecting the overall infrastructure health (e.g., Critical, Warning, or Healthy).  
* **Services Metric:** The total number of monitored services, color-coded to show exactly how many are currently healthy, warning, or experiencing critical issues/unknown states.  
* **Failing Checks:** Displays the number of latest failing monitoring checks and provides access to their details.
* **Availability Today:** Displays the real-time, aggregated availability percentage of the entire infrastructure for the current day.

### Tenant-wide Availability Overview

A seven-day historical overview showing the tenant-wide availability for each day, together with the overall seven-day average. 

![](/img/ui/image14b.png)

It enables administrators to review:

* Daily availability percentages.  
* The overall running 7-day average across all combined services.

### Service Breakdown

The Service Breakdown section provides detailed per-service information.

![](/img/ui/image14c.png)

A granular list detailing individual service performance. For each service item, the interface maps out:

* Service Name: The specific name of the resource.  
* Status: A color-coded indicator for the  live status.  
* Avail (Week): The trailing weekly availability percentage.  
* Per Day (Last 7 Days): A visual block timeline mapping out daily status over the past week.

Tabs of (has problems, healthy) are also available, grouping services by status to highlight those requiring attention.

Finally, a search box at the top right of the Service Breakdown sessions is available and allows the user to search individual services. 

