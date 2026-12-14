# Module 29: Run It in Your IDE (JetBrains, Zed, VS Code)

Run your Java ACP agent in IntelliJ IDEA, PyCharm, WebStorm, and other JetBrains IDEs, and, with the
same JAR, in Zed and VS Code.

## What You'll Learn

- Configuring JetBrains IDEs for ACP agents
- The `~/.jetbrains/acp.json` configuration format
- Follow-along: reporting file locations on tool calls, so the editor can track the agent
- Running the same JAR in Zed and VS Code

## Prerequisites

- JetBrains IDE version 2026.1 or later
- JetBrains AI Assistant plugin enabled (no AI subscription required)
- Java 17+

## The Agent

The agent is identical in every editor; only the IDE configuration differs:

```java
AcpSyncAgent agent = AcpAgent.sync(transport)
    .initializeHandler(req -> InitializeResponse.ok())
    .newSessionHandler(req ->
        new NewSessionResponse(UUID.randomUUID().toString(), null, null))
    .promptHandler((req, context) -> {
        String promptText = req.text();
        // Follow-along demo: report tool call locations so the editor can jump to each file
        if (promptText.toLowerCase().contains("tour")) {
            return tourProject(context);
        }
        context.sendThought("Analyzing your request...");
        context.sendMessage(generateResponse(promptText));
        return PromptResponse.endTurn();
    })
    .build();

agent.run();
```

## Build and Configure

### 1. Build the JAR

```bash
./mvnw package -pl module-29-jetbrains-integration -q
realpath module-29-jetbrains-integration/target/jetbrains-agent.jar
```

### 2. Configure JetBrains

Follow the [JetBrains ACP documentation](https://www.jetbrains.com/help/ai-assistant/acp.html#add-custom-agent)
to add a custom agent in the IDE; the UI may change over time, so this tutorial doesn't list menu
paths. Or create or edit `~/.jetbrains/acp.json`:

```json
{
  "default_mcp_settings": {},
  "agent_servers": {
    "Java Tutorial Agent": {
      "command": "java",
      "args": [
        "-jar",
        "/absolute/path/to/jetbrains-agent.jar",
        "acp"
      ]
    }
  }
}
```

Replace `/absolute/path/to/jetbrains-agent.jar` with the path `realpath` printed.

### 3. Use the agent

Open AI Chat (`Alt+Shift+C`), select **Java Tutorial Agent** from the agent dropdown, and try
prompts like `hello`, `help`, `tour`, or `tell me about jetbrains`.

## Follow-Along: Reporting File Locations

ACP has no agent-to-client "open this file" request. Instead, tool call updates carry a `locations`
field, and clients that support follow-along navigate to each location as it arrives. The spec calls
this ["Following the Agent"](https://agentclientprotocol.com/protocol/tool-calls#following-the-agent).
Each location is an absolute `path` plus an optional 1-based `line`:

```java
context.sendSessionUpdate(new ToolCall(
    "tool_call", toolCallId,
    "Visiting pom.xml", "read_file",   // title, then the tool's name (may be null)
    ToolKind.READ, ToolCallStatus.IN_PROGRESS,
    List.of(),
    List.of(new ToolCallLocation("/abs/path/to/pom.xml", 1)),
    null, null, null));
```

Say **`tour`** to the agent. It walks well-known files in the project (`pom.xml`, `README.md`, ...),
reporting each as a tool call location: it opens the file at line 1, then scrolls to the middle with a
`tool_call_update`. See `tourProject()` in `JetBrainsAgent.java`.

| Client | Behavior |
|--------|----------|
| **Zed** | Click the crosshair icon at the bottom left of the Agent Panel (or hold `cmd`/`ctrl` when submitting). The editor jumps to every location the agent reports. |
| **JetBrains** | Locations render on the tool call cards in AI Chat. No auto-follow toggle yet; report locations anyway, so your agent is ready when it ships. |

`locations` is not `fs/read_text_file` or `fs/write_text_file` (`context.readFile()` and
`context.writeFile()`), which read and write the editor's buffers and don't navigate. And it isn't
imperative: it's a one-way notification, and the editor follows only if the user turned follow mode on.

## Other ACP Editors: Same JAR, Different Config

### Zed

Open Zed settings (`Cmd/Ctrl+,`) and add:

```json
{
  "agent_servers": {
    "Java Tutorial Agent": {
      "type": "custom",
      "command": "java",
      "args": ["-jar", "/absolute/path/to/jetbrains-agent.jar"]
    }
  }
}
```

Pick the agent in Zed's Agent Panel.

### VS Code

VS Code has no native ACP support yet, but the community
[vscode-acp](https://marketplace.visualstudio.com/items?itemName=omercnet.vscode-acp) extension
provides it. Install it (`code --install-extension omercnet.vscode-acp`), then put the agent on your
`PATH` with a wrapper script; the extension finds agents on `PATH`:

```bash
cat > ~/.local/bin/java-tutorial-agent <<'EOF'
#!/bin/bash
exec java -jar /absolute/path/to/jetbrains-agent.jar "$@"
EOF
chmod +x ~/.local/bin/java-tutorial-agent
```

## Supported IDEs

All JetBrains IDEs with AI Assistant support ACP in version 2026.1 and later: IntelliJ IDEA, PyCharm,
WebStorm, GoLand, PhpStorm, Rider, CLion, RubyMine, DataGrip. ACP agents are not supported in WSL.

## Source Code

[View on GitHub](https://github.com/markpollack/acp-java-tutorial/tree/main/module-29-jetbrains-integration)

## Running the Example

The module is an agent for an editor to launch; it has no demo client. Build it, then test that it
starts:

```bash
./mvnw package -pl module-29-jetbrains-integration -q
java -jar module-29-jetbrains-integration/target/jetbrains-agent.jar
# [JetBrainsAgent] Starting Java ACP agent...
# [JetBrainsAgent] Ready - waiting for IDE to connect...
```

## Next Module

[Module 31: Elicitation](/docs/acp-java-sdk/tutorial/31-elicitation) — ask the user for structured input.
