# Module 05: Streaming Updates

Receive real-time updates from an agent while it processes your prompt.

## What You'll Learn

- Registering a `sessionUpdateHandler` on the client
- Dispatching on `SessionUpdate` types with `instanceof`
- Handling message chunks, thoughts, tool calls, and plans

## The Code

The client registers an update consumer that receives each `SessionUpdate` as it arrives:

```java
AtomicInteger updateCount = new AtomicInteger();
AcpSyncClient client = AcpClient.sync(transport)
    // A plain Consumer (no Mono): this is a sync handler
    .sessionUpdateHandler(notification -> handleSessionUpdate(notification, updateCount))
    .build();
```

The handler uses `instanceof` to dispatch on the `SessionUpdate` type, numbering each update:

```java
private static void handleSessionUpdate(SessionNotification notification, AtomicInteger counter) {
    int count = counter.incrementAndGet();
    SessionUpdate update = notification.update();

    if (update instanceof AgentMessageChunk msg) {
        System.out.print(((TextContent) msg.content()).text());  // streams naturally
    } else if (update instanceof AgentThoughtChunk thought) {
        String text = ((TextContent) thought.content()).text();
        System.out.println("[" + count + "][Thinking] " + text.trim());
    } else if (update instanceof ToolCall tc) {
        System.out.println("[" + count + "][ToolCall] " + tc.title() + " | " + tc.kind() + " | " + tc.status());
    } else if (update instanceof ToolCallUpdateNotification tcUpdate) {
        System.out.println("[" + count + "][ToolUpdate] " + tcUpdate.toolCallId() + " -> " + tcUpdate.status());
    } else if (update instanceof Plan plan) {
        System.out.println("[" + count + "][Plan] " + plan.entries().size() + " entries:");
        plan.entries().forEach(entry ->
            System.out.println("         - " + entry.content() + " [" + entry.status() + "]"));
    } else if (update instanceof AvailableCommandsUpdate commands) {
        System.out.println("[" + count + "][Commands] " + commands.availableCommands().size() + " available");
    } else if (update instanceof CurrentModeUpdate mode) {
        System.out.println("[" + count + "][Mode] " + mode.currentModeId());
    } else if (update instanceof UsageUpdate usage) {
        System.out.println("[" + count + "][Usage] " + usage.used() + "/" + usage.size() + " tokens");
    } else if (update instanceof UserMessageChunk userMsg) {
        System.out.println("[" + count + "][UserEcho] " + ((TextContent) userMsg.content()).text());
    } else {
        System.out.println("[" + count + "][" + update.getClass().getSimpleName() + "]");
    }
}
```

After the prompt returns, the demo prints the stop reason and `Total updates received: ` with the count.

## Session Update Types

| Type | Description |
|------|-------------|
| `AgentMessageChunk` | Incremental response text (the main output) |
| `AgentThoughtChunk` | Agent's thinking process |
| `ToolCall` | Tool execution starting |
| `ToolCallUpdateNotification` | Tool progress update |
| `Plan` | Agent's planned steps with priorities and status |
| `AvailableCommandsUpdate` | Slash commands the agent supports |
| `CurrentModeUpdate` | Agent mode change |
| `UsageUpdate` | Context window and cost usage |

Updates arrive during `client.prompt()`. The prompt call blocks until the agent returns a `PromptResponse`, but updates stream in continuously through the consumer.

As of 0.80.0, `prompt()` returns only after the consumer has finished handling every update from that turn. So by the time `prompt()` returns, whatever your consumer collected (printed text, counted tool calls, and so on) is already complete; there's no need to wait or poll for trailing updates afterward.

## Source Code

[View on GitHub](https://github.com/markpollack/acp-java-tutorial/tree/main/module-05-streaming-updates)

## Running the Example

Requires the Grok CLI on your `PATH`, signed in once with `grok login`. The module launches it as `grok agent stdio`; no API key is needed.

```bash
./mvnw exec:java -pl module-05-streaming-updates
```

## Next Module

[Module 12: Echo Agent](/docs/acp-java-sdk/tutorial/12-echo-agent) — build your first ACP agent (no API key required).
