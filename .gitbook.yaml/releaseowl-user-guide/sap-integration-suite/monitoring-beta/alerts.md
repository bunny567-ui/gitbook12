# Alerts

The **Alerts** feature allows users to configure notifications based on specific **CPI environments** and **monitoring statuses**. When a configured alert condition is triggered, **ReleaseOwl** sends notification emails to the specified users so that integration issues can be addressed quickly. Alerts help teams proactively monitor **integration failures, escalations, or retries**, enabling them to respond promptly and maintain stable integrations.

1. Log in to the **ReleaseOwl Dashboard**.
2. Navigate to: **Monitoring → Alerts**
3. Click on the " **Create Alert Configuration.**"

<figure><img src="../../../.gitbook/assets/image (9) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

4. Fill in the following details:&#x20;

| Field                                             | Description                                                                                                                                                                                                                                                                                                                                                                                            |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Name**                                          | Enter a unique and identifiable name that represents the purpose and environment of the alert configuration.                                                                                                                                                                                                                                                                                           |
| **Description**                                   | Enter a description that explains the purpose of the alert. For example, notifications for failed iFlow executions.                                                                                                                                                                                                                                                                                    |
| **Environment**                                   | Select the CPI environment for which the alert should be triggered.                                                                                                                                                                                                                                                                                                                                    |
| **Active**                                        | Enable the **Active** checkbox to activate the alert configuration. When enabled, notifications are sent whenever the configured alert conditions are triggered. When disabled, notifications are not sent.                                                                                                                                                                                            |
| **Similar Error Notification Interval (Minutes)** | Prevents duplicate notifications for the same error from being sent repeatedly. If the same artifact generates multiple identical errors within the specified interval, ReleaseOwl sends only one notification during that period. For example, if the interval is set to 10 minutes and the same artifact generates 10 identical errors, only one notification email is sent within those 10 minutes. |
| **Notification Email(s)**                         | Specify the email addresses that should receive alert notifications. Multiple email addresses can be added and must be separated by a comma (,).                                                                                                                                                                                                                                                       |
| **Artifacts**                                     | Configure alerts for specific Packages or Artifacts. This allows users to monitor specific integration packages, track failures for particular integration artifacts, and receive targeted notifications only for selected integrations.                                                                                                                                                               |

<figure><img src="../../../.gitbook/assets/image (10) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

* After clicking the **Save** button in the Alert Configuration screen, the system redirects to the **CPI Alerts Monitoring** page.&#x20;
* This screen displays real-time alert-triggered message details based on the configured alert rules.

<figure><img src="../../../.gitbook/assets/image (1900).png" alt=""><figcaption></figcaption></figure>

#### **Top-Level Filters**

The following filters are available in the CPI Alerts screen to refine and analyze alert-triggered messages:

| **Filter Name**          | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Environment**          | Displays the selected CPI environment. Only alerts triggered within the selected environment are shown.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| **Alert Configurations** | Allows selection of a specific alert configuration . The grid displays only the messages that triggered this selected alert rule.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| **Group By**             | <p>The <strong>Group By</strong> option in the filter section allows users to control how <strong>CPI Monitoring Alerts</strong> are displayed in ReleaseOwl.</p><p>Two options are available:</p><p><strong>None</strong><br>When <strong>None</strong> is selected:</p><ul><li>All CPI Monitoring Alerts are displayed <strong>individually</strong>.</li><li>Each alert appears as a <strong>separate record</strong>.</li><li>This view shows the <strong>complete list of alerts without grouping</strong>.</li></ul><p><strong>Error</strong><br>When <strong>Error</strong> is selected:</p><ul><li>Alerts are <strong>grouped based on the error type</strong>.</li><li>Identical errors are grouped together.</li><li>The system displays a <strong>count</strong> showing how many times that error has occurred.</li></ul> |
| **Time**                 | Filters alert records based on the selected time range. Useful for reviewing alerts within a specific monitoring window.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| **Alert Status**         | Filters alerts by their current lifecycle status: • **Open** – Alert is active and unresolved. • **Resolved** – Alert has been marked as resolved. • **All** – Displays both Open and Resolved alerts.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| **Type**                 | Filters alerts based on the artifact type.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Package**              | Filters alerts based on the CPI package to which the artifact belongs.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| **Artifacts**            | Allows selection of specific artifacts (iFlows) to narrow down alert-triggered messages for targeted analysis.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |

<figure><img src="../../../.gitbook/assets/image (1901).png" alt=""><figcaption></figcaption></figure>

#### **Messages Grid**

The **Messages** section displays all runtime instances that triggered the configured alert. Each row represents a failed execution that met the alert condition.

**Alert Detail Panel (Right Side)**

When a message row is selected, detailed information appears on the right panel:

**Status Tab**

* Displays failure message.
* Shows error details from CPI runtime.
* Provides technical error information (e.g., HTTP exceptions, adapter errors).

**Generate AI Recommendation**

The **Generate AI Recommendation** feature helps users identify the possible cause of an **artifact failure** using AI-generated insights. When an artifact fails in **CPI Monitoring**, users can click **Generate AI Recommendation** to analyze the failure details.

Once triggered:

* The system analyzes the **error information**.
* An **AI-based recommendation** is generated.
* The recommendation helps determine the **possible cause of the failure** and assists users in troubleshooting the issue more efficiently.

<figure><img src="../../../.gitbook/assets/image (1902).png" alt=""><figcaption></figcaption></figure>

#### Mark as Resolved

The **Mark as Resolved** feature allows users to update the status of an alert once the underlying issue has been fixed. This helps maintain accurate alert tracking and provides visibility into issues that have been successfully addressed.

**Resolving an Alert**

1. Select the alert that has been addressed.
2. Click **Mark as Resolved**.
3. The alert status is updated from **Open** to **Resolved**, indicating that the issue has been successfully resolved.

**Resolve All Similar Errors**

The **Resolve All Similar Errors** feature enables users to resolve multiple alerts that were triggered by the same artifact and error pattern. This helps reduce manual effort and simplifies alert management when the same issue generates multiple alerts.

**Resolving All Similar Errors**

1. Select the alert to be resolved.
2. Enable the **Resolve All Similar Errors** checkbox.
3. Click **Resolved**.
4. The system automatically resolves all alerts associated with the same artifact and matching error pattern.

<figure><img src="../../../.gitbook/assets/image (1903).png" alt=""><figcaption></figcaption></figure>

#### Raise Defect

The **Raise Defect** feature enables users to create and manage defects directly from CPI Monitoring alerts whenever issues are identified in integration flows or message processing.

**Creating a Defect from an Alert**

1. Select the alert for which a defect needs to be created.
2. Click **Raise Defect**.
3. A pop-up window is displayed, allowing you to select the required ALM integration for defect management.
4. Select the ALM platform where the defect should be created.

<figure><img src="../../../.gitbook/assets/image (1904).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**Note** : Currently, **SAP Cloud ALM** is supported as the integrated ALM platform. Users can optionally set the selected ALM integration as the default integration for future defect creation activities. Once configured, the application automatically redirects users to SAP Cloud ALM whenever a defect is raised.
{% endhint %}

**Access the Created Defect**

1. Return to the CPI Alert record.
2. Navigate to the **Status** section.
3. Locate the **Defect ID** associated with the alert.
4. Click the **Defect ID** hyperlink to open the corresponding defect record in SAP Cloud ALM.
5. View, track, update, and manage the defect throughout its lifecycle.

<figure><img src="../../../.gitbook/assets/image (1906).png" alt=""><figcaption></figcaption></figure>

#### **Code Change**

The **Code Change** feature allows users to compare the previous and current versions of an artifact to understand the changes that may have contributed to an issue. This helps users analyze modifications, perform impact assessments, and support troubleshooting activities.

**Viewing Code Changes**

1. Select an alert from the **Messages** grid.
2. Click the **Code Change** button.
3. The system displays the previous and current versions of the selected artifact side by side.
4. Review and compare the changes between the two versions.

<figure><img src="../../../.gitbook/assets/image (1907).png" alt=""><figcaption></figcaption></figure>

#### **Viewing Alert Data**&#x20;

Once an alert is triggered, the corresponding alert information will be available in **ReleaseOwl** for monitoring and analysis. At the same time, notification emails will be sent to the configured users to inform them about the alert. This allows users to quickly review the issue and take the necessary action.

<figure><img src="../../../.gitbook/assets/unknown (3).png" alt=""><figcaption></figcaption></figure>
