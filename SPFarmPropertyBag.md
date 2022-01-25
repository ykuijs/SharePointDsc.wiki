# SPFarmPropertyBag

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Key** | Key | String | The key of the SPFarm property bag | |
| **Value** | Write | String | Value of the SPfarm property bag | |
| **Ensure** | Write | String | Set to present to ensure the SPfarm property exists, or absent to ensure it is removed | `Present`, `Absent` |

## Description

**Type:** Distributed
**Requires CredSSP:** No

This resource is used to work with SharePoint Property Bags at the farm level.
The account that runs this resource must be a farm administrator.

The default value for the Ensure parameter is Present. When not specifying this
parameter, the property bag is configured.

## Examples

### Example 1


This example shows how add property bag in the current farm.


```powershell
Configuration Example
{
    param
    (
        [Parameter(Mandatory = $true)]
        [PSCredential]
        $SetupAccount
    )

    Import-DscResource -ModuleName SharePointDsc

    node localhost
    {
        SPFarmPropertyBag APPLICATION_APPCodeProperty
        {
            PsDscRunAsCredential = $SetupAccount
            Key = "FARM_TYPE"
            Value = "SearchFarm"
            Ensure = "Present"
        }
    }
}
```

### Example 2


This example shows how remove property bag in the current farm.


```powershell
Configuration Example
{
    param
    (
        [Parameter(Mandatory = $true)]
        [PSCredential]
        $SetupAccount
    )

    Import-DscResource -ModuleName SharePointDsc

    node localhost
    {
        SPFarmPropertyBag APPLICATION_APPCodeProperty
        {
            PsDscRunAsCredential = $SetupAccount
            Key = "KeyToRemove"
            Ensure = "Absent"
        }
    }
}
```

