## Creating the form app
Use the hoodie-cli to bootstrap the app
    
    hoodie new form

After the wizard has finished creating the app type:
  
    cd form
    hoodie start

It will prompt you for an admin password and print some info regarding the urls to reach the app as well as the admin

    Version: 0.6.3 (node v6.0.0, npm 2.15.11, platform: darwin)

    Initializing...
    (node:34857) DeprecationWarning: sys is deprecated. Use util instead.
    CouchDB started: http://127.0.0.1:6003
    Waiting for CouchDB [--*---] SUCCESS
    prompt: Please set an admin password :
    WWW:    http://127.0.0.1:6001
    Admin:  http://127.0.0.1:6002
    Starting Plugin: 'hoodie-plugin-appconfig'
    Starting Plugin: 'hoodie-plugin-email'
    Starting Plugin: 'hoodie-plugin-users'
    All plugins started.

    [hoodie] Hoodie app is running!

Nice! To access the couchdb admin, aka Futon, hit http://127.0.0.1:6003/_utils




