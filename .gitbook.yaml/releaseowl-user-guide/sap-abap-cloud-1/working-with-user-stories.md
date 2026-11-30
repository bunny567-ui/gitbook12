# Working with User Stories

A user story represents the changes to be delivered. The way changes are associated with a user story depends on the branching model used by the RAP application. User stories allow you to group and manage related changes that are deployed together through a [Release Pipeline.](https://releaseowl.gitbook.io/releaseowl-docs/releaseowl-user-guide/sap-abap-cloud-1/automated-rap-applications)

#### Add RAP Applications <a href="#add-mtar-applications" id="add-mtar-applications"></a>

To associate RAP applications with a User Story:

1. Navigate to **Change Management** and click **User Stories**.
2. Click **Create New User Story**.

<figure><img src="../../.gitbook/assets/image (2277).png" alt=""><figcaption></figcaption></figure>

3. Enter the required details and click **Create**.

<figure><img src="../../.gitbook/assets/image (2278).png" alt=""><figcaption></figcaption></figure>

4. Click **Actions**, and then click **Edit**.

<figure><img src="../../.gitbook/assets/image (2279).png" alt=""><figcaption></figcaption></figure>

#### Setting the Change Type

1. In the User Story section, the **Change Type** field displays two options:

* **Normal**
* **Hotfix**

2. Select the required change type.
3.  **Normal:** . The user selects the required commits related to the change; those commits are cherry-picked onto the target environment's branch during promotion.

    **Hotfix:** The user story is used for urgent fixes. ReleaseOwl always creates and assigns a dedicated hotfix    &#x20;branch to the user story. Promotion is carried out using the application's Hotfix configuration, so    &#x20;the fix can be delivered to production without waiting for the regular release.&#x20;

<figure><img src="../../.gitbook/assets/image (2280).png" alt=""><figcaption></figcaption></figure>

#### **Attaching a RAP Application**

Go to the user story's RAP Applications tab and use + Add to attach one or more RAP applications to the&#x20;story (and Remove to detach). A single user story can contain multiple applications. The Source Reference&#x20;step that follows differs by the story's Change Type.&#x20;

<div><figure><img src="../../.gitbook/assets/image (2281).png" alt=""><figcaption></figcaption></figure> <figure><img src="../../.gitbook/assets/image (2282).png" alt=""><figcaption></figcaption></figure></div>

**Normal story — selecting commits**

The **Source Reference** step lists the commits of the application's development branch, which is the landscape row flagged **Development Branch**. Select the commits this change needs. During promotion, ReleaseOwl cherry-picks them onto the target environment's branch.

**Step 1: Review the available commits**

The **Available Commits** list shows these columns:

* **Commit ID:** The ID of the commit.
* **Commit Message:** The message entered with the commit.
* **Transport Request:** The transport request of the commit, read from the commit message.
* **User Story:** The user story the commit is already assigned to.
* **Commit Time:** The date and time of the commit.
* **Commit By:** The user who made the commit.

**Step 2: Find a commit**

Use **Search by Author** or **Search by ID** to find a commit.

**Step 3: Select the commits**

Select the check box of each commit you need. The selected commits appear in **Selected Commits**.

If a commit is already assigned to another user story, a **Warning** shows the commit and its user story:

* Click **Add** to add the commit to this user story.
* Click **Cancel** to leave the commit out.

<figure><img src="../../.gitbook/assets/image (2490).png" alt=""><figcaption></figcaption></figure>

**Step 4: Check your selection**

Check the commits in **Selected Commits**. To remove a commit, click the **Delete** icon in the **Action** column.

**Step 5: Finish**

Click **Finish** to save the selected commits to the user story. Click **Back** to return to the previous step, or **Cancel** to close without saving.

<figure><img src="../../.gitbook/assets/image (2493).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**Note:** Validation (ATC) checks only the transport requests of the selected commits. Select commits that have a **Transport Request**. Commits without one, such as merge commits, are not included in the check.
{% endhint %}

#### Hotfix Story — Hotfix Branch

For a **Hotfix Story**, ReleaseOwl always creates and assigns the hotfix branch. There is no commit-selection step for a Hotfix Story.

| **Field**          | **Type** | **Description**                                                                                                                                                                      |
| ------------------ | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Select**         | Radio    | Select **Create Hotfix Branch** to have ReleaseOwl create the branch in Git, or **I Already Have a Hotfix Branch** to reference an existing branch.                                  |
| **Hotfix Branch**  | Text     | The hotfix branch name.                                                                                                                                                              |
| **From Branch**    | Dropdown | The dropdown lists the application's environment branches . For a production fix, select the branch running in production so the hotfix contains exactly what is live plus your fix. |

* Click **Finish** to create the hotfix branch and complete the assignment.

<figure><img src="../../.gitbook/assets/image (2285).png" alt=""><figcaption></figcaption></figure>

* If **I Already Have a Hotfix Branch** is selected, enter the existing hotfix branch name and click **Finish.**

<figure><img src="../../.gitbook/assets/image (2286).png" alt=""><figcaption></figcaption></figure>

**Edit Commits**

You can edit the  selected **commits** after a RAP application has been added to the User Story.

To edit the source reference:

1. In the **RAP** **Applications** section, click the **Actions** button corresponding to the required RAP application.
2. Click **Edit Commits**.

<figure><img src="../../.gitbook/assets/image (2318).png" alt=""><figcaption></figcaption></figure>

3. Modify the selected **commits**.
4. Click **Add** to apply the changes.

#### User Story Actions <a href="#user-story-actions" id="user-story-actions"></a>

The following actions are available on the User Story toolbar:

* **Validate** – Validates the User Story against the configured target environment and generates a **Validation Report**.
* **Promote** – Promotes the User Story to the next stage in the release pipeline.
* **Save** – Saves the changes made to the User Story. Ensure that you click **Save** before clicking **Promote**.
* **Refresh** – Refreshes the User Story and reloads the latest information.

<figure><img src="../../.gitbook/assets/image (2291).png" alt=""><figcaption></figcaption></figure>

* **Activity Log**- Click **Activity Log** to view the complete history of actions performed on the User Story.

<figure><img src="../../.gitbook/assets/image (2292).png" alt=""><figcaption></figcaption></figure>

* **Release Package Details**: Click **Release Package Details** to view the release package information associated with the User Story.
* **Export User Story** : Click **Export User Story** to export the User Story details.

<figure><img src="../../.gitbook/assets/image (2293).png" alt=""><figcaption></figcaption></figure>

#### User Story promotion <a href="#user-story-promotion" id="user-story-promotion"></a>

• Initiated manually from the user story.

• Each user story is processed individually. As the story progresses through the deployment lifecycle (Development → QA → Production), the commits are merged into the corresponding environment branch at each stage. The source branch remains constant, while only the **Target Environment** changes according to the current stage.

<figure><img src="../../.gitbook/assets/image (2294).png" alt=""><figcaption></figcaption></figure>

#### Deployment - RAP

1. Click **Promote** to start the deployment process.

<figure><img src="../../.gitbook/assets/image (2310).png" alt=""><figcaption></figcaption></figure>

2. If the [Release Pipeline](https://releaseowl.gitbook.io/releaseowl-docs/releaseowl-user-guide/sap-abap-cloud-1/automated-rap-applications) includes a **Deployment** task, monitor the deployment status of the User Story.
3. Click **Deploy Logs** to view the deployment details.

<div><figure><img src="../../.gitbook/assets/image (2311).png" alt=""><figcaption></figcaption></figure> <figure><img src="../../.gitbook/assets/image (2312).png" alt=""><figcaption></figcaption></figure></div>

#### ABAP Checkout -RAP

* If your [Release Pipeline](https://releaseowl.gitbook.io/releaseowl-docs/releaseowl-user-guide/sap-abap-cloud-1/automated-rap-applications) includes an **ABAP Checkout** task, click **Checkout Log** to view the details of the checkout operation.

<figure><img src="../../.gitbook/assets/image (2313).png" alt=""><figcaption></figcaption></figure>

#### Validation Task-RAP

If your [Release Pipeline ](https://releaseowl.gitbook.io/releaseowl-docs/releaseowl-user-guide/sap-abap-cloud-1/automated-rap-applications)includes a **Validation** task, click **Validation Report** to see the results of the checks run on the user story's RAP applications.

The **User Story Validation Report** shows:

* **Validation Status:** The overall result of the validation, for example **Success**.
* **Last Validated:** The date and time of the last validation.
* **ABAP Cloud** tab: The results for each RAP application, listed by application name and branch. Expand an application to see two reports:
  * **ATC Report:** The ATC findings for the transport requests of the selected commits. **Summary** shows the number of files checked and the total errors. **Files** lists each object with its number of errors.
  * **AUnit Report:** The ABAP Unit test results.
    * **Summary:** The number of **Tests**, **Failures**, **Errors** and **Skipped** tests, the **Success rate**, and the total **Time**. Failures are expected outcomes that the test assertions check for. Errors are unexpected problems during the test run.
    * **Packages:** Each package tested, with its **Name**, **Tests**, **Errors**, **Failures**, **Skipped**, **Time(s)**, **Time Stamp** and **Host**.
* **User Story Dependency Check** tab: The result of the dependency check for the user story.

<div><figure><img src="../../.gitbook/assets/image (2491).png" alt=""><figcaption></figcaption></figure> <figure><img src="../../.gitbook/assets/image (2492).png" alt=""><figcaption></figcaption></figure></div>

#### Merge Task-RAP

If your [Release Pipeline](https://releaseowl.gitbook.io/releaseowl-docs/releaseowl-user-guide/sap-abap-cloud-1/automated-rap-applications) includes a **Merge** task, click **Merge Details** to see how the RAP application's changes were merged into the target branch.

The **Merge Details** page shows the name of the RAP application in its title, and these fields:

* **Description:** The description of the merge.
* **Repository:** The Git repository of the RAP application.
* **Branches:** The source branch and the target branch of the merge.
* **Merge status:** The result of the merge.
* **Merge Type:** How the changes were merged. **branch** merges the whole source branch into the target branch.
* **Message:** The message returned by the merge.

**Merge Details** lists each merged commit:

* **Commit / File:** The commit ID. Expand a commit to see the files it changed, with the type of each change, for example **Modified**.
* **Source Commit:** The commit in the source branch.
* **Target Commit:** The resulting commit in the target branch.

Click the refresh icon to load the latest status.

<figure><img src="../../.gitbook/assets/image (2494).png" alt=""><figcaption></figcaption></figure>
