## HTTP Security
- **HTTP Basic Auth:** - browser is able to authenticate to a web page using a username and password.
- **HTTP Digest Auth:** - password is not used directly in the digest, but rather `HA1 = MD5(username:realm:password)`.

### OAuth 2.0
*The Goal:* Give the client access to the protected resource on behalf of the resource owner.

The OAuth 2.0 authorization framework **enables a third-party application to obtain limited access to an HTTP service**, either **on behalf of a resource owner** by orchestrating an approval interaction between the resource owner and the HTTP service, or by allowing the third-party application to obtain access on its own behalf.

OAuth replaces the password-sharing antipattern with a delegation protocol that’s simultaneously more secure and more usable.

![OAuth 2 in Twitter](https://raw.githubusercontent.com/ttulka/design-principles/master/assets/oauth-in-twitter.png)

OAuth systems often follow the principle of *TOFU: Trust On First Use*. In a TOFU model, the first time a **security decision needs to be made at runtime**, and there is no existing context or configuration under which the decision can be made, the user is prompted (“Do you want this client to do what it’s asking to do?”).

Components use direct (**back channel**) and indirect (**front channel**) HTTP to communicate with each other.

- OAuth isn’t an authentication protocol, even though it can be used to build one.
- OAuth doesn’t define a mechanism for user-to-user delegation.
- OAuth doesn’t define authorization-processing mechanisms.
- OAuth doesn’t define a token format.
- OAuth 2.0 defines no cryptographic methods (unlike OAuth 1.0).

**OAuth Access Token** - artifact issued by the authorization server to a client that indicates the rights that the client has been delegated.
- OAuth tokens are opaque to the client, which means that the client has no need (and often no ability) to look at the token itself.
- The client’s job is to carry the token, requesting it from the authorization server and presenting it to the protected resource.
- The authorization server’s job is to issue the token, and the protected resource’s job is to validate the token.

**OAuth Scope** - representation of a set of rights at a protected resource.
- Scopes are defined by the protected resource, based on the API that it’s offering.
- *Example:* `read-photo` scope, `read-metadata` scope.

**OAuth Refresh Token** - used by the client to request new access tokens without involving the resource owner.
- The refresh token is never sent to the protected resource.
- Access token could stop working for a client at any point => need of a refresh token.
- Refresh tokens also give the client the ability to down-scope its access (this lets a smart client follow the security principle of least privilege).

**OAuth Authorization Grant** - method for getting a token (the entire OAuth process) - the flow of the OAuth protocol.

### OpenID Connect
OAuth is designed only for authorization. OpenID Connect is a thin layer on the top of OAuth that add login session and profile information about who the user is (identity). 

With OpenID Connect the client receives both the access token and additionally an ID token (JWT). 
- Information in JWT are called claims. 
- The client can request additional identity information from the authorization server, such as user's e-mail address.

Do **not** use ID tokens to gain access to an API. Each token contains information for the intended audience (which is usually the recipient). According to the OpenID Connect specification, the audience of the ID token (indicated by the aud claim) must be the client ID of the application making the authentication request. If this is not the case, you should not trust the token.

**Access tokens** (which aren't always JWTs) are used to inform an API that the *bearer* of the token has been authorized to access the API and perform a predetermined set of actions (specified by the scopes granted).
- Access tokens must **never** be used for authentication. 

## References
- Justin Richer, Antonio Sanso: OAuth 2 in Action
- [Security Cheatsheets](https://cheatsheetseries.owasp.org)
- [Twitter OAuth](https://www.wikitechy.com/tutorials/oauth/twitter-oauth)
- [Java security best practices](https://snyk.io/blog/10-java-security-best-practices/)
- [10 ways to secure Spring boot](https://developer.okta.com/blog/2018/07/30/10-ways-to-secure-spring-boot)
- [Cryptography in Java](https://www.youtube.com/watch?v=SEKsvHYZz8s)
- [OAuth 2.0 Patterns with Spring Cloud](https://developer.okta.com/blog/2020/08/14/spring-gateway-patterns)
- [JWTs Suck as Session Tokens](https://developer.okta.com/blog/2017/08/17/why-jwts-suck-as-session-tokens)
- [Mutual TLS Authentication (mTLS) De-Mystified](https://codeburst.io/mutual-tls-authentication-mtls-de-mystified-11fa2a52e9cf)