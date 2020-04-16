# General purpose
To have a possibility to use B2SAFE as storage of objects referenced in B2SHARE a connection between these two systems was evaluated. So the B2SAFE user can trigger a set of iRODS rules that are calling the b2shareclientCLI python script that connects to the HTTP API of B2SHARE and performs actions requested from the user.
It is not an official part of B2SAFE and can be found in a separate development branch “b2share” of B2SAFE-core package.

# Installation
B2SHARE connection component is an extension of the B2SAFE core package (https://github.com/EUDAT-B2SAFE/B2SAFE-core), so following software are expected to be in place before installation:
* iRODS
* B2SAFE
* python 3

To install the component you have to do following steps:
* clone “b2share” branch of the B2SAFE core from GitHub https://github.com/EUDAT-B2SAFE/B2SAFE-core.git to get the scripts and rules you need for B2SHARE connection establishing.
* add following scripts to \<your path to B2SAFE\>/B2SAFE-core/cmd:
  * b2shareclient.py
  * b2shareclientCLI.py
  * configuration.py
  * create_md_file.py
  * irodsUtility.py
* add the rule “b2share.re” from B2SAFE-core/rulebase folder to the "rulebase" folder of your iRODS instance \<your path to B2SAFE\>/B2SAFE-core/rulebase
* add to your configuration folder \<your path to B2SAFE\>/B2SAFE-core/conf and modify the configuration file “b2share_client_example.json” according to your environment as described in "Configuration" section of this wiki page and rename it to “b2share_client.json”
* check for missing python libraries trying to run the major scripts with -d (dry run) option
  * b2shareclientCLI.py
  * create_md_file.py
This are mostly: python-irodsclient jsonpatch requests configparser mock pytest
Try to install missing packages with the standard package manager like pip (sudo pip3.6 install), apt, yum, zypper etc.
As described in the “Example Workflow” section, the iRODS rules will trigger these scripts according to the flags user specify in the imeta of the collection.

# Configuration
There are two major scripts for the B2SHARE connection component b2shareclientCLI.py and create_md_file.py that are using the configuration file “b2share_client.json”. If the configurations 
It consists of 3 parts. The first two sections `logging` and `b2share_http_api` are prefilled with default values.
* `logging` - with 2 values needed to be specified: log level, default is **"loglevel": "DEBUG"**, and the file where to safe the logging information, default value is **"logfile": "/opt/eudat/b2safe/log/b2share_connection_client.log"**, so in a file named b2share_connection_client.log in folder log under the installation path.
* `b2share_http_api` - with 1 value needed to be specified: host_name of the B2SHARE instance, default is the address of the training instance of B2SHARE **"host_name": "https://trng-b2share.eudat.eu/"**. Do not change the attribute **"access_parameter": "?access_token"** or any other attributes of `b2share_http_api`. It is a part of the string needed to build the URL for the B2SHARE HTTP API and need to be changed only if the B2SHARE HTTP API will change.
* `irods` - connection information of the iRODS instance like the name of the iRODS zone **"zone_name": "YOUR_ZONE"** and **"irods_env": "/home/irods/.irods/irods_environment.json"**.

# Example Workflow
Following workflow was considered during the component development:

1. The user is registered at B2SHARE and has an B2SHARE access token. The user provides the b2share token to the B2SAFE administrator, who adds it to the user metadata: `imeta add -u <irods_user_name> access_token <token_value>`

2. The user adds a specific metadata attributes to the collection, that will be used to create a draft:
`imeta add -C \<collection_X\> EUDAT_B2SHARE_PUBLISH EUDAT` with community name as the value, to publish the collection unter
`imeta add -C \<collection_X\> EUDAT_B2SHARE_TITLE Some_Title` and the title of the publication.

The `imeta ls -C \<collection_X\>` will then deliver:
    ```
     AVUs defined for collection collection_X:
     attribute: EUDAT_B2SHARE_PUBLISH
     value: EUDAT
     units:
     \----
     attribute: EUDAT_B2SHARE_TITLE
     value: Some_Title
     units:
    ```

3. As preparation the user can create a meta data file **b2share_metadata.json** in the collection. The helper script **create_md_file.py** creates a sceleton file according to the B2SHARE schema of the community.

4. The B2SAFE administrator executes a rule to scan the B2SAFE repository for that meta data tag or configure a cron job or a script to do so.
* The workflow the rule executes will then create a draft in B2SHARE with a list of files the collection contains. (see worflow diagram below)
* Then it will add a meta data to the draft if the collection is containing the file **b2share_metadata.json** with describing meta data. For this it will compare the meta data in B2SHARE and that in the file and override the ones that user has added online in B2SHARE.
* Finaly it will publish the draft and "freez" the collection in B2SAFE by taking away the users access rights for the collection and giving the rights to the B2SAFE administrator.

5. The user has then the possibility to fill out the meta data online in the B2SHARE in the published record. The record id will be add to the imeta (EUDAT_B2SHARE_PUBLISHED_ID) of the collection and the record in B2SHARE will be accessable to the user as it will be published with his access token.

Following assumptions were made: 
* there is just one owner for each collection. 
* the drafts are registered in B2SHARE just one time, even if the rule to scan for draft is executed multiple times.
* the collections are copied and published just one time, even if the rule to publish them is executed multiple times.

# The rule will call the methods of the python script **b2shareclientCLI.py** to execute the workflow, this methods can also be called directly.

The B2SAFE B2SHARE client has 3 major functions: draft, meta, publish; to create a draft, add metadata to and publish it. Further it has helping functions to list all names of communities available in B2SHARE, to get the schema of a community, to understand possible key value pairs of metadata file user has to fill, to get a specific draft to check it before publishing and to delete a draft if it is not correct.
The arguments that are needed to be specified for every call are the **--collection_path** the path to the collection in B2SAFE to operate on and the **--user** name of the user in iRODS, to get the B2SHARE access token of the user from his meta data.
The script has to be executed by a linux user that is the same user in iRODS who is owning the collection.
```
e.g.
sudo su - irods
cd /opt/eudat/b2safe/cmd/

python3 b2shareclientCLI.py -h
usage: b2shareclientCLI.py [-h] [--confpath CONFPATH] -u USER -p
                           COLLECTION_PATH [-d] [-v]
                           {draft,compare_meta,meta,publish,listCommunities,communitySchema,getDraft,deleteDraft}
                           ...

B2SAFE B2SHARE command line client

positional arguments:
  {draft,compare_meta,meta,publish,listCommunities,communitySchema,getDraft,deleteDraft}
                        sub-command help
    draft               create a draft in B2Share
    compare_meta        compare metadata of the draft and collection
    meta                add metadata to the draft
    publish             publish the draft
    listCommunities     list all communities with their names and id's
    communitySchema     get community schema
    getDraft            get draft and if there, write it to the log file
    deleteDraft         delete the draft

optional arguments:
  -h, --help            show this help message and exit
  --confpath CONFPATH   path to the configuration file if not in default
                        /path_to_b2safe/conf/b2share_client.json
  -u USER, --user USER  irods user to get B2SHARE access token
  -p COLLECTION_PATH, --collection_path COLLECTION_PATH
                        irods path to the collection
  -d, --dryrun          run without performing any real change
  -v, --verbose         enable printouts for debug
```


Depending on what function is called further options are needed to be specified.
```
e.g.
python3 b2shareclientCLI.py -u irods -p /JULK_ZONE/home/irods/collection_A -v draft -t "Test publication 10" -comm EUDAT
python3 b2shareclientCLI.py -u irods -p /JULK_ZONE/home/irods/collection_A -v compare_meta -idc 00some00B2SHARE00record00id00
python3 b2shareclientCLI.py -u irods -p /JULK_ZONE/home/irods/collection_A -v meta -rid 00some00B2SHARE00record00id00
python3 b2shareclientCLI.py -u irods -p /JULK_ZONE/home/irods/collection_A -v -d publish -pubid 00some00B2SHARE00record00id00

python3 b2shareclientCLI.py -u irods -p /JULK_ZONE/home/irods/collection_A -v listCommunities
python3 b2shareclientCLI.py -u irods -p /JULK_ZONE/home/irods/collection_A -v communitySchema -comm_name EUDAT
python3 b2shareclientCLI.py -u irods -p /JULK_ZONE/home/irods/collection_A -v getDraft -di 00some00B2SHARE00record00id00
python3 b2shareclientCLI.py -u irods -p /JULK_ZONE/home/irods/collection_A -v -d deleteDraft -ddi 00some00B2SHARE00record00id00
```

To add some describing meta data to the collection of files, the user want to publish on B2SHARE, it is possible to add a metadata file directly into the collection before triggering the publication process. 
This file needs to be written in a specific way so it can be processed by the **b2shareclientCLI.py** and its information send to B2SHARE over the REST API. 
The script **create_md_file.py** can help one to create such a file for specified community. It is requesting the schema of the community and saves optional and required options. The user needs then fill the values (only the values) in for the options he wants to be saved in the meta data of the draft.
```
e.g. with -d dry run option that will print the resulting file content to the console and will not create the file in the collection
python3 create_md_file.py -u irods -p /JULK_ZONE/home/irods/collection_A -v -d -comm EUDAT
``` 

An example of a generated meta data file **b2share_metadata.json** for EUDAT community schema filled with some fake values in correct JSON format.
```
{
    "metadata": {
        "required": [
            {
                "option_name": "titles",
                "value": [{"title":"Demo b2shareclient"}],
                "type": "array"
            },
            {
                "option_name": "descriptions",
                "value": [{"description":"A collection to demostrate the b2shareclient functionality", "description_type":"Abstract"}],
                "type": "array"
            },
            {
                "option_name": "creators",
                "value": [{"creator_name":"Mustermann, Max"}],
                "type": "array"
            },
            {
                "option_name": "open_access",
                "value": true,
                "type": "boolean"
            },
            {
                "option_name": "embargo_date",
                "value": "November 12, 2017",
                "type": "string"
            },
            {
                "option_name": "license",
                "value": "",
                "type": "object"
            },
            {
                "option_name": "disciplines",
                "value": "",
                "type": "array"
            },
            {
                "option_name": "keywords",
                "value": ["Test", "Demo"],
                "type": "array"
            },
            {
                "option_name": "contact_email",
                "value": "email@example.com",
                "type": "string"
            }
        ],
        "optional": [
            {
                "option_name": "contributors",
                "value": [{"contributor_name":"Hulk", "contributor_type": "Editor"}, {"contributor_name":"Banner", "contributor_type": "ContactPerson"}],
                "type": "array"
            },
            {
                "option_name": "resource_types",
                "value": "",
                "type": "array"
            },
            {
                "option_name": "alternate_identifiers",
                "value": "",
                "type": "array"
            },
            {
                "option_name": "version",
                "value": "",
                "type": "string"
            },
            {
                "option_name": "publisher",
                "value": "",
                "type": "string"
            },
            {
                "option_name": "language",
                "value": "",
                "type": "string"
            }
        ]
    }
}
```

# iRODS rules

# Unit tests
There are unit tests for the 3 scripts of the connection component in the repository under /scripts/tests/testB2shareConnectionClient:
  * b2shareclienttest.py for the worker class B2shareClient in b2shareclient.py
  * b2shareclient_cli_test.py for the b2shareclientCLI.py
  * configurationtest.py for the configuration.py
All this test can be executed at ones with the "b2shareclient_testsuite.py", that can be found one folder back in /scripts/tests.

e.g. 
```
cd /home/irods/B2SAFE-core/scripts/tests/
python3 b2shareclient_testsuite.py

.......................
----------------------------------------------------------------------
Ran 23 tests in 0.107s
OK
```

# worflow diagram
![publish from B2SAFE to B2SHARE workflow ](https://raw.githubusercontent.com/wiki/EUDAT-B2SAFE/B2SAFE-core/use_cases_publish_to_b2share.png)
