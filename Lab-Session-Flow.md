## Lab Session Flow

```mermaid
sequenceDiagram
    participant E as Experimenter
    participant P1 as Participant 1
    participant P2 as Participant 2
    participant Platform as LOBX Platform
    participant Log as Log Files

    Note over E: Before the session
    E->>Platform: Configure treatments.yaml + admin settings

    Note over E: In the lab room
    E->>P1: "Open london-trader.web.app?LAB=T1_P1"
    E->>P2: "Open london-trader.web.app?LAB=T1_P2"

    P1->>Platform: GET ?LAB=T1_P1
    Platform->>Platform: Parse T1 = treatment 0, P1 = participant 1
    Platform->>P1: Login OK, join waiting room T0_M0

    P2->>Platform: GET ?LAB=T1_P2
    Platform->>Platform: Parse T1 = treatment 0, P2 = participant 2
    Platform->>P2: Login OK, join waiting room T0_M0

    Note over Platform: All participants ready
    Platform->>Platform: Start market
    Platform->>Log: T0_M0_1775749397.log
    Platform->>Log: parameter_history.json (participants, treatment, params)

    Note over E: Next session or next day
    E->>Platform: Reset Experiment
    E->>P1: Same link: ?LAB=T1_P1
    Platform->>Log: T0_M0_1775753000.log (different timestamp)
```

The experimenter controls assignment. The platform only parses the link and records data. No token generation, no link management, no state to get out of sync.
