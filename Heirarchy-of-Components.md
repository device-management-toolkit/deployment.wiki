
## Deployment Models

``` mermaid
flowchart TB

    DMT["Device Management Toolkit"]

    DMT --> Cloud["Cloud Deployment"]
    DMT --> Enterprise["Enterprise Deployment"]
```


## Cloud Deployment

``` mermaid
flowchart TB

    Cloud["Cloud Deployment - v2 (Current Deployment)"]

    Cloud --> MPSRouter["MPS Router"]
    Cloud --> MPS["MPS"]
    Cloud --> RPS["RPS"]
    Cloud --> RPC["RPC-Go"]

    Cloud --> SWUI["Sample Web UI"]
    Cloud --> EA["Enterprise Assistant"]

    SWUI --> UITAngular["UI Toolkit Angular"]
    UITAngular --> UIT["UI Toolkit"]

    MPS --> WSMAN["WSMAN-Messages"]
    RPS --> WSMAN

    RPC --> GoWSMAN["Go-WSMAN-Messages"]
```

## Enterprise Deployment (On-premises Environment)
``` mermaid
flowchart TB

    Enterprise["Enterprise Deployment"]

    Enterprise --> Console["Console"]
    Enterprise --> RPC["RPC-Go"]

    Enterprise --> SWUI["Sample Web UI"]
    Enterprise --> EA["Enterprise Assistant"]

    SWUI --> UITAngular["UI Toolkit Angular"]
    UITAngular --> UIT["UI Toolkit"]

    Console --> GoWSMAN["Go-WSMAN-Messages"]
    RPC --> GoWSMAN
```

## Future Direction 

- Replace MPS with Console
- EA Replacement or Maintenance

``` mermaid
flowchart TB

    Cloud["Cloud Deployment"]

    Cloud --> MPSRouter["MPS Router"]
    Cloud --> MPS["MPS"]
    Cloud --> RPS["RPS"]
    Cloud --> RPC["RPC-Go"]
    Cloud --> Console["Console (Future Direction)"]

    Cloud --> SWUI["Sample Web UI"]

    SWUI --> UITAngular["UI Toolkit Angular"]
    UITAngular --> UIT["UI Toolkit"]

    MPS --> WSMAN["WSMAN-Messages"]
    RPS --> WSMAN

    RPC --> GoWSMAN["Go-WSMAN-Messages"]
    Console --> GoWSMAN

    MPS -. "Future Transition" .-> Console

   Cloud --> EA["Enterprise Assistant"]
```