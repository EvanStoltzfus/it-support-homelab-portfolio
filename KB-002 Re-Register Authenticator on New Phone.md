# KB-002: How to Re-Register Microsoft Authenticator on a New Phone

**Category:** Accounts, Access & MFA  
**Applies To:** Microsoft 365 / Entra ID Users  
**Estimated Time:** 5–10 minutes

## Overview
Use this guide when a user upgrades, replaces, or resets their mobile phone and needs to move their Microsoft Authenticator MFA prompts to the new device.

## Prerequisites
* New smartphone with the **Microsoft Authenticator** app installed from the App Store or Google Play.
* Access to a computer browser and either an existing backup MFA method or IT Help Desk assistance.

## Resolution Steps
1. **If you do not have a backup MFA method:** Contact the IT Help Desk to confirm your identity and select **Require re-register multifactor authentication** in the Microsoft Entra admin center.
2. On your computer, open a browser and go to `https://aka.ms/mfasetup`.
3. Sign in with your work email and password.
4. Select **Add sign-in method**, choose **Microsoft Authenticator**, and click **Add**.
5. Follow the prompts until a **QR code** appears on your computer screen.
6. On your new phone, open **Microsoft Authenticator**, tap **+** (Add account) > **Work or school account** > **Scan a QR code**, and scan the code on your screen.
7. Approve the test notification prompt on your new phone to finish linking.
8. Return to **Security Info** in your browser and **Delete** the old phone entry so notifications stop routing to the previous device.

## Verification
Sign out and sign back in to Microsoft 365 webmail to confirm the MFA approval prompt arrives on the new phone.
