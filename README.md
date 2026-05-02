# Fablo: Fabric-X Integration (Proof of Work)

This repository is a Proof of Work (PoW) for the LFX Mentorship project: **Fablo - Add support for Fabric-X**. 

## Architectural Approach
To avoid polluting the existing Fabric v2/v3 logic within Fablo, this PoW demonstrates a dedicated schema-to-template pipeline specifically for the decomposed Fabric-X architecture. 

The flow demonstrated here is:
`fabric-x-schema.json -> CLI Engine -> EJS Templates -> docker-compose.yaml`

### Files Included:
1. **`fabric-x-schema.json`**: A proposed minimal schema for a developer to define their Fabric-X network, explicitly separating the decomposed microservices (e.g., separating committer and endorser ports).
2. **`docker-compose.ejs`**: The rendering engine template that consumes the schema to generate an isolated, conflict-free Docker network for the Arma Orderer and the decomposed peer services.

## Next Steps for MVP
* Build the Go/TypeScript CLI parser to bridge the JSON schema into the EJS rendering engine.
* Map the remaining Fabric-X specific environment variables required by the new microservices.
