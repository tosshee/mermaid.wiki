```plantuml
@startuml
!include <C4/C4_Container>
LAYOUT_LEFT_RIGHT()

title On-Premises to Azure via ExpressRoute



System_Boundary(on_prem, "On-Premises Network") {
    System(on_prem_server, "On-Prem Server", "Application needing access to Azure")
    System(on_prem_er_gw, "Customer Router (ExpressRoute Gateway)", "On-prem router connected to Azure ExpressRoute")
}

System_Boundary(azure, "Azure Cloud - VNet") {
    System(azure_er_gw, "Azure ExpressRoute Gateway", "Azure-side private network connection")
    
    System_Boundary(private_subnet, "Azure Private Subnet") {
        System(vm_instance, "Azure VM", "SQL Server / Application Server")
    }
}

' Define relationships between components
Rel(on_prem_server, on_prem_er_gw, "Sends Requests")
Rel(on_prem_er_gw, azure_er_gw, "Private Network Connection (ExpressRoute)")
Rel(azure_er_gw, vm_instance, "Private Network Access")
Rel(vm_instance, azure_er_gw, "Response Traffic")
Rel(azure_er_gw, on_prem_er_gw, "Private Network Connection (ExpressRoute)")
Rel(on_prem_er_gw, on_prem_server, "Returns Data")

SHOW_LEGEND()
@enduml

```
