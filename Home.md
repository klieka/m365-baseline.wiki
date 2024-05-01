# RCMC Best Practices
## 1.1.1 Inactive Users Accounts
## 1.1.2 Risky Users
## 1.2.1 Inactive Devices
## 1.3.1 Expired App Registrations

# CIS Benchmark Recommendations

### 5.3.3 M365 Foundation L1 v3.0
- [X] **Ensure 'Access reviews' for high privileged Azure AD roles are configured**
Access reviews enable administrators to establish an efficient automated process for reviewing group memberships, access to enterprise applications, and role assignments. These reviews can be scheduled to recur regularly, with flexible options for delegating the task of reviewing membership to different members of the organization. Ensure `Access reviews` for high privileged Azure AD roles are done no less frequently than `weekly`. 

_How to implement_

> **STEP 01:** Create Security Groups for high privileged and other roles and assign as eligible:
> ![image](https://github.com/klieka/klieka.github.io/assets/168641483/d22c6a63-daf8-490d-ba0d-eafd3d5c3860)

> **STEP 02:** Repeat the previsous step and use the following naming convention for high privileged roles:
> ```
> # rcmc-entraid-sg-pim-global-administrator
> # rcmc-entraid-sg-pim-role-administrator
> # rcmc-entraid-sg-pim-application-administrator
> # rcmc-entraid-sg-pim-compliance-administrator
> # rcmc-entraid-sg-pim-security-administrator
> # rcmc-entraid-sg-pim-site-administrator
> # rcmc-entraid-sg-pim-billing-administrator
> ```
![image](https://github.com/klieka/m365-baseline/assets/168641483/9d1a450c-7750-41e2-9869-a40c22aaee80)

> https://portal.azure.com/#view/Microsoft_AAD_IAM/RolesManagementMenuBlade/~/AllRoles/adminUnitObjectId//resourceScope/%2F

> - STEP 03: Repeat the previous step and use the following naming convention for other privileged roles:
> ```
> # rcmc-entraid-sg-pim-global-reader
> # rcmc-entraid-sg-pim-exchange-administrator
> # rcmc-entraid-sg-pim-sharepoint-administrator
> # rcmc-entraid-sg-pim-dynamics-administrator
> # rcmc-entraid-sg-pim-intune-administrator
> # rcmc-entraid-sg-pim-teams-administrator
> ```

- [X] Use the following setting and naming convention for access reviews:
![image.png](/.attachments/image-8e45e813-38b2-4df9-beeb-093b39e17612.png)
```
# Review name:                            rcmc-pim-review-global-administrator
# Frequency:                              Weekly
# Role:                                   Global Administrator
# Assigment Type:                         All active and eligible assigments
# Reviewers:                              rcmc-entraid-sg-review-global-administrator
# Auto apply results to resource:         Enabled
# If reviewers don't respond:             Remove access
# At end of review, send notification to: rcmc-pim-review-global-administrator
```
https://portal.azure.com/#view/Microsoft_Azure_PIMCommon/ResourceMenuBlade/~/AccessReviews/resourceId//resourceType/tenant/provider/aadroles




Device Lifecycle Management
https://www.tbone.se/2024/02/09/cleaning-up-inactive-intune-and-entra-id-devices




Welcome to the klieka.github.io wiki!
