# Calculator Task Agent Instructions

## Goal

Create a simple Python calculator with exactly two operations: multiplication and division.

Work only inside `calculator_demo/`. Do not modify the AI Context Manager backend or its root `agents.md`.

## User Prompt to Preserve

The original user prompt for this task is:

> Create a simple Python calculator with only multiply and divide.

Keep this prompt verbatim in the context message sent to the Context Manager.

## Implementation Requirements

Create `calculator.py` with these public functions:

```python
def multiply(left: float, right: float) -> float:
    ...


def divide(left: float, right: float) -> float:
    ...
```

- Implement only multiplication and division.
- Division by zero must raise `ZeroDivisionError` with a clear message.
- Keep the code small and use only the Python standard library.
- Run a short verification for positive, negative, and decimal inputs, plus division by zero.
- Do not report a check as successful unless you ran it.

## Handoff to the Context Manager

After implementation and verification, write a concise factual agent output. Include the original prompt and the actual output in the message sent to the backend:

```text
Original user prompt:
Create a simple Python calculator with only multiply and divide.

Agent output:
<describe the files changed, the two operations implemented, and verification actually run>
```

Save that complete message as `calculator_demo/context-message.txt`. Do not include private reasoning, credentials, or the entire conversation.

The backend accepts a JSON object containing one string field named `context`. Encode the message as JSON with Python's standard library, then send it with `curl`:

```powershell
$baseUrl = $env:CONTEXT_MANAGER_URL
if (-not $baseUrl) { $baseUrl = "http://127.0.0.1:8000" }

$payload = & python -c 'import json,sys; print(json.dumps({"context": open(sys.argv[1], encoding="utf-8").read()}))' "calculator_demo/context-message.txt"
[System.IO.File]::WriteAllText(
    "calculator_demo/context-payload.json",
    $payload,
    [System.Text.UTF8Encoding]::new($false)
)

curl.exe --fail-with-body --silent --show-error `
    --request POST "$baseUrl/tasks" `
    --header "Content-Type: application/json" `
    --data-binary "@calculator_demo/context-payload.json"
```

The server returns a `cID`. Confirm the response is successful and report the `cID` to the user. Do not claim synchronization succeeded without receiving the successful HTTP response.
