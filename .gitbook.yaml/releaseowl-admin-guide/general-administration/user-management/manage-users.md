# Manage Users

In Manage Users, you create the people who can use ReleaseOwl and decide what they can access. You can also see how many licenses are used.

## Prerequisites

* You need the **Admin** user type.
* A license must be available for the new user.

## Open Manage Users

1. In the left menu, select **Administration**.
2. Under **User Management**, select **Manage Users**.

<figure><img src="../../../.gitbook/assets/The Manage Users page (1).png" alt="The Manage Users page"><figcaption><p>The Manage Users page</p></figcaption></figure>

## Check your licenses

The charts at the top show your licenses.

| Chart              | What it shows                                                                       |
| ------------------ | ----------------------------------------------------------------------------------- |
| **User Licenses**  | The used and available licenses for each module, such as SAP CPI or SAP On-Premise. |
| **Admin Licenses** | The used and available licenses for Admin users, and the total.                     |

## Create a user

1. Select **Create**.
2. Fill in the fields.

| Field          | Required | Description                                                                            |
| -------------- | -------- | -------------------------------------------------------------------------------------- |
| **First Name** | Yes      | The first name of the user.                                                            |
| **Last Name**  | Yes      | The last name of the user.                                                             |
| **Email ID**   | Yes      | The email address of the user.                                                         |
| **User Type**  | Yes      | Admin or User. See the table below.                                                    |
| **Module**     | No       | The modules the user can work with. You can select more than one. Not shown for Admin. |

<figure><img src="../../../.gitbook/assets/The Create User form (1).png" alt="The Create User form"><figcaption><p>The Create User form</p></figcaption></figure>

3. Select **Create**. The new user appears in the list.

### Choose the user type

| User type | What the user can do                                                                                                           |
| --------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **Admin** | Everything in the Administration View: manage users, roles, projects, environments and settings. Admin users have all modules. |
| **User**  | Work in the projects they are added to. What they can do depends on their role in each project.                                |

### Choose the module

A module matches a project type. A user can be added only to projects of the modules they have. For example, a user needs the SAP CPI module to work in an SAP CPI project.

<figure><img src="../../../.gitbook/assets/Select one or more modules (1).png" alt="Select one or more modules"><figcaption><p>Select one or more modules</p></figcaption></figure>

## Manage module users

**Module Users** shows who has each module.

1. Select **Module Users**.
2. In **Module**, select the module.

<figure><img src="../../../.gitbook/assets/The users of a module (1).png" alt="The users of a module"><figcaption><p>The users of a module</p></figcaption></figure>

3. To add users, select **Add User**, tick the users, and then select **OK**.

<figure><img src="../../../.gitbook/assets/Add users to a module (1).png" alt="Add users to a module"><figcaption><p>Add users to a module</p></figcaption></figure>

To remove users from the module, tick them and select **Delete**.

## View and change a user

1. Select the **arrow** at the end of the row. The user details open on the right.

<figure><img src="../../../.gitbook/assets/The user details (1).png" alt="The user details"><figcaption><p>The user details</p></figcaption></figure>

2. To change the user, select **Edit**. To remove the user from ReleaseOwl, select **Delete**.

### Add a project to the user

1. In the user details, under **Projects**, select **Add**.
2. Select a project. You can select one project at a time.

<figure><img src="../../../.gitbook/assets/Select a project (1).png" alt="Select a project"><figcaption><p>Select a project</p></figcaption></figure>

3. If the user should manage the project, tick **Project Admin**.

### Assign roles and deploy permission

1. In the **Actions** column, select the three dots next to the project, and then select **Edit**.

<figure><img src="../../../.gitbook/assets/The Actions menu of a project (2).png" alt="The Actions menu of a project"><figcaption><p>The Actions menu of a project</p></figcaption></figure>

2. Under **Roles**, tick the roles the user needs in this project.
3. Under **Environments**, tick **Deploy** for each environment the user can deploy to.

<figure><img src="../../../.gitbook/assets/Assign roles and deploy permission (1).png" alt="Assign roles and deploy permission"><figcaption><p>Assign roles and deploy permission</p></figcaption></figure>

To remove the project from the user, select the three dots, and then select **Delete**.

## Lock or unlock a user

A locked user cannot log in. Use this when someone should not have access for a while, and you do not want to delete the user.

1. Tick one or more users in the list.
2. Select **Lock**.

To give access again, tick the users and select **Unlock**.

## Find a user

* **Filter:** type a name or an email address.
* **Show:** select **All**, **Admin**, **User** or **Locked Users**.

<figure><img src="../../../.gitbook/assets/Show only certain users (1).png" alt="Show only certain users"><figcaption><p>Show only certain users</p></figcaption></figure>

## Import users from Excel

Use the import to add many users at once. Import the users first, and then their projects and roles.

### Import users

1. Select **Import**.
2. Select **Import Users**.
3. Select **Users Template** at the top right to download the Excel template, and fill it in.
4. Select **Browse**, and choose your file.
5. In **Module**, select the module for these users, or leave **None**.
6. Select **Import**.

<figure><img src="../../../.gitbook/assets/Import users (1).png" alt="Import users"><figcaption><p>Import users</p></figcaption></figure>

### Import projects and roles

1. Select **Import**.
2. Select **Import Projects and Roles**.
3. Select **Projects/Roles Template** at the top right to download the Excel template, and fill it in.
4. Select **Browse**, and choose your file.
5. Select **Import**.

<figure><img src="../../../.gitbook/assets/Import projects and roles (1).png" alt="Import projects and roles"><figcaption><p>Import projects and roles</p></figcaption></figure>

### What the Excel file must contain

| Import                        | Columns                                               |
| ----------------------------- | ----------------------------------------------------- |
| **Import Users**              | First Name, Last Name, Email, Project Access Admin    |
| **Import Projects and Roles** | User Email, Project Name, Project Access Admin, Roles |

Keep the columns and the type of values as they are in the template. To enter more than one project or role, separate them with a comma. To see these rules in ReleaseOwl, select the **information** icon next to **Import Details**.

<figure><img src="../../../.gitbook/assets/The import instructions (1).png" alt="The import instructions"><figcaption><p>The import instructions</p></figcaption></figure>
