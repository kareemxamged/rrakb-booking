# From a question to a request

```mermaid
sequenceDiagram
  participant T as Team
  participant D as Database
  participant F as Public form
  participant G as Guest
  T->>D: Adds a question
  G->>F: Opens the page
  F->>D: Which questions are on now?
  D-->>F: The saved list, in order
  F-->>G: Draws the form
  G->>F: Sends the answers
  F->>D: Checks them, then sends a new request
  T->>D: Opens the list
  T->>G: Answers on WhatsApp
```

## Folders

| Part | What it holds |
|---|---|
| Public page | The form and the client's links |
| Team screen | Requests, statuses, export and import, the form editor |
| Server actions | Saving requests, fields, lists and links |
