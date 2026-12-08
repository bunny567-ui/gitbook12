# Schedule

The Schedules screen shows the deployments that are waiting for their scheduled time, and the automatic status checks of deployments that have timed out. Use it to see what will be deployed and when, and to change the time if needed. In the left menu, expand Monitoring (Beta) and click Schedules. The title shows the number of schedules in the list.

### How Scheduled Deployment and Auto Refresh Work

The schedules on this screen are created by deployment tasks. This section explains what happens in the deployment task and in the pipeline activity when Schedule or Enable auto refresh when deployment timeout is selected in the task's Advanced settings.

#### Scheduled Deployment

| Stage                                              | Deployment task                                                                                                                                                                                          | Pipeline activity                                                                                             |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| The user story or release package reaches the task | The task is not run straight away. It joins the deployment window for the next scheduled time.                                                                                                           | The task shows the status SCHEDULED, and the pipeline waits at this task.                                     |
| Waiting for the scheduled time                     | All user stories and release packages that reach the task before the scheduled time wait in the same window. One that arrives less than 5 minutes before the scheduled time waits for the following one. | The pipeline stays at the task. You can see the waiting jobs on the Schedules screen under Monitoring (Beta). |
| The scheduled time is reached                      | ReleaseOwl starts the deployments of the window, in the order in which they joined it.                                                                                                                   | The pipeline continues with the deployment, and the task shows the deployment result as usual.                |

<figure><img src="../../../.gitbook/assets/image (2506).png" alt=""><figcaption></figcaption></figure>

Deploy before the scheduled time: Click Force Continue on the deployment task in the pipeline activity. The user story is removed from the window and deployed straight away. Its job shows Cancelled on the Schedules screen, so it is not deployed a second time. The others keep waiting.

<div><figure><img src="../../../.gitbook/assets/image (2507).png" alt=""><figcaption></figcaption></figure> <figure><img src="../../../.gitbook/assets/image (2508).png" alt=""><figcaption></figcaption></figure></div>

**Abort:** If you abort a pipeline that is waiting at the task, only that user story is removed from the window. Its job shows Cancelled, and the others are deployed as planned.

#### Auto Refresh on Deployment Timeout

| Stage                         | Deployment task                                                             | Pipeline activity                                                                                                    |
| ----------------------------- | --------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| The deployment times out      | The deployment takes longer than expected. ReleaseOwl starts auto refresh.  | The task is Suspended.                                                                                               |
| Auto refresh is running       | ReleaseOwl checks the deployment status after every Refresh every interval. | The task stays suspended. You can follow each check on the Schedules screen, with Schedule Type set to Auto Refresh. |
| Everything is deployed        | The checks stop.                                                            | The pipeline continues automatically.                                                                                |
| A transport or artifact fails | The checks stop.                                                            | The deployment task fails.                                                                                           |
| The Up to time is over        | The checks stop.                                                            | The task stays suspended. Complete it manually, as before.                                                           |

<figure><img src="../../../.gitbook/assets/image (2509).png" alt=""><figcaption></figcaption></figure>

#### Options at the top

* **Schedule Type:** Select the type of schedules to display:
  * **Deploy Schedule:** Displays deployments that are waiting for their scheduled deployment time.
  * **Auto Refresh:** Displays automatic status checks for deployments that have timed out.
* **History:** Select this option to include schedules that have already run, completed, or been cancelled. Clear this option to display only active schedules.
* **Refresh:** Click the refresh icon to load the latest list.
* **Filter:** Enter text to search the list.
* **Sort:** Click the sort icon to change the order of the list.
* **Settings:** Click the settings icon to choose which columns to display.

<figure><img src="../../../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

#### Deploy Schedule

When Schedule Type is Deploy Schedule, each row is one deployment window:

* **Pipeline Name**: The release pipeline the schedule belongs to.
* **Task Name:** The deployment task in the pipeline that has the schedule.
* **Schedule Time:** The date and time the deployment window runs.
* **Modified On:** When the schedule was created or last changed.
* **Status:** Shows Created while the deployment window is waiting for its scheduled time. User stories that reach the task join it. After the window has run, it moves to History.

#### Actions

Click … at the end of a row to see the actions for that schedule:

* **Edit Schedule:** Change the Schedule Time and click Update. All user stories waiting in the schedule move to the new time. The new time must be at least 5 minutes from now, and the schedule can't be changed once it has started.

<figure><img src="../../../.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

#### Jobs

The **Jobs** page displays all user stories and release packages that have joined the deployment window. The page title shows the pipeline name and the total number of jobs. Click the back arrow to return to the **Schedules** page.

* **Reference ID:** The ID of the user story or release package.
* **Source:** Indicates whether the job is a User Story or a release package.
* **Environment Type:** The type of target environment.
* **Created On:** The date and time when the user story or release package joined the deployment window.
* **Status:** The current state of the job:
  * **Created:** The job is waiting for its scheduled deployment time.
  * **Initiated:** The job deployment is being initiated, for example, after someone clicks **Force Continue**.
  * **Completed:** The job deployment was initiated at the scheduled time. The deployment result is available in the pipeline.
  * **Cancelled:** The job was removed from the deployment window because someone clicked **Force Continue** or aborted the pipeline. Click the **Cancelled** status to see who performed the action.
  * **Failed:** The job deployment could not be initiated. Click the **Failed** status to view the error details.

<figure><img src="../../../.gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>

The same user story can appear more than once, for example when it was promoted again after its earlier job was cancelled. Use Filter to search the jobs, the sort icon to change the order, and the settings icon to choose the columns.

#### Auto Refresh

When Schedule Type is Auto Refresh, each row is one deployment that timed out and that ReleaseOwl is checking automatically. A row is added when a deployment times out and Enable auto refresh when deployment timeout is selected on the deployment task.

* **Pipeline Name:** The release pipeline of the deployment.
* **Task Name:** The deployment task that timed out.
* **Reference ID:** The ID of the user story or release package being deployed.
* **Source:** Whether it is a user story or a release package.
* **Status:** Shows **Created** while auto refresh is active. This means the deployment has timed out, and ReleaseOwl is still checking its status at every **Refresh every** interval, until the deployment finishes or the **Up to** time is over.

<figure><img src="../../../.gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>

Click … at the end of a row and select Executions to see every check.

#### Executions

The Executions page shows each time ReleaseOwl checked the deployment status.

* **Reference ID:** The ID of the user story or release package.
* **Source:** Whether it is a user story or a release package.
* **Environment Type:** The type of the target environment.
* **Execution Time:** When the check ran.
* **Status:** The result of the check:
* **Initiated:** The check is running.
* **Completed:** The check ran. Click it to see what it found, such as how many transports are still in progress.
* **Failed:** The check found a failed transport or artifact, or couldn't get the status. Click it to see the details.

<figure><img src="../../../.gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>
