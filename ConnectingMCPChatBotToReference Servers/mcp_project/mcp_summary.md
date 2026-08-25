# Model Context Protocol (MCP) — Architecture Overview

> **Source:** https://modelcontextprotocol.io/docs/concepts/architecture  
> **Protocol Version:** 2026-07-28 (latest)

---

## 1. What Is MCP?

The **Model Context Protocol (MCP)** is an open protocol that defines how AI applications (called *hosts*) connect to external context providers (called *servers*) in a standardised, interoperable way. MCP focuses **solely on the protocol for context exchange** — it does not dictate how AI applications use LLMs or manage the context they receive.

---

## 2. Scope of MCP

The MCP project consists of four main components:

| Component | Description |
|---|---|
| **MCP Specification** | Formal specification of the protocol (client & server requirements) |
| **MCP SDKs** | Language-specific libraries that implement the protocol |
| **MCP Development Tools** | Tools for building/testing MCP (e.g., the MCP Inspector) |
| **MCP Reference Server Implementations** | Official example servers (e.g., filesystem, Sentry) |

---

## 3. Core Architecture: Participants

MCP follows a **client-server architecture** with three key roles:

### 3.1 MCP Host
- The **AI application** (e.g., Claude Desktop, Claude Code, VS Code) that coordinates everything.
- Creates and manages **one MCP Client per MCP Server** it connects to.

### 3.2 MCP Client
- A component **inside the host** that maintains a dedicated connection to a single MCP server.
- Fetches context from the server for the host to use.

### 3.3 MCP Server
- A **program that provides context** (tools, resources, prompts) to MCP clients.
- Can run **locally** (same machine, STDIO transport) or **remotely** (cloud/network, Streamable HTTP transport).

> **Example:** VS Code (host) connects to both the Sentry MCP server (remote) and the local filesystem server (local). It instantiates a separate MCP client object for each connection.

---

## 4. Two Layers of MCP

MCP is structured into two conceptual layers:

### 4.1 Data Layer (inner layer)
Defines the **JSON-RPC 2.0 based protocol** for client–server communication. Includes:
- **Discovery** — `server/discover` request for version & capability negotiation.
- **Server Features** — tools, resources, and prompts that servers expose.
- **Client Features** — elicitation (servers requesting user input).
- **Utility Features** — notifications and progress tracking.

### 4.2 Transport Layer (outer layer)
Defines **how messages travel** between clients and servers. Handles connection setup, message framing, and authentication. Two mechanisms are supported:

| Transport | Use Case | Auth |
|---|---|---|
| **Stdio (Standard I/O)** | Local processes on the same machine | N/A (process-level) |
| **Streamable HTTP** | Remote servers over the network | Bearer tokens, API keys, OAuth, custom headers |

The transport layer abstracts away communication details so the same JSON-RPC 2.0 messages work across both transports.

---

## 5. Data Layer Protocol

### 5.1 Statelessness & Discovery
- MCP is a **stateless protocol**: every request carries the protocol version and client capabilities in a `_meta` field.
- Clients **may** send a `server/discover` request first to learn what the server supports. The response is cacheable.
- If a version mismatch occurs, the server replies with an `UnsupportedProtocolVersionError` and the client retries.

### 5.2 Primitives (Server-side)
Primitives are the **most important concept** in MCP — they define what servers can offer clients:

| Primitive | Description | Example Methods |
|---|---|---|
| **Tools** | Executable functions AI can invoke (file ops, API calls, DB queries) | `tools/list`, `tools/call` |
| **Resources** | Data sources for context (file contents, DB records, API responses) | `resources/list`, `resources/get` |
| **Prompts** | Reusable interaction templates (system prompts, few-shot examples) | `prompts/list`, `prompts/get` |

Discovery of primitives uses `*/list` methods. Listings are **dynamic** — clients list first, then act.

### 5.3 Primitives (Client-side)
Servers can also trigger actions on the client:

| Primitive | Status | Description |
|---|---|---|
| **Elicitation** | ✅ Current | Server requests additional user input (`elicitation/create`) |
| **Sampling** | ⚠️ Deprecated (2026-07-28) | Server requests LLM completions from client |
| **Logging** | ⚠️ Deprecated (2026-07-28) | Server sends log messages to client |

### 5.4 Notifications
- The protocol supports **real-time, server-to-client notifications** (e.g., `notifications/tools/list_changed`).
- Notifications are **opt-in**: clients open a `subscriptions/listen` stream specifying which notification types they want.
- Notifications use JSON-RPC 2.0 notification messages (no response expected).

### 5.5 Extensions
Beyond core primitives, optional **extensions** build on the protocol. For example, the **Tasks extension** lets servers return a durable handle for long-running operations so clients can poll for results later.

---

## 6. Example: Data Layer Interaction Flow

A typical MCP session (data layer) follows these steps:

### Step 1 — Discovery
Client sends `server/discover`, carrying `_meta` with:
- `io.modelcontextprotocol/protocolVersion`
- `io.modelcontextprotocol/clientInfo` (name, version)
- `io.modelcontextprotocol/clientCapabilities` (e.g., `"elicitation": {}`)

Server responds with:
- `supportedVersions` — list of accepted protocol versions
- `capabilities` — which primitives the server supports (e.g., `"tools": {"listChanged": true}`, `"resources": {}`)
- `io.modelcontextprotocol/serverInfo` — server identity
- `ttlMs` & `cacheScope` — caching hints (response can be re-used)

### Step 2 — Tool Discovery (Primitives)
Client sends `tools/list`. Server responds with an array of tool objects, each containing:
- `name` — unique identifier (e.g., `calculator_arithmetic`)
- `title` — human-readable display name
- `description` — what the tool does
- `inputSchema` — JSON Schema for input validation

### Step 3 — Tool Execution
Client sends `tools/call` with the tool `name` and `arguments`. Server executes the tool and returns results. Each request includes the same `_meta` fields.

### Step 4 — Notifications (Subscriptions)
Client sends `subscriptions/listen` to subscribe to updates (e.g., `toolsListChanged`). When the server's tool list changes, it sends a `notifications/tools/list_changed` notification. The client then re-fetches the tool list.

---

## 7. Key Design Principles

- **Stateless per request** — every request is self-contained with version and capability metadata.
- **Transport-agnostic** — same JSON-RPC 2.0 protocol works over STDIO or HTTP.
- **Dynamic discovery** — clients discover capabilities at runtime, enabling flexible integrations.
- **Separation of concerns** — MCP defines context exchange only; it does not prescribe LLM usage or context management.
- **Opt-in notifications** — real-time updates are subscribed to explicitly, avoiding unnecessary traffic.
