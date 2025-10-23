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
  - [GraphClient](https://github.com/codyburkard/azol/wiki/Graph-Client): call the https://graph.microsoft.com API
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

### Abuse FOCI functionality

Abuse the FOCI token to refresh to the Microsoft Azure CLI Client. First, check your current token claims:

```
from pprint import pprint
token_claims=arm_client.get_token_claims()
pprint(token_claims)
```

Now, we use our cached refresh token for this client to attempt to fetch an access token for the Microsoft Azure CLI:

```
arm_client.switch_client(FOCIClients.MicrosoftAzureCLI)
arm_client.fetch_token()
token_claims=arm_client.get_token_claims()
pprint(token_claims)
```

Notice how the App ID has now changed.

### Abuse Microsoft Identity Platform to refresh across tenants

We can also use this client to refresh across tenants. From the list of tenants above, choose a tenant and run the following:

```
arm_client.switch_tenant("microsoft.com")
arm_client.fetch_token()
claims=arm_client.get_token_claims()
pprint(claims)
```
notice how the tid claim has now changed. Verify that it is the desired value with the following, replacing "microsoft.com" with the domain name you switched to:

```
tid=get_tenant_id("microsoft.com")
print(tid)
```
## Installation

```bash
pip install azol
```

---

## Usage

### Basic usage

Azol has two main objects that users must be familiar with - the *credential* object and the *client* object. Most operations are performed using a "client" object, which coordinates all authorization and authentication based on a pluggable credential.

For example, consider the following code, where we create a credential object for our User, and plug it into a Graph Client to authenticate to Microsoft Graph with our user:

```
from azol import User, GraphClient

username="demouser@demotenant.com"

credential=User(username)
graph_client=GraphClient(cred=credential)

graph_client.get("/me")
```

Try using the above code, replacing the username with one that you own. A browser will be opened to start a device code flow to log in to "Azure PowerShell" - by default, Azol spoofs the first party Azure PowerShell app when the User credential is used. This is easily configurable, but we will revisit this later.

[screenshot]

The above commands should return a python dictionary that contains the raw deserialized JSON response from the Graph API at https://graph.microsoft.com/beta/me.

[screenshot]


### Configuring the User credential

#### Setting the client

When using a user credential object, the default configuration in Azol is to use a device code oauth flow to fetch a token for Azure PowerShell. The PowerShell client is used by default because it is built into every directory as a first party app, it supports an oauth device code flow, and it is pre-consented to access many important scopes, including in ARM and Graph. However, to request a token using a different client id, initialize the user object as follows:

```
username="demouser@demotenant.com"
client_id="01234567-1234-1234-1234-123456789012"
credential=User(username, client_id=client_id)
```

This capability is particularly helpful when working with FOCI clients. The well-known FOCI clients are saved in a dataclass within Azol for ease of use, and can be accessed within the object FOCIClients. For example:

```
from azol import *

print(FOCIClients.MicrosoftAzureCLI)

# Output: 04b07795-8ddb-461a-bbee-02f9e1bf7b46


username="demouser@demotenant.com"
credential=User(username, client_id=FOCIClients.MicrosoftAzureCLI)

```

There are many other scenarios you may want to get a token for a client besides PowerShell, but these reasons wont be covered within this guide.


#### Setting username in an environment variable

For ease of use, the username can be stored in the environment variable "azol_username". If this environment variable is configured, you can skip the username argument in the User object:

```
from azol import *

credential=User()
client=GraphClient(credential)
client.get("/me")
```

#### Logging in with a Refresh Token

Sometimes you may have a refresh token that you want to plug in to azol or re-use. The user object has a refresh_token parameter that may be used to pre-load a token for a user, which will be used by any client that uses that user to fetch new access tokens.

For example:

```
from azol import *

refresh_token = "[insert token]"
username="demouser@demotenant.com"
credential=User(username, refresh_token=refresh_token)
client=GraphClient(cred=credential)

client.fetch_token()
print(client.get_current_token())

# output: eyj... etc
```

Try combining this with the client_id argument to abuse FOCI refresh tokens.

#### Azol Token Cache

Azol caches tokens by default, so you may notice that sequential logins do not require a re-login. Both refresh tokens and access tokens are cached - lifetime of the cached token depends on what type of token is collcted. This is configured in the Client object, which we will cover next.


### Configuring the Service Principal Credential

Another commonly used credential type is a Service Principal. Service Principals do not require as much configuration as User objects, because they only support the OAuth client credential grant. To access Graph with a service principal, simply initialize the service principal and plug it into a GraphClient. However, note that the Graph Client now requires a tenant parameter. See the below example:

```
from azol import *

client_id="[insert client id]"
client_secret="[insert client secret]"
tenant="demotenant.com" # OR tenant guid

credential=ServicePrincipal(client_id, client_secret)
client=GraphClient(cred=credential, tenant=tenant)
client.fetch_token()
print(client.get_current_token())

# output: eyj...etc 
```

### Configuring other credentials

Azol supports a number of other credential types. For more information on these, see the Reference section below.

### Configuring the Client object

To effectively use Azol, it is important to understand the client class type. The client class orchestrates the authentication and authorization flows, automatic token refreshing and caching, and custom operations against backends, dependent on which client is used. Client classes are the objects that perform the actual API requests. 

A Client normally has a 1:1 relationship with a Microsoft API. For example, the ArmClient only communicates with the ARM API, and the GraphClient only communicates with the Graph API. This relationship extends to OAuth resources as well when a client is an OAuth client. We will cover this in the next section.

#### Client Types

There are two categories of clients in Azol:

1. OAuth HTTP Clients
2. Custom Clients 

A significant number of APIs in the Microsoft cloud ecosystem are authenticated via Entra ID and OAuth. Azol contains a generic OAuthHTTPClient class, which provides functionality for managing oauth tokens as well as accessing a backend API. Several of the clients in azol inherit from this base class, such as ARMClient, GraphClient, and AzureDevOpsClient. However, it can be also be initialized to orchestrate authorization for any Entra resource. We will cover an example later.

In other cases where authorization is not performed using Entra OAuth tokens, a client must implement authorization itself. This is the case for clients such as the AzureDevOpsAgentClient and DataFactoryClient.

#### Configuring the Generic OAuth Client

All operations in the OAuth clients could be performed using an OAuthHTTPClient. Let's take a look at an example of how to use this client to call the Graph API:

```
from azol import *
from pprint import pprint

# Configure a user credential
username="demouser@demotenant.com"
credential=User(username)

# Configure the parameters to initialize a new client
resource="https://graph.microsoft.com"
base_url="https://graph.microsoft.com/beta"
tenant="demotenant.com"

client=OAuthHTTPClient(cred=credential, oauth_resource=resource, tenant=tenant, base_url=base_url)

# fetch a token
client.fetch_token()

# get the token that was collected
token=client.get_current_token()
print(token)

# get the current token's claims
claims=client.get_token_claims()
pprint(claims)


# output: 
eyj... etc

{
claim: claimvalue,
claim2: claimvalue,
etc
}

```

In the token claims that were printed, you will find the application to be Azure Powershell, the default app, and the aud claim should contain https://graph.microsoft.com, the oauth resource. 

Continuing this demo, call the /me graph API:

```
pprint( client.get("/me") )
```

This will print information about the current logged in user, collected from the "/me" endpoint.

Th OAuthHTTPClient is a low level but powerful client, which is useful for research and detailed testing. However, for the most part, other clients should be used when working with a common API like ARM or Graph.

Note that many of the configurable methods for Azol OAuth clients will be inherited from this client. The most useful methods and settings are covered below:

##### Setting the tenant

OAuth clients can be used to log into several different tenants. This is useful for logging in with guest users, or when using a service principal, where the tenant needs to be explicitly defined. Pass this parameter as follows:

```
client=ArmClient(cred=user_cred, tenant="guesttenant.com")
```

##### Setting the scope

When working with users and service principals, it is important to be able to specify the scopes that should be requested in tokens. If you dont specify a valid scope, the login may fail.

The scope can first be specified in teh constructor as a list of scopes:


```
scopes=["https://graph.microsoft.com/Application.ReadWrite.All"]
client=OAuthHTTPClient(cred=sp_cred, tenant="guesttenant.com", scopes=scopes)
```


##### Requesting refresh tokens

When a user credential is used, a refresh token is requested by default by sending the offline_access scope to Entra ID. 

##### Changing tenants

The tenant that is used by a client can be changed after client initialization by using the *switch_tenant( "new_tenant.com" )* method.
 When this method is run, it removes any cached token from client, and any subsequent requests are performed against the new tenant. This is helpful when working with a compromised user that belongs to several tenants.

 ```
from azol import *

tenant2="othertenant.com"

username="demouser@demotenant.com"
credential=User(username)

client=ArmClient(cred=credential)
print( tenants=client.get_tenants() )

client.switch_tenant(tenant2)
print( client.get_tenants() )
print( client.get_token_claims )
 ```

### Abusing FOCI clients

As identified by previous researchers from SecureWorks, there is a set of clients in Entra that can share refresh tokens, called the The Family of Client IDs(FOCI). If a refresh token is collected for one client, a common next step may be to attempt to exchange that refresh token for a new access token across other FOCI clients.

This is supported in several ways within azol, depending on the goal. To simply exchange a refresh token issued for one FOCI client to another, try the following(in  this case, we just use the graph API):

```
from azol import *
rt="[insert refresh token]"
new_client_id="insert desired client id"

credential=User(refresh_token=rt, client_id=new_client_id)

client=GraphClient(cred=credential)
client.fetch_token()
client.get_current_token()
```

The main abuse case for FOCI tokens is to fetch new access tokens for resources the original client was not consented to access. If the resource has a supported client in Azol, the above code can be used to directly initialize a client using a FOCI refresh token. This makes it simple to plug a FOCI refresh token into azol and run pre-made scripts using the supported azol clients. 

Alternatively, to abuse this functionality for other resources, the generic OAuthHTTPClient cant be used:

```
from azol import *
rt="[insert refresh token]"
new_client_id="insert desired FOCI client id"
new_resource="specify target oauth resource"

credential=User(refresh_token=rt, client_id=new_client_id)

client=OAuthHTTPClient(cred=credential, ouauth_resource=new_resource)
client.fetch_token()
client.get_current_token()
```


