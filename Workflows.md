This page contains some examples of typical usage patterns that can be defined using the B2SAFE service rule sets. Each example includes a rule to implement the pattern, which can be copied, pasted to a file and executed with the icommand:  
`irule -F my_rule_filenamme.r`  
The input parameters must be adapted to the user environment.
The names of the rules in the pictures (pid-creation-rule.r, pid-search-rule.r ...) are just examples. The name of the rule file does not need to match the name of the rule itself. Even the name of the rule example, like _PID_DO_reg_ in the first paragraph, is arbitrary. The only important name is that of the EUDAT core rules like EUDATCreatePID, EUDATPidsForColl ...
For most part of the examples a link to test rules is also included. Those rules are in the folder rules of the package and can be executed with the usual irule command, but no input parameter is required, unless the "home" path in the local iRODS environment is different from the default (/ZoneName/home/userName). Their scope is to show a running application of the EUDAT rules out of the box.

#### Acronyms:

**RoR**: Repository of Records, <span class="st">the _repository_ where data was stored first</span>.  
**PID**: Peristent identifier associated to a digital object or to a whole collection.  
**PPID**: Parent PID, the persistent identifier associated to the source object in a replication chain. If the chain has only two elements, the master copy and the first replica, then the PPID = RoR.  

***

### Register a PID for a DO {look at [test rule][1]}

Client side orchestration of the process:

![create PID](https://raw.githubusercontent.com/wiki/EUDAT-B2SAFE/B2SAFE-core/b2safe_flows_create-PID1.png)

Server side orchestration of the process:

![create PID 2](https://raw.githubusercontent.com/wiki/EUDAT-B2SAFE/B2SAFE-core/b2safe_flows_create-PID2_v2.png)

The boxes with red borders and labels represent new patterns which rely on b2safe metadata stored on json files.

**B2SAFE metadata**  

    attribute: eudat_dpm_checksum_date:cinecaRes1  
    value: 01431422755  
    units:  
    ----  
    attribute: PID  
    value: 842/f5188714-f8b8-11e4-a506-fa163e62896a  
    units:  

**PID record metadata**  

    URL        irods://130.186.13.14:1247/cinecaDMPZone/home/claudio/datum.txt  
    10320/LOC  <locations><location href="irods://hostname:1247/Zone/home/claudio/datum.txt" id="0"/></locations>  
    CHECKSUM   sha2:nmDjK/7k1D5jjMUFoWHjX5qZmke9vpQbR6FaY9sk6eI=  

**client side rule: pid creation**  

    PID_DO_reg {
        *iCATCache = "true";
        EUDATCreatePID(*parent_pid, *source, *ror, *iCATCache, *newPID);
        writeLine("stdout","PID: *newPID");
    }
    INPUT *source="/My collection of registered data/datum.txt",*parent_pid="None",*ror="None"
    OUTPUT ruleExecOut

**server side rule: pid creation**  

    PID_DO_reg {  
    on (($objPath like "My collection of registered data/*") {  
        *parent_pid = "None";  
        *ror = "None";  
        *iCATCache = "true";  
        EUDATCreatePID(*parent_pid, $objPath, *ror, *iCATCache, *newPID);  
    }}  

**function preview**

It is possible to get back some basic metadata even with file system only browser clients like those supporting the protocols WebDAV and GridFTP. In fact the following json file is stored within the special collection ".metadata" for each registered object:  

    {
    "checksum": "[sha2:nmDjK/7k1D5jjMUFoWHjX5qZmke9vpQbR6FaY9sk6eI=](http://sha2nmDjK)",
    "ror": "None",
    "pid": "842/6cff9eb8-47ef-11e5-a889-fa163e62896a",
    "checksum_timestamp": "01440065311"
    }

The json file is stored with the following path:

**<span style="color: rgb(128,0,0);">/path/to/data set/</span>.metadata/** object-name_metadata.json


***

### Register PIDs for a whole collection recursively {look at [test rule][4]}

The flow is the same as depicted above for a single digital object, however there is no way to get back the list of PIDs yet.

**replication**  

    PID_Coll_reg {  
    on (($objPath == "My collection of registered data") {  
        EUDATPidsForColl($objPath);  
    }}  

The aforementioned mechanism based on json files allows to retrieve asynchronously the PIDs of all the objects of a collection.

***

### Replication 

Replication process triggered client-side without PID registration ( **registered data boolean flag** = False) {look at [test rule][2]}:

![replication](https://raw.githubusercontent.com/wiki/EUDAT-B2SAFE/B2SAFE-core/b2safe_flows_replication_v2.png)

The red box with the label "Messaging system" is an experimental feature to provide back the results in case of asynchronous (server side triggered) process. The messages are posted to a queue which can be accessed via HTTP interface. The queue is provided by dweet.io.

**System metadata Zone A**

    data_name: data-object.dat  
    data_path : /phisycal/path/to/data-object.dat  

**B2SAFE Zone A metadata**  

    attribute: eudat_dpm_checksum_date:resource1 Zone A  
    value: 01431422755  
    units:   

**System metadata Zone B**  

    data_name: data-object-replica.dat  
    data_path : /phisycal/path/to/data-object-replica.dat  

**B2SAFE Zone B metadata**  

    attribute: eudat_dpm_checksum_date:resource1 Zone B
    value: 1431529743
    units: 

Replication process triggered client-side with PID registration ( **registered data boolean flag** = True) {look at [test rule][3]}:

![replication 2](https://raw.githubusercontent.com/wiki/EUDAT-B2SAFE/B2SAFE-core/b2safe_flows_registered-replication_v2.png)

**System metadata Zone A**

    data_name: data-object.dat  
    data_path : /phisycal/path/to/data-object.dat  

**B2SAFE Zone A metadata**

    attribute: eudat_dpm_checksum_date:resource1 Zone A  
    value: 01431422755  
    units:  
    ----  
    attribute: PID  
    value: 842/f5188714-f8b8-11e4-a506-fa163e62896a  
    units: 

**PID record metadata (842/f5188714-f8b8-11e4-a506-fa163e62896a)**

    URL        irods://hostname/Zone A/path/to/data-object.dat  
    10320/LOC  <locations><location href="irods://hostname:1247/Zone A/path/to/data-object.dat" id="0"/><location href="http://hdl.handle.net/843/7d4c7ad2-24ab-11e5-bf18-0050569ed64e" id="1"/></locations></locations>  
    CHECKSUM   md5:076aad9622fa3118f006927f05222817   

**System metadata Zone B**  

    data_name: data-object-replica.dat  
    data_path : /phisycal/path/to/data-object-replica.dat  

**B2SAFE Zone B metadata**

    attribute: eudat_dpm_checksum_date:resource1 Zone B  
    value: 1431529743  
    units:  
    ----  
    attribute: PID  
    value: 843/7d4c7ad2-24ab-11e5-bf18-0050569ed64e  
    units:   

**PID record metadata (843/7d4c7ad2-24ab-11e5-bf18-0050569ed64e)**  

    URL        irods://hostname/Zone B/path/to/data-object-replica.dat  
    10320/LOC  <locations><location href="irods://hostname:1247/Zone B/path/to/data-object-replica.dat" id="0"/></locations>  
    CHECKSUM   md5:076aad9622fa3118f006927f05222817  
    EUDAT/ROR  842/f5188714-f8b8-11e4-a506-fa163e62896a  
    EUDAT/PPID 842/f5188714-f8b8-11e4-a506-fa163e62896a  

The **registered data boolean flag** is an input parameter which can be True or False. If True, the replication mechanism assumes that the data have PIDs. If it is not the case, the procedure creates and registers automatically new PIDs for the data.

The **recursive boolean flag** is considered by the mechanism only when the **registered data boolean flag** is True. It can be True or False. In the first case the PID registration process is applied to each object and sub-collection under the root collection, otherwise only the root collection will be taken into account for PID registration, while all the objects and sub-collections will be replicated anyway.

The **status** output parameter is True if the replication has been successful, False otherwise.

The **response** output parameter contains the error message in case of failure.

Error messages:

*   no access permission (on the source)
*   empty PID (of the source)
*   empty source's PID
*   empty destination's PID
*   missing replicated object
*   different size (between source and destination)
*   different checksum (between source and destination)

**Replication**

    Replication {  
        *source = /My/source/irods/path;  
        *destination = /My/destination/irods/path;  
        *registered = "true";  
        *recursive = "true";  
        *status = EUDATReplication(*source, *destination, *registered, *recursive, *response);  
        if (*status) {  
            writeLine("stdout", "Success!");  
        }  
        else {  
            writeLine("stdout", "Failed: *response");  
        }  
    }  
    OUTPUT ruleExecOut  

***

### Replication with asynchronous PID registration

In this case the replication is performed with **registered data boolean flag = False**. And the PID registration is triggered in a second step.

**Replication rule**  

    Replication {
        *source = /My/source/irods/path;  
        *destination = /My/destination/irods/path;  
        *registered = "false";
        *recursive = "false";
        *status_repl = EUDATReplication(*source, *destination, *registered, *recursive, *response);
        if (*status_repl) {
            writeLine("stdout", "Successful replication!");
        }
        else {
            writeLine("stdout", "Failed replication: *response");
        }
    }
    OUTPUT ruleExecOut

![replication async](https://raw.githubusercontent.com/wiki/EUDAT-B2SAFE/B2SAFE-core/b2safe_flows_registration.png)

**Registration rule**

    PID_Registration {
        *source = /My/source/irods/path;
        *destination = /My/destination/irods/path;
        *status_reg = EUDATPIDRegistration(*source, *destination, *registration_response);
        if (*status_reg) {
            writeLine("stdout", "Successful PID registration!");
        }
        else {
            writeLine("stdout", "Failed PID registration = *registration_response");
        }
    }
    OUTPUT ruleExecOut

***

### Integrity check between a DO and its replica {look at [test rule][5]}

This procedure allows to verify the coherence between a digital object and its replica.

![integrity check](https://raw.githubusercontent.com/wiki/EUDAT-B2SAFE/B2SAFE-core/b2safe_flows_integrity-check.png)

The boolean input parameter **log enabled** allows to enable the logging of failed checks. In this way it is possible to manage the inconsistencies both in a synchronous way (**log enabled**=False) and in a asynchronous way (**log enabled**=True). For the second option see the pattern "Recover failed transfers from the logging system's queue", while the first option implies to couple the integrity check procedure with another one like "Replication".

Error messages:

*   missing replicated object
*   different size (between source and destination)
*   different checksum (between source and destination)

**Integrity check rule**

    IntCheck_DO {
        *source = /My/source/irods/path;
        *destination = /My/destination/irods/path;
        *logEnabled = bool("true");
        *status_check = EUDATCheckIntegrityDO(*source,*destination,*logEnabled,*response);
        if (*status_check) {
            writeLine("stdout", "Successful check!");
        }
        else {
            writeLine("stdout", "Failed check: *response");
        }
    }
    OUTPUT ruleExecOut

***

### Recover failed transfers from the logging system's queue {look at [test rule][6]}

![integrity check](https://raw.githubusercontent.com/wiki/EUDAT-B2SAFE/B2SAFE-core/b2safe_flows_failrecover_v2.png)

The input parameter **buffer length** defines the number of failed operations that are processed by the rule. They are the last operations logged in the queue. If the parameter is > of the queue length, the process stops after the last operation logged in the queue.

**Recover rule**

    Recover_failures {
        *buffer_length = 10;
        EUDATTransferUsingFailLog(*buffer_length, *stats);
        writeLine("stdout", "Result: *stats");
    }
    OUTPUT ruleExecOut

***

### Update URL field in the PID record

![integrity check](https://raw.githubusercontent.com/wiki/EUDAT-B2SAFE/B2SAFE-core/b2safe_flows_url-update.png)

**Update rule**

    Update_rule {
        *pid = "843/7d4c7ad2-24ab-11e5-bf18-0050569ed64e";
        *newURL = "irods://hostname/ZoneB/new_path/to/data-object-replica.dat"
        EUDATeURLupdate(*pid, *newURL);
    }
    OUTPUT ruleExecOut

[1]: https://github.com/EUDAT-B2SAFE/B2SAFE-core/blob/master/rules/eudatCreatePid.r "eudatCreatePid.r"
[2]: https://github.com/EUDAT-B2SAFE/B2SAFE-core/blob/master/rules/eudatRepl_not_registered.r "eudatRepl_not_registered.r"
[3]: https://github.com/EUDAT-B2SAFE/B2SAFE-core/blob/master/rules/eudatRepl_registered.r "eudatRepl_registered.r"
[4]: https://github.com/EUDAT-B2SAFE/B2SAFE-core/blob/master/rules/eudatRepl_coll.r "eudatRepl_coll.r"
[5]: https://github.com/EUDAT-B2SAFE/B2SAFE-core/blob/master/rules/eudatRepl_checkIntegrity.r "eudatRepl_checkIntegrity.r"
[6]: https://github.com/EUDAT-B2SAFE/B2SAFE-core/blob/master/rules/eudatRepl_recoverTransfer.r "eudatRepl_recoverTransfer.r"