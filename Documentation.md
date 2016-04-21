## User documentation
http://eudat.eu/services/userdoc

## Authentication
The B2SAFE service relies on the [authentication mechanisms supported by iRODS](https://docs.irods.org/master/manual/authentication/). However there is a preference for the GSI scheme, since it is used for the integration with other EUDAT services, like [B2ACCESS](https://eudat.eu/services/b2access) and MyProxy.
The integration with the B2ACCESS service allows to support the approach described [here](https://github.com/EUDAT-B2SAFE/B2SAFE-core/wiki/Authentication).
The configuration for the authentication scripts, which are placed in the directory _scripts/authN_and_authZ_, is described in the [readme](https://github.com/EUDAT-B2SAFE/B2SAFE-core/blob/master/scripts/authN_and_authZ/README.md).

## Authorization
B2SAFE supports unix-like ACLs on the stored data.  

The ACLs on iRODS rules are enforced applying the rule **EUDATAuthZ**(*user, *action, *target, *response).  
For example:  

    acPreProcForExecCmd(*cmd, *args, *addr, *hint) {
        if (*cmd != "authZmanager.py") {
            EUDATAuthZ("$userNameClient#$rodsZoneClient", *cmd, *args, *response);
        }
    }
The above code, placed in /_etc/irods/core.re_, will enforce the permission to execute external commands according to the assertions defined in the file _authZ.map.json_ described [here](https://github.com/EUDAT-B2SAFE/B2SAFE-core/wiki/Python-script-configuration).  

The aforementioned ACLs can be associated to roles, exploiting the role based approach described in the [readme](https://github.com/EUDAT-B2SAFE/B2SAFE-core/blob/master/scripts/authN_and_authZ/README.md).

## [Typical workflows](https://github.com/EUDAT-B2SAFE/B2SAFE-core/wiki/Workflows)

## Performance

## PID service (EPIC, HSv8)