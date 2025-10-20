# Week 7 — Governance, Backup, DR, Management Groups, Blueprints

## Theory (why)
Enterprises need consistent governance, backup strategies, and disaster recovery (DR) solutions. Management groups and blueprints bring consistency across many subscriptions and teams.

## Prerequisites
- Resources created in previous weeks.

## Lab Tasks (Portal steps)
1. **Create Management Groups and link subscriptions**
   - Azure Portal → Management Groups → + Create → Add structure: Root → Landing Zones (Prod, NonProd).
   - Move subscriptions under the appropriate management group.
2. **Azure Blueprints**
   - Azure Blueprints → Create blueprint → Add artifacts: role assignments, policy assignments, ARM templates → Publish and assign blueprint to subscription.
3. **Backup and Recovery**
   - Azure Backup → Vaults → Create Recovery Services vault.
   - Configure Backup for VMs, SQL Databases (Azure SQL), and storage snapshots.
4. **Azure Site Recovery (DR)**
   - Recovery Services vault → Site Recovery → Prepare source and target → Enable replication for VMs.
   - Test failover to ensure RTO/RPO meet requirements.
5. **Cost Management and Budgets**
   - Cost Management → Budgets → Create budgets and set alerts for overrun.
   - Use Cost analysis to identify expensive resources and apply rightsizing.

## Validation Steps
- Trigger an on-demand backup and restore.
- Execute a DR Test Failover in a non-prod environment.
- Assign a blueprint and confirm policies and role assignments were applied.

## Expected Outcomes
- Centralized governance structure, backups configured, DR tested, and cost controls in place.
