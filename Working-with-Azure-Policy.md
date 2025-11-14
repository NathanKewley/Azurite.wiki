This needs to be covered a lot better. Its not in the main README.md either.

Policy is a bit different since you can target subscription scope. It does not really fit into the general folder structure that Azurite uses. 

Prob need a bit more thought around this.

Bicep exmaple:

```
targetScope = 'subscription'

param policyDisplayName string
param policyAssignmentName string
param enforcementMode string
param allowedLocations array

resource assignment 'Microsoft.Authorization/policyAssignments@2019-09-01' = {
    name: policyAssignmentName
    scope: subscription()
    properties: {
        displayName: policyDisplayName
        policyDefinitionId: '/providers/Microsoft.Authorization/policyDefinitions/e56962a6-4747-49cd-b67b-bf8b01975c4c'
        enforcementMode: enforcementMode
        parameters: {
            listOfAllowedLocations: {
                value: allowedLocations
            }
        }
    }
}

output assignmentId string = assignment.id

```

Config Example:

```
---
bicep_path: policy/assignAllowedLocations.bicep
scope: subscription

params:
  policyDisplayName: allowed-locations
  policyAssignmentName: allowed_locations
  enforcementMode: Default
  allowedLocations: "['australiaeast','australiasoutheast']"

```