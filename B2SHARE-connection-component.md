# General purpose
To have a possibility to use B2SAFE as storage of objects referenced in B2SHARE a connection between these two systems was evaluated. So the B2SAFE user can trigger a set of iRODS rules that are calling the b2safe_b2share_client python script that connects to the HTTP API of B2SHARE and performs actions requested from the user.
It is not an official part of B2SAFE and can be found in a separate development branch “b2share” of B2SAFE-core package.

# Installation
B2SHARE connection component is an extension of the B2SAFE core package (https://github.com/EUDAT-B2SAFE/B2SAFE-core), so following software are expected to be in place before installation:
* iRODS
* B2SAFE
* python

To install the component you have to do following steps:
* clone “b2share” branch of the B2SAFE core from GitHub https://github.com/EUDAT-B2SAFE/B2SAFE-core.git to get the scripts and rules you need for B2SHARE connection establishing.
* add following scripts to \<your path to B2SAFE\>/B2SAFE-core/cmd:
  * b2shareclient.py
  * b2shareclientworker.py
  * configuration.py
  * create_md_file.py
  * and the whole directory “manifest”
* add the rule “b2share.re” from B2SAFE-core/rulebase folder to the "rulebase" folder of your iRODS instance \<your path to B2SAFE\>/B2SAFE-core/rulebase
* add to your configuration folder \<your path to B2SAFE\>/B2SAFE-core/conf and modify the configuration files “b2safe_b2share.conf” and “create_md_file.conf” according to your environment as described in "Configuration" section of this wiki page
* check for missing python libraries trying to run the major scripts with -d (dry run) option
  * b2shareclient.py
  * create_md_file.py
Try to install missing packages with the standard package manager like apt, yum, zypper etc.
If packages are not within the standards install and use pip to install the missing packages.
As described in the “Example Workflow” section, the iRODS rules will trigger these scripts according to the flags user specify in the imeta of the collection.

# Configuration
There are two major scripts for the B2SHARE connection component b2shareclient.py and create_md_file.py that are using the configuration files b2safe_b2share.conf” and “create_md_file.conf” accordingly. The configurable options are identical. The configurations were only separated as the scripts could be used independently. It consists of 3 parts. The first tow sections `Logging` and `B2SHARE_HTTP_API` are prefilled with default values.
* `Logging` - with 2 values needed to be specified: log level, default is **log_level=DEBUG**, and the file where to safe the logging information, default value is **log_file=log/ b2safe_b2share.log**, so in a file named b2safe_b2share.log in folder log under the installation path.
* `B2SHARE_HTTP_API` - with 1 value needed to be specified: host_name of the B2SHARE instance, default is the address of the training instance of B2SHARE **host_name=https://trng-b2share.eudat.eu/**. Should the HTTP API of B2SHARE be changed in the meantime, than the values for the required endpoints are needed to be adapted.
* `iRODS` - connection information of the iRODS instance: the name of the iRODS zone like **zone_name=cinecaDMPZone** and the endpoint consisting of the host_name:port information like **zone_ep=dmp1.novalocal:1247** and the information about the iRODS **resources** to be used as well as the logical home directory in iRODS like **irods_home_dir=/cinecaDMPZone/home**.

# Example Workflow

# Available functions of the python scripts
