```mermaid
classDiagram
    Router --> Index
    Router --> Signin
    Router --> Signout
    Router --> OAuthCallback
    OAuthCallback --> Database
    OAuthCallback --> GitHub
    Signin --> GitHub
    Signin --> Database
    Signout --> Database
    Router --> Database
    Router --> Chat
    Chat --> Database
```