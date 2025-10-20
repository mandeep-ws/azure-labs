# Week 4 — VNet (Hub-Spoke), NSGs, Route Tables, Private Endpoints

## Theory (why)
Network segmentation, private connectivity, and controlled egress are essential in enterprise Azure deployments. A Hub-Spoke topology centralizes common services (firewall, VPN) while isolating workloads in spokes.

## Prerequisites
- Weeks 1–3 completed. Subscription with region quotas for VNets.

## Lab Tasks (Portal steps)
1. **Create Hub VNet**
   - Networking → Virtual networks → + Create → Name: hub-vnet → Address space: 10.0.0.0/16 → Subnets: FirewallSubnet (AzureFirewallSubnet), GatewaySubnet (for VPN Gateway), SharedServices.
2. **Create Spoke VNets**
   - Create spoke-vnet-dev (10.1.0.0/16) and spoke-vnet-prod (10.2.0.0/16) with subnets: app, db, management.
3. **VNet Peering**
   - Hub → Peerings → + Add → Peer to spoke; enable Use remote gateways as needed.
   - Repeat from spoke to hub.
4. **Network Security Groups (NSGs)**
   - Create NSGs for each subnet: define rules for inbound/outbound (deny all, then allow specific ports).
   - Associate NSGs to subnets or NICs.
5. **User Defined Routes (UDR)**
   - Route tables → + Create → Add routes directing 0.0.0.0/0 to AzureFirewall private IP.
   - Associate route table to spoke subnets.
6. **Azure Firewall and Private Endpoints**
   - Create Azure Firewall in hub firewall subnet.
   - For storage, Key Vault, SQL: create Private Endpoint in respective VNet/subnet.
7. **VPN Gateway (Hybrid Simulation)**
   - Create Virtual Network Gateway in hub (GatewaySubnet) → Configure local network gateway and connection for Site-to-site.

## Validation Steps
- Deploy VMs in spoke subnets, test connectivity to internet (through firewall) and to hub services.
- Verify private endpoints resolve to private IPs from VMs (nslookup).
- Test NSG rules blocking/allowing expected traffic.

## Expected Outcomes
- Hub-Spoke topology with peering, firewall, NSGs, and private endpoints protecting PaaS resources.
