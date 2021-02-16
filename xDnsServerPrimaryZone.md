# xDnsServerPrimaryZone

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | String | Name of the DNS Server primary zone | |
| **ZoneFile** | Write | String | Name of the DNS Server primary zone file. If not specified, defaults to 'ZoneName.dns'. | |
| **DynamicUpdate** | Write | String | Primary zone dynamic DNS update option. Defaults to `'None'`. | `None`, `NonSecureAndSecure` |
| **Ensure** | Write | String | Whether the DNS zone should be present or absent | `Present`, `Absent` |

## Description

The xDnsServerPrimaryZone DSC resource manages a standalone file-backed Primary zone on a given Domain Name System (DNS) server.

## Examples

### Example 1


```powershell
Configuration xDnsServerPrimaryZone_config
{
    Import-DscResource -ModuleName 'xDnsServer'

    Node localhost
    {
        xDnsServerPrimaryZone 'AddPrimaryZone'
        {
            Ensure        = 'Present'
            Name          = 'demo.contoso.com'
            ZoneFile      = 'demo.contoso.com.dns'
            DynamicUpdate = 'NonSecureAndSecure'
        }
    }
}
```

