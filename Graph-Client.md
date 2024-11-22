# Instantiating the Graph Client

The Graph Client can be used with any azol credential type that supports Graph.

Instantiate a credential, and feed it to the GraphClient class:

```
from azol import *
cred=ServicePrincipal(client_id="yourid", client_secret="yoursecret")
graph_client=GraphClient(cred=cred, tenant="yourtenant.com")
```

From here, any OAuthHTTPClient method can be called. For example:

```
graph_client.fetch_token()
token=graph_client.get_current_token()
claims=graph_client.get_token_claims()
graph_client.switch_tenant("tenant.com")
```

