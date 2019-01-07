The following functions are included in the rule set _/opt/eudat/b2safe/rulebase/local.re_ :  

- **getEUDATLoggerLevel**(*euLogLevel)  
Provides parameters for the server side logging level of the EUDAT iRODS rules.

- **getEpicApiParameters**(*credStoreType, *credStorePath, *epicApi, *serverID, *epicDebug)  
Provides parameters for the connection with the EPIC service (PID registry). They must be configured by the B2SAFE administrator in order to enable the PID registration.
 - `credStoreType`: states if the file path is based on irods namespace or on the filesystem [os | irods]
 - `credStorePath`: the path to the file containing the credentials to connect to an EPIC service (e.g. /opt/eudat/b2safe/conf/credentials)
 - `epicApi`:       the reference URL for EPIC API [http://hdl.handle.net/]
 - `serverID`:      the id related the irods service [irods://hostnameWithFullDomain:1247]
 - `epicDebug`:     the debug level for the EPIC client scripts [2]

- **getAuthZParameters**(*authZMapPath)  
Provides parameters for the [authorization mechanism](https://github.com/EUDAT-B2SAFE/B2SAFE-core/wiki/Documentation#authorization)  
 - `authZMapPath`:   the file path to the authorization map, containing the authorization assertions.

- **getLogParameters**(*logConfPath)
Provides parameters for the logging mechanism
 - `logConfPath`: the file path to the logging configuration.

- **getConfParameters**(*authzEnabled)  
Provides parameters for some B2SAFE configurations.  
 - `authzEnabled`:   if True the authorization mechanism enforces the assertions defined in the file retrieved by getAuthZParameters.

- **getHttpApiParameters**(*serverApireg, *serverApipub)  
Provides parameters for the B2SAFE HTTP interfaces: if there is no HTTP interface then it is necessary to fill both the parameters' values with the aforementioned serverID.
 - `serverApireg`: the endpoint of the HTTP API interface for data protected by credentials (for example: https://hostnameWithFullDomain/api/registered)
 - `serverApipub`: the endpoint of the HTTP API interface for public data (for example: https://hostnameWithFullDomain/api/public)

***
### Optional configurations

- **getMessageParameters**(*msgConfPath, *controlQueueName, *enabled)   
Provides parameters for the message management mechanism
 - `msgConfPath`: the file path to the message conf file.
 - `controlQueueName`: the name of the queue/topic which stores the list of modified collections
 - `enabled`:    boolean value to enable (if true) globally the the usage of the messaging system

- **parseCredentials** (*baseuri, *username, *prefix, *password)  
Parse the credentials to connect to an EPIC server. The same parameters listed [here](https://github.com/EUDAT-B2SAFE/B2SAFE-core/wiki/Python-script-configuration).

- **rp_getRpIngestParameters**(*protectArchive, *archiveOwner)  
Required only for interaction with DSPACE archiving tool.

### Keep off
The following functions do not influence the behavior of the B2SAFE rules, therefore please do not modify them. They are required only for very specific tasks.  
getB2SAFEVersion(\*version)  