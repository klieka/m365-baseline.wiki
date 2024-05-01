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

1. **Create Security Groups for high privileged and other roles and assign as eligible:**
![image](https://github.com/klieka/klieka.github.io/assets/168641483/d22c6a63-daf8-490d-ba0d-eafd3d5c3860)

2. **STEP 02:** Repeat the previsous step and use the following naming convention for high privileged roles:
2. ```
2. # rcmc-entraid-sg-pim-global-administrator
2. # rcmc-entraid-sg-pim-role-administrator
2. # rcmc-entraid-sg-pim-application-administrator
2. # rcmc-entraid-sg-pim-compliance-administrator
2. # rcmc-entraid-sg-pim-security-administrator
2. # rcmc-entraid-sg-pim-site-administrator
2. # rcmc-entraid-sg-pim-billing-administrator
2. ```
2. Direct link: https://portal.azure.com/#view/Microsoft_AAD_IAM/RolesManagementMenuBlade/~/AllRoles/adminUnitObjectId//resourceScope/%2F

- [X] STEP 03: Repeat the previous step and use the following naming convention for other privileged roles:
```
# rcmc-entraid-sg-pim-global-reader
# rcmc-entraid-sg-pim-exchange-administrator
# rcmc-entraid-sg-pim-sharepoint-administrator
# rcmc-entraid-sg-pim-dynamics-administrator
# rcmc-entraid-sg-pim-intune-administrator
# rcmc-entraid-sg-pim-teams-administrator
```
- [X] STEP 04: Use the following setting and naming convention for access reviews:
![image](https://github.com/klieka/m365-baseline/assets/168641483/6966e7ca-319f-410b-bc66-c113de86bdd4)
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
Direct link: https://portal.azure.com/#view/Microsoft_Azure_PIMCommon/ResourceMenuBlade/~/AccessReviews/resourceId//resourceType/tenant/provider/aadroles




Device Lifecycle Management
https://www.tbone.se/2024/02/09/cleaning-up-inactive-intune-and-entra-id-devices


