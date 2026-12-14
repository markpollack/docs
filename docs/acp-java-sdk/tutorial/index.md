---
title: "Tutorial"
sidebarTitle: "Overview"
description: "A progressive tutorial for learning the ACP Java SDK — from client basics to IDE integration."
---

A progressive, hands-on tutorial. Each module focuses on one concept and includes runnable source code
in the [ACP Java Tutorial repository](https://github.com/markpollack/acp-java-tutorial). The tutorial
builds against **ACP Java SDK 0.84.0** from Maven Central.

## Prerequisites

- Java 17 or later, and Java 21 or later for the Spring Boot modules (23, 24, 26, 38, and the
  `spring-boot` application of 42) and module 32
- Maven 3.8+ (or use the included `./mvnw` wrapper)
- Most modules need nothing else: they build the agent they talk to. These need something the
  repository can't supply:

| Modules | Needs | Why |
|---|---|---|
| 01-08, 21 | The [Grok CLI](https://github.com/xai-org/grok-cli) on your `PATH`, signed in once with `grok login` | They are clients of a real agent, launched as `grok agent stdio`. No API key is needed |
| 25, 26, 27 | An `ANTHROPIC_API_KEY` | The agent's prompt handler actually calls the model |
| 32 | The Claude CLI installed and signed in, run without `ANTHROPIC_API_KEY` | The agent drives a Claude agent through Agent Client |
| 29 | IntelliJ, Zed or VS Code | The agent runs inside your editor |

## Tutorial Structure

**1. Client Basics.** [01 First Contact](/docs/acp-java-sdk/tutorial/01-first-contact) ·
[02 Protocol Basics](/docs/acp-java-sdk/tutorial/02-protocol-basics) ·
[03 Sessions](/docs/acp-java-sdk/tutorial/03-sessions) ·
[04 Prompts](/docs/acp-java-sdk/tutorial/04-prompts) ·
[05 Streaming Updates](/docs/acp-java-sdk/tutorial/05-streaming-updates) ·
[06 Update Types](/docs/acp-java-sdk/tutorial/06-update-types) ·
[07 Agent Requests (client side)](/docs/acp-java-sdk/tutorial/07-agent-requests) ·
[08 Permissions](/docs/acp-java-sdk/tutorial/08-permissions) ·
[09 Session Resume](/docs/acp-java-sdk/tutorial/09-session-resume) ·
[10 Cancellation](/docs/acp-java-sdk/tutorial/10-cancellation) ·
[11 Error Handling](/docs/acp-java-sdk/tutorial/11-error-handling).
Modules 01-08 talk to the Grok CLI; 09-11 build their own agent.

**2. Building Agents.** [12 Echo Agent](/docs/acp-java-sdk/tutorial/12-echo-agent) ·
[14 Sending Updates](/docs/acp-java-sdk/tutorial/14-sending-updates) ·
[15 Agent Requests](/docs/acp-java-sdk/tutorial/15-agent-requests) ·
[16 In-Memory Testing](/docs/acp-java-sdk/tutorial/16-in-memory-testing) ·
[17 Capability Negotiation](/docs/acp-java-sdk/tutorial/17-capability-negotiation) ·
[18 Terminal Operations](/docs/acp-java-sdk/tutorial/18-terminal-operations) ·
[19 MCP Servers](/docs/acp-java-sdk/tutorial/19-mcp-servers) ·
[20 Session Management](/docs/acp-java-sdk/tutorial/20-session-management).

**3. Advanced.** [21 Async Client](/docs/acp-java-sdk/tutorial/21-async-client) ·
[22 Async Agent](/docs/acp-java-sdk/tutorial/22-async-agent) ·
[23 Spring Boot Agent](/docs/acp-java-sdk/tutorial/23-spring-boot-agent) ·
[24 Spring Boot Client](/docs/acp-java-sdk/tutorial/24-spring-boot-client).

**4. AI-Backed Agents.** The echo agent with a real model behind it:
[25 AI Chatbot Agent](/docs/acp-java-sdk/tutorial/25-ai-chatbot-agent) (Anthropic Java SDK) ·
[26 Spring AI Chatbot](/docs/acp-java-sdk/tutorial/26-spring-ai-chatbot) ·
[27 LangChain4j Chatbot](/docs/acp-java-sdk/tutorial/27-langchain4j-chatbot).

**5. IDE Integration.** [29 Run it in your IDE](/docs/acp-java-sdk/tutorial/29-jetbrains-integration):
JetBrains, Zed or VS Code, the same jar with a different configuration.

**6. Beyond Chat.** [31 Elicitation](/docs/acp-java-sdk/tutorial/31-elicitation) (structured user input) ·
[32 Agent-Client Agent](/docs/acp-java-sdk/tutorial/32-agent-client) (an agent loop behind an ACP agent).

**7. New in SDK 0.80.0.** Every module runs a Java agent it builds itself, plus a client:
[33 Session Config Options](/docs/acp-java-sdk/tutorial/33-session-config-options) ·
[34 Extension Methods](/docs/acp-java-sdk/tutorial/34-extension-methods) ·
[35 Cancellation and Timeouts](/docs/acp-java-sdk/tutorial/35-cancellation-timeouts) ·
[36 Terminal Auth and Logout](/docs/acp-java-sdk/tutorial/36-terminal-auth-logout) ·
[37 Streamable HTTP and WebSocket](/docs/acp-java-sdk/tutorial/37-streamable-http-websocket) ·
[38 Spring Boot over HTTP](/docs/acp-java-sdk/tutorial/38-spring-boot-http) ·
[39 Forward Compatibility and `_meta`](/docs/acp-java-sdk/tutorial/39-forward-compatibility) ·
[40 Micronaut](/docs/acp-java-sdk/tutorial/40-micronaut) ·
[41 Quarkus](/docs/acp-java-sdk/tutorial/41-quarkus).

**8. New in SDK 0.82.0.** [42 One Agent, Three Frameworks, In Process](/docs/acp-java-sdk/tutorial/42-in-process):
`transport.type=in-process` in Spring Boot, Micronaut and Quarkus, with permission and session-update
handler beans.

### Changed in SDK 0.83.0 and 0.84.0

No new modules; the lessons these releases change are updated in place:

- **[Module 40 (Micronaut)](/docs/acp-java-sdk/tutorial/40-micronaut):** from 0.83.0, ACP over HTTP and
  WebSocket is a route of Micronaut's own HTTP server, on `micronaut.server.port`, instead of the SDK's
  Jetty listener on a port of its own.
- **[Module 35 (cancellation)](/docs/acp-java-sdk/tutorial/35-cancellation-timeouts):** a fifth scenario
  cancels a turn while the agent waits for the user's permission; from 0.84.0 the turn ends `cancelled`.
  The agent sets `userResponseTimeout` (0.83.0), and the page lists every SDK timeout.
- **[Module 19 (MCP servers)](/docs/acp-java-sdk/tutorial/19-mcp-servers):** the client sets
  `sessionSetupTimeout` (0.84.0), the limit for `session/new`, `load`, `resume` and `fork`.

0.83.0 and 0.84.0 also add caller identity and session ownership, `AcpForwarder` and `acp-turn-queue`;
no module teaches them yet. See [What's New](/docs/acp-java-sdk/whats-new).

## Getting the Code

```bash
git clone https://github.com/markpollack/acp-java-tutorial.git
cd acp-java-tutorial
./mvnw compile
```

## Running a Module

Agent modules run locally with no API key:

```bash
./mvnw package -pl module-12-echo-agent -q
./mvnw exec:java -pl module-12-echo-agent
```

Client modules 01-08 and 21 require the Grok CLI on your `PATH`, signed in once with `grok login`:

```bash
./mvnw exec:java -pl module-01-first-contact
```

## Three Agent API Styles

The SDK provides three ways to build agents:

| Style | Entry Point | Programming Model |
|-------|-------------|-------------------|
| **Annotation-based** | `@AcpAgent`, `@Prompt` | Declarative, least boilerplate |
| **Sync** | `AcpAgent.sync()` | Blocking handlers, plain return values |
| **Async** | `AcpAgent.async()` | Reactive, Project Reactor `Mono` |

The tutorial uses Sync for agent examples (most accessible to most developers) and introduces annotations and async where relevant.

## Start Learning

Begin with [Module 01: First Contact](/docs/acp-java-sdk/tutorial/01-first-contact) to connect to your first ACP agent.

Or jump to [Module 12: Echo Agent](/docs/acp-java-sdk/tutorial/12-echo-agent) to build an agent without any API key, then give it a brain in [Module 25: AI Chatbot Agent](/docs/acp-java-sdk/tutorial/25-ai-chatbot-agent).
