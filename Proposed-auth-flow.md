# Proposed auth flow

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

## Notes
1. Browser makes a request to a support-frontend endpoint that is wrapped in a `MaybeAuthenticatedAction`.
2. The request includes a `GU_ID_TOKEN` cookie and a `GU_ACCESS_TOKEN` cookie containing an ID and an access token respectively.  These are verified and used to create a `User` instance, which is available for subsequent processing in the requested action.
 
