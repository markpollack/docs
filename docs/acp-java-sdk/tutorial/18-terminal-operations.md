# Module 18: Terminal Operations

Execute shell commands on the client through the terminal API.

## What You'll Learn

- The four-step terminal lifecycle: create, wait, output, release, plus `kill` to end a command early
- Implementing terminal handlers on the client, all five: advertising `terminal` needs every one
- Using the terminal API from the agent side

## The Code

### Client: Implement terminal handlers

```java
// As of 0.80.0, the client advertises the terminal capability once all five handlers below are
// registered (create, output, wait for exit, kill, release); with only some of them it logs a
// warning naming the missing ones and advertises no terminal, with no clientCapabilities(..) call
// needed either way.
AcpSyncClient client = AcpClient.sync(transport)
    .createTerminalHandler(req -> {
        String terminalId = UUID.randomUUID().toString();
        try {
            List<String> cmd = new ArrayList<>();
            cmd.add(req.command());
            if (req.args() != null) cmd.addAll(req.args());

            Process process = new ProcessBuilder(cmd)
                .redirectErrorStream(true)
                .start();

            // Drain the output as it arrives, so terminal/output can return what the command
            // has printed so far
            StringBuilder output = new StringBuilder();
            Thread outputReader = new Thread(() -> { /* append each line to output */ });
            terminals.put(terminalId, new TerminalState(process, outputReader, output, null));
            outputReader.start();
            return new CreateTerminalResponse(terminalId);
        } catch (Exception e) {
            throw new RuntimeException("Failed to create terminal: " + e.getMessage());
        }
    })
    .waitForTerminalExitHandler(req -> {
        TerminalState state = terminals.get(req.terminalId());
        try {
            int exitCode = state.process().waitFor();
            // Wait for the reader to drain the last of the output
            state.outputReader().join();
            return new WaitForTerminalExitResponse(exitCode, null);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            return new WaitForTerminalExitResponse(-1, null);
        }
    })
    .terminalOutputHandler(req -> {
        // Drained live by the reader thread as the process writes, not read only at the end,
        // so a terminal/output call mid-run sees everything printed so far
        return new TerminalOutputResponse(terminals.get(req.terminalId()).outputSoFar(), false, null);
    })
    .killTerminalHandler(req -> {
        // Ends a still-running command early; the terminal stays valid, so its output can
        // still be read and the agent releases it afterwards, same as a terminal that exited
        terminals.get(req.terminalId()).process().destroyForcibly();
        return new KillTerminalCommandResponse();
    })
    .releaseTerminalHandler(req -> {
        Process process = terminals.remove(req.terminalId()).process();
        process.destroyForcibly();
        return new ReleaseTerminalResponse();
    })
    .build();

client.initialize();
```

<Note>
`initialize(InitializeRequest)` is removed as of 0.80.0: capabilities come from the client builder,
either derived from registered handlers (as here) or set explicitly with `clientCapabilities(..)`.
See the [0.80.0 migration guide](/docs/acp-java-sdk/migration-0.80).
</Note>

<Note>
Advertising `terminal` needs all five handlers registered; with only some of them, the client logs a
warning naming the missing ones and advertises no terminal at all, rather than a partial one.
`createTerminalHandler` starts a background thread that drains the process's output as it arrives, so
`terminalOutputHandler` can answer with everything printed so far even while the command is still
running; `waitForTerminalExitHandler` joins that thread before answering, so a `terminal/output` call
right after exit still sees the command's last lines.
</Note>

### Agent: Use terminal API

```java
.promptHandler((req, context) -> {
    // Check capability first
    if (!context.getClientCapabilities().supportsTerminal()) {
        context.sendMessage("Terminal not supported");
        return PromptResponse.endTurn();
    }

    // Extract the command to run (format: "run <command>")
    String text = req.text();
    if (!text.startsWith("run ")) {
        context.sendMessage("Usage: 'run <command>' to execute a shell command");
        return PromptResponse.endTurn();
    }
    String command = text.substring(4);

    String terminalId = null;
    try {
        // Step 1: Create terminal
        var createResp = context.client().createTerminal(
            new CreateTerminalRequest(
                context.getSessionId(),
                "sh", List.of("-c", command),
                null, null, null));
        terminalId = createResp.terminalId();

        // Step 2: Wait for exit
        var exitResp = context.client().waitForTerminalExit(
            new WaitForTerminalExitRequest(context.getSessionId(), terminalId));

        // Step 3: Get output
        var outputResp = context.client().getTerminalOutput(
            new TerminalOutputRequest(context.getSessionId(), terminalId));

        context.sendMessage("Exit code: " + exitResp.exitCode() +
            "\nOutput:\n" + outputResp.output());
    } finally {
        // Step 4: Always release
        if (terminalId != null) {
            context.client().releaseTerminal(
                new ReleaseTerminalRequest(context.getSessionId(), terminalId));
        }
    }
    return PromptResponse.endTurn();
})
```

## Terminal Lifecycle

| Step | Agent calls | Client handles | Purpose |
|------|-------------|----------------|---------|
| 1 | `client().createTerminal()` | `createTerminalHandler` | Spawn process |
| 2 | `client().waitForTerminalExit()` | `waitForTerminalExitHandler` | Block until done |
| 3 | `client().getTerminalOutput()` | `terminalOutputHandler` | Read stdout/stderr |
| 4 | `client().releaseTerminal()` | `releaseTerminalHandler` | Clean up resources |

`client().killTerminal()` / `killTerminalHandler` ends a still-running command early, outside this four-step
sequence: the terminal stays valid afterward, so its output can still be read and it's released the
same as any other terminal. All five handlers are required to advertise `terminal` at all, not only
the four in the table above.

The agent requests command execution, but the client controls what actually runs. This keeps command execution under the user's control — the client decides whether to allow, sandbox, or deny terminal requests.

<Note>
The SDK also provides `context.execute()` as a convenience method that combines all four steps.
</Note>

## Source Code

[View on GitHub](https://github.com/markpollack/acp-java-tutorial/tree/main/module-18-terminal-operations)

## Running the Example

```bash
./mvnw package -pl module-18-terminal-operations -q
./mvnw exec:java -pl module-18-terminal-operations
```

## Next Module

[Module 19: MCP Servers](/docs/acp-java-sdk/tutorial/19-mcp-servers) — pass MCP server configurations to agents.
