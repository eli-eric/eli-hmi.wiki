# Documentation

Canonical, in-repo map of the **eli-hmi** stack: Next.js frontend, Go mock backend, Python FastAPI/aioca backend.

This tree mirrors to the [GitHub Wiki](https://github.com/eli-eric/eli-hmi/wiki) on every push to `dev` ([[workflows-publishing-wiki]]).

## Start here

- [[architecture]] — all three modules and the seams between them
- [[glossary]] — domain (PV, EPICS, …) ⨯ architecture vocabulary
- [[context]] — `CONTEXT.md` shape for the [improve-codebase-architecture skill](https://github.com/eli-eric/eli-hmi/blob/main/.agents/skills/improve-codebase-architecture/SKILL.md)

## Frontend

- [[frontend-overview]]
- [[frontend-websocket-client]]
- [[frontend-module-pages]]
- [[frontend-hmi-components]]
- [[frontend-auth]]
- [[frontend-zones]]
- [[frontend-l4-opcpa]]

## Backend

- [[backend-overview]]
- [[backend-mock-server]]
- [[backend-python-server]]
- [[backend-websocket-protocol]]
- [[backend-pv-write-endpoint]]

## Reference

- [[reference-pv-naming]]
- [[reference-env-vars]]

## Runbooks

- [[runbooks-local-dev]]
- [[runbooks-running-mock-backend]]
- [[runbooks-running-python-backend]]
- [[runbooks-deploying-python-backend]]
- [[runbooks-operator-stations]]

## ADRs

- [[adr-template]]
- [[adr-0001-ws-pubsub-pattern]]
- [[adr-0002-zone-based-access-control]]
- [[adr-0003-compound-components-for-hmi-panels]]
- [[adr-0004-single-pv-write-endpoint]]
- [[adr-0005-mock-vs-python-backend-split]]
- [[adr-0006-pv-name-registry-l4-opcpa]]
- [[adr-0007-l4-custom-shell-not-modulecontrolpage]]
- [[adr-0008-laser-specs-location]]
- [[adr-0009-shared-ws-protocol-contract]]
- [[adr-0010-per-laser-yaml-config]]
- [[adr-0011-runtime-zone-config]]
- [[adr-0012-in-repo-config]]

## Workflows

- [[workflows-adding-a-control-page]]
- [[workflows-adding-a-pv-to-mock-backend]]
- [[workflows-adding-an-adr]]
- [[workflows-publishing-wiki]]
