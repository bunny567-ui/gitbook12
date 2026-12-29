# Manage Roles

A role is a set of actions that a user can do in a project, such as creating a user story or running a release pipeline. In Manage Roles, you create the roles and choose their actions. You then assign the roles to users in each project.

## Prerequisites

* You need the **Admin** user type.

## Open Manage Roles

1. In the left menu, select **Administration**.
2. Under **User Management**, select **Manage Roles**.

The list shows the name and description of each role. Use **Filter** to find a role.

<figure><img src="../../../.gitbook/assets/The list of roles.png" alt="The list of roles"><figcaption><p>The list of roles</p></figcaption></figure>

## Create a role

1. Select **Create Role**.
2. Enter the **Role Name**. The **Role Description** is optional.

<figure><img src="../../../.gitbook/assets/The Create New Role form.png" alt="The Create New Role form"><figcaption><p>The Create New Role form</p></figcaption></figure>

3. Select **Save**. The new role appears in the list.

Each role name must be unique. If the name is already used, a message is shown, and you have to enter another name.

<figure><img src="../../../.gitbook/assets/The role name is already used.png" alt="The role name is already used"><figcaption><p>The role name is already used</p></figcaption></figure>

**Next:** choose the actions of the role. A new role has no actions.

## Choose the role actions

1. Select the **pencil** icon next to the role. The **Role Actions** page opens.
2. Tick the actions that the role should allow. Clear the ones it should not allow.

<figure><img src="../../../.gitbook/assets/Choose the actions of the role.png" alt="Choose the actions of the role"><figcaption><p>Choose the actions of the role</p></figcaption></figure>

3. Select **Save** at the top right. A message confirms that the role is saved.

<figure><img src="../../../.gitbook/assets/The role is saved.png" alt="The role is saved"><figcaption><p>The role is saved</p></figcaption></figure>

You can also change the description here. The role name cannot be changed.

To see who has the role, select the **Users** tab.

## Delete a role

1. Select the **Delete** icon next to the role.
2. Check the role name in the message, and then select **Delete** to confirm.

<figure><img src="../../../.gitbook/assets/Confirm the deletion (1).png" alt="Confirm the deletion"><figcaption><p>Confirm the deletion</p></figcaption></figure>

**Note:** the role is also removed from all users who have it. Before you delete a role, check the **Users** tab.

## Role actions explained

The actions are grouped by area. The tables below explain each action.

<figure><img src="../../../.gitbook/assets/More role actions further down the page.png" alt="More role actions further down the page"><figcaption><p>More role actions further down the page</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/The last role actions on the page.png" alt="The last role actions on the page"><figcaption><p>The last role actions on the page</p></figcaption></figure>

### Change Management

**Change Management** is where the team plans and tracks its work in sprints and user stories, and moves each change from development through to production.

| Role Action                           | What it does                                                                                |
| ------------------------------------- | ------------------------------------------------------------------------------------------- |
| Create/Edit Sprint                    | Lets the user create a new sprint or change an existing one's name, dates or goal.          |
| Sync Sprints                          | Pulls the latest sprints in from the connected planning tool, such as Jira or Azure DevOps. |
| Cancel Sprint                         | Lets the user stop or close a sprint before it is finished.                                 |
| Create/Edit User stories              | Lets the user create a user story or change its details.                                    |
| Sync User stories                     | Pulls the latest user stories in from the connected planning tool.                          |
| Update User Story Status              | Lets the user change a story's status, for example from "In Progress" to "Done".            |
| Promote User stories                  | Moves a user story and all its linked changes to the next stage, for example DEV → QA.      |
| Change Release Pipeline of User Story | Lets the user switch which release pipeline a user story is deployed through.               |

### Pipelines

**Pipelines** is where the team sets up and runs the automated steps that build, test and deploy changes across SAP systems.

| Role Action                     | What it does                                                                                                          |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Create Build Pipeline           | Lets the user set up a new pipeline that builds and checks the code automatically.                                    |
| Edit Build Pipeline             | Lets the user change a build pipeline's stages or settings.                                                           |
| Run Build Pipeline              | Lets the user start a build pipeline run.                                                                             |
| Delete Build Pipeline           | Lets the user permanently remove a build pipeline.                                                                    |
| Archive/Active Build Pipeline   | Lets the user archive a build pipeline that isn't used, or make it active again.                                      |
| Create Release Pipeline         | Lets the user set up a new pipeline that deploys changes from one landscape to the next, for example DEV → QA → PROD. |
| Edit Release Pipeline           | Lets the user change a release pipeline's stages, approvals or target systems.                                        |
| Run Release Pipeline            | Lets the user start a deployment through a release pipeline.                                                          |
| Delete Release Pipeline         | Lets the user permanently remove a release pipeline.                                                                  |
| Abort Release Pipeline          | Lets the user stop a deployment that is in progress.                                                                  |
| Archive/Active Release Pipeline | Lets the user archive a release pipeline that isn't used, or make it active again.                                    |
| Force Continue On Schedule      | Lets the user deploy a user story straight away, without waiting for its scheduled deployment window.                 |

### Release Package

**Release Package** is where several changes are grouped into one bundle so they can be deployed together as a single release.

| Role Action                                | What it does                                                                                    |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| Create Release Package                     | Lets the user create a new bundle of user stories, transports or artifacts to release together. |
| Edit Release Package                       | Lets the user add or remove items in a release package or change its details.                   |
| Delete Release Package                     | Lets the user permanently remove a release package.                                             |
| Lock Release Package                       | Freezes a release package so nobody can change its contents.                                    |
| Unlock Release Package                     | Unfreezes a locked release package so it can be edited again.                                   |
| Promote Release Package                    | Moves the whole release package to the next stage, for example QA → PROD.                       |
| Change Release Pipeline of Release Package | Lets the user switch which release pipeline the package is deployed through.                    |
| Set Release Package Deployment Schedule    | Lets the user set when a release package is deployed.                                           |

### Transport Management

**Transport Management** is where ABAP transport requests are created, released, imported and tracked across the SAP landscape.

| Role Action                   | What it does                                                                                                |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Create Transport              | Lets the user create a new transport request in the SAP system from ReleaseOwl.                             |
| Edit Transport                | Lets the user change a transport's description or other details.                                            |
| Release Transport             | Releases a transport in the source system so it is ready to be imported.                                    |
| Import Transport              | Imports a transport into a target system such as QA or PROD.                                                |
| Sync Transports From SAP      | Pulls the latest transports from the SAP system into ReleaseOwl.                                            |
| Manage Critical Objects       | Lets the user keep the list of sensitive objects that need extra checks before they are moved.              |
| Retrofit Transports           | Copies changes from one track back into another, for example from the maintenance line to the project line. |
| Remove Transport From Project | Takes a transport out of the project so it is no longer tracked there.                                      |
| Promote Transports            | Moves a transport to the next stage in its pipeline.                                                        |
| Import via ToC                | Imports a Transport of Copies first, so the change can be tested before the real transport moves.           |
| Manage External Transports    | Lets the user handle transports that were created outside ReleaseOwl.                                       |

### gCTS Transport

**gCTS Transport** is where Git-based ABAP changes (gCTS) are merged between branches and any conflicts are fixed.

| Role Action                     | What it does                                                                       |
| ------------------------------- | ---------------------------------------------------------------------------------- |
| Create gCTS Merge Configuration | Lets the user set up rules for merging one gCTS branch into another.               |
| Edit gCTS Merge Configuration   | Lets the user change existing gCTS merge rules.                                    |
| Execute gCTS Merge              | Runs the gCTS branch merge.                                                        |
| Delete gCTS Merge Configuration | Lets the user permanently remove a gCTS merge configuration.                       |
| Resolve gCTS merge conflicts    | Lets the user fix conflicts that come up during a gCTS merge.                      |
| Resolve Transport Conflicts     | Lets the user fix clashes, for example when two transports change the same object. |

### CPI Management

**CPI Management** is where SAP Cloud Integration (CPI) packages and iFlows are tracked, configured, tested and deployed.

| Role Action                             | What it does                                                                                                 |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Add/Remove Packages from Project        | Lets the user choose which CPI packages the project manages.                                                 |
| Sync CPI Artifacts from CPI Environment | Pulls the latest iFlows and other artifacts from the CPI tenant.                                             |
| Assign User Story to CPI Artifact       | Links a CPI artifact to a user story so it moves along with that story.                                      |
| Edit IFlow Configuration                | Lets the user change an iFlow's externalized parameters (URLs, credentials, and so on) for each environment. |
| Download CPI Artifact                   | Lets the user download a CPI artifact as a zip file.                                                         |
| Rollback CPI Deployment                 | Puts the previously deployed version of an artifact back in place.                                           |
| Generate CPI Testcases                  | Creates test cases for iFlows automatically.                                                                 |
| Edit Import Settings                    | Lets the user set how CPI artifacts are imported or deployed into the target tenant.                         |
| Update CPI Testcases                    | Lets the user change existing CPI test cases.                                                                |
| Run CPI Testcases                       | Runs the CPI test cases to check the iFlows work correctly.                                                  |

### API Management

**API Management** is where API proxies and providers are tracked, configured and moved between API Management tenants.

| Role Action                             | What it does                                                                                |
| --------------------------------------- | ------------------------------------------------------------------------------------------- |
| Sync API Artifacts from API Environment | Pulls the latest API proxies, providers and other artifacts from the API Management tenant. |
| Assign User Story to API Artifact       | Links an API artifact to a user story so it moves along with that story.                    |
| Edit API Configuration                  | Lets the user change API settings, such as the target endpoint, for each environment.       |
| Download API Artifact                   | Lets the user download an API artifact.                                                     |
| Add/Remove Packages from Project        | Lets the user choose which API packages the project manages.                                |
| Edit Import Settings                    | Lets the user set how API artifacts are imported into the target tenant.                    |

### Integration Advisor

**Integration Advisor** is where message guidelines (MIGs) and mapping guidelines (MAGs) are tracked and moved between tenants.

| Role Action                                       | What it does                                                                             |
| ------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Add/Remove Artifacts from Project                 | Lets the user choose which MIGs and MAGs the project manages.                            |
| Sync Artifact from Environment                    | Pulls the latest MIGs and MAGs from the tenant.                                          |
| Assign User Story to Integration Advisor Artifact | Links a MIG or MAG to a user story so it moves along with that story.                    |
| Download Integration Advisor Artifact             | Lets the user download a MIG or MAG.                                                     |
| Edit Import Settings                              | Lets the user set how Integration Advisor artifacts are imported into the target tenant. |

### B2B Scenarios

**B2B Scenarios** is where Trading Partner Management artifacts, such as partner agreements, are tracked and moved between tenants.

| Role Action                               | What it does                                                             |
| ----------------------------------------- | ------------------------------------------------------------------------ |
| Add/Remove Artifacts from Project         | Lets the user choose which B2B artifacts the project manages.            |
| Edit Partner Directory Data Configuration | Lets the user change Partner Directory values for each environment.      |
| Download B2B Agreements                   | Lets the user download trading partner agreements.                       |
| Edit Import Settings                      | Lets the user set how B2B artifacts are imported into the target tenant. |

### SAP Analytics Cloud

**SAP Analytics Cloud** is where SAC content, such as stories and models, is moved from a source SAC tenant to a target one.

| Role Action                                    | What it does                                                                                        |
| ---------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Add/Remove Packages from Project               | Lets the user choose which SAC content packages the project manages.                                |
| Sync SAC Network Item from Sap Analytics Cloud | Pulls the latest Content Network items from SAC.                                                    |
| Assign User Story to SAC Network Item          | Links a SAC item to a user story so it moves along with that story.                                 |
| Edit SAC Package Configuration                 | Lets the user change a SAC package's settings for each target tenant.                               |
| Edit Import Settings                           | Lets the user set how SAC content is imported, for example whether existing content is overwritten. |

### SAP Datasphere

**SAP Datasphere** is where Datasphere packages, such as views and models, are tracked and moved between tenants.

| Role Action                      | What it does                                                                   |
| -------------------------------- | ------------------------------------------------------------------------------ |
| Add/Remove Packages from Project | Lets the user choose which Datasphere packages the project manages.            |
| Sync Package from Environment    | Pulls the latest packages from the Datasphere tenant.                          |
| Assign User Story to SDS Package | Links a Datasphere package to a user story so it moves along with that story.  |
| Edit SDS Package Configuration   | Lets the user change a package's settings for each environment.                |
| Edit Import Settings             | Lets the user set how Datasphere packages are imported into the target tenant. |

### SAP Public Cloud

**SAP Public Cloud** is where S/4HANA Public Cloud artifacts are tracked and moved between systems.

| Role Action                       | What it does                                                                      |
| --------------------------------- | --------------------------------------------------------------------------------- |
| Add/Remove Artifacts from Project | Lets the user choose which Public Cloud artifacts the project manages.            |
| Sync Artifact from Environment    | Pulls the latest artifacts from the Public Cloud system.                          |
| Assign User Story to PC Artifact  | Links a Public Cloud artifact to a user story so it moves along with that story.  |
| Edit Import Settings              | Lets the user set how Public Cloud artifacts are imported into the target system. |

### Central Business Configuration

**Central Business Configuration** is where CBC configuration content is tracked and moved between systems.

| Role Action                       | What it does                                                             |
| --------------------------------- | ------------------------------------------------------------------------ |
| Sync Artifact from Environment    | Pulls the latest CBC configuration artifacts from the system.            |
| Assign User Story to CBC Artifact | Links a CBC artifact to a user story so it moves along with that story.  |
| Edit Import Settings              | Lets the user set how CBC artifacts are imported into the target system. |

### RAP Application

**RAP Application** is where ABAP RESTful (RAP) applications are added to a project and managed there.

| Role Action            | What it does                                             |
| ---------------------- | -------------------------------------------------------- |
| Create RAP Application | Lets the user add a new RAP application to the project.  |
| Edit RAP Application   | Lets the user change a RAP application's settings.       |
| Delete RAP Application | Lets the user remove a RAP application from the project. |

### BTP Application

**BTP Application** is where SAP BTP applications, such as CAP or MTA apps, are added to a project and set up for build and deployment.

| Role Action            | What it does                                                                       |
| ---------------------- | ---------------------------------------------------------------------------------- |
| Create BTP Application | Lets the user add a new BTP application to the project.                            |
| Edit BTP Application   | Lets the user change a BTP application's repository, build or deployment settings. |
| Delete BTP Application | Lets the user remove a BTP application from the project.                           |

### Test Automation

**Test Automation** is where automated tests are set up and run to check changes before they move forward.

| Role Action               | What it does                                                                  |
| ------------------------- | ----------------------------------------------------------------------------- |
| Create Test Configuration | Lets the user set up a new automated test suite or connection to a test tool. |
| Edit Test Configuration   | Lets the user change an existing test setup.                                  |
| Run Test Configuration    | Runs the automated tests.                                                     |
| Delete Test Configuration | Lets the user permanently remove a test setup.                                |

### Monitoring

**Monitoring** is where scheduled deployments are followed and managed.

| Role Action     | What it does                                |
| --------------- | ------------------------------------------- |
| Modify Schedule | Lets the user change a deployment schedule. |
