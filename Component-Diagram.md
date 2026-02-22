flowchart LR
  subgraph V["VOLTTRON Platform"]
    A["VOLTTRON Agents<br/>(User Applications)"]
    B["PlatformDriver Agent"]
    D["Config Store<br/>(Device + Registry Config)"]
    C["HomeAssistant Driver"]
    E["HA REST Client<br/>(auth / retries / HTTP)"]
  end

  subgraph H["Home Assistant"]
    F["Home Assistant Instance<br/>(Entities + Services)"]
  end

  A -->|RPC / PubSub| B
  B -->|Uses config| D
  B -->|Delegates read/write| C
  C -->|HTTP REST calls| E
  E -->|POST / GET| F