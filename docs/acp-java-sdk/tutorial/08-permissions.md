# Module 08: Permissions

Handle permission requests from agents on the client side.

## What You'll Learn

- Registering a `requestPermissionHandler`
- `PermissionOption` and `PermissionOptionKind` types
- Permission outcomes: selected vs cancelled

## The Code

When an agent wants to perform a sensitive operation (like writing a file or running a command), it can ask the client for permission first. The client registers a `requestPermissionHandler` that receives the request details and a list of options (allow once, allow always, reject). Your handler decides which option to select — typically by showing a dialog to the user:

```java
var scanner = new Scanner(System.in);
AcpSyncClient client = AcpClient.sync(transport)
    .requestTimeout(Duration.ofMinutes(2))  // the user needs time to respond
    .requestPermissionHandler(req -> {
        if (req.toolCall() != null) {
            System.out.println("Tool: " + req.toolCall().title());
            System.out.println("Kind: " + req.toolCall().kind());
        }
        List<PermissionOption> options = req.options();
        for (int i = 0; i < options.size(); i++) {
            PermissionOption opt = options.get(i);
            System.out.printf("  [%d] %s (%s) - %s%n", i + 1, opt.name(), opt.optionId(), opt.kind());
        }
        System.out.println("  [0] Cancel");

        // Read the user's choice; 0 or invalid input cancels
        try {
            int choice = Integer.parseInt(scanner.nextLine().trim());
            if (choice >= 1 && choice <= options.size()) {
                return new RequestPermissionResponse(
                    new PermissionSelected(options.get(choice - 1).optionId()));
            }
        }
        catch (NumberFormatException e) {
            // invalid input
        }
        return new RequestPermissionResponse(new PermissionCancelled());
    })
    .readTextFileHandler(req -> /* file handler */)
    .writeTextFileHandler(req -> /* file handler */)
    .build();
```

## Permission Option Kinds

| Kind | Description |
|------|-------------|
| `ALLOW_ONCE` | Allow this specific operation |
| `ALLOW_ALWAYS` | Allow all similar operations |
| `REJECT_ONCE` | Deny this specific operation |
| `REJECT_ALWAYS` | Deny all similar operations |

The agent sends a `RequestPermissionRequest` containing the tool call details and a list of options. The client presents choices to the user and returns the selected option ID. This completes the bidirectional request flow (with Module 07 for files).

## Source Code

[View on GitHub](https://github.com/markpollack/acp-java-tutorial/tree/main/module-08-permissions)

## Running the Example

Requires the Grok CLI on your `PATH`, signed in once with `grok login`. The module launches it as `grok agent stdio`; no API key is needed.

The prompt asks Grok to create `hello.txt`. In Grok's default (ask) mode it sends `session/request_permission` before the write, and the client prints the options and reads your choice. Grok also reads Claude Code's settings: if `~/.claude/settings.json` sets `"defaultMode"` to `"auto"` or `"acceptEdits"`, Grok writes the file without asking, and no permission request appears.

```bash
./mvnw exec:java -pl module-08-permissions
```

## Next Module

[Module 09: Session Resume](/docs/acp-java-sdk/tutorial/09-session-resume) — load and resume existing sessions.
