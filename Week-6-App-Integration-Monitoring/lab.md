# Week 6 — App Service Integration, VNet Integration, Monitoring

## Theory (why)
Applications must run securely inside the network, use managed identities for secrets, and deliver observability via Application Insights and Log Analytics for incident response and reliability.

## Prerequisites
- Storage, Key Vault, VNets, and App Service plan quotas available.

## Lab Tasks (Portal steps)
1. **Deploy App Service in App Service Plan**
   - Create App Service → Configure Runtime stack (.NET, Node, etc.) → Publish.
2. **Enable VNet Integration**
   - App Service → Networking → VNet Integration → Select the spoke VNet and subnet (delegated if required).
3. **Assign Managed Identity & Access to Key Vault/Storage**
   - App Service → Identity → System assigned → On.
   - Grant identity RBAC to Key Vault and Storage.
4. **Configure App settings with Key Vault references**
   - App Service → Configuration → New application setting → Use Key Vault reference: `@Microsoft.KeyVault(...)`.
5. **Enable Application Insights & Log Analytics**
   - App Service → Application Insights → Turn on (create resource).
   - Create Log Analytics workspace → Connect App Service and other resources.
6. **Create Alerts and Dashboards**
   - Azure Monitor → Alerts → + New alert rule → Target App Service → Add criteria (Response time, Failed requests).
   - Azure Dashboard → Pin metrics and create a Workbook for app health.

## Validation Steps
- Access the app through front-end (use Private Endpoint or Front Door if configured).
- Generate traffic and verify Application Insights logs and request traces.
- Trigger an alert (e.g., simulate high CPU) and check Action Group notifications.

## Expected Outcomes
- App Service integrated with VNet, using Managed Identity for secrets, instrumented with Application Insights, and connected to Log Analytics.
