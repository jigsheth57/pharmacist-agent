# pharmacist-agent

An AI **Pharmacist Agent** that performs medication-safety clearance. Given a patient and a proposed prescription, it retrieves the patient's EHR through MCP tools, checks allergies and interactions, and returns an **Approved / Rejected** decision with the reason and a safe alternative. It is exposed to other agents using the **A2A** (Agent-to-Agent) protocol.

## Interfaces

- `GET /.well-known/agent-card.json` — A2A agent card (name, skills)
- `POST /a2a` — A2A JSON-RPC endpoint used by the orchestrator
- Outbound: MCP client (streamable HTTP) to `ehr-mcp-server` **only via the MCP Gateway** (`clinical-mcp-gateway-1`, `<gateway>/ehr-mcp/mcp`), never directly; LLM via an OpenAI-compatible endpoint

## Stack

Spring Boot 4.1.x, Spring AI 2.0.x (OpenAI starter + MCP client), Java 17. On Tanzu the LLM comes from the `clinical-llm` (`ai-models`) service binding through the `tanzu` profile.

## Architecture

This service is one component of the **Multi-Agent Clinical Triage System**. The full application and platform-stack diagrams live in the Clinical Triage UI repo:

- [`architecture.html`](https://github.com/jigsheth57/clinical-triage-ui/blob/main/public/architecture.html) — app/service diagram, Tanzu Platform on VCF stack, request flow (also served by the UI at `/architecture.html`)
- [`deployment-guide.html`](https://github.com/jigsheth57/clinical-triage-ui/blob/main/public/deployment-guide.html) — ordered, step-by-step deployment of all components (also served at `/deployment-guide.html`)

```
Browser ─SSO─> clinical-triage-sso-gateway ─> clinical-triage-ui ─> triage-orchestrator-agent
                (p-identity)                    (React + nginx)       │ A2A (JSON-RPC)
                                                                      v
                                                               pharmacist-agent ─MCP─> mcp-gateway ─> ehr-mcp-server ─> Postgres
                                                                      │
                                                               clinical-llm (ai-models, OpenAI-compatible)
```

All service-to-service traffic uses internal `*.apps.internal` routes (container-to-container), each hop allowed by an explicit `cf add-network-policy`. Only the SSO gateway has a public route.

**Role here:** specialist agent, called by `triage-orchestrator-agent` (A2A) and calling `ehr-mcp-server` through the MCP Gateway (MCP). Internal route only: `pharmacist-agent.apps.internal`.

## Profiles

- `local` — local MCP server URL and local OpenAI-compatible model (e.g. Ollama)
- `tanzu` — credentials from `VCAP_SERVICES` (`clinical-llm`), MCP URL from `MCP_GATEWAY_URL` (the gateway), endpoint `/ehr-mcp/mcp`

## Deploy to Tanzu Platform (Cloud Foundry)

```bash
mvn clean package -DskipTests
cf push                                   # manifest.yaml; binds clinical-llm and clinical-mcp-gateway-1
cf add-network-policy triage-orchestrator-agent pharmacist-agent --protocol tcp --port 61443
```
