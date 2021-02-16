# xDnsServerDiagnostics

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | String | Key for the resource.  It doesn't matter what it is as long as it's unique within the configuration. | |
| **Answers** | Write | Boolean | Specifies whether to enable the logging of DNS responses. | |
| **EnableLogFileRollover** | Write | Boolean | Specifies whether to enable log file rollover. | |
| **EnableLoggingForLocalLookupEvent** | Write | Boolean | Specifies whether the DNS server logs local lookup events. | |
| **EnableLoggingForPluginDllEvent** | Write | Boolean | Specifies whether the DNS server logs dynamic link library (DLL) plug-in events. | |
| **EnableLoggingForRecursiveLookupEvent** | Write | Boolean | Specifies whether the DNS server logs recursive lookup events. | |
| **EnableLoggingForRemoteServerEvent** | Write | Boolean | Specifies whether the DNS server logs remote server events. | |
| **EnableLoggingForServerStartStopEvent** | Write | Boolean | Specifies whether the DNS server logs server start and stop events. | |
| **EnableLoggingForTombstoneEvent** | Write | Boolean | Specifies whether the DNS server logs tombstone events. | |
| **EnableLoggingForZoneDataWriteEvent** | Write | Boolean | Specifies whether the DNS server logs zone data write events. | |
| **EnableLoggingForZoneLoadingEvent** | Write | Boolean | Specifies whether the DNS server logs zone load events. | |
| **EnableLoggingToFile** | Write | Boolean | Specifies whether the DNS server logs logging-to-file. | |
| **EventLogLevel** | Write | UInt32 | Specifies an event log level. Valid values are Warning, Error, and None. | |
| **FilterIPAddressList** | Write | StringArray[] | Specifies an array of IP addresses to filter. When you enable logging, traffic to and from these IP addresses is logged. If you do not specify any IP addresses, traffic to and from all IP addresses is logged. | |
| **FullPackets** | Write | Boolean | Specifies whether the DNS server logs full packets. | |
| **LogFilePath** | Write | String | Specifies a log file path. | |
| **MaxMBFileSize** | Write | UInt32 | Specifies the maximum size of the log file. This parameter is relevant if you set **EnableLogFileRollover** and **EnableLoggingToFile** to `$true`. | |
| **Notifications** | Write | Boolean | Specifies whether the DNS server logs notifications. | |
| **Queries** | Write | Boolean | Specifies whether the DNS server allows query packet exchanges to pass through the content filter, such as the **FilterIPAddressList** parameter. | |
| **QuestionTransactions** | Write | Boolean | Specifies whether the DNS server logs queries. | |
| **ReceivePackets** | Write | Boolean | Specifies whether the DNS server logs receive packets. | |
| **SaveLogsToPersistentStorage** | Write | Boolean | Specifies whether the DNS server saves logs to persistent storage. | |
| **SendPackets** | Write | Boolean | Specifies whether the DNS server logs send packets. | |
| **TcpPackets** | Write | Boolean | Specifies whether the DNS server logs TCP packets. | |
| **UdpPackets** | Write | Boolean | Specifies whether the DNS server logs UDP packets. | |
| **UnmatchedResponse** | Write | Boolean | Specifies whether the DNS server logs unmatched responses. | |
| **Update** | Write | Boolean | Specifies whether the DNS server logs updates. | |
| **UseSystemEventLog** | Write | Boolean | Specifies whether the DNS server uses the system event log for logging. | |
| **WriteThrough** | Write | Boolean | Specifies whether the DNS server logs write-throughs. | |

## Description

The xDnsServerDiagnostics DSC resource manages the debugging and logging paramters on a Domain Name System (DNS) server.

## Examples

### Example 1


```powershell
Configuration xDnsServerDiagnostics_config
{
    Import-DscResource -ModuleName 'xDnsServer'

    Node localhost
    {
        xDnsServerDiagnostics 'Diagnostics'
        {
            Name                                 = 'Diagnostics'
            Answers                              = $true
            EnableLogFileRollover                = $true
            EnableLoggingForLocalLookupEvent     = $true
            EnableLoggingForPluginDllEvent       = $true
            EnableLoggingForRecursiveLookupEvent = $true
            EnableLoggingForRemoteServerEvent    = $true
            EnableLoggingForServerStartStopEvent = $true
            EnableLoggingForTombstoneEvent       = $true
            EnableLoggingForZoneDataWriteEvent   = $true
            EnableLoggingForZoneLoadingEvent     = $true
            EnableLoggingToFile                  = $true
            EventLogLevel                        = 7
            FilterIPAddressList                  = @('10.0.10.1', '10.0.10.2')
            FullPackets                          = $false
            LogFilePath                          = 'd:\dnslogs\dns.log'
            MaxMBFileSize                        = 500000000
            Notifications                        = $true
            Queries                              = $true
            QuestionTransactions                 = $true
            ReceivePackets                       = $false
            SaveLogsToPersistentStorage          = $true
            SendPackets                          = $false
            TcpPackets                           = $false
            UdpPackets                           = $false
            UnmatchedResponse                    = $false
            Update                               = $true
            UseSystemEventLog                    = $true
            WriteThrough                         = $true
        }
    }
}
```

