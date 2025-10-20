# Week 2 — SSO, App Registrations, Service Principals, Managed Identities

## Theory (why)
Applications in enterprises require secure authentication and authorization. App registrations and service principals enable apps to access Azure resources. Managed identities remove credential management by allowing Azure services to access resources securely.

## Prerequisites
- Completed Week 1 (AAD tenant with users).
- An example sample web app (you can use Azure App Service later).

## Lab Tasks (Portal steps)
1. **Register an enterprise application (SSO)**
   - Azure AD → Enterprise applications → + New application → Create your own application → Integrate any on-prem or custom app.
   - Configure Single sign-on → Select SAML or OIDC → Enter Identifier (Entity ID), Reply URL, Sign-on URL.
   - Test SSO from a test user.
2. **App registration and service principal**
   - Azure AD → App registrations → + New registration → Name: "lab-sample-app" → Supported account types: choose your tenant.
   - After creation, note Application (client) ID and Directory (tenant) ID.
   - Certificates & secrets → + New client secret → note value (use only for lab, rotate later).
   - API permissions → Add required Microsoft Graph or resource permissions → Grant admin consent.
3. **Create Service Principal and assign RBAC**
   - Go to Subscription → Access control (IAM) → + Add role assignment → Choose role (Storage Blob Data Contributor) → Assign to the app's service principal (search by name).
4. **Managed Identity on App Service**
   - Create an App Service: Home → Create a resource → Web App → fill basics → Create.
   - App Service → Identity → System assigned -> On → Save.
   - Note the principal ID; grant it RBAC role (e.g., Storage Blob Data Reader) on a storage account.
5. **Access resources without secrets**
   - From App Service, use Managed Identity to request tokens for Key Vault or Storage (sample code provided in "How to do it" section).

## Validation Steps
- Test SSO login for the enterprise application.
- From App Service console, curl the Managed Identity endpoint to retrieve an access token:
  - `curl 'http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https://vault.azure.net' -H Metadata:true`
- Verify the app can access assigned storage/container.

## Expected Outcomes
- An enterprise app configured for SSO.
- An app registration with a service principal and RBAC assignment.
- App Service using a managed identity to access resources without credentials.

## Mini-Quiz / Review
1. When should you prefer managed identities over client secrets?
2. What are the security risks of long-lived client secrets?
