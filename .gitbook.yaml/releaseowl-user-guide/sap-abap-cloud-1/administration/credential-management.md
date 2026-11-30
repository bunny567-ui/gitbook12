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

Similarly, create a credential for the **ABAP Cloud Environment**:

1. Navigate to **Administration → Credential Manager** in the ReleaseOwl dashboard.
2. Click **Register Credential**.

<figure><img src="../../../.gitbook/assets/image (44).png" alt=""><figcaption></figcaption></figure>

**Provide the Following Details**:

* **Credential Name**: Enter a name as per your naming convention.
* **Credential Type**: Select **ABAP Cloud Communication**.
* **Scope**: Select **Global**.
* **User Name**: Enter the username from the abap section of the service key of your ABAP environment instance.
* **Password**: Enter the password from the abap section of the same service key.

3. Click **Save** to register the credential.

<div><figure><img src="../../../.gitbook/assets/image (2289).png" alt=""><figcaption></figcaption></figure> <figure><img src="../../../.gitbook/assets/image (2489).png" alt=""><figcaption></figcaption></figure></div>
