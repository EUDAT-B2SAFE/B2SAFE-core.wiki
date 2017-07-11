- Download/make/install b2handle 1.x.x on system where you want to use the b2handle library. For example you can use "export PYTHONDONTWRITEBYTECODE=true | python setup.py bdist_rpm" to build an rpm and install that.
- Create a public/private keypair and certificates. This is described in: http://eudat-b2safe.github.io/B2HANDLE/authentication.html. At the moment it is described using [handle utilities](http://www.handle.net/download_hnr.html). In the future openssl only could be used. You need to confer with the PID registry administrator for the correct Distinguished Name (DN) to use.
- Ask PID registry administrator to upload public key in the correct handle system and set it up correctly.
- Create a credentials file for use with the _b2handle_ and _epicclient2.py_. For example (as reported in the pull request: https://github.com/EUDAT-B2SAFE/B2SAFE-core/pull/53):  
```
    {
      "handle_server_url": "https://fqdn:<port>",
      "private_key": "/<path>/<index>_<prefix>_ADMIN_privkey.pem",
      "certificate_only": "/<path>/<index>_<prefix>_ADMIN_certificate_only.pem",
      "prefix": "<prefix>",
      "handleowner": "200:0.NA/<prefix>",
      "reverse_username": "<prefix>",
      "reverse_password": "<password>",
      "HTTPS_verify": "True"
    }  
```
