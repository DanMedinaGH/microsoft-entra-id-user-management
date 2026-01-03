# Microsoft Entra ID User Management
## Summary
**Microsoft Entra ID** is microsoft's cloud-based directory service. It is the cloud version of Active Directory Domain Services and was actually previous called **Azure Active Directory**. However, this was later changed to make the distinction clearer.

As an Entra ID admin we can configure different security policies for users in our domain.

## Acknowledments
This project was created using [Dobuman's](https://www.youtube.com/watch?v=qnlx4ZKOfBc&list=PL4jgQJG6eMDPBHQ4UHueb1xoABkGO6WbQ&index=4&t=10s) Office 365 Tutorial series.

## Environments
- Microsoft Azure Portal
- Microsoft Entra ID

## Where to Access Users
To access Entra ID we go to the Microsoft Azure portal and go to **Manage Microsoft Entra ID**.

![View Entra ID](./assets/images/view_entra_id.png)

Then we select ```Manage > Users```

![Manage Users](./assets/images/manage_users.png)

From here we can select a user in the domain.

## User Overview/Profile
After selecting the User, we will be navigated to the User's overview/profile. Here we can perform different actions such as resetting their password, changing profile picture, viewing their sign-in data, etc.

### Reset Password
We can select Reset password to reset their password.

![Reset Password](./assets/images/reset_password.png)

After it is reset we can assign a temporary password.

![Assign Temporary Password](./assets/images/assign_password.png)

**Note:** We can perform the same action in the Microsoft 365 Admin Center's **Active Users**.

### Change Profile Picture
We can change the User's profile picture.

![Change Pic](./assets/images/change_pic.png)

### User Sign-Ins
We can view when and where a user is signing in as well as the IP of the device the user signed in with and other information.

![User Sign-Ins](./assets/images/user_sign_ins.png)

## Revoke Sessions
If a user is having log-in issues, usually caused by being signed into multiple devices, then we can revoke all of their sessions and force them to sign-in again by selecting **revoke sessions**.

![Revoke Sessions](./assets/images/revoke_sessions.png)



### Properties
In the Overview section we can navigate to ```Properties```. Here we can view the user's identity, job information, etc.

#### Identity
We can view and change a user's identity.

![User Identity](./assets/images/user_identity.png)

**Display name** would be the user's publicly shown name.

**User Principal Name** (not shown) would be the user's domain email.

**Object ID** (not shown) would be the user's unique identifier in the domain.

#### Job Information
We can edit their job information.

![Job Information](./assets/images/job_information.png)

#### Contact Information

We can edit their contact information.

![Contact Information](./assets/images/contact_info.png)

### Delete
We can delete a user by selecting the **Delete** option.

## Assigned Roles
In the **Assigned roles** tab we can assign and remove user roles.

![Assigned Roles](./assets/images/assigned_roles.png)

## Groups
The **Groups** tab allows us to assign and remove **Microsoft 365** and **Distribution** groups for the user.

## Applications
The **Applications** shows the assignment and projects a user is working on.

![User Applications](./assets/images/user_applications.png)

## Licenses
The **Licenses** tab allows you to manage the licenses currently assigned to a user.

![User Licenses](./assets/images/user_licenses.png)

We can also manage what features from the license(s) the user has access to.

![License Features](./assets/images/license_features.png)

## Devices
If we select the **Devices** tab we can view all of the devices the user has logged in with.

If we select a device we can manage its configurations.

![Device Configurations](./assets/images/device_configurations.png)