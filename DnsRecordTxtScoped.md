## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **DescriptiveText** | Key | System.String | Specifies additional text to describe a resource record on a DNS server. It is limited to 254 characters per line. | |
| **Name** | Key | System.String | Specifies the name of a DNS server resource record object. | |
| **ZoneName** | Key | System.String | Specifies the name of a DNS zone. (Key Parameter) | |
| **ZoneScope** | Key | System.String | Specifies the name of a zone scope. (Key Parameter) | |
| **DnsServer** | Write | System.String | The host name of the Domain Name System (DNS) server, or use 'localhost' for the current node. Defaults to `'localhost'`. | |
| **Ensure** | Write | Ensure | Whether the host record should be present or removed. | `Present`, `Absent` |
| **TimeToLive** | Write | System.String | Specifies the TimeToLive value of the SRV record. Value must be in valid TimeSpan string format (i.e.: Days.Hours:Minutes:Seconds.Miliseconds or 30.23:59:59.999). | |

## Description

The DnsRecordTxtScoped DSC resource manages TXT DNS records against a specific zone and zone scope on a Domain Name System (DNS) server.

## Examples

### Example 1

This configuration will ensure a DNS TXT scoped record exists when only the mandatory properties are specified.

```powershell
Configuration DnsRecordTxtScoped_Mandatory_config
{
    Import-DscResource -ModuleName 'DnsServerDsc'

    Node localhost
    {
        DnsRecordTxtScoped 'TestRecord'
        {
            ZoneName        = 'contoso.com'
            ZoneScope       = 'external'
            Name            = 'test'
            DescriptiveText = 'Example text for test.contoso.com TXT record.'
            Ensure          = 'Present'
        }
    }
}
```

### Example 2

This configuration will ensure a DNS TXT scoped record exists when all properties are specified.

Example presents creation of multiline DNS TXT scoped record with DKIM.

```powershell
Configuration DnsRecordTxtScoped_Full_config
{
    Import-DscResource -ModuleName 'DnsServerDsc'

    Node localhost
    {
        DnsRecordTxtScoped 'TestRecord Multiline Full'
        {
            ZoneName        = 'contoso.com'
            ZoneScope       = 'external'
            Name            = 'sea2048._domainkey'
            DescriptiveText = 'Example text for test.contoso.com TXT record.'
            TimeToLive      = '01:00:00'
            DnsServer       = 'localhost'
            Ensure          = 'Present'
        }
    }
}
```

### Example 3

This configuration will ensure a DNS TXT record does not exist when mandatory properties are specified.

Note that not all mandatory properties are necessarily key properties. Non-key property values will be ignored when determining whether the record is to be removed.

```powershell
Configuration DnsRecordTxtScoped_Remove_config
{
    Import-DscResource -ModuleName 'DnsServerDsc'

    Node localhost
    {
        DnsRecordTxtScoped 'TestRecord'
        {
            ZoneName        = 'contoso.com'
            ZoneScope       = 'external'
            Name            = 'test'
            DescriptiveText = 'Example text for test.contoso.com TXT record.'
            Ensure          = 'Absent'
        }
    }
}
```


