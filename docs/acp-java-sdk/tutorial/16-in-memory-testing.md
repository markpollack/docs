# Module 16: In-Memory Testing

Test client-agent communication without subprocesses or I/O.

## What You'll Learn

- Using `InMemoryTransportPair`, the in-process transport in `acp-core`
- Wiring a client and agent together in-process
- Fast, deterministic testing without external dependencies

## The Code

`InMemoryTransportPair`, a supported transport in `acp-core` since SDK 0.82.0, creates a pair of connected transports — one for the client, one for the agent. Messages pass through in-memory buffers instead of subprocess stdin/stdout. This makes tests fast, deterministic, and free of external dependencies. The pattern below wires up an agent and client in the same JVM, sends a prompt, and verifies the round-trip:

```java
import com.agentclientprotocol.sdk.agent.transport.InMemoryTransportPair;
import com.agentclientprotocol.sdk.agent.*;
import com.agentclientprotocol.sdk.client.*;
import com.agentclientprotocol.sdk.spec.AcpSchema.*;
import reactor.core.publisher.Mono;
import java.util.*;
import java.util.concurrent.atomic.AtomicReference;

// 1. Create in-memory transport pair
var transportPair = InMemoryTransportPair.create();

// 2. Create agent (using async API here)
AtomicReference<String> receivedPrompt = new AtomicReference<>();

AcpAsyncAgent agent = AcpAgent.async(transportPair.agentTransport())
    .initializeHandler(req -> Mono.just(InitializeResponse.ok()))
    .newSessionHandler(req ->
        Mono.just(new NewSessionResponse(
            UUID.randomUUID().toString(), null, null)))
    .promptHandler((req, context) -> {
        String text = req.text();
        receivedPrompt.set(text);

        return context.sendMessage("Echo: " + text)
            .then(Mono.just(PromptResponse.endTurn()));
    })
    .build();

agent.start().subscribe();

// 3. Create client
AtomicReference<String> receivedMessage = new AtomicReference<>();

AcpSyncClient client = AcpClient.sync(transportPair.clientTransport())
    .sessionUpdateHandler(notification -> {
        if (notification.update() instanceof AgentMessageChunk msg) {
            receivedMessage.set(((TextContent) msg.content()).text());
        }
    })
    .build();

// 4. Run test
client.initialize();
var cwd = java.nio.file.Path.of(".").toAbsolutePath().toString();
var session = client.newSession(new NewSessionRequest(cwd, List.of()));
client.prompt(new PromptRequest(
    session.sessionId(),
    List.of(new TextContent("Hello from in-memory test!"))
));

// 5. Verify
assert "Hello from in-memory test!".equals(receivedPrompt.get());
assert "Echo: Hello from in-memory test!".equals(receivedMessage.get());

// 6. Cleanup
client.close();
transportPair.closeGracefully().block();
```

## How It Works

`InMemoryTransportPair.create()` returns a pair of connected transports:

| Transport | Used By | Description |
|-----------|---------|-------------|
| `transportPair.clientTransport()` | Client | Sends to agent, receives from agent |
| `transportPair.agentTransport()` | Agent | Receives from client, sends to client |

Messages pass through in-memory buffers. No subprocess launching, no stdin/stdout, no network I/O. This makes tests fast and deterministic.

## Maven Dependency

`InMemoryTransportPair` is in `acp-core`, which carries no JSON implementation; `create()` takes the
JSON mapper from the classpath, so add a JSON module beside it:

```xml
<dependency>
    <groupId>com.agentclientprotocol</groupId>
    <artifactId>acp-core</artifactId>
    <version>0.82.0</version>
</dependency>
<dependency>
    <groupId>com.agentclientprotocol</groupId>
    <artifactId>acp-json-jackson2</artifactId>
    <version>0.82.0</version>
</dependency>
```

**Changed in SDK 0.82.0:** `InMemoryTransportPair` moved from `acp-test`
(`com.agentclientprotocol.sdk.test`) to `acp-core` (`com.agentclientprotocol.sdk.agent.transport`), so
this module no longer depends on `acp-test`. `acp-test` keeps `MockAcpAgent` and `MockAcpClient`; see
[Testing](/docs/acp-java-sdk/testing).

## Source Code

[View on GitHub](https://github.com/markpollack/acp-java-tutorial/tree/fcda8865ce4e995b5270d5c4f197c46cd258a594/module-16-in-memory-testing)

## Running the Example

```bash
./mvnw exec:java -pl module-16-in-memory-testing
```

## Next Module

[Module 17: Capability Negotiation](/docs/acp-java-sdk/tutorial/17-capability-negotiation) — advertise and check capabilities between client and agent.
