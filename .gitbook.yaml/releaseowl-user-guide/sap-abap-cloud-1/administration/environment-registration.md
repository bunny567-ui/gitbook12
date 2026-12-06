# Environment Registration

This section explains the process of registering SAP Cloud and SAP ABAP environments in **ReleaseOwl**.

### SAP Cloud Environment Registration in ReleaseOwl

1. Log in to the **ReleaseOwl Dashboard**.
2. Navigate to **Environments**.
3. Click **Register SAP Cloud Environment**.

<figure><img src="../../../.gitbook/assets/image (2480).png" alt=""><figcaption></figcaption></figure>

**Provide the Following Details:**

4. **Name**: Enter a name as per your environment naming convention (e.g., DEV\_ABAP\_CLOUD).
5. **Region**: Select the region where the SAP BTP environment is hosted.
6. **API Endpoint**: Enter the API endpoint URL of the SAP BTP Cloud Foundry environment.

* This can be found in the **SAP BTP Cockpit** under:\
  **Subaccount → Cloud Foundry Environment → Overview**.

7. Copy the **API Endpoint** URL

<figure><img src="../../../.gitbook/assets/image (40).png" alt=""><figcaption></figcaption></figure>

8. **Credential Name**: Select the previously registered credential from the dropdown list.
9. **Org**: Automatically populated after validating the API endpoint.
10. **Space**: Automatically populated after selecting the Org.
11. **Environment Type**: Select the appropriate environment type (e.g., Development, Quality, Production).
12. Click **Save** to register the SAP Cloud Environment.

<figure><img src="../../../.gitbook/assets/image (2481).png" alt=""><figcaption></figcaption></figure>

### SAP ABAP Environment Registration in ReleaseOwl

1. Navigate to **SAP ABAP Environment** in the ReleaseOwl dashboard.
2. Click **Register ABAP Environment**.

<figure><img src="../../../.gitbook/assets/image (2479).png" alt=""><figcaption></figcaption></figure>

**Provide the Following Details:**

3. **Name**: Enter a name as per your environment naming convention.
4. **SAP Cloud Environment** (required): The SAP Cloud Environment of the ABAP instance. Select **None** if you don't use an SAP Cloud Environment, and enter the instance details yourself.
5. **ABAP Instance Name** (required): The name of the ABAP environment instance in the SAP BTP cockpit.
6. **ABAP Instance ID** (required): The **Instance ID** of the ABAP environment instance. In the SAP BTP cockpit, open the instance and copy the **Instance ID**.

<figure><img src="../../../.gitbook/assets/image (2502).png" alt=""><figcaption></figcaption></figure>

7. **Host URL** (required): The URL of the ABAP environment instance. It is the `url` in the service key of the instance.

<figure><img src="../../../.gitbook/assets/image (2475).png" alt=""><figcaption></figcaption></figure>

8. **ABAP Credential** (required): Select the **SAP\_COM\_0510** credential.
9. **ATC Credential:** Select the **SAP\_COM\_0901** credential.
10. **AUnit Credential:** Select the **SAP\_COM\_0735** credential.
11. **Component Credential** (required): Select the **SAP\_COM\_0948** credential.

{% hint style="info" %}
**Note:**&#x49;f you leave **ATC Credential** or **AUnit Credential** empty, ReleaseOwl can't run ATC checks or ABAP Unit tests during validation in this environment.
{% endhint %}

12. **Environment Type**: Select the appropriate environment type (e.g., Development).
13. Click **Save** to complete the registration.

<figure><img src="../../../.gitbook/assets/image (2503).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**Note:** To register the QA system, register a new ABAP environment by following the same steps. In the SAP BTP cockpit, open the QA ABAP environment instance and enter its **ABAP Instance Name**, **ABAP Instance ID**, and **Host URL**.
{% endhint %}
