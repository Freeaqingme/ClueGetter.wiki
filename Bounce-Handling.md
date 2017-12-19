It's possible to track all bounces and deferred messages. To accomplish this,
you need to add some configuration to Postfix.

**main.cf**:
```
notify_classes = resource, software, bounce, data, delay, protocol
bounce_notice_recipient = bounce-processing
```

In your `/etc/aliases` file (don't forget to run *postalias* afterwards):
```
bounce-processing: "|/usr/bin/cluegetter bouncehandler submit"
```

Afterwards, all that needs to be done is update the ClueGetter config,
set `enabled=true` in the 'bounceHandler' section and give it a restart.
 
This feature can be used independently from any of the other modules. It does
not rely on having an archive of your email or the Milter functionality.

## Configuration
```
[bounceHandler]
enabled     = false
listen-port = 10034
listen-host = "127.0.0.1"

# For debugging purposes a directory can be specified to persist a copy
# of all incoming delivery reports.
# dump-dir = "/var/cache/cluegetter/deliveryreports"
```