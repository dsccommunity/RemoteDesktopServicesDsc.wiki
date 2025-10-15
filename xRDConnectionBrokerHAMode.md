## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **ClientAccessName** | Key | String | Specifies the FQDN of client access name. | |
| **DatabaseConnectionString** | Required | String | Specifies the primary connection string to the database. | |
| **ConnectionBroker** | Write | String | Specifies the FQDN of a server to host the RD Connection Broker role service. | |
| **DatabaseFilePath** | Write | String | Specifies the database file path of SQL Server. | |
| **DatabaseSecondaryConnectionString** | Write | String | Specifies the secondary connection string to the database. | |

## Description

This resource is used to configure the Remote Desktop Connection Broker HA.

## Examples

### Example 1

This example shows how to configure HA mode on a connection broker.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'xRemoteDesktopSessionHost'

    node localhost {

        xRDConnectionBrokerHAMode MyGateway {
            ConnectionBroker         = 'RDCB1'
            DatabaseConnectionString = 'DRIVER=SQL Server Native Client 11.0;SERVER=RDDB1;Trusted_Connection=Yes;APP=Remote Desktop Services Connection Broker;Database=RDS'
            ClientAccessName         = 'rdsfarm.contoso.com'
        }
    }
}
```



