```mermaid
C4Context
title On-Premises to AWS via Direct Connect



Enterprise_Boundary(on_prem, "On-Premises Network") {
    System(on_prem_server, "On-Prem Server", "Application needing access to AWS")
    System(on_prem_dx_gw, "Customer Router (DX Gateway)", "On-prem router connected to AWS Direct Connect")
}

Enterprise_Boundary(aws, "AWS Cloud - VPC") {
    System(aws_dx_gw, "AWS Direct Connect Gateway (DXG)", "AWS-side connection for private network")
    
    System_Boundary(private_subnet, "Private Subnet") {
        System(ec2_instance, "EC2 Instance", "SQL Server / Application Server")
    }
}

%% Define relationships between components
Rel(on_prem_server, on_prem_dx_gw, "Sends Requests")
Rel(on_prem_dx_gw, aws_dx_gw, "Private Network Connection (Direct Connect)")
Rel(aws_dx_gw, ec2_instance, "Private Network Access")
Rel(ec2_instance, aws_dx_gw, "Response Traffic")
Rel(aws_dx_gw, on_prem_dx_gw, "Private Network Connection (Direct Connect)")
Rel(on_prem_dx_gw, on_prem_server, "Returns Data")
```
