---
title: Projects
identifier: "cloudplatform@uioverview@projects"
parent: "uioverview"
weight: 500
---

## Overview

A project is the higher-level entity that groups together other entities and services. Devices, channels, dashboards, integrations, plugins and alarms are all linked to a specific project. Users may have access to multiple projects and projects can be shared across multiple users with different roles.

When a user registers to the Console, a new project is created by default. Users can create more projects as shown below. Project administrators can also add other users (via invitations) to the project by also assigning them the appropriate role for access control.

## User Roles

User roles are used to authorize access to a project. User roles are defined at the project level and are the following:

- **Administrators** have full project access. They can view, edit, create and delete entities and services within the project. Administrators can also invite other users to the project. When a user creates a new project, they are also administrator of the project.
- **Editors** can view, edit and create entities and services within the project. They do not have the delete permission.
- **Viewers** can only view entities and services within the project.

## Create a Project

Projects can be created via the Projects dialog at the right side of the NavBar. When creating a new project, users can specify:

- The project name
- Any project tags (optional)

{{% notice note %}}
The creator of a project automatically has the _administrator_ role in the project.
{{% /notice %}}

![Project Creation](/images/projects/create-project.gif?width=60pc)

{{% notice tip %}}
Having multiple smaller projects instead of a few bigger ones is a good practice. It allows to group together devices that conceptually are related and also allows for more fine-grained access control.
{{% /notice %}}

{{% notice warning %}}
It is not possible to combine information from different projects. For example, it is not possible to define a dashboard that shows data from devices that are created in different projects.
{{% /notice %}}

## Project View

The Project view is the home page of the current project. It is the first page shown after login and can also be opened from the **Project** entry in the sidebar. The page shows the project name and its tags. From the buttons at the top right, users with edit permission can edit the project, and project administrators can disable or enable it. When the project is disabled, a warning is shown at the top of the page.

![Project Info](/images/projects/project-view.png?width=60pc)

The view has three tabs: **Overview**, **Statistics**, and **Team & Settings**.

### Overview

The Overview tab summarizes the project fleet and the main resources of the project.

The cards at the top show:

- **Total Devices**, the number of devices in the project. Under the total, the card splits devices into **Active**, **Inactive**, and **Never seen**. A device is active when it has reported in the last 24 hours, inactive when its last report is older than 24 hours, and never seen when it has not reported yet. The card opens the Device List.
- **Active Devices**, the percentage of devices that are active in the last 24 hours. The card opens the Device List.
- **Low Battery**, the number of devices whose battery is at 3.7 V or lower. The card opens the Device Overview.
- **Raised Alarms**, the number of alarms that are currently raised, out of the alarms configured in the project. The card opens the Alarms page.

The **Fleet Map** shows where the project devices are. A device is placed on the map from its latest GPS position, or, when that is not available, from the project location assigned to the device. Devices that share the same coordinates are shown as one marker. Devices without a location are not placed on the map, and their number is shown in the legend.

Markers are colored by status: active, inactive, or never seen. A device with a raised alarm is highlighted. The filters above the map limit the markers to all devices, active, inactive, or never seen. An **Alarming** filter is also shown when at least one device on the map has a raised alarm. **Fit bounds** recenters the map on the markers that are currently visible.

Selecting a marker opens its details. A single device shows its name, status, location, last seen time, and a link to a raised alarm when one exists. **Open Device** opens that device. A marker that groups several devices shows the location name, how many devices are active, inactive, or never seen, and the list of devices at that location.

The **Raised Alarms** card lists the alarms that are currently raised. Each row shows the alarm name, the measurement and threshold, and how many devices are raised. Selecting a row opens that alarm. **View all** opens the Alarms page. When no alarm is raised, the card shows that the project is clear.

The **Quick Dashboards** card lists the project dashboards. Each row shows the dashboard name, its description, its tags, and how many widgets it has. Selecting a row opens that dashboard. **View all** opens the dashboards list.

The **Project Resources** card shows how many locations, transformations, integrations, plugins, and packages the project has. Selecting a resource opens the corresponding page.

### Statistics

The Statistics tab shows how the project devices have been reporting.

![Project Statistics](/images/projects/project-statistics.png?width=60pc)

The **Duration** setting selects the last day, the last week, or the last month. The **Window** setting groups that range by hour or by day. The hourly window is not available for the last month.

The tab then shows:

- **Active Devices**, how many devices reported in each window
- **Number of Points**, how many measurements were received in each window
- **Points per Device**, a table with the number of points reported by each device in the same windows. The table is shown when the project has up to 100 devices.

### Team & Settings

The Team & Settings tab shows who belongs to the project and the project details.

![Project Team and Settings](/images/projects/project-team-and-settings.png?width=60pc)

The **Project Users** card lists the project members:

- The user email
- The user role in the project
- The user status, which can be either "active" or "pending"
  - "active" users are the ones that have successfully joined the project
  - "pending" users are the ones that have been invited to the project but have not yet accepted the invitation. Pending invitations are shown to project administrators.

Project administrators can invite a user with the **Add** button, change a member's role, or remove a user from the project.

The **Information** card shows:

- The project status
- The project creation date
- The project last update date
- The project tags

## Edit a Project

To update a project, go to the Project view and click the edit button at the top right of the screen. The project name and the project tags can be updated. Users with the "viewer" role cannot update the project.

![Edit Project](/images/projects/edit-project.png?width=60pc)

## Add Users to Project

Project administrators can add other users to the project and assign them the appropriate roles for access control. The users are invited to the projects and can either accept or reject the pending invitation. The invited users must have registered to the Console before, otherwise the invitation request will fail. Note that currently, the invitation is **not** sent by email. Rather, the invited user will be notified when they login to the Console.

To add a user to the project (i.e., send an invitation), open the Project view, select the **Team & Settings** tab, and click the "Add" button at the "Project Users" card. Then, specify the email of the user (the email that they used to register their account to the Console), as well as the user's role in the project that specifies their permissions.

![Add Users](/images/projects/invite-users.png?width=60pc)

Now, the other user will need to accept the invitation to join the project. Upon user login, they are notified if there are pending invitations in two ways:

- An information message is shown at the top of the screen
- A red badge is shown in the Projects button at the right of the navbar at the top of the screen

![Invitation Notification](/images/projects/invitation-notification.png?width=60pc)

To reply to the invitation, the invited user needs to click the Projects button at the top right of the screen (must have a red badge as shown above), click the invitations tab and accept or reject the invitation.

![Invitation Reply](/images/projects/invitation-reply.png?width=60pc)

## Switching projects

Users can switch between projects by selecting the active project via the Projects dialog that opens with the button at the top right of the screen.

![Switch Project](/images/projects/switch-project.png?width=60pc)

The dialog shows:

- The projects that the user has joined, along with the user's role in each project, the project tags, the project creation and update dates. The projects list can be filtered based on the project status (enabled or disabled). The current project is also highlighted in the list.
- The pending invitations that the user needs to reply (accept or reject).

To switch to a different project, open the projects dialog and click on the desired project.

## Disable a project

When a project is disabled, only project administrators can login to the project and perform any action. Editors and viewers are not allowed to access the project, its entities and services. To disable a project, switch to the project, visit the Project view and click the Disable Project button at the top right of the screen.

![Disable Project](/images/projects/disable-project.png?width=60pc)

{{% notice note %}}
Only project administrators can enable or disable a project.
{{% /notice %}}

The disabled projects are shown in the projects list when the respective option is selected:

![Disabled Projects](/images/projects/disabled-projects.png?width=60pc)

The list only shows disabled projects on which the current user has an administrator role.

## Enable a project

Disabled projects can be re-enabled by project administrators. Enabling a project will restore access to editors and viewers. To enable a project, switch to the disabled project, visit the Project view and click the Enable Project button at the top right of the screen.

![Enable Project](/images/projects/enable-project.png?width=60pc)
