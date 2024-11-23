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

## GraphClient.get(), post(), patch(), put(), delete()

If a Graph API method is not directly supported by azol, the .get, .post, .put, .patch and .delete methods can be used to directly interact with the API.

***

# GraphClient Methods

## GraphClient.get_directory_role_definitions()

Get all directory role definitions.

### Parameters
None

### Returns
`list[dict]` role definitions

### Usage
```
>>> from azol import *
>>> user=User("user@company.com")
>>> graph_client=GraphClient(cred=user, tenant="company.com")
>>> role_definitions = graph_client.get_directory_role_definitions()
>>> role_definitions 
[{'displayName': 'Global Administrator', 'id': '62e90394-69f5-4237-9190-012177145e10', 'isBuiltIn': True, 'inheritsPermissionsFrom@odata.context': "https://graph.microsoft.com/beta/$metadata#roleManagement/directory/roleDefinitions('62e90394-69f5-4237-9190-012177145e10')/inheritsPermissionsFrom", 'inheritsPermissionsFrom': [{'id': '88d8e3e3-8f55-4a1e-953a-9b9898b8876b'}]},
...]
```

## GraphClient.get_access_catalogs_roles(*catalogId*)

Get all the roles assigned to a specific access catalog

### Parameters

 - catalogId: The ID of the catalog. Each catalog in Entra has its own unique ID

### Returns
`list[dict]` Role assignments for the catalog

### Usage
```
>>> from azol import *
>>> user=User("user@company.com")
>>> graph_client=GraphClient(cred=user, tenant="company.com")
>>> graph_client.get_access_catalogs_roles("00000000-0000-0000-0000-000000000000")

```

## GraphClient.create_package_policy(*policy*)
Create policy for Entitlement Management Package

### Parameters
 - policy: a dict containing the entitlement management policy

### Returns
`dict` Entitlement Management Policy that was created

### Usage
```
>>> from azol import *
>>> user=User("user@company.com")
>>> graph_client=GraphClient(cred=user, tenant="company.com")
>>> graph_client.create_package_policy(policyObject)
```

## GraphClient.create_entitlement_management_package(*package*)
Create Entitlement Management Pacakge

### Parameters
 - package: dictionary containing the entitlement management package definition

### Returns
`dict` A dictionary describing the entitlement management package

### Usage
```
>>> from azol import *
>>> user=User("user@company.com")
>>> graph_client=GraphClient(cred=user, tenant="company.com")
>>> graph_client.create_entitlement_management_package(package)
```

## GraphClient.create_entitlement_management_catalog(*catalog*)
Create Entitlement Management Catalog

### Parameters
 - catalog: A dictionary containing the Entitlement Management catalog definition

### Returns
`list[dict]` A list of dictionaries containing the entitlement management catalog.

### Usage
```
>>> from azol import *
>>> user=User("user@company.com")
>>> graph_client=GraphClient(cred=user, tenant="company.com")
>>> graph_client.create_entitlement_management_catalog(catalog)
```

## GraphClient.get_access_packages()

Get Entitlement Management Access Packages.

### Parameters
None

### Returns

`list[dict]` Access Packages from Entitlement Management

### Usage
```
>>> from azol import *
>>> user=User("user@company.com")
>>> graph_client=GraphClient(cred=user, tenant="company.com")
>>> graph_client.get_access_packages()
```

## GraphClient.get_entitlement_management_catalogs()
Get Entitlement Management Catalogs.

### Parameters
None

### Returns
`list[dict]` Entitlement Management Catalogs

### Usage
```
>>> from azol import *
>>> user=User("user@company.com")
>>> graph_client=GraphClient(cred=user, tenant="company.com")
>>> graph_client.get_entitlement_management_catalogs()
```

## GraphClient.get_current_pim_eligibility()
Get pim eligibility of the current principal.

### Parameters
None

### Returns
`list[dict]` PIM eligibility of the current principal

### Usage
```
>>> from azol import *
>>> user=User("user@company.com")
>>> graph_client=GraphClient(cred=user, tenant="company.com")
>>> graph_client.get_current_pim_eligibility()
```


## GraphClient.get_current_pim_activations()
Get pim activations of the current principal.

### Parameters
None

### Returns
`list[dict]` PIM Activations of the current principal

### Usage
```
>>> from azol import *
>>> user=User("user@company.com")
>>> graph_client=GraphClient(cred=user, tenant="company.com")
>>> graph_client.get_current_pim_activations()
```


## GraphClient.get_active_pim_assignments()
Get all active PIM sessions.

### Parameters
None

### Returns
`list[dict]` Current active PIM Assignments in the directory

### Usage
```
>>> from azol import *
>>> user=User("user@company.com")
>>> graph_client=GraphClient(cred=user, tenant="company.com")
>>> graph_client.get_active_pim_assignments()
```


## GraphClient.get_eligible_pim_assignments()
Get all eligible PIM assignments.

### Parameters
None

### Returns
`list[dict]` All Eligible PIM Assignments in the directory

### Usage
```
>>> from azol import *
>>> user=User("user@company.com")
>>> graph_client=GraphClient(cred=user, tenant="company.com")
>>> graph_client.get_eligible_pim_assignments()
```

## GraphClient.get_transitive_group_memberships(*group_id*)
Get transitive group memberships of a specific group.

### Parameters
 - group_id: The object ID of the group in Entra

### Returns
`list[dict]` members of the group

### Usage
```
>>> from azol import *
>>> user=User("user@company.com")
>>> graph_client=GraphClient(cred=user, tenant="company.com")
>>> graph_client.get_transitive_group_memberships("00000000-0000-0000-0000-000000000000")
```

## GraphClient.get_all_users(*select=[]*)
Get all users in the directory.

### Parameters
 - select: list[str] the JSON properties that should be returned. Uses an odata query.
           By default, will only return the id and displayName of each user.
           if None, return the entire user objects

### Returns
`list[dict]` users

### Usage
```
>>> from azol import *
>>> user=User("user@company.com")
>>> graph_client=GraphClient(cred=user, tenant="company.com")
>>> graph_client.get_all_users()
```

## GraphClient.get_all_service_principals(*select=[]*)
Get all Service Principal objects in the directory.

### Parameters
 - select: list[str] the JSON properties that should be returned. Uses an odata query.
           By default, will only return the id and displayName of each service principal.
           if None, return the entire object

### Returns
`list[dict]` Entra Service Principals

### Usage
```
>>> from azol import *
>>> user=User("user@company.com")
>>> graph_client=GraphClient(cred=user, tenant="company.com")
>>> graph_client.get_all_service_principals(["id", "displayName", "appId"])
```

## GraphClient.get_all_applications(*select=[]*)
Get all application objects in the directory.

### Parameters
 - select: list[str] the JSON properties that should be returned. Uses an odata query.
           By default, will only return the id and displayName of each application.
           if None, return the entire object

### Returns
`list[dict]` Entra Application Objects

### Usage
```
>>> from azol import *
>>> user=User("user@company.com")
>>> graph_client=GraphClient(cred=user, tenant="company.com")
>>> graph_client.get_all_applications()
```

## GraphClient.get_directory_role_assignments(*object=None*)
Get all Entra ID role assignments in the directory, ignoring assignments through PIM

### Parameters
 - object: Search for role assignments on a single Entra Object ID. Uses odata filter

### Returns
`list[dict]` Entra Role Assignments

### Usage
```
>>> from azol import *
>>> user=User("user@company.com")
>>> graph_client=GraphClient(cred=user, tenant="company.com")
>>> graph_client.get_directory_role_assignments()
```

