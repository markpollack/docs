# Module 42: One Agent, Three Frameworks, In Process

**New in SDK 0.82.0.** One agent class, carrying only `@AcpAgent` and no framework import, is served in
process by a Spring Boot, a Micronaut and a Quarkus application. Each application sets its framework's
`transport.type=in-process` property, injects `AcpSyncClient`, and declares one `AcpPermissionHandler`
bean. The integration serves the agent on one side of an `InMemoryTransportPair` and hands the
application an initialized client on the other. The application writes no transport, pair, client or
lifecycle code. No process, no port, no API key.

## Prerequisites

- Java 21+ for the Spring Boot application (Spring Boot 4.x); the agent, Micronaut and Quarkus modules
  build on Java 17
- Completed [Module 23: Spring Boot Agent](/docs/acp-java-sdk/tutorial/23-spring-boot-agent); Modules
  [40](/docs/acp-java-sdk/tutorial/40-micronaut) and [41](/docs/acp-java-sdk/tutorial/41-quarkus) help

## What You'll Learn

- `transport.type=in-process`: an application driving its own agent, in the same JVM
- Injecting the application's `AcpSyncClient`, already initialized
- The `AcpPermissionHandler` and `AcpSessionUpdateHandler` beans, and why a client without a
  permission handler now refuses
- What each framework needs to find an `@AcpAgent` class compiled in another jar

## Layout

| Module | What it is |
|---|---|
| `agent/` | `ReleaseAgent`: the one `@AcpAgent` class, in a plain jar built on `acp-annotations` and `acp-core` only |
| `spring-boot/` | A Spring Boot application that serves it in process |
| `micronaut/` | A Micronaut application that serves it in process |
| `quarkus/` | A Quarkus application that serves it in process |

The agent is compiled once, into `module-42-agent.jar`, and each application depends on that jar. This
is how a team shares one agent across applications, and it shows what each framework needs to find a
class it did not compile.

## The Agent

```java
@AcpAgent(name = "release-agent", version = "1.0.0")
public class ReleaseAgent {

    @NewSession
    public NewSessionResponse newSession(NewSessionRequest request) {
        return new NewSessionResponse(UUID.randomUUID().toString(), null, null);
    }

    @Prompt
    public PromptResponse prompt(PromptRequest request, SyncPromptContext context) {
        String action = request.text();
        context.sendMessage("I am ready to " + action + ".");
        boolean allowed = context.askPermission(action);      // one session/request_permission
        context.sendMessage(allowed ? "Done: " + action + "." : "Not done: permission refused.");
        return PromptResponse.endTurn();
    }
}
```

## The Application Side

The three applications share the same Java; only the bean annotations differ. `ReleaseDesk` injects
the client, opens a session and sends a prompt:

```java
@Service
public class ReleaseDesk {

    private final AcpSyncClient client;
    private final Transcript transcript;

    public ReleaseDesk(AcpSyncClient client, Transcript transcript) {
        this.client = client;
        this.transcript = transcript;
    }

    public Reply ask(String action) {
        String sessionId = client.newSession(new AcpSchema.NewSessionRequest("/release", List.of())).sessionId();
        AcpSchema.PromptResponse response = client.prompt(
                new AcpSchema.PromptRequest(sessionId, List.of(new AcpSchema.TextContent(action))));
        return new Reply(transcript.messages(sessionId), response.stopReason());
    }

    /** The agent's messages in the session, and how the turn ended. */
    public record Reply(List<String> messages, AcpSchema.StopReason stopReason) {
    }
}
```

No `client.initialize()`: the integration initializes the client once the agent has started.
`Approver` answers the agent's permission request, and `Transcript` keeps the agent's messages:

```java
@Component
public class Approver implements AcpPermissionHandler {

    @Override
    public AcpSchema.RequestPermissionResponse onPermissionRequest(AcpSchema.RequestPermissionRequest request) {
        AcpSchema.PermissionOption allow = request.options().stream()
                .filter(option -> AcpSchema.PermissionOptionKind.ALLOW_ONCE.equals(option.kind()))
                .findFirst()
                .orElseThrow();
        return new AcpSchema.RequestPermissionResponse(new AcpSchema.PermissionSelected(allow.optionId()));
    }
}

@Component
public class Transcript implements AcpSessionUpdateHandler {

    private final Map<String, List<String>> messages = new ConcurrentHashMap<>();

    @Override
    public void onSessionUpdate(AcpSchema.SessionNotification notification) {
        if (notification.update() instanceof AcpSchema.AgentMessageChunk chunk
                && chunk.content() instanceof AcpSchema.TextContent text) {
            messages.computeIfAbsent(notification.sessionId(), id -> new CopyOnWriteArrayList<>()).add(text.text());
        }
    }

    public List<String> messages(String sessionId) {
        return List.copyOf(messages.getOrDefault(sessionId, List.of()));
    }
}
```

The module's own `Approver` also records the titles it was asked about, for its test.

## What Each Framework Needs

These are all the lines that differ between the three applications:

| | Spring Boot | Micronaut | Quarkus |
|---|---|---|---|
| **Dependency** | `com.agentclientprotocol:acp-spring-boot-starter` | `com.agentclientprotocol:acp-micronaut` | `com.agentclientprotocol:acp-quarkus`, built by `quarkus-maven-plugin` |
| **Annotation processor** | none | `com.agentclientprotocol:acp-micronaut-processor` beside `io.micronaut:micronaut-inject-java` | none |
| **In process** | `spring.acp.agent.transport.type=in-process` | `acp.agent.transport.type=in-process` | `quarkus.acp.agent.transport.type=in-process` |
| **Find the agent in the shared jar** | none: the `@SpringBootApplication` class is in `com.acptutorial.module42`, which encloses the agent's package | `@Import(packages = "com.acptutorial.module42.agent")` on the application class | `quarkus.index-dependency.agent.group-id=com.agentclientprotocol` and `quarkus.index-dependency.agent.artifact-id=module-42-agent` |
| **The client** | `ReleaseDesk(AcpSyncClient client, ...)` | `ReleaseDesk(AcpSyncClient client, ...)` | `ReleaseDesk(AcpSyncClient client, ...)` |
| **Permission handler bean** | `@Component class Approver implements AcpPermissionHandler` | `@Singleton class Approver implements AcpPermissionHandler` | `@ApplicationScoped class Approver implements AcpPermissionHandler` |
| **Test** | `@SpringBootTest` | `ApplicationContext.run()` | `@QuarkusTest` |

The Micronaut application class:

```java
@Import(packages = "com.acptutorial.module42.agent")
public final class MicronautInProcessApplication {

    public static void main(String[] args) {
        try (ApplicationContext context = Micronaut.build(args)
                .mainClass(MicronautInProcessApplication.class)
                .banner(false)
                .start()) {
            ReleaseDesk.Reply reply = context.getBean(ReleaseDesk.class).ask("publish the release notes");
            System.out.println("=== Module 42: Micronaut, in process ===");
            reply.messages().forEach(message -> System.out.println("agent: " + message));
            System.out.println("stop reason: " + reply.stopReason());
        }
    }
}
```

The Quarkus `application.properties`, where the property is fixed at build time:

```properties
quarkus.acp.agent.transport.type=in-process
# Index the shared agent jar, so that Quarkus finds its @AcpAgent class at build time.
quarkus.index-dependency.agent.group-id=com.agentclientprotocol
quarkus.index-dependency.agent.artifact-id=module-42-agent
```

### Why "find the agent" differs

`@AcpAgent` alone makes a class a bean in all three frameworks, but each finds classes its own way, and
a class compiled elsewhere meets each one differently:

- **Spring Boot** scans the application's packages at startup, those of its `@SpringBootApplication`,
  and the scan covers jars on the classpath. An application class placed above the agent's package is
  enough. With the application class in a sibling package, the agent would not be found; import it or
  declare it as a bean.
- **Micronaut** has no runtime scan. Its annotation processors write bean definitions at compile time,
  and only for the sources they compile. `acp-micronaut-processor` maps `@AcpAgent` to `@Singleton`
  there, but the agent arrives already compiled. `@Import(packages = ...)` tells the processors to write
  definitions for that package's classes while they compile the application. Without it, the
  application has no agent bean, and its client's first `session/new` fails with "Call initialize()
  first: the agent has not answered initialize".
- **Quarkus** finds `@AcpAgent` at build time in its Jandex index, which covers the application's
  classes and jars that carry an index, but not a plain jar like this one. `quarkus.index-dependency.*`
  adds the jar to the index. Without it, the build finds no agent, and startup fails with "No ACP client
  transport is configured".

The tutorial reproduced the Micronaut and Quarkus failures by removing that one line and running the
module's test.

If the agent class sits in each application's own sources instead of a shared jar, the "find the agent"
row is empty for all three. Micronaut still needs `acp-micronaut-processor`.

### The Permission Handler

The agent asks permission once per prompt (`context.askPermission(action)`). The client the framework
built passes the request to the application's one `AcpPermissionHandler` bean, here `Approver`, which
selects the `allow_once` option. **Changed in SDK 0.82.0:** without such a bean, the client refuses: it
selects the agent's first reject option, so this agent would answer "Not done: permission refused."
Before 0.82.0, the client answered `-32601`, method not found. More than one permission handler bean
fails the startup.

## Running the Example

```bash
# The shared agent jar, once
./mvnw -q install -pl module-42-in-process/agent -am -DskipTests

./mvnw -q compile exec:java -pl module-42-in-process/spring-boot
./mvnw -q compile exec:java -pl module-42-in-process/micronaut
./mvnw -q package -pl module-42-in-process/quarkus -DskipTests
java -jar module-42-in-process/quarkus/target/quarkus-app/quarkus-run.jar
```

Each one prints:

```text
=== Module 42: <framework>, in process ===
agent: I am ready to publish the release notes.
agent: Done: publish the release notes.
stop reason: end_turn
```

One test per framework runs the same round trip, permission request included:

```bash
./mvnw verify -pl module-42-in-process/agent,module-42-in-process/spring-boot,module-42-in-process/micronaut,module-42-in-process/quarkus -am
```

## Source Code

[View on GitHub](https://github.com/markpollack/acp-java-tutorial/tree/fcda8865ce4e995b5270d5c4f197c46cd258a594/module-42-in-process)

See the framework pages for every in-process setting:
[Spring Boot](/docs/acp-java-sdk/autoconfig#in-process-the-agent-and-your-own-client),
[Micronaut](/docs/acp-java-sdk/micronaut#in-process-the-agent-and-your-own-client),
[Quarkus](/docs/acp-java-sdk/quarkus#in-process-the-agent-and-your-own-client).

## Back to the Overview

[Tutorial Overview](/docs/acp-java-sdk/tutorial/index): all modules and the recommended paths through them.
