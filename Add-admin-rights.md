After installing and running server run mongodb client:

```/home/rocketchat/.meteor/packages/meteor-tool/.1.1.3.4sddkj++os.linux.x86_64+web.browser+web.cordova/mt-os.linux.x86_64/dev_bundle/mongodb/bin/mongo --port 3001```

`/home/rocketchat/` - is directory where my server instance lives.

switch to meteor DB:
```use meteor```
Find id of user that you need to be admin:
```db.users.find({ username: 'admin' });```

and push update in db:
```db.users.update( { "_id" : "n9kTahy6nzWGG8dny" }, { $set: { "admin" : true } } )```

Then relogin in rockechat.

That's it.
