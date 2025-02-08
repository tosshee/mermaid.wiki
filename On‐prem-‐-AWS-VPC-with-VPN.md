```mermaid
C4Context
title On-Premises to AWS VPN Architecture



Enterprise_Boundary(on_prem, "On-Premises Network") {
    System(on_prem_server, "On-Prem Server", "Application needing access to AWS")   
    System(on_prem_vpn_gw, "Customer Gateway (CGW)", "On-prem VPN device handling secure tunnel")
}

Enterprise_Boundary(aws, "AWS Cloud - VPC") {
    System(aws_vpg, "AWS Virtual Private Gateway (VGW)", "VPN termination point in AWS")
    
    System_Boundary(private_subnet, "Private Subnet") {
        System(ec2_instance, "EC2 Instance", "SQL Server / Application Server")
    }
}

%% Define relationships between components
Rel(on_prem_server, on_prem_vpn_gw, "Sends Requests")
Rel(on_prem_vpn_gw, aws_vpg, "VPN Tunnel (IPSec)")
Rel(aws_vpg, ec2_instance, "Private Network Access")
Rel(ec2_instance, aws_vpg, "Response Traffic")
Rel(aws_vpg, on_prem_vpn_gw, "VPN Tunnel (IPSec)")
Rel(on_prem_vpn_gw, on_prem_server, "Returns Data")
```

