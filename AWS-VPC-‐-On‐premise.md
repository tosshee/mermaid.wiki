```mermaid
C4Context
  Boundary(on_prem, "On-Premises Network") {
    Person(on_prem_server, "On-Prem Server")
    System_Boundary(on_prem_vpn, "On-Prem VPN Gateway") {
        System(on_prem_vpn_gw, "Customer Gateway (CGW)", "VPN Device")
    }
  }

  Boundary(aws, "AWS Cloud - VPC") {
    System_Boundary(aws_vpn, "AWS VPN") {
        System(aws_vpg, "AWS Virtual Private Gateway (VGW)", "VPN Termination")
    }
    System_Boundary(private_subnet, "Private Subnet") {
        System(ec2_instance, "EC2 Instance", "SQL Server or Application")
    }
  }
```
  on_prem_server -> on_prem_vpn_gw : "Encrypted VPN Tunnel"
  on_prem_vpn_gw -> aws_vpg : "IPSec VPN Connection"
  aws_vpg -> ec2_instance : "Private Network Traffic"

