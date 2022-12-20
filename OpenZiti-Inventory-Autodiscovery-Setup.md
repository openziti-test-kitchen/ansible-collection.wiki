General Steps:
--------------

1) Define a `config-type` with name `ansible-target-discovery.v1`:
```json
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "type": "object",
  "properties": {
    "connection_plugin": {
      "type": "string",
      "enum": ["paramiko", "libssh"]
    }
  },
  "required": [
    "connection_plugin"
  ]
}
```

2) Define a concrete `config` which implements the type from above:

`impl-ansible-target-discovery.v1`

```json
{
  "connection_plugin": "paramiko"
}
```

3) Create a `service`, add the `config` from above to it, and also define an `host.v1` config for the service:

`ansible-ssh-host.v1`

```json
{
  "address": "localhost",
  "port": 22,
  "protocol": "tcp",
  "listenOptions": {
  	"bindUsingEdgeIdentity": true
   }
}
```