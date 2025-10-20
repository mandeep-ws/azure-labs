# Week 3 — Key Vault, Secrets, PIM, Azure Policy

## Theory (why)
Key Vault centralizes secret, key, and certificate management. PIM enforces just-in-time elevation for privileged roles. Azure Policy enforces organizational controls and compliance.

## Prerequisites
- Week 1 & 2 completed, App Service & storage in place.

## Lab Tasks (Portal steps)
1. **Create Key Vault with secure defaults**
   - Azure → Create a resource → Key Vault → Basics: select subscription, resource group, name.
   - Networking: Choose "Private endpoint" to restrict public access (optional for paid subscription).
   - Access control: Use Azure RBAC for Key Vault access model (preview may be required).
   - Enable Soft Delete and Purge Protection under Properties.
2. **Add secret, key, certificate**
   - Key Vault → Secrets → + Generate/Import → Add a test secret (e.g., "storage-connection-string").
   - Certificates → Generate/Import → Use managed certificate for TLS if needed.
3. **Integrate App Service with Key Vault**
   - App Service → Configuration → Add Key Vault reference: @Microsoft.KeyVault(SecretUri=...)
   - Ensure App Service identity has Key Vault access via Access policies or RBAC.
4. **Enable Privileged Identity Management (PIM)**
   - Azure AD → Privileged Identity Management → Azure AD roles → Discover roles → Assign eligible role to a user/group.
   - Configure Approval workflow, notification, and MFA requirements for activation.
5. **Azure Policy**
   - Azure Policy → Definitions → Built-in policies: Assign "Allowed locations" or "Require tag on resources".
   - Create initiative (group of policies) and assign at management group or subscription level.

## Validation Steps
- From App Service, fetch secret via Key Vault reference in configuration.
- Try activating a PIM role as an eligible admin and verify approval/MFA flows.
- Create a resource in a forbidden region to test policy enforcement (expect deny).

## Expected Outcomes
- A Key Vault protected and integrated with apps.
- PIM configured for critical roles with JIT activation.
- Policies assigned enforcing basic governance.
