# Module 35: Cancellation and Timeouts

The two ways to cancel in ACP (`session/cancel` for a prompt turn, `$/cancel_request` for any request), graceful cancellation with `RequestCancellation.cancelWhen`, and the Java SDK's own prompt timeouts: `cancelGracePeriod` and `maxPromptDuration`.

See the spec's [Cancellation](https://agentclientprotocol.com/protocol/v1/cancellation) page for the protocol rules this module builds on.

## What You'll Learn

- Why `session/cancel` doesn't end a turn by itself, and what happens to a prompt sent in between
- `$/cancel_request` as a graceful cancel (`cancelWhen`) versus disposing the request's `Mono`
- `cancelGracePeriod` and `maxPromptDuration`: Java SDK policy, not protocol, and why they exist
- Writing a cooperative handler that checks for cancellation between steps
- Why a client-side request timeout now cancels the turn at a Java agent
- `promptTimeout(Duration)`: the client-side bound a prompt turn needs now that `requestTimeout` no longer provides one
- Cancelling a turn while the agent waits for the user's permission, which ends `cancelled` from SDK 0.84.0
- `userResponseTimeout` (SDK 0.83.0), and every timeout the SDK has

## The Code

### A deterministic agent, driven by the prompt text

```java
AcpSyncAgent agent = AcpAgent.sync(new StdioAcpAgentTransport())
    .cancelGracePeriod(Duration.ofSeconds(1))     // 60s by default
    .maxPromptDuration(Duration.ofSeconds(3))     // off by default
    .userResponseTimeout(Duration.ofMinutes(5))   // SDK 0.83.0: for requests a person answers
    .cancelHandler(notification -> cancelled.add(notification.sessionId()))
    .promptHandler((req, ctx) -> {
        cancelled.remove(ctx.getSessionId());
        try {
            if (req.text().contains("#slow")) {
                return slow(ctx);       // cooperative: checks for cancellation between ticks
            }
            if (req.text().contains("#stubborn")) {
                return stubborn(ctx);   // ignores session/cancel entirely
            }
            if (req.text().contains("#ask")) {
                return ask(ctx);        // asks permission and waits for the person
            }
            if (req.text().contains("#hang")) {
                Thread.sleep(Duration.ofMinutes(5).toMillis());  // never answers on its own
            }
            ctx.sendMessage("pong");
            return AcpSchema.PromptResponse.endTurn();
        }
        catch (InterruptedException e) {
            // The SDK interrupted this handler: $/cancel_request, the grace period, or
            // maxPromptDuration. It has already answered the prompt; this return is dropped.
            Thread.currentThread().interrupt();
            return new AcpSchema.PromptResponse(AcpSchema.StopReason.CANCELLED);
        }
    })
    .build();
```

`session/cancel` is a notification: the `cancelHandler` runs (here it just records the session id), but the turn is **not** over. It stays active until the cancelled prompt actually answers. A new prompt on that session sent before that happens is rejected with `-32600`.

A cooperative handler checks for cancellation itself and wraps up on its own terms:

```java
private static AcpSchema.PromptResponse slow(SyncPromptContext ctx) throws InterruptedException {
    for (int tick = 1; tick <= 10; tick++) {
        if (cancelled.remove(ctx.getSessionId())) {
            ctx.sendMessage("cancelled after tick " + (tick - 1) + "; wrapping up");
            Thread.sleep(500); // still the active turn: a prompt sent now is rejected
            return new AcpSchema.PromptResponse(AcpSchema.StopReason.CANCELLED);
        }
        ctx.sendMessage("tick " + tick);
        Thread.sleep(200);
    }
    return AcpSchema.PromptResponse.endTurn();
}
```

As of 0.80.0, the explicit `StopReason.CANCELLED` return above is good practice (it stops the loop
instead of ticking to 10 for nothing) but no longer the reason the turn ends in `cancelled`: once
`session/cancel` has been received for a prompt, the agent session sends `cancelled` regardless of
what the handler returns, or even throws, so `slow` could return `PromptResponse.endTurn()` in that
branch too and the client would still see `cancelled`.

A handler that ignores `session/cancel` entirely (`stubborn`, above) just keeps running: the SDK's grace period is what eventually ends it.

### Client: `session/cancel`

As of 0.80.0, send the prompt with a `CancellationSignal` and call `stop.cancel()` from any thread:
the client sends `session/cancel` for the prompt's session, once, and the prompt still returns the
agent's answer.

```java
CancellationSignal stop = new CancellationSignal();
CompletableFuture<PromptResponse> slow = client.prompt(prompt(sid, "#slow"), stop).toFuture();
// ...wait for a few ticks...

stop.cancel();

try {
    client.prompt(prompt(sid, "ping")).block();  // sent before the cancelled turn answered
}
catch (AcpError e) {
    // AcpErrorCodes.INVALID_REQUEST (-32600): the previous turn is still active
}

AcpSchema.PromptResponse answer = slow.get(10, TimeUnit.SECONDS);
// StopReason is an open value: compare with equals, never ==.
boolean cancelled = AcpSchema.StopReason.CANCELLED.equals(answer.stopReason());
```

### Client: `$/cancel_request`, graceful and immediate

```java
// Graceful: the SDK sends $/cancel_request when the trigger completes, but keeps waiting
// for the peer's actual answer.
Mono<Void> twoTicks = Mono.fromFuture(CompletableFuture.runAsync(() -> awaitQuietly(latch)));
try {
    client.prompt(prompt(sid, "#slow"))
            .contextWrite(RequestCancellation.cancelWhen(twoTicks))
            .block(Duration.ofSeconds(10));
}
catch (AcpError e) {
    // AcpErrorCodes.REQUEST_CANCELLED (-32800): the real answer, just a cancelled one
}

// Disposing the Mono (here via .timeout()) also sends $/cancel_request, but returns at once;
// the peer's late answer is discarded.
try {
    client.prompt(prompt(sid2, "#slow")).timeout(Duration.ofMillis(300)).block();
}
catch (RuntimeException e) {
    // the client sees a timeout locally; the agent's eventual answer is dropped
}
```

### `cancelGracePeriod` and `maxPromptDuration`

Neither exists in the protocol; this SDK adds them because the spec requires every cancelled prompt to be answered `cancelled`, and a session allows only one active turn, so a handler that never answers would leave its session busy for good.

```java
client.cancel(new AcpSchema.CancelNotification(sid)).block();
// The "stubborn" handler ignores this. After cancelGracePeriod (1s here, 60s by default),
// the SDK cancels the handler itself (interrupting a sync handler's thread) and answers
// `cancelled` on its behalf.
AcpSchema.PromptResponse answer = stubborn.get(10, TimeUnit.SECONDS);
```

```java
// "#hang" never answers. After maxPromptDuration (3s here, off by default), the SDK answers
// -32800 with data {"maxPromptDuration": "<ISO-8601>"}.
try {
    client.prompt(prompt(sid, "#hang")).block(Duration.ofSeconds(15));
}
catch (AcpError e) {
    System.out.println(e.getError().message() + "; data " + e.getData());
}
```

`Duration.ZERO` turns either off; exactly one answer is ever sent per prompt. Both are also available on `AcpAgentSupport.Builder` for annotated agents.

<Note>
**Document `cancelGracePeriod` and `maxPromptDuration` as SDK policy, not protocol behavior.** No other ACP SDK has an exact equivalent, and the spec defines neither.

Three behavior changes worth knowing if you're upgrading from 0.18.0:

- A client-side request timeout now sends `$/cancel_request`, so it actually cancels the work at a
  Java agent instead of leaving it running after the client gives up.
- **A prompt is no longer bounded by the client's `requestTimeout` at all**, since its answer comes
  only at the end of the turn, however long that takes. To put a bound back, set
  `promptTimeout(Duration)` on the client builder (none by default); it fails the call with a
  `TimeoutException` and sends `$/cancel_request`, the same as a plain `requestTimeout` used to. A
  one-off bound on a single prompt, without changing the client's configuration, still works too:
  `client.prompt(request).timeout(Duration.ofSeconds(5))`.
- **The handler no longer needs to answer `cancelled` itself.** Once `session/cancel` has been
  received for a prompt, the agent session sends `cancelled` regardless of what the handler returns
  (any stop reason) or throws (any exception, not just `InterruptedException`), keeping the handler's
  own `_meta` when it did return a response. A `try`/`catch` written solely to turn a post-cancel
  failure into `cancelled` is now redundant, not wrong.
</Note>

### Cancelling while the agent waits for permission (SDK 0.84.0)

The agent asks the user's permission and waits. If the turn is cancelled meanwhile, it ends the turn
`cancelled`:

```java
private static AcpSchema.PromptResponse ask(SyncPromptContext ctx) {
    boolean allowed = ctx.askPermission("delete the build cache");
    if (cancelled.remove(ctx.getSessionId())) {
        ctx.sendMessage("the turn was cancelled while I waited for permission; nothing deleted");
        return new AcpSchema.PromptResponse(AcpSchema.StopReason.CANCELLED);
    }
    ctx.sendMessage(allowed ? "build cache deleted" : "not allowed; nothing deleted");
    return AcpSchema.PromptResponse.endTurn();
}
```

The demo's client plays a person who hasn't decided yet: its permission handler never answers
(`Mono.never()`). The demo then calls `stop.cancel()` on the turn's `CancellationSignal`:

```java
CancellationSignal stop = new CancellationSignal();
CompletableFuture<AcpSchema.PromptResponse> asking = client.prompt(prompt(sid, "#ask"), stop).toFuture();
PERMISSION_ASKED.get().await(5, TimeUnit.SECONDS);

stop.cancel();   // session/cancel first, then the pending permission request answered cancelled
AcpSchema.PromptResponse answer = asking.get(10, TimeUnit.SECONDS);   // stop reason CANCELLED
```

From 0.84.0 the client sends `session/cancel` first and only then answers the pending permission
request `cancelled`. So the agent's cancel handler has run by the time `askPermission` returns, and the
turn ends `cancelled`. On 0.83.0 the same demo ended `end_turn`, because the answer arrived first.

`userResponseTimeout` (from 0.83.0) is how long the agent waits for a person to answer
`session/request_permission` or `elicitation/create`, while a file read, a terminal call or an
extension request still fails at `requestTimeout`. A person may take minutes; this agent allows five.

### The SDK's timeouts

All are Java SDK policy; ACP defines none.

| Side | Setting | Bounds | Default |
|---|---|---|---|
| client | `requestTimeout` | each request, except `session/prompt` | 60 s |
| client | `promptTimeout` | one whole prompt turn | none |
| client | `sessionSetupTimeout` (0.84.0) | `session/new`, `load`, `resume`, `fork`, for an agent slow to start a session, such as an agentic CLI started through `npx` ([Module 19](/docs/acp-java-sdk/tutorial/19-mcp-servers)) | `requestTimeout` |
| agent | `requestTimeout` | each request to the client | 60 s |
| agent | `userResponseTimeout` (0.83.0) | `session/request_permission` and `elicitation/create`, which a person answers | `requestTimeout` |
| agent | `cancelGracePeriod` | a handler's time to answer after `session/cancel` | 60 s |
| agent | `maxPromptDuration` | one turn, answered `-32800` | none |

## Source Code

[View on GitHub](https://github.com/markpollack/acp-java-tutorial/tree/main/module-35-cancellation-timeouts)

## Running the Example

```bash
./mvnw package -pl module-35-cancellation-timeouts -q
./mvnw exec:java -pl module-35-cancellation-timeouts
```

The demo runs all five scenarios with short timeouts (1s grace period, 3s max duration) so it finishes in a few seconds. No API key required.

## Next Module

[Module 36: Terminal Auth and Logout](/docs/acp-java-sdk/tutorial/36-terminal-auth-logout): an agent that requires sign-in, with two auth methods and a logout capability.
