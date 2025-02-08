```mermaid
C4Context
title On-Premises to Azure via VPN



Enterprise_Boundary(on_prem, "On-Premises Network") {
    System(on_prem_server, "On-Prem Server", "Application needing access to Azure")
    System(on_prem_vpn_gw, "Customer VPN Gateway", "On-prem VPN device handling secure tunnel")
}

Enterprise_Boundary(azure, "Azure Cloud - VNet") {
    System(azure_vpn_gw, "Azure VPN Gateway", "VPN termination point in Azure")
    
    System_Boundary(private_subnet, "Azure Private Subnet") {
        System(vm_instance, "Azure VM", "SQL Server / Application Server")
    }
}

%% Define relationships between components
Rel(on_prem_server, on_prem_vpn_gw, "Sends Requests")
Rel(on_prem_vpn_gw, azure_vpn_gw, "VPN Tunnel (IPSec)")
Rel(azure_vpn_gw, vm_instance, "Private Network Access")
Rel(vm_instance, azure_vpn_gw, "Response Traffic")
Rel(azure_vpn_gw, on_prem_vpn_gw, "VPN Tunnel (IPSec)")
Rel(on_prem_vpn_gw, on_prem_server, "Returns Data")
```
