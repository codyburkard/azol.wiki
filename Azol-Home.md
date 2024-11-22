# Getting Started with azol

azol stands for "Azure Offensive Library". It is a python3 library that aims to be a swiss knife for Azure and Entra ID security testing and auditing.

azol provides much of the piping that is required to write security tools for Azure and Entra. It supports the following high-level capabilities:

- Sign in using different credential types:
  - User
  - Service Principal with client secret
  - Refresh Token
  - ESTS cookie
  - Plaintext access token
- OAuth2 support: azol supports OAuth semantics for testing various OAuth flows
- Token caching: stay stealthy by avoiding consecutive logins during a security engagement.
- FOCI tokens: azol supports abuse of Family of Client ID OAuth clients
- built-in clients: azol currently includes the following clients, with built-in support for OAuth2 and refreshing tokens between these clients.
  - ArmClient: call the https://management.azure.com API 
  - GraphClient: call the https://graph.microsoft.com API
  - KeyVaultClient: call the keyvault API
  - OAuthHTTPClient: A generic Microsoft identity platform client, which other clients inherit from.

Client-specific features can be found in their respective wiki pages.

## Install

Install azol with the following command:

`pip install azol`

### Import the library

`from azol import *`

### Logging in with a user

Log in with a user via a device code OAuth flow, and print the access token to screen:

```
cred = User("user@domain.com")
arm_client = ArmClient(cred)
token = arm_client.get_current_token()
print(token)
```

### Use a cached token

Restart the python interpreter and run the following code. Notice that you are not prompted to log in again - your cached refresh token is used:

```
from azol import *
cred = User("user@domain.com")
arm_client = ArmClient(cred)
tenants=arm_client.get_tenants()
subscriptions=arm_client.get_subscriptions()
for tenant in tenants:
  print(tenant["defaultDomain"])

for sub in subscriptions:
  print(sub)
```

### Abuse the cached refresh token to get an access token for the Graph API

Abuse the refresh token by instantiating the Graph client directly from the ARM client:

```
graph_client=GraphClient.from_client(arm_client)
```
Alternatively, refresh from the arm client to a new OAuthHttpClient class:

```
graph_client=arm_client.refresh_to_new_resource(GraphClient)
```

Call the Graph API to list all users:

```
graph_client.get_all_users()
```





