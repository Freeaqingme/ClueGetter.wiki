# Bounce Handling
It's possible to track all bounces and deferred messages. To accomplish this,
you need to add some configuration to Postfix.

Main.cf:
```
notify_classes = resource, software, bounce, data, delay, protocol
bounce_notice_recipient = bounce-processing
```

In your aliases file (don't forget to run *postalias*):
```
bounce-processing: |"/bin/nc cluegetter.host 10034"
```

Afterwards, all that needs to be done is update the ClueGetter config,
 set *enabled=true* in the bounceHandler section and give it a restart.
 
This feature can be used independently from any of the other modules. It does
not rely on having an archive of your email or the Milter functionality.

# Configuration
```
[bounceHandler]
enabled     = false
listen-port = 10034
listen-host = "127.0.0.1"
```