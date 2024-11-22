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

# How the GraphClient works

The azol GraphClient is a lightweight layover of the Graph API. Many of the methods supported by the client just call the Graph API and return the raw results as a python dictionary.

In general, most methods return dictionaries or lists of dictionaries. These dictionaries contain the plain contents of the deserialized JSON object returned by Graph.

In some cases, the Graph odata APIs are used to filter out the data or expand the data to include a limit amount of additional information. This speeds of enumeration efforts significantly.

## Paging

Often, the Graph API pages responses. azol automatically pages the results of GraphAPI requests. This happens invisibly

## GraphClient.get(), GraphClient.Post

If a graph api method is not directly supported by azol, the .get, .post, .put, .patch and .delete methods can be used to directly interact with the API

