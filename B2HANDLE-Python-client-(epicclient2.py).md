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

The script supports several functions. They are described with the help function. The only function which is not extensive subscribed is the bulk function.

The bulk function is invoked as follows:

    ./epicclient2.py os <path>/<credentials_file> --input <input_file> --result <output_result_file>

