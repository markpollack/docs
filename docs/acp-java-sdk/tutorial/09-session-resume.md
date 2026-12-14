# Module 09: Session Resume

Load and resume existing sessions.

## What You'll Learn

- Using `client.loadSession()` to resume a session by ID
- `LoadSessionRequest` and `LoadSessionResponse` structure
- Session state persistence across load operations

## How It Works

`loadSession()` tells the agent to resume a previously created session. The agent looks up its stored state for that session ID and restores the conversation context. Whether state actually persists depends on the agent implementation — the demo includes a `StatefulAgent` that stores session history in a `ConcurrentHashMap`.

The client checks this locally before sending: calling `loadSession` on an agent whose `initialize` answer didn't advertise `loadSession` fails at once with `AcpCapabilityException`, without a request going out. `StatefulAgent` advertises it from its own `initializeHandler` (`AgentCapabilities.builder().loadSession().build()`), which is why this example's call succeeds.

## The Code

This example creates a session, sends messages to build history, then loads the same session by ID. After loading, the agent has access to the previous conversation context:

```java
// Create a session and send some messages
String cwd = System.getProperty("user.dir");
var session = client.newSession(new NewSessionRequest(cwd, List.of()));
client.prompt(new PromptRequest(session.sessionId(),
    List.of(new TextContent("Hello, this is my first message!"))));
client.prompt(new PromptRequest(session.sessionId(),
    List.of(new TextContent("This is my second message."))));

// Later: resume the same session by ID
var loadResponse = client.loadSession(
    new LoadSessionRequest(session.sessionId(), cwd, List.of()));

// Continue the conversation with context preserved
client.prompt(new PromptRequest(session.sessionId(),
    List.of(new TextContent("Third message after resuming!"))));
// The agent lists the earlier messages in this session
```

The client launches the agent it talks to, `StatefulAgent`, as `java -jar target/stateful-agent.jar`
(`./mvnw package` builds it). A last part loads a session ID the agent has never seen,
`unknown-session-12345`; this agent creates fresh state for it.

## Source Code

[View on GitHub](https://github.com/markpollack/acp-java-tutorial/tree/main/module-09-session-resume)

## Running the Example

```bash
./mvnw package -pl module-09-session-resume -q
./mvnw exec:java -pl module-09-session-resume
```

## Next Module

[Module 10: Cancellation](/docs/acp-java-sdk/tutorial/10-cancellation) — cancel an in-progress prompt.
