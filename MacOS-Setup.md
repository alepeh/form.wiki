## NodeJS and npm
I assume you have these two installed 

## CouchDB
If you can, use the native OSX app from [[http://couchdb.apache.org]].
If you cannot (because of the security settings on your MAC), use homebrew.

Just follow the instructions outlined here:
[[http://docs.couchdb.org/en/stable/install/mac.html]]
[[http://d.pr/i/SySs]]

After installing couchdb, launch it by typing `couchdb`, to verify the setup, type:

    $ curl http://127.0.0.1:5984/

    {"couchdb":"Welcome","uuid":"aadf7a550768b0de5239ac7f9030c02e","version":"1.6.1","vendor":{"name":"Homebrew","version":"1.6.1_6"}}

## Install hoodie-cli
    npm install -g hoodie-cli