More access points in an enterprise setting separate controllers are needed to manage 50-100s of APs (access points). Authentication can be managed via a server. 

They also provide scalability as a configuration can be passed across many of the APs 

Wireless Lan Controller:
```mermaid
erDiagram
	WLC }|--|{ AP1 : "CAPWAP"
	WLC }|--|{ AP2 : "CAPWAP"
	AP1 ||..o{ Endpoint : WIFI
	AP2 ||..o{ Endpoint : WIFI
```
In this example the WLC provides a configuration for the APs such that the endpoint can connect to WIFI regardless of which AP is providing the best signal. The connection to the APs is controlled by CAPWAN which is the protocol. As the APs are controlled by the same protocol users shouldn't notice a disruption as they move between APs 

```mermaid
erDiagram
	WLC1 }|--|{ AP1 : "CAPWAP"
	WLC2 }|--|{ AP2 : "CAPWAP"
	AP1 ||..o{ Endpoint : WIFI
	AP2 ||..o{ Endpoint : WIFI
```

If N+N two WLCs are on the same IP subnet then though not directly connected can still fail over and pass through connection if one WLC fails. 

With 2 subnets each one can be backed up providing greater failover 

```mermaid
graph TD
Secondary-WLAN-controller --> Primary-WLC-group-1
Secondary-WLAN-controller --> Primary-WLC-group-2
```
We can go a step further and have a groups of WLCs N+N+1. We set up two groups of WLCs with one in reserve. If one of the primary groups go down failover is provided by the secondary WLAN. 

Where consistency is key we can use something like cisco DNA center to manage these groups from single portal and therefore provide consistent management. 