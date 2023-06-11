```mermaid
classDiagram
    Router --> Signin
    Router --> Signout
    Router --> OAuthCallback
    OAuthCallback --> Database
    OAuthCallback --> GitHub
    Signin --> GitHub
    Signin --> Database
    Signout --> Database
    Router --> Database
    Router --> ChatHandler
    Router --> UserHandler
    ChatHandler--> Database
    UserHandler--> Database
    GitHub --> OAuth2Client
```