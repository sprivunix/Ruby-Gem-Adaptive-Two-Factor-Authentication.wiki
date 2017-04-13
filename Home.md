Welcome to the Ruby-Gem-Adaptive-Two-Factor-Authentication wiki!

This section explains how to integrate your web service with Spriv’s API Code workflow. Prerequisites:  create an account for your company. How to create a free account: [Getting Started](https://spriv.com/adaptive-authentication-getting-started/) 

First complete the [Getting Started](https://spriv.com/adaptive-authentication-getting-started/) steps and start the API phase by adding a username (AddUserToCompany), once the username is added you should pair (SendInvitation) that username with the user’s phone. The pairing process identify for Spriv which username is using a particular phone so that Spriv will be able to send authentication push notification to that user’s phone.

Users management can be automated by using the API options: “Delete user” (DeleteEndUserFromCompany) and “Edit User” (UpdateCompanyEndUser).

Once the pairing completes successfully you can start authenticating the users with the Two Factor Authentication methods:

1. Adaptive Two Factor Authentication: AddLogin
2. Allow/Deny Push Notification: AddVerifcation: nMethod=1
3. Two Way SMS Authentication: AddVerifcation: nMethod=2
4. TOTP Authentication: AddTotp
