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
3. The action makes calls out to APIs using the access token provided in the cookie. 
4. The response to the request uses the claims in the ID token to populate user-specific fields.
5. The request is redirected through a [silent auth code with PKCE flow](https://auth0.com/docs/authenticate/login/configure-silent-authentication).  This responds with ID and access tokens if the user is signed in to the auth server.
6. Same as (3).
7. Same as (4).
8. As the user isn't signed in, no calls to APIs will be possible and the response to the request will have no access to ID claims.  Nevertheless, the response will still succeed.


