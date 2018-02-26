## HTTP Security
- **HTTP Basic Auth:** - browser is able to authenticate to a web page using a username and password.
- **HTTP Digest Auth:** - password is not used directly in the digest, but rather `HA1 = MD5(username:realm:password)`.

### OAuth 2.0
*The Goal:* Give the client access to the protected resource on behalf of the resource owner.

The OAuth 2.0 authorization framework **enables a third-party application to obtain limited access to an HTTP service**, either **on behalf of a resource owner** by orchestrating an approval interaction between the resource owner and the HTTP service, or by allowing the third-party application to obtain access on its own behalf.

OAuth replaces the password-sharing antipattern with a delegation protocol that’s simultaneously more secure and more usable.

![OAuth 2 in Twitter](https://raw.githubusercontent.com/ttulka/design-principles/master/assets/oauth-in-twitter.png)

OAuth systems often follow the principle of *TOFU: Trust On First Use*. In a TOFU model, the first time a **security decision needs to be made at runtime**, and there is no existing context or configuration under which the decision can be made, the user is prompted (“Do you want this client to do what it’s asking to do?”).

- OAuth isn’t an authentication protocol, even though it can be used to build one.
- OAuth doesn’t define a mechanism for user-to-user delegation.
- OAuth doesn’t define authorization-processing mechanisms.
- OAuth doesn’t define a token format.
- OAuth 2.0 defines no cryptographic methods (unlike OAuth 1.0).

## References
- Justin Richer, Antonio Sanso: OAuth 2 in Action
- https://www.wikitechy.com/tutorials/oauth/twitter-oauth