flowchart LR
    A[VOLTTRON Agents\n(User Applications)]
    B[PlatformDriver Agent]
    C[HomeAssistant Driver]
    D[Config Store\n(Device + Registry Config)]
    E[HA REST Client]
    F[Home Assistant Instance\n(Entities + Services)]

    A -->|RPC / PubSub| B
    B -->|Uses config| D
    B -->|Delegates read/write| C
    C -->|HTTP REST Calls| E
    E -->|POST / GET| F