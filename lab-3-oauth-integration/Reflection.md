# Lab 3 Reflection – OAuth Integration

## CSRF and the State Parameter

A Cross-Site Request Forgery (CSRF) attack in an OAuth flow occurs when an attacker tricks a user into unknowingly authorizing a request that the attacker controls. In a typical OAuth authorization code flow, the user is redirected from the application to the OAuth provider and then back to the application with an authorization code. If the application does not properly verify that the authorization response belongs to the original user session, an attacker can inject their own authorization response.

For example, an attacker could initiate an OAuth flow using their own account and capture the authorization code returned by the provider. They could then craft a malicious link that causes a victim’s browser to send that authorization code to the application. If the application accepts the code without validation, the victim may be logged into the attacker’s account or have their session linked incorrectly.

The `state` parameter prevents this attack by acting as a unique, unpredictable value tied to the user’s session. When the OAuth request is initiated, the application generates a random `state` value and stores it server-side. When the provider redirects the user back, the application verifies that the returned `state` matches the original value. If it does not match, the request is rejected. This ensures the authorization response was initiated by the same user session, effectively blocking CSRF attacks.

## Redirect URI Attacks

A redirect URI attack occurs when an application allows overly permissive redirect URI validation. A common mistake is allowing any path on a trusted domain rather than validating the full redirect URI exactly.

In a hypothetical scenario, an application allows `https://example.com/*` as a valid redirect URI. An attacker discovers that `https://example.com/redirect` is an open redirect endpoint that forwards users to an external site. The attacker registers an OAuth request using this URI. When the OAuth provider redirects back with the authorization code, the open redirect immediately forwards the code to the attacker’s server.

Because authorization codes are bearer credentials, the attacker can exchange the stolen code for an access token and gain unauthorized access to the user’s data. This attack works even though the domain itself is trusted, demonstrating why strict redirect URI validation is critical.

## User Experience vs. Security

Implementing third-party login significantly improves user experience by reducing friction during registration and login. Users do not need to create new passwords, and authentication feels faster and more convenient. However, this convenience introduces additional security responsibilities for the application.

One key trade-off is that OAuth shifts part of the authentication process outside the application’s direct control. While providers like Google or GitHub handle credential security, the application is still responsible for securely handling tokens, validating redirects, and preventing logic flaws. A small misconfiguration can lead to serious vulnerabilities.

Development teams must balance ease of use with strict security controls. While OAuth reduces password-related risks, it increases the importance of correct implementation. Teams must invest time in understanding OAuth flows, enforcing strict validation, and monitoring for misuse to ensure that user convenience does not come at the cost of compromised security.
