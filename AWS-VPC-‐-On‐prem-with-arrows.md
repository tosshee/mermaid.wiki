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

  %% Network Connections with Arrows
  on_prem_server --> on_prem_vpn_gw : "Sends Requests"
  on_prem_vpn_gw --> aws_vpg : "VPN Tunnel (IPSec)"
  aws_vpg --> ec2_instance : "Private Network Traffic"
  ec2_instance --> aws_vpg : "Response Traffic"
  aws_vpg --> on_prem_vpn_gw : "VPN Tunnel (IPSec)"
  on_prem_vpn_gw --> on_prem_server : "Returns Data"
```
