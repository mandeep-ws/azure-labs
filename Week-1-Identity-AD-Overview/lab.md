# Week 1 — Identity Foundation: Azure AD Tenant, Users, Groups, MFA

## Theory (why)
Identity is the foundation of security and access in Azure. Enterprises centralize authentication and authorization using Azure Active Directory (AAD) to provide single sign-on (SSO), conditional access, multi-factor authentication (MFA), and role-based access control (RBAC). Proper design reduces risk and simplifies management.

## Prerequisites
- Azure paid subscription (you confirmed paid).
- Owner or User Access Administrator role on subscription to create resources and RBAC roles.
- Azure Portal access: https://portal.azure.com

## Lab Tasks (Portal steps)
1. **Create a new Azure AD tenant**
   - Portal: Azure Active Directory → Manage tenants → + Create
   - Select "Create a new tenant" → Directory type = Azure Active Directory → Fill Organization name, Initial domain name → Review + Create.
2. **Add custom domain (optional)**
   - Azure AD → Custom domain names → + Add custom domain → verify using DNS TXT record at registrar.
3. **Create users and groups**
   - Azure AD → Users → + New user → create users for IT, HR, Finance (set usage location).
   - Azure AD → Groups → + New group → Security, Membership type: Assigned or Dynamic. Create groups: IT-Admins, Devs, Finance.
   - Create a dynamic group: Groups → + New group → choose Membership type = Dynamic user → Add rule (e.g., (user.department -eq "Finance")).
4. **Enable MFA**
   - Azure AD → Security → MFA → Additional cloud-based MFA settings.
   - Or Conditional Access → + New policy → Assign users/groups, Cloud apps, Conditions and Grant → Require multi-factor authentication.
5. **Configure Self-Service Password Reset (SSPR)**
   - Azure AD → Password reset → Properties → Enable for Selected / All users. Configure Authentication methods.
6. **Create administrative roles and assign**
   - Azure AD → Roles and administrators → Choose role (e.g., Global Administrator, Security Administrator) → Assign → Select member user or group.

## Validation Steps
- Log in as a created user; verify you can sign in.
- Try accessing portal resources; verify assigned role permissions.
- Test MFA by forcing sign-in or using Conditional Access policy.

## Expected Outcomes
- A dedicated Azure AD tenant with at least 3 users and groups, MFA enforced, SSPR enabled, and role assignments in place.

## Mini-Quiz / Review
1. Why use dynamic groups in enterprise AD?
2. What’s the difference between MFA and Conditional Access?
3. How would you roll out MFA incrementally in a large organization?
