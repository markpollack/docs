# Module 06: Update Types

Comprehensive coverage of all `SessionUpdate` types in ACP.

## What You'll Learn

- All `SessionUpdate` types and when they appear
- Dispatching on update types with `instanceof`
- Building rich UIs that show agent activity

## The Code

The client counts each update type in a small `UpdateStats` class, then prints a summary:

```java
var stats = new UpdateStats();
AcpSyncClient client = AcpClient.sync(transport)
    .sessionUpdateHandler(notification -> stats.handleUpdate(notification.update()))
    .build();
```

```java
private static class UpdateStats {
    int messageChunks, thoughtChunks, toolCalls, toolUpdates, plans,
        commandUpdates, modeUpdates, usageUpdates, otherUpdates;

    void handleUpdate(Object update) {
        if (update instanceof AgentMessageChunk msg) {
            messageChunks++;
            System.out.print(((TextContent) msg.content()).text());
        } else if (update instanceof AgentThoughtChunk thought) {
            thoughtChunks++;
            System.out.println("[THOUGHT] " + ((TextContent) thought.content()).text().trim());
        } else if (update instanceof ToolCall tool) {
            toolCalls++;
            System.out.println("[TOOL] " + tool.title() + " (" + tool.kind() + ") - " + tool.status());
        } else if (update instanceof ToolCallUpdateNotification toolUpdate) {
            toolUpdates++;
            System.out.println("[TOOL_UPDATE] " + toolUpdate.toolCallId() + " -> " + toolUpdate.status());
        } else if (update instanceof Plan plan) {
            plans++;
            System.out.println("[PLAN] " + plan.entries().size() + " steps");
        } else if (update instanceof AvailableCommandsUpdate commands) {
            commandUpdates++;
            System.out.println("[COMMANDS] " + commands.availableCommands().size() + " available");
        } else if (update instanceof CurrentModeUpdate mode) {
            modeUpdates++;
            System.out.println("[MODE] " + mode.currentModeId());
        } else if (update instanceof UsageUpdate usage) {
            usageUpdates++;
            System.out.println("[USAGE] " + usage.used() + "/" + usage.size() + " tokens");
        } else {
            otherUpdates++;
            System.out.println("[OTHER] " + update.getClass().getSimpleName());
        }
    }

    void printSummary() { /* one line per update type with its count */ }
}
```

## Update Types Reference

| Type | Content | Typical Use |
|------|---------|-------------|
| `AgentMessageChunk` | Incremental response text | Main output, streamed word by word |
| `AgentThoughtChunk` | Agent's thinking process | Show reasoning in a collapsible panel |
| `ToolCall` | Tool execution start | Show tool name, kind, and status |
| `ToolCallUpdateNotification` | Tool progress | Update status of in-progress tool |
| `Plan` | Agent's planned steps | Show step list with priorities and completion |
| `AvailableCommandsUpdate` | Slash commands | Populate command palette |
| `CurrentModeUpdate` | Mode change | Update UI mode indicator |
| `UsageUpdate` | Token usage and cost | Show context window usage bar |

This module adds per-type counters (`UpdateStats`) to Module 05's dispatch and prints a summary of each update type received.

## Source Code

[View on GitHub](https://github.com/markpollack/acp-java-tutorial/tree/main/module-06-update-types)

## Running the Example

Requires the Grok CLI on your `PATH`, signed in once with `grok login`. The module launches it as `grok agent stdio`; no API key is needed.

```bash
./mvnw exec:java -pl module-06-update-types
```

## Next Module

[Module 07: Agent Requests](/docs/acp-java-sdk/tutorial/07-agent-requests) — handle file read/write requests from agents.
