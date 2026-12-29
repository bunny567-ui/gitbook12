# Approval Task

This guide takes you through the approval process in ReleaseOwl from start to finish. You create a pipeline, add an Approval Task, choose who approves and how many approvals are needed, promote a user story, approve the task, and follow the progress.

## Prerequisites

* You need permission to create or edit release pipelines in the project.
* The approvers must be added as users of the project.
* If you assign the task to roles, each role must have enough users. To check, open Project Settings, select **Roles**, open the role, and select the **Users** tab.

## What is an Approval Task?

An Approval Task pauses the release pipeline until the assigned approvers sign off. The pipeline does not move to the next task until the approval is completed. If a deployment needs approval first, add the Approval Task **before** the Deployment Task.

## The approval flow

<figure><img src="../../../.gitbook/assets/The approval flow from start to finish (2).png" alt="The approval flow from start to finish"><figcaption><p>The approval flow from start to finish</p></figcaption></figure>

## Step 1: Create the pipeline

1. In the left menu, under Release, select **Release Pipelines**.
2. Select **New Release Pipeline**.
3. Choose one of these options:
   * **Create New Release Pipeline:** build the stages and tasks yourself.
   * **Import Release Pipeline:** use a pipeline saved as a JSON file. Select **Browse**, choose the file, and check the pipeline name.
4. Select **Create**.

<figure><img src="../../../.gitbook/assets/Create a new pipeline, or import one from a JSON file (1).png" alt="Create a new pipeline, or import one from a JSON file"><figcaption><p>Create a new pipeline, or import one from a JSON file</p></figcaption></figure>

**Next:** the pipeline opens, and you can add the Approval Task.

## Step 2: Add the Approval Task

1. Under **Add Stages**, select the stage.
2. Under Tasks, select **Add** and choose the Approval Task. In an imported pipeline, select the task that is already there. The task details open on the right.
3. Fill in the fields.

| Field                               | Type                            | Description                                                                                                                |
| ----------------------------------- | ------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **Name**                            | Text                            | Task name. Only letters, numbers, underscores (\_) and periods (.) are permitted.                                          |
| **Description**                     | Text                            | Message conveyed to the task performer.                                                                                    |
| **Assign To**                       | User / Role / Custom / Promoter | Who can approve the task. See Step 3.                                                                                      |
| **Approval Rule**                   | Dropdown                        | How many approvals are needed. Not shown for Promoter. See Step 4.                                                         |
| **Number of users to approve**      | Number                          | The minimum number of approvals. Shown only for the rules with a number.                                                   |
| **Promoter cannot be the approver** | Checkbox                        | The user who promoted the change cannot approve or reject this task. Not shown for Promoter.                               |
| **Disable email notification**      | Checkbox                        | Approvers do not receive the approval email link. They are notified only of the final status and have to look in My Tasks. |
| **Approval message required**       | Checkbox                        | A comment is mandatory for every Approve or Reject. This keeps a record of why each decision was made.                     |
| **Message**                         | Rich text                       | Instruction shown to the task approver.                                                                                    |

**Next:** decide who can approve the task.

## Step 3: Choose who approves

In **Assign To**, select one of the four assignment types.

| Assign To | Who approves                                                      | When to use it                                                                                                          |
| --------- | ----------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| User      | The users you select by name.                                     | You know exactly who has to approve.                                                                                    |
| Role      | The users who have the selected roles.                            | The approval belongs to a function, such as Release Manager, and not to one person.                                     |
| Custom    | The users in the roles linked to the component of the user story. | Different components need different approvers.                                                                          |
| Promoter  | The user who promoted the change.                                 | The promoter should check and confirm before the pipeline continues. This is a self-check, not an independent approval. |

Then select the approvers:

* **User:** open the user selection, tick every person who should be able to approve, and select **Select**. After an import, check the users, because you may need to select them again.
* **Role:** select one or more roles.
* **Custom:** select the plus icon. In **Custom Role Map**, select the component and its roles, and then select **Add**. Repeat this for each component.

<figure><img src="../../../.gitbook/assets/Linking a component to its roles (2).png" alt="Linking a component to its roles"><figcaption><p>Linking a component to its roles</p></figcaption></figure>

To use the same components and roles in another pipeline, select **Export Roles** here and **Import Roles** in the other pipeline.

* **Promoter:** nothing more to select. There is no approval rule, so continue with Step 5.

<figure><img src="../../../.gitbook/assets/A task assigned to the promoter (2).png" alt="A task assigned to the promoter"><figcaption><p>A task assigned to the promoter</p></figcaption></figure>

**Next:** for User, Role and Custom, choose the approval rule.

## Step 4: Choose the approval rule

In **Approval Rule**, select how many approvals the task needs. The list shows only the rules for the assignment type you chose.

| Approval rule                             | Available for      | The task is completed when                 |
| ----------------------------------------- | ------------------ | ------------------------------------------ |
| At least one user should approve          | User, Role, Custom | Any one approver approves.                 |
| All users must approve                    | User               | Every assigned user approves.              |
| Number of users must approve              | User               | The number of users you set have approved. |
| One user from each role must approve      | Role, Custom       | Every role has at least one approval.      |
| Number of users to approve from each role | Role, Custom       | Every role reaches the number you set.     |

<br>

<figure><img src="../../../.gitbook/assets/The rules for User (2).png" alt="The rules for User"><figcaption><p>The rules for User</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/The rules for Role (2).png" alt="The rules for Role"><figcaption><p>The rules for Role</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/The rules for Custom, which are the same as for Role (2).png" alt="The rules for Custom, which are the same as for Role"><figcaption><p>The rules for Custom, which are the same as for Role</p></figcaption></figure>

### 4.1 At least one user should approve

The first approval completes the task. The other approvers do not need to do anything.

**Example:** Four users are assigned. Any one of them approves, and the pipeline continues.

<figure><img src="../../../.gitbook/assets/At least one user should approve (2).png" alt="At least one user should approve"><figcaption><p>At least one user should approve</p></figcaption></figure>

### 4.2 All users must approve

The task waits until every assigned user has approved.

**Example:** Four users are assigned, so all four must approve. If one has not approved, the pipeline does not continue.

<figure><img src="../../../.gitbook/assets/All users must approve (2).png" alt="All users must approve"><figcaption><p>All users must approve</p></figcaption></figure>

### 4.3 Number of users must approve

Enter the minimum number of approvals in **Number of users to approve**. It must be at least 1 and not more than the number of users you selected.

**Example:** Four users are assigned and the number is 2. Any two of them approve, and the pipeline continues.

<figure><img src="../../../.gitbook/assets/Number of users must approve, with the number set to 2 (2).png" alt="Number of users must approve, with the number set to 2"><figcaption><p>Number of users must approve, with the number set to 2</p></figcaption></figure>

### 4.4 One user from each role must approve

Every role needs at least one approval. For Custom, these are the roles linked to the component.

**Example:** Four roles are assigned. At least one user from each of the four roles must approve.

<figure><img src="../../../.gitbook/assets/One user from each role must approve (2).png" alt="One user from each role must approve"><figcaption><p>One user from each role must approve</p></figcaption></figure>

### 4.5 Number of users to approve from each role

Every role must reach the number on its own. Extra approvals from one role do not count for another.

**Example:** Four roles are assigned and the number is 2. Two users from each role must approve, so at least eight approvals are needed.

<figure><img src="../../../.gitbook/assets/Number of users to approve from each role (2).png" alt="Number of users to approve from each role"><figcaption><p>Number of users to approve from each role</p></figcaption></figure>

**Next:** save the pipeline.

## Step 5: Save the pipeline

1. Go to **Advanced settings** and fill in the optional settings if you need them.
2. Select **Save**. A success message appears.

<figure><img src="../../../.gitbook/assets/The pipeline is saved (2).png" alt="The pipeline is saved"><figcaption><p>The pipeline is saved</p></figcaption></figure>

**Next:** use the pipeline for a user story.

## Step 6: Promote a user story

1. In the left menu, under Change Management, select **User Stories**.
2. Open the user story. To add a new one, select **Create New User Story**, enter the summary, select **Create**, and then open it.
3. In **Release Pipeline**, select your pipeline.
4. If the pipeline has Custom approvals, select the **Component**.
5. If the user story has nothing to deploy, tick **No Artifacts**.
6. Select **Save**, and then select **Promote**.

<figure><img src="../../../.gitbook/assets/The user story, with Save and Promote at the top right (1).png" alt="The user story, with Save and Promote at the top right"><figcaption><p>The user story, with Save and Promote at the top right</p></figcaption></figure>

The pipeline starts. In the User Stories list, **Pipeline Stage** shows the current stage and **Pipeline Status** shows the task that is waiting.

<figure><img src="../../../.gitbook/assets/The user story is waiting for an approval (1).png" alt="The user story is waiting for an approval"><figcaption><p>The user story is waiting for an approval</p></figcaption></figure>

**Next:** the approvers receive the task.

## Step 7: Approve or reject the task

### 7.1 Make your decision

1. Sign in as an approver. In the left menu, select **My Tasks**.
2. Select **Approve** or **Reject** in the Action column, or open the task to see its details first.

<figure><img src="../../../.gitbook/assets/An approval task in My Tasks (2).png" alt="An approval task in My Tasks"><figcaption><p>An approval task in My Tasks</p></figcaption></figure>

3. In the task, check the user story, and then select **Approve** or **Reject**. If a message is required, enter your comment.

<figure><img src="../../../.gitbook/assets/An approval task waiting for a decision (2).png" alt="An approval task waiting for a decision"><figcaption><p>An approval task waiting for a decision</p></figcaption></figure>

* **Reject:** the pipeline does not continue.
* **Approve:** your approval is counted, and ReleaseOwl checks the approval rule.

### 7.2 If the rule is met

The task is completed, and the pipeline continues with the next task. With "At least one user should approve", this happens after the first approval. The task shows who approved it in **Completed By**.

<figure><img src="../../../.gitbook/assets/A completed task, showing who approved it and when (2).png" alt="A completed task, showing who approved it and when"><figcaption><p>A completed task, showing who approved it and when</p></figcaption></figure>

### 7.3 If more approvals are needed

1. **Waiting for another approval** is shown to you in My Tasks.

<figure><img src="../../../.gitbook/assets/Waiting for another approval, in My Tasks (2).png" alt="Waiting for another approval, in My Tasks"><figcaption><p>Waiting for another approval, in My Tasks</p></figcaption></figure>

2. Select it to see who has approved and who is pending. The same details are shown when you open the task.

<figure><img src="../../../.gitbook/assets/All users must approve the task after the first of four approvals (2).png" alt="All users must approve: the task after the first of four approvals"><figcaption><p>All users must approve: the task after the first of four approvals</p></figcaption></figure>

3. The approvers who are still needed see **Approve** and **Reject**.

<figure><img src="../../../.gitbook/assets/The task as seen by a user who still has to approve (2).png" alt="The task as seen by a user who still has to approve"><figcaption><p>The task as seen by a user who still has to approve</p></figcaption></figure>

4. When the last approval that is needed arrives, the task is completed. Approvers who were not needed show **No action**.

What you see for each rule:

**All users must approve:** every user must show Approved.

<figure><img src="../../../.gitbook/assets/All four users have approved (2).png" alt="All four users have approved"><figcaption><p>All four users have approved</p></figcaption></figure>

**Number of users must approve:** **Required Approvals** shows the number that is needed.

<figure><img src="../../../.gitbook/assets/One of the two required approvals is done (2).png" alt="One of the two required approvals is done"><figcaption><p>One of the two required approvals is done</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/Both required approvals are done, and the other users show No action (2).png" alt="Both required approvals are done, and the other users show No action"><figcaption><p>Both required approvals are done, and the other users show No action</p></figcaption></figure>

**One user from each role must approve:** the users are listed under their roles. When a role has its approval, the other roles can still be pending.

<figure><img src="../../../.gitbook/assets/Developer has its approval, and Tester is still pending (2).png" alt="Developer has its approval, and Tester is still pending"><figcaption><p>Developer has its approval, and Tester is still pending</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/Both roles have an approval, and the task is completed (2).png" alt="Both roles have an approval, and the task is completed"><figcaption><p>Both roles have an approval, and the task is completed</p></figcaption></figure>

**Number of users to approve from each role:** **Required Approvals** is the number needed from each role.

<figure><img src="../../../.gitbook/assets/Each role has reached the required number, which is 1 (2).png" alt="Each role has reached the required number, which is 1"><figcaption><p>Each role has reached the required number, which is 1</p></figcaption></figure>

**Next:** follow the task until the pipeline is finished.

## Step 8: Check the status in Pipeline Activity

### 8.1 Open Pipeline Activity

1. Open the task from My Tasks and select **Pipeline Activity**.
2. Select a stage to see its tasks. A green line marks a completed task, and an orange line marks the task that is waiting.

<figure><img src="../../../.gitbook/assets/The first task is completed and the second one is waiting (2).png" alt="The first task is completed and the second one is waiting"><figcaption><p>The first task is completed and the second one is waiting</p></figcaption></figure>

3. For Role and Custom tasks, select the role names in **Assigned To** to see who can approve.

<figure><img src="../../../.gitbook/assets/The users who can approve, with their roles (2).png" alt="The users who can approve, with their roles"><figcaption><p>The users who can approve, with their roles</p></figcaption></figure>

### 8.2 Open the View Approval Details dialog

Under the task, select **View Approval Details**. It is available for every rule except "At least one user should approve", where one approval completes the task.

| What it shows                  | Description                                                             |
| ------------------------------ | ----------------------------------------------------------------------- |
| **Approval Rule**              | The rule set for the task.                                              |
| **Required Approvals**         | The number of approvals needed. Shown only for the rules with a number. |
| **Assigned users** or **Role** | The approvers. For Role and Custom, they are grouped by role.           |
| **Pending**                    | The approval is still needed.                                           |
| **Approved**                   | The user has approved. The date, the time and the comment are shown.    |
| **No action**                  | The user did not act, and the approval is no longer needed.             |

<br>

<figure><img src="../../../.gitbook/assets/User three users have approved and one is pending (2).png" alt="User: three users have approved and one is pending"><figcaption><p>User: three users have approved and one is pending</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/User, with a number one of two approvals is done (2).png" alt="User, with a number: one of two approvals is done"><figcaption><p>User, with a number: one of two approvals is done</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/Custom one user from each role has approved (2).png" alt="Custom: one user from each role has approved"><figcaption><p>Custom: one user from each role has approved</p></figcaption></figure>

### 8.3 Waiting or Completed?

| Where you look    | Task is waiting                                                        | Task is completed                                                |
| ----------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------- |
| My Tasks          | **Approve / Reject** or **Waiting for another approval**               | The task leaves the list. Your own approval is shown in History. |
| Task page         | Status is **Needs to take action** or **Waiting for another approval** | **Approval Details** shows who approved.                         |
| Pipeline Activity | Status is **WAITING**, with an orange line                             | Status is **COMPLETED**, with a green line and an End Time       |
| User Stories list | **Pipeline Status** shows the name of the waiting task                 | **Pipeline Status** shows the next task                          |

**Note:** on the task page, **Pipeline Status** is the status of the whole pipeline and not of the task. It can show Waiting for a completed task, because a later task is still waiting.

<figure><img src="../../../.gitbook/assets/One completed and one waiting task in Pipeline Activity (2).png" alt="One completed and one waiting task in Pipeline Activity"><figcaption><p>One completed and one waiting task in Pipeline Activity</p></figcaption></figure>

When all tasks in a stage are completed, the next stage starts.

<figure><img src="../../../.gitbook/assets/Three stages are completed, and the next stage has started (1).png" alt="Three stages are completed, and the next stage has started"><figcaption><p>Three stages are completed, and the next stage has started</p></figcaption></figure>

**Next:** look back at the approvals at any time.

## Step 9: See the history

### 9.1 Your approval history

1. In **My Tasks**, tick **History** at the top right. The list shows your past tasks, with **Completed On**, **Completed By** and the result, such as **Approved**.

<figure><img src="../../../.gitbook/assets/Past approval tasks in My Tasks (2).png" alt="Past approval tasks in My Tasks"><figcaption><p>Past approval tasks in My Tasks</p></figcaption></figure>

2. Select the arrow at the end of the row to open the task. **Approval Details** shows each approver with the status, the date and time in **Acted On**, and the comment.

<figure><img src="../../../.gitbook/assets/A past task with its approval details (2).png" alt="A past task with its approval details"><figcaption><p>A past task with its approval details</p></figcaption></figure>

3. Clear **History** to return to the open tasks.

### 9.2 Pipeline history

In Pipeline Activity, select **History** at the top right. The list shows each run of the pipeline for the user story: who triggered it, when, the current stage and the current task.

<figure><img src="../../../.gitbook/assets/The pipeline history of a user story (2).png" alt="The pipeline history of a user story"><figcaption><p>The pipeline history of a user story</p></figcaption></figure>
