# Credential Management

This section describes the process of registering system credentials in ReleaseOwl to enable secure communication with **SAP Cloud** and **ABAP Cloud environments.**

### Register SAP Cloud Credential in ReleaseOwl

1. Log in to the **ReleaseOwl Dashboard**.
2. Navigate to **Administration → Credential Manager**.
3. Click **Register Credential.**

<figure><img src="../../../.gitbook/assets/image (34) (1).png" alt=""><figcaption></figcaption></figure>

4. Provide the following details:

* **Credential Name**: Enter a name as per your naming convention.
* **Credential Type**: Select **SAP Cloud Environment**.
* **Scope**: Select the appropriate scope based on your project or environment configuration.
* **Authentication Type**: Select **Basic**.
* **User Name**: Enter your **SAP BTP user name.**
* **Password**: Enter the **password** for that SAP BTP user.

5. Click **Save** to register the credential.

<figure><img src="../../../.gitbook/assets/image (2462).png" alt=""><figcaption></figcaption></figure>

### Register ABAP Cloud Credential in ReleaseOwl

Each communication scenario has its own service key, with its own user name and password. Register one credential for each communication scenario.

##### Register the SAP\_COM\_0510 credential <a href="#user-content-register-the-sap_com_0510-credential" id="user-content-register-the-sap_com_0510-credential"></a>

ReleaseOwl uses this credential for Git operations on software components, such as pull and checkout, and to read their execution logs.

**Step 1: Copy the user name and password from the service key**

1. In the SAP BTP cockpit, go to your **Subaccount** > **Instances and Subscriptions**.
2. Open your ABAP environment instance and click **View Credentials**.
3. Select the **SAP\_COM\_0510** service key.

<figure><img src="../../../.gitbook/assets/image (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

4. Open the **JSON** tab. In the **ABAP** section, note down the username and password.

<figure><img src="../../../.gitbook/assets/image (3) (1).png" alt=""><figcaption></figcaption></figure>

**Step 2: Register the credential in ReleaseOwl**

1. Navigate to **Administration → Credential Manager** in the ReleaseOwl dashboard.
2. Click **Register Credential**.

<figure><img src="../../../.gitbook/assets/image (44).png" alt=""><figcaption></figcaption></figure>

**Provide the Following Details**:

* **Credential Name**: Enter a name as per your naming convention.
* **Credential Type**: Select **ABAP Cloud Communication**.
* **Scope**: Select **Global**.
* **User Name:** Paste the username copied from the abap section of the SAP\_COM\_0510 service key.
* **Password:** Paste the password copied from the abap section of the SAP\_COM\_0510 service key.
* **Scenario ID:** Select **SAP\_COM\_0510**.

{% hint style="info" %}
**Note:**&#x52;epeat the same steps to register credentials for **SAP\_COM\_0735**, **SAP\_COM\_0901**, and **SAP\_COM\_0948**.
{% endhint %}

<figure><img src="../../../.gitbook/assets/image (2) (1) (1).png" alt=""><figcaption></figcaption></figure>
