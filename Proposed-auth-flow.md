```mermaid
sequenceDiagram
  autonumber
  Participant B as Browser
  Participant A as Maybe authenticated action
  Participant O as Auth server
  Participant API
  B->>A: Request
  alt token cookies present
    A->>A: Find auth tokens
    A->>API: Use access token
    A->>B: Use ID token
  else
    A->>O: Silent authentication
    alt User signed in
      A->>API: Use access token
      A->>B: Use ID token
    else
      A->>B: Without ID
    end
  end
```
