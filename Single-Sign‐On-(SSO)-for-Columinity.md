Single Sign-On (SSO) is a technology that allows users to access Columinity with their company accounts. This is more convenient and secure because companies can enforce their log-in policies and manage accounts centrally. 

## Requirements
Because Single Sign-On (SSO) requires manual configuration work on both our sides, we require a minimum scale:

- Annual enterprise plan
- A minimum of 25 teams

## Supported platforms
Verified with customers:

- OpenID Connect 1.0
- Google Workspace (OpenID Connect)
- Microsoft Entra ID

Supported, but not yet verified with customers:

- SAML 2.0
- OAuth v2
- GitHub / GitLab

## Implementation steps

1. We create an Identity Provider integration for your required integration
2. You receive a redirect URL from us
3. You create an integration on your end, using our redirect URL.
4. You provide us with a ClientID / Client Secret (in a secure manner, so not in plain-text email!)
5. We test the connection together
6. Once the tests complete, you can begin enabling SSO for existing user accounts and/or create new accounts.