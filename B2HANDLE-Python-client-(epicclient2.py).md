The B2HANDLE library in itself does nothing. A client is needed to communicate with it. Therefore a epicclient2.py is supplied in the B2SAFE product/service.

It has a help function. This can be invoked as follows:

    ./epicclient2.py --help
    usage: epicclient2.py [-h]
                          {os,irods} credpath
                          {search,read,create,modify,bulk,relation,delete} ...
    
    EUDAT EPIC client API. Supports reading, querying, creating, modifying and
    deleting handle records.

    ...

It always needs a file with credentials. So it will always be invoked as follows:

    ./epicclient2.py os <path>/<credentials_file> --help
    usage: epicclient2.py [-h]
                          {os,irods} credpath
                          {search,read,create,modify,bulk,relation,delete} ...
    
    EUDAT EPIC client API. Supports reading, querying, creating, modifying and
    deleting handle records.

    ...

The script supports several functions. They are described with the help function. The only function which is not extensive subscribed in the help is the bulk function.

It has the following functions:

* create
* modify
* delete
* read
* search
* relation
* bulk

Each function is shortly described:


## create
Create handles.
The create function is invoked as follows:

    ./epicclient2.py os <path>/<credentials_file> create [--checksum CHECKSUM] [--extratype EXTRATYPE] [--loc10320 LOC10320] location

A handle is created with the URL value of `location`. The handle is generated using a uuid for the suffix.
There are several optional values:
* --checksum  This is a value which will be assigned to a key `CHECKSUM`
* --extratype This is a `;` separated list of extra values to add. Example: `NOOT=pinda;FIETS=transport`
* --loc10320  This is a value which will be assigned to a key `10320/LOC`


## modify
Modify handles.
The modify function is invoked as follows:

    ./epicclient2.py os <path>/<credentials_file> modify handle key value

The handle is modified. The field with `key` is changed with a new value.  

## delete
Delete handles.
The delete function is invoked as follows:

    ./epicclient2.py os <path>/<credentials_file> delete [--key KEY] handle

Either the whole handle is deleted or the field with value `KEY` is deleted.

## read
Read handles.
The read function is invoked as follows:

    ./epicclient2.py os <path>/<credentials_file> read [-h] [--key KEY] handle

Either the whole handle is returned or only the value of the field with value `KEY`.

## search
Search handles.
The search function is invoked as follows:

    ./epicclient2.py os <path>/<credentials_file> search {URL,CHECKSUM} value

The handle database is searched for either URL or CHECKSUM with the given value. It gives back the handles which match.

## relation
Add a relation in 10320/LOC in a handle.
The relation function is invoked as follows:

    ./epicclient2.py os <path>/<credentials_file> relation ppid cpid


## bulk
Perform bulk operations on handles.
The bulk function is invoked as follows:

    ./epicclient2.py os <path>/<credentials_file> bulk --input <input_file> --result <output_result_file>

The following bulk actions are defined:

*
*
*
*
*

