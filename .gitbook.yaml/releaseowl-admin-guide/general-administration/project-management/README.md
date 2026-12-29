# Project Management

A project is the workspace where a team plans, builds and releases its SAP changes. This guide shows how to create a project, manage it, and set up its environments, users, integrations and roles.

## Prerequisites

* You need the **Admin** user type to create, archive or delete projects.
* To change the settings of a project, you must be an Admin or a Project Admin of that project.
* The environments, users and credentials you want to use must already be set up in the Administration View.

## Open the project list

1. In the left menu, select **Administration**.
2. Select **Projects**.

The list shows the name, description, type, creator and creation date of each project. Use **Filter** to find a project. The icons next to it sort the list, change the columns and refresh the list.

<figure><img src="../../../.gitbook/assets/The project list.png" alt="The project list"><figcaption><p>The project list</p></figcaption></figure>

## Create a project

1. At the top right, select **Create New Project**.
2. Fill in the fields.

| Field              | Required | Description                                                                                      |
| ------------------ | -------- | ------------------------------------------------------------------------------------------------ |
| **Name**           | Yes      | A unique name for the project.                                                                   |
| **Description**    | No       | A short text that explains what the project is for.                                              |
| **Project Prefix** | Yes      | A short identifier for the project. ReleaseOwl fills it in from the name, and you can change it. |
| **Project Type**   | Yes      | The type of SAP content the project manages. See the list below.                                 |



<figure><img src="../../../.gitbook/assets/The Create Project form.png" alt="The Create Project form"><figcaption><p>The Create Project form</p></figcaption></figure>

Select one of these project types:

* Multiverse
* SAP BTP (MTAR)
* SAP HANA XSA (MTAR)
* ABAP Cloud
* SAP On-Premise
* SAP CPI
* SAP Analytics Cloud
* SAP Datasphere
* SAP S/4HANA Public Cloud

<figure><img src="../../../.gitbook/assets/The project types.png" alt="The project types"><figcaption><p>The project types</p></figcaption></figure>

**Note:** check the name, prefix and type before you continue. They cannot be changed after the project is created.

3. Select **Create**. A message confirms that the project has been created.
4. Select **OK**. The new project appears in the list.

<figure><img src="../../../.gitbook/assets/The project has been created.png" alt="The project has been created"><figcaption><p>The project has been created</p></figcaption></figure>

## Manage a project

In the **Actions** column, select the three dots next to the project.

<figure><img src="../../../.gitbook/assets/The Actions menu of a project.png" alt="The Actions menu of a project"><figcaption><p>The Actions menu of a project</p></figcaption></figure>

| Option                | What it does                                                           |
| --------------------- | ---------------------------------------------------------------------- |
| **Project Settings**  | Opens the settings of the project.                                     |
| **Switch To Project** | Opens the project in the Project View, so you can start working in it. |
| **Archive**           | Moves a project you no longer use out of the active list.              |
| **Delete**            | Permanently removes the project.                                       |

### Archive a project

1. Select the three dots next to the project, and then select **Archive**.
2. Select **Archive** to confirm.

<figure><img src="../../../.gitbook/assets/Confirm the archive.png" alt="Confirm the archive"><figcaption><p>Confirm the archive</p></figcaption></figure>

### View archived projects

1. Select the three dots at the top right of the list, next to the refresh icon.
2. Change **Active** to **Archived**.

<figure><img src="../../../.gitbook/assets/Switch between active and archived projects.png" alt="Switch between active and archived projects"><figcaption><p>Switch between active and archived projects</p></figcaption></figure>

### Activate an archived project

1. Open the list of archived projects.
2. Select the three dots next to the project, and then select **Active**.

<figure><img src="../../../.gitbook/assets/The Actions menu of an archived project.png" alt="The Actions menu of an archived project"><figcaption><p>The Actions menu of an archived project</p></figcaption></figure>

3. Select **Activate** to confirm. The project moves back to the active list.

<figure><img src="../../../.gitbook/assets/Confirm the activation.png" alt="Confirm the activation"><figcaption><p>Confirm the activation</p></figcaption></figure>

While a project is archived, you cannot open its settings or switch to it.

### Delete a project

1. Select the three dots next to the project, and then select **Delete**.
2. Check the project name in the message, and then select **Delete** to confirm.

<figure><img src="../../../.gitbook/assets/Confirm the deletion.png" alt="Confirm the deletion"><figcaption><p>Confirm the deletion</p></figcaption></figure>

**Note:** a deleted project cannot be restored. If you may need it again, archive it instead.

## Project Settings

Select the three dots next to the project, and then select **Project Settings**. The settings are divided into tabs.

| Tab                  | What you set up                                                                 |
| -------------------- | ------------------------------------------------------------------------------- |
| **General**          | Description, default release pipeline, checks and components.                   |
| **Environments**     | The systems the project works with.                                             |
| **Users**            | Who can work in the project, and what they can do.                              |
| **ALM Integrations** | The connection to tools such as Jira or ServiceNow.                             |
| **Roles**            | The roles available in the project, and who has them.                           |
| **CVEs**             | Known security vulnerabilities to check for. Shown for SAP BTP (MTAR) projects. |

## General

<figure><img src="../../../.gitbook/assets/The General tab.png" alt="The General tab"><figcaption><p>The General tab</p></figcaption></figure>

| Field                          | Description                                                           |
| ------------------------------ | --------------------------------------------------------------------- |
| **Name**                       | The name of the project. It cannot be changed.                        |
| **Description**                | A short text about the project.                                       |
| **Project Prefix**             | The short identifier of the project. It cannot be changed.            |
| **Project Type**               | The type selected when the project was created. It cannot be changed. |
| **Release Pipeline (default)** | The release pipeline used by default in this project.                 |

### Additional Settings

| Setting                                                | What happens when it is on                                                                                     |
| ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
| **Attachments are mandatory for User Story Promotion** | A user story without an attachment cannot be promoted. An error message is shown until an attachment is added. |
| **Do not Approve without opening Task Details**        | Approvers must open the task details before they can approve.                                                  |
| **Enable User Story Component Field as Required**      | The component must be filled in when a user story is created or changed.                                       |

### Project Components

Components group user stories by area, for example FI or SD. Add the components that your project uses.

1. In **Project Components**, select **Add**.
2. Tick the components. Use **Search** and **Go** to find a component.
3. Select **OK**.

<figure><img src="../../../.gitbook/assets/Select the components of the project.png" alt="Select the components of the project"><figcaption><p>Select the components of the project</p></figcaption></figure>

The list shows the components created in the Administration View, under **Settings**, **Components**.

### On-Premise Settings

These settings are shown only for **SAP On-Premise** projects.

| Setting                                                        | What happens when it is on                                                |
| -------------------------------------------------------------- | ------------------------------------------------------------------------- |
| **Set Transport Description from User Story**                  | The description of the transport is filled in from the linked user story. |
| **Enable Project Field as Required during Transport creation** | The project must be filled in when a transport is created.                |
| **gCTS Transport via STMS Route**                              | gCTS transports are moved through the STMS route, like other transports.  |
| **Require Owner During Transport Creation**                    | The owner must be filled in when a transport is created.                  |



<figure><img src="../../../.gitbook/assets/The On-Premise settings.png" alt="The On-Premise settings"><figcaption><p>The On-Premise settings</p></figcaption></figure>

### CPI Settings

This setting is shown only for **SAP CPI** projects. In **CPI Governance Check**, select which checks are used for the CPI artifacts.

| Option                    | What it checks                               |
| ------------------------- | -------------------------------------------- |
| **CPI Lint**              | Technical standards and best practices.      |
| **CPI Design Guidelines** | The design guidelines for integration flows. |
| **Both**                  | CPI Lint and CPI Design Guidelines.          |



<figure><img src="../../../.gitbook/assets/The CPI Governance Check.png" alt="The CPI Governance Check"><figcaption><p>The CPI Governance Check</p></figcaption></figure>

When you finish, select **Save** at the top right.

## Environments

Add the systems that the project works with.

1. Select the **Environments** tab, and then select **Add**.
2. Tick the environments you need. Use **Search** to find an environment.
3. Select **Select**.

<figure><img src="../../../.gitbook/assets/Select the environments.png" alt="Select the environments"><figcaption><p>Select the environments</p></figcaption></figure>

4. If the changes come from this environment, tick **Source**.

<figure><img src="../../../.gitbook/assets/The environments of a project.png" alt="The environments of a project"><figcaption><p>The environments of a project</p></figcaption></figure>

To remove an environment from the project, select the **Delete** icon.

## Users

The **Users** tab shows everyone who can work in the project.

### Add users to the project

1. Select the **Users** tab, and then select **Add**.
2. Tick the users. Use **Search** to find a user.
3. Select **Select**.

<figure><img src="../../../.gitbook/assets/Select the users.png" alt="Select the users"><figcaption><p>Select the users</p></figcaption></figure>

**Note:** a user can be added only if they have the module of the project. For example, a user needs the SAP CPI module for an SAP CPI project. Admin users have all modules. To check the modules, see the **Manage Users** page.

### Choose what the user can do

| Access                         | What the user can do                                                                                                                                   |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Project Admin is ticked**    | Manage the project: change its settings, add or remove users, assign roles, set up ALM integrations, give deploy permission and approve project tasks. |
| **Not ticked, with a role**    | Only the actions allowed by the role.                                                                                                                  |
| **Not ticked, without a role** | View the project only: user stories, sprints, builds, tasks, deployments and reports.                                                                  |



<figure><img src="../../../.gitbook/assets/The users of a project.png" alt="The users of a project"><figcaption><p>The users of a project</p></figcaption></figure>

**Note:** a user can always approve or reject a task that is assigned to them in a release pipeline.

### Assign roles and deploy permission

1. Select the **lock** icon next to the user. The **Permissions** page opens.
2. Under **Roles**, tick the roles the user needs. To see what a role allows, select the icon under **Role Actions**.

<figure><img src="../../../.gitbook/assets/Assign roles to a user.png" alt="Assign roles to a user"><figcaption><p>Assign roles to a user</p></figcaption></figure>

3. Scroll down to **Environments**, and tick **Deploy** for each environment the user can deploy to.

<figure><img src="../../../.gitbook/assets/Give deploy permission.png" alt="Give deploy permission"><figcaption><p>Give deploy permission</p></figcaption></figure>

To remove a user from the project, select the **Delete** icon next to the user.

## ALM Integrations

Connect the project to the tool where your team manages its work.

1. Select the **ALM Integrations** tab, and then select **Add**.
2. Fill in the fields.

| Field                                 | Required | Description                                                                                                                                  |
| ------------------------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **Name**                              | Yes      | A name for the integration.                                                                                                                  |
| **Description**                       | No       | A short text about the integration.                                                                                                          |
| **External System**                   | Yes      | The tool you want to connect: Jira, 4Me, ServiceNow, Freshservice, Azure DevOps, Zoho Service Desk, SAP Cloud ALM or ReleaseOwl Integration. |
| **Credential**                        | Yes      | The credential for this tool. Create it first in **Credential Manager**.                                                                     |
| **Host URL**                          | Yes      | The address of the tool. You cannot type in this field.                                                                                      |
| **Disable writing of comments/notes** | No       | Tick this if ReleaseOwl should not write comments or notes in the external tool.                                                             |



<figure><img src="../../../.gitbook/assets/Create an ALM integration.png" alt="Create an ALM integration"><figcaption><p>Create an ALM integration</p></figcaption></figure>

3. Select **Save**.

## Roles

The **Roles** tab shows the roles you can use in the project. Here you can only view them. To create or change a role, see the **Manage Roles** page.

1. Select the **Roles** tab.

<figure><img src="../../../.gitbook/assets/The roles of a project.png" alt="The roles of a project"><figcaption><p>The roles of a project</p></figcaption></figure>

2. Select the **person** icon next to a role. The **Role Actions** tab shows what the role allows.

<figure><img src="../../../.gitbook/assets/The actions of a role.png" alt="The actions of a role"><figcaption><p>The actions of a role</p></figcaption></figure>

3. Select the **Users** tab to see who has this role in the project.

<figure><img src="../../../.gitbook/assets/The users of a role.png" alt="The users of a role"><figcaption><p>The users of a role</p></figcaption></figure>

## CVEs

A CVE is a publicly known security vulnerability. The **CVEs** tab keeps a list of the CVEs you want to check for. When the **Check SAP CVEs** scan is turned on in a build pipeline, ReleaseOwl checks each MTAR build against this list. A build that matches a CVE in the list fails.

The CVEs must be for **Java** or **Node.js** libraries. Each project has its own list.

1. Select the **CVEs** tab.

<figure><img src="../../../.gitbook/assets/The CVEs tab.png" alt="The CVEs tab"><figcaption><p>The CVEs tab</p></figcaption></figure>

2. Select **Add**, and fill in the fields. All fields are required.



| Field            | Description                                                                                                                                 |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **CVE ID**       | The public ID of the vulnerability, for example CVE-2023-12345.                                                                             |
| **Library Name** | The affected library. For Java, use groupId:artifactId, for example org.apache.logging.log4j:log4j-core. For Node.js, use the package name. |
| **Version**      | The affected version or range, for example 2.14.1 or >=2.0 && <2.15.0.                                                                      |



<figure><img src="../../../.gitbook/assets/Add a CVE.png" alt="Add a CVE"><figcaption><p>Add a CVE</p></figcaption></figure>

3. Select **Save**.

To change or remove a CVE, use the **Edit** and **Delete** icons in the list.
