# Updating your plugin

The process of updating a plugin is fairly similar to first submission.

After updating, devices will start to load the new code instantly. Nevertheless, old rpc calls may still be queued and run on the new backend code. Ideally, your new server-side rpc’s should support old call semantics is well. If the rpc call fails, it will be discarded.

// can the old app-side code receive responses from a new backend? i would say no

Data in the synchronized data store might be converted by code in the ‘onupdate’ hook in your server.js.