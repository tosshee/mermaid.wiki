```mermaid
graph TD
    subgraph "On-Premises Network"
        A[On-Prem Server] --> B[Customer Gateway ]
    end

    subgraph "AWS Cloud - VPC"
        C[AWS Virtual Private Gateway ] --> D[Private Subnet]
        D --> E[EC2 Instance SQL Server]
    end

    %% Network Connections
    B -- VPN Tunnel (IPSec) --> C
    C -- Private Network Traffic --> E
    E -- Response Traffic --> C
    C -- VPN Tunnel (IPSec) --> B
    B -- Returns Data --> A
```
