# Approval Task

This guide explains the Approval Task in ReleaseOwl from start to finish: what it is, how to add it to a release pipeline, how to choose the approvers and the approval rule, how to approve a task, and how to follow the approvals.

### **Prerequisites**

* You must have permission to create or edit release pipelines in the project.
* The approvers must be added as users of the project.
* For **Role** and **Custom** assignments, ensure that each role has a sufficient number of users assigned. To verify, open **Project Settings**, select **Roles**, open the required role, and select the **Users** tab.

### Approval Task

An Approval Task pauses the release pipeline until the assigned approvers provide their approval. The pipeline proceeds to the next task only after the approval is completed. If a deployment requires approval, add the **Approval Task** before the **Deployment Task** in the pipeline.

#### **Approval Task Workflow**

1. When a user story is promoted, the release pipeline proceeds to the **Approval Task**.
2. The task is sent to the assigned approvers and appears in their **My Tasks** page.
3. Each approver reviews the task and selects **Approve** or **Reject**.
4. ReleaseOwl evaluates the approval rule. If additional approvals are required, the task remains in the waiting state.
5. Once the approval rule is satisfied, the pipeline proceeds to the next task, usually the **Deployment Task**. If the task is rejected, the pipeline does not proceed.

<figure><img src="../../../.gitbook/assets/image (2510).png" alt=""><figcaption></figcaption></figure>

### Create a pipeline and add an Approval Task

1. In the left menu, under **Release**, select **Release Pipelines**.
2. Select **New Release Pipeline**.
3. Choose one of the following options:
   * **Create New Release Pipeline:** Create the pipeline stages and tasks manually.
   * **Import Release Pipeline:** Import a pipeline from a JSON file. Select **Browse**, choose the JSON file, and verify the pipeline name.
4. Select **Create** to create the release pipeline.

<figure><img src="../../../.gitbook/assets/image (2511).png" alt=""><figcaption></figcaption></figure>

##### **Add the Approval Task**

1. Under **Add Stages**, select the required stage.
2. Under **Tasks**, select **Add**, then choose **Approval Task**. If you are using an imported pipeline, select the existing Approval Task. The task details open on the right.

##### **Approval Task Fields**

Configure the following fields in the **Approval Task** details panel.

| Field                               | Type                            | Description                                                                                                                                                                                                                                                 |
| ----------------------------------- | ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Name**                            | Text                            | Enter a task name. Only letters, numbers, underscores (\_) and periods (.) are allowed.                                                                                                                                                                     |
| **Description**                     | Text                            | Enter a message to be displayed to the task performer.                                                                                                                                                                                                      |
| **Assign To**                       | User / Role / Custom / Promoter | Specify who can approve the task. See Section 3.1.                                                                                                                                                                                                          |
| **Approval Rule**                   | Dropdown                        | Specify the approval condition that must be satisfied before the pipeline can proceed. The available rules depend on the selected **Assign To** option. This field is not available when Promoter is selected. For more details, see the explanation below. |
| **Number of users to approve**      | Number                          | Enter the minimum number of approvals required. This field appears only for rules that require a specific number.                                                                                                                                           |
| **Promoter cannot be the approver** | Checkbox                        | Prevents the user who promoted the change from approving or rejecting the task. This field is not shown for Promoter.                                                                                                                                       |
| **Disable email notification**      | Checkbox                        | Prevents approvers from receiving the approval email link. They receive only the final status notification and must access the task through **My Tasks**.                                                                                                   |
| **Approval message required**       | Checkbox                        | Requires approvers to enter a comment when selecting **Approve** or **Reject**, maintaining a record of the reason for their decision.                                                                                                                      |
| **Message**                         | Rich text                       | Enter instructions to be displayed to the task approvers.                                                                                                                                                                                                   |

<figure><img src="../../../.gitbook/assets/image (2512).png" alt=""><figcaption></figcaption></figure>

### **Assignment Types and Approval Rules**

#### **1.1 Assignment Types**

In **Assign To**, select who can approve the task.

| Assign To    | Who approves                                                  | When to use it                                                                                                                         |
| ------------ | ------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| **User**     | Users selected by name.                                       | When you know exactly who must approve the task.                                                                                       |
| **Role**     | Users assigned to the selected roles.                         | When approval is assigned to a function, such as Release Manager, rather than a specific person.                                       |
| **Custom**   | Users assigned to roles linked to the user story's component. | When different components require different approvers.                                                                                 |
| **Promoter** | The user who promoted the change.                             | When the promoter must review and confirm the change before the pipeline continues. This is a self-check, not an independent approval. |

<figure><img src="../../../.gitbook/assets/image (2514).png" alt=""><figcaption></figcaption></figure>

#### **1.2 Approval Rules**

The **Approval Rule** determines how many approvals are required to complete the Approval Task.

**To configure an approval rule:**

1. Open the Approval Task and select an assignment type in **Assign To**.
2. In **Approval Rule**, select the required rule. The available options depend on the selected assignment type.
3. If the selected rule requires a specific number of approvals, enter the value in **Number of users to approve**.

The following table describes the available approval rules:

| Assign To          | Approval Rule                             | The task is completed when                             |
| ------------------ | ----------------------------------------- | ------------------------------------------------------ |
| **User**           | At least one user should approve          | Any one assigned user approves.                        |
| **User**           | All users must approve                    | Every assigned user approves.                          |
| **User**           | Number of users must approve              | The specified number of assigned users approves.       |
| **Role or Custom** | At least one user should approve          | Any one user from any of the assigned roles approves.  |
| **Role or Custom** | One user from each role must approve      | At least one user from every assigned role approves.   |
| **Role or Custom** | Number of users to approve from each role | The specified number of users from each role approves. |
| **Promoter**       | No approval rule                          | The promoter approves the task.                        |

<figure><img src="../../../.gitbook/assets/image (2515).png" alt=""><figcaption></figcaption></figure>

### **2. User Assignment: Approval Rules**

Use the **User** assignment type when you want to select specific users as approvers.

**To configure User assignment:**

1. In **Assign To**, select **User**.
2. Open the user selection list and select the checkboxes next to the users who should approve the task.
3. Verify that all required users are selected, then select **Select**.
4. In **Approval Rule**, choose one of the three available rules.

<figure><img src="../../../.gitbook/assets/image (2516).png" alt=""><figcaption></figcaption></figure>

#### **2.1 At Least One User Should Approve**

* You can assign multiple users, and any one of them can approve the task.
* The first approval completes the task. The remaining users do not need to approve.

**Example:** Four users are assigned to the task. When any one of them approves, the task is completed, and the pipeline proceeds to the next task.

<figure><img src="../../../.gitbook/assets/image (2517).png" alt=""><figcaption></figcaption></figure>

#### **2.2 All Users Must Approve**

* Every assigned user must approve the task.
* The task remains pending until all assigned users have approved.
* The pipeline proceeds only after the last required approval is received.

**Example:** Four users are assigned to the task. All four must approve it. If even one user has not approved, the pipeline does not proceed.

<figure><img src="../../../.gitbook/assets/image (2518).png" alt=""><figcaption></figcaption></figure>

#### **2.3 Number of Users Must Approve**

* Enter the minimum number of approvals required in **Number of users to approve**.
* The number must be at least 1 and cannot exceed the total number of selected users.
* Once the required number of approvals is reached, the task is completed. The remaining users do not need to approve.

**Example:** Four users are assigned, and the required number of approvals is set to 2. Any two users can approve the task for the pipeline to proceed.

<figure><img src="../../../.gitbook/assets/image (2519).png" alt=""><figcaption></figcaption></figure>

### **3. Role Assignment: Approval Rules**

Use the **Role** assignment type when users with specific roles can approve the task.

**To configure Role assignment:**

1. In **Assign To**, select **Role**.
2. Select one or more roles.
3. In **Approval Rule**, choose one of the following rules.

<figure><img src="../../../.gitbook/assets/image (2521).png" alt=""><figcaption></figcaption></figure>

#### **3.1 At Least One User Should Approve**

* This rule works in the same way as before.
* Any one user from any of the assigned roles can approve the task.
* The first approval completes the task. Users from the remaining roles do not need to approve.

**Example:** Four roles are assigned to the task. When any one user from any of these roles approves, the task is completed, and the pipeline proceeds.

<figure><img src="../../../.gitbook/assets/image (2522).png" alt=""><figcaption></figcaption></figure>

#### **3.2 One User from Each Role Must Approve**

* At least one user from every assigned role must approve the task.
* The task remains pending until every role has received at least one approval.
* The pipeline proceeds only after all assigned roles have an approval.

**Example:** Four roles are assigned to the task. At least one user from each of the four roles must approve it before the pipeline proceeds.

<figure><img src="../../../.gitbook/assets/image (2523).png" alt=""><figcaption></figcaption></figure>

#### **3.3 Number of Users to Approve from Each Role**

* Enter the minimum number of approvals required from each role.
* Each role must independently meet the specified approval count. Additional approvals from one role do not count toward another role.
* The task is completed only when every assigned role reaches the required number of approvals.

**Example:** Four roles are assigned, and the required number of approvals is set to 2. At least two users from each role must approve the task, resulting in a minimum of eight approvals.

<figure><img src="../../../.gitbook/assets/image (2524).png" alt=""><figcaption></figcaption></figure>

### **4. Custom Assignment: Approval Rules**

Use the **Custom** assignment type when approvers depend on the components associated with the user story. You can map each component to specific roles, and ReleaseOwl identifies the users assigned to those roles.

**To configure Custom assignment:**

1. In **Assign To**, select **Custom**.
2. Select the plus icon. In **Custom Role Map**, select a component and its associated roles, then select **Add**.
3. Repeat the process for each component you want to include.
4. In **Approval Rule**, choose one of the three available rules. These rules work in the same way as the Role assignment rules.

<figure><img src="../../../.gitbook/assets/image (2525).png" alt=""><figcaption></figcaption></figure>

**Reuse roles in other pipelines:** You can configure the component-to-role mappings once and reuse them in other pipelines. Select **Export Roles** to save the mappings. In another pipeline, select **Import Roles** to load them. This helps maintain consistent approval assignments across pipelines.

#### **4.1 At Least One User Should Approve**

* Any one user from any role mapped to the component can approve the task.
* The first approval completes the task.

<figure><img src="../../../.gitbook/assets/image (2526).png" alt=""><figcaption></figcaption></figure>

#### **4.2 One User from Each Role Must Approve**

* At least one user from every role mapped to the component must approve the task.
* The task is completed only after every assigned role has at least one approval.

<figure><img src="../../../.gitbook/assets/image (2527).png" alt=""><figcaption></figcaption></figure>

#### **4.3 Number of Users to Approve from Each Role**

* Enter the minimum number of approvals required from each role mapped to the component.
* Every role must independently reach the specified number of approvals.

**Example:** A component has four mapped roles, and the required number of approvals is set to 2. At least two users from each of the four roles must approve the task.

<figure><img src="../../../.gitbook/assets/image (2528).png" alt=""><figcaption></figcaption></figure>

### **5. Promoter Assignment**

Use the **Promoter** assignment type when the user who promotes the change must review and confirm it before the pipeline proceeds.

**To configure Promoter assignment:**

1. In **Assign To**, select **Promoter**. No approval rule is required.
2. After the change is promoted, the promoter receives the Approval Task in **My Tasks** and can approve or reject it.

This assignment type works in the same way as before.

<figure><img src="../../../.gitbook/assets/image (2529).png" alt=""><figcaption></figcaption></figure>

### **6. Save the Pipeline and Promote a User Story**

#### **6.1 Save the Pipeline**

1. Go to **Advanced Settings** and configure the optional settings, if required.
2. Select **Save**. A success message appears confirming that the pipeline has been saved.

<figure><img src="../../../.gitbook/assets/image (2530).png" alt=""><figcaption></figcaption></figure>

### **7. Promote a User Story**

1. In the left menu, under **Change Management**, select **User Stories**.
2. Open an existing user story. To create a new one:
   * Select **Create New User Story**.
   * Enter the summary and select **Create**.
   * Open the newly created user story.
3. In **Release Pipeline**, select the pipeline you created.
4. If the pipeline uses Custom assignments, select the required **Component**.
5. If the user story has no artifacts to deploy, select the **No Artifacts** checkbox.
6. Select **Save**, then select **Promote**.

<figure><img src="../../../.gitbook/assets/image (2531).png" alt=""><figcaption></figcaption></figure>

The release pipeline starts, and the first Approval Task is assigned to the configured approvers. In the **User Stories** list, **Pipeline Stage** displays the current stage, and **Pipeline Status** displays the task that is waiting for action.

<figure><img src="../../../.gitbook/assets/image (2533).png" alt=""><figcaption></figcaption></figure>

### **8. Task Details: Approve a Task and View Its Status**

1. Sign in as an assigned approver. In the left menu, select **My Tasks**.
2. Find the Approval Task. You can select **Approve** or **Reject** directly from the **Action** column, or open the task to review its details before making a decision.

<figure><img src="../../../.gitbook/assets/image (2534).png" alt=""><figcaption></figcaption></figure>

3\. Review the user story details, then select **Approve** or **Reject**.

<figure><img src="../../../.gitbook/assets/image (2535).png" alt=""><figcaption></figcaption></figure>

If a comment is mandatory, enter your message before submitting the decision.

* **Approve:** Your approval is recorded. The pipeline proceeds when the configured approval rule is satisfied.
* **Reject:** The pipeline does not proceed.

The task status and available actions depend on the selected approval rule.

#### **8.1** At least one user should approve

_Applies to User, Role, and Custom assignments._

* All assigned users receive the task, and any one of them can approve it.
* The first approval completes the task. No additional approvals are required.
* All assigned users can open the task and view the approver's name in **Completed By**.

**Example:** Four users receive the task. When one user approves it, the task is completed. All four users can view who approved it.

<figure><img src="../../../.gitbook/assets/image (2536).png" alt=""><figcaption></figcaption></figure>

#### **8.2 All Users Must Approve**

_Applies to User assignment._

* All assigned users receive the task, and every user must approve it.
* After submitting an approval, the status **Waiting for another approval** appears in **My Tasks** while other approvals are pending.

<figure><img src="../../../.gitbook/assets/image (2537).png" alt=""><figcaption></figcaption></figure>

* Select **Waiting for another approval** to view which users have approved and which are still pending.
* The same approval information is available under **Approval Details** when you open the task.
* Users whose approvals are pending can still select **Approve** or **Reject**.

<figure><img src="../../../.gitbook/assets/image (2538).png" alt=""><figcaption></figcaption></figure>

**Example:** Four users receive the task. After the first approval, three approvals are still required. The task is completed only after all four users have approved it.

#### **8.3 One User from Each Role Must Approve**

_Applies to Role and Custom assignments._

* All users in the assigned roles receive the task.
* When one user from a role approves, that role's approval requirement is satisfied.
* The status **Waiting for another approval** appears while other roles still require approval. Select it to view the approved and pending users for each role. The same information is available under **Approval Details** when you open the task.
* Once a role has received its required approval, the remaining users in that role see **No action**.

<figure><img src="../../../.gitbook/assets/image (2539).png" alt=""><figcaption></figcaption></figure>

* Users whose approvals are still required can select **Approve** or **Reject**.
* The task is completed only after every assigned role has at least one approval.

<figure><img src="../../../.gitbook/assets/image (2540).png" alt=""><figcaption></figcaption></figure>

**Example:** Four roles are assigned. After one user from the first role approves, the remaining three roles still need approval. The task is completed when all four roles have at least one approval.

#### **8.4 Number of Users Must Approve**

_Applies to User assignment._

* This rule works similarly to the previous rules. The task also displays **Required Approvals**, which indicates the minimum number of approvals needed.
* **Waiting for another approval** displays the users who have approved and those whose approvals are pending.

<figure><img src="../../../.gitbook/assets/image (2541).png" alt=""><figcaption></figcaption></figure>

* Users whose approvals are pending can select **Approve** or **Reject**.

<figure><img src="../../../.gitbook/assets/image (2542).png" alt=""><figcaption></figcaption></figure>

* Once the required number of approvals is reached, the task is completed. Users whose approvals are no longer needed see **No action**.

<figure><img src="../../../.gitbook/assets/image (2543).png" alt=""><figcaption></figcaption></figure>

**Example:** Four users are assigned, and **Required Approvals** is set to 2. After the first approval, one more approval is needed. Any two users can approve the task to complete it.

#### **8.5 Number of Users to Approve from Each Role**

_Applies to Role and Custom assignments._

* All users in the assigned roles receive the task.
* **Waiting for another approval** appears until every role reaches its required number of approvals.

<figure><img src="../../../.gitbook/assets/image (2544).png" alt=""><figcaption></figcaption></figure>

* **Approval Details** displays the users in each role and their approval status.
* **Required Approvals** shows the minimum number of approvals needed from each role.
* **No action** indicates that the user has not taken any action and their role has already met its approval requirement.

<figure><img src="../../../.gitbook/assets/image (2545).png" alt=""><figcaption></figcaption></figure>

**Example:** Four roles are assigned, and **Required Approvals** is set to 2. The task is completed when two users from each role have approved it.

#### **8.6 Custom Assignment**

* The task details and approval status work in the same way as for Role assignment.
* The approvers are identified based on the roles mapped to the user story's selected component.
* **Required Approvals** is displayed when you select an approval rule that requires a specific number of approvals.

#### **8.7 Promoter Assignment**

Promoter assignment works in the same way as before. The task details, status, and available actions remain unchanged.

### **9. Pipeline Activity: Track Approvals**

You can use **Pipeline Activity** to monitor the progress of approval tasks and view their assigned users and statuses.

1. Open the task from **My Tasks** and select **Pipeline Activity**.
2. Select a stage to view its tasks. Each task displays its assigned users and current status.
   * A green line indicates a completed task.
   * An orange line indicates a task waiting for action.
3. For Role assignments, select the role names under **Assigned To** to view the users who can approve the task.

<figure><img src="../../../.gitbook/assets/image (2546).png" alt=""><figcaption></figcaption></figure>

#### **9.1 At Least One User Should Approve**

_Applies to User, Role, and Custom assignments._

* The task displays the existing details, including its status and the user who completed it.
* **View Approval Details** is not displayed because the first approval completes the task.

<figure><img src="../../../.gitbook/assets/image (2547).png" alt=""><figcaption></figcaption></figure>

#### **9.2 All Users Must Approve**

_Applies to User assignment._

* The task displays **Approval Rule: All users must approve**.
* Select **View Approval Details** to see which users have approved and which users are still pending.

<figure><img src="../../../.gitbook/assets/image (2548).png" alt=""><figcaption></figcaption></figure>

**Example:** Four users are assigned to the task. While the pipeline is running, select **View Approval Details** to check which users have approved and whose approvals are still required.

#### **9.3 Number of Users Must Approve**

_Applies to User assignment._

* The task displays **Approval Rule: Number of users must approve**.
* Select **View Approval Details** to view the approved and pending users, along with the **Required Approvals** count.

<figure><img src="../../../.gitbook/assets/image (2549).png" alt=""><figcaption></figcaption></figure>

**Example:** Four users are assigned, and the required number of approvals is set to 2. The approval details display **Required Approvals: 2**. Once any two users approve, the task is completed.

#### **9.4 Role and Custom: Other Approval Rules**

For Role and Custom assignments, the task details depend on the selected approval rule:

* **One user from each role must approve:** The task displays the selected approval rule. **View Approval Details** lists the approved and pending users across the assigned roles.
* **Number of users to approve from each role:** The task displays the approval rule and **Required Approvals** for each role.
* **Custom assignment:** The approval details display the roles mapped to the selected component.

<figure><img src="../../../.gitbook/assets/image (2550).png" alt=""><figcaption></figcaption></figure>

<div><figure><img src="../../../.gitbook/assets/image (2551).png" alt=""><figcaption></figcaption></figure> <figure><img src="../../../.gitbook/assets/image (2553).png" alt=""><figcaption></figcaption></figure></div>

#### Promoter Assignment

Nothing has changed. The existing task details are shown, with no approval rule.
