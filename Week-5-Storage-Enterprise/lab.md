# Week 5 — Storage Accounts: Private Endpoints, AD Authentication, CMK, Immutable Blobs

## Theory (why)
Enterprise storage must protect data at rest and in transit, provide access control using Azure AD, support retention (immutable blobs), lifecycle policies, and allow customer-managed encryption keys (CMK) for compliance.

## Prerequisites
- Hub-Spoke network with private endpoints (Week 4).
- Key Vault created to hold CMK.

## Lab Tasks (Portal steps)
1. **Create Storage Account with secure defaults**
   - Storage accounts → + Create → Choose Resource Group, Name, Region.
   - Networking: Select "Private endpoint" and ensure public access disabled.
   - Advanced: Enable secure transfer required.
2. **Enable Azure AD Authentication for blobs**
   - Storage Account → Configuration → Azure Active Directory Domain Services (or Blob public access: Disabled).
   - Use RBAC roles "Storage Blob Data Owner/Contributor/Reader" for users or service principals.
3. **Private Endpoint for Storage**
   - Storage Account → Networking → Private endpoint connections → + Private endpoint → Select VNet/subnet.
4. **Customer-Managed Keys (CMK)**
   - Storage Account → Encryption → Select "Customer-managed keys" → Choose Key Vault and key.
   - Ensure Key Vault has correct access permissions and that Key Vault is in same subscription or accessible.
5. **Immutable Blob Storage**
   - Storage Account → Data protection → Immutable storage → Create a container with immutability policy (time-based).
6. **Lifecycle management & Soft Delete**
   - Storage Account → Lifecycle Management → Add rule to tier/archive blobs after X days.
   - Enable Soft delete for blobs.

## Validation Steps
- From VM in VNet, access blob via Azure Storage Explorer or AzCopy using AD auth (connect via managed identity).
- Confirm storage account denies public access and resolves to private IP.
- Attempt to delete immutable blob (should be denied).
- Confirm encryption uses CMK by checking Storage Account encryption settings.

## Expected Outcomes
- Secure storage accounts accessible only via private endpoints, AD-authenticated, and encrypted with CMK; retention policies enforced.
