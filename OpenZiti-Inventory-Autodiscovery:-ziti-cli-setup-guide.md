NOTE:
-----
 
Please read through the overview before stepping through this setup guide.

The naming of objects below is required in some cases, and up to the user in others. The overview describes these accordingly.

Steps:
------

1) Define `ansible-target-discovery.v1` config-type:
```bash
ziti edge create config-type ansible-target-discovery.v1 '{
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
}'
```
2) Define `sample-impl-ansible-target-discovery.v1` config:
```bash
ziti edge create config ansible-ssh-ansible-target-discovery.v1 ansible-target-discovery.v1 '{                                                                        
  "connection_plugin": "paramiko"                                                                                                                                                             
}'
```
3) Define `host.v1` config:
```bash
ziti edge create config ansible-ssh-host.v1 host.v1 '{                                                                                                                
  "address": "localhost",                                                                                                                                                                     
  "port": 22,                                                                                                                                                                                 
  "protocol": "tcp",                                                                                                                                                                          
  "listenOptions": {                                                                                                                                                                          
        "bindUsingEdgeIdentity": true                                                                                                                                                         
   }                                                                                                                                                                                          
}'
```
4) Define `ansible-ssh` service:
```bash
# Use the config ids from #2 and #3 for --configs
ziti edge create service --configs 6FwYKKTd9VqUGMJIUl9uXg,2TV2BfRB93x5Fltm3S7DCb --role-attributes ansibleSSH --terminator-strategy smartrouting ansible-ssh
```
5) Define `ansible-ssh-bind` service-policy:
```bash
ziti edge create service-policy ansible-ssh-bind Bind --identity-roles '#ansibleTargets' --service-roles '#ansibleSSH' --semantic AllOf
```
6) Define `ansible-ssh-dial` service-policy:
```bash
ziti edge create service-policy ansible-ssh-dial Dial --identity-roles '#ansibleControllers' --service-roles '#ansibleSSH' --semantic AllOf
```
7) Define `identities` for each ansible target to match the `inventory_hostname` in ansible
```bash
ziti edge create identity service "ansible-target-1" --role-attributes "ansibleTargets"
ziti edge create identity service "ansible-target-2" --role-attributes "ansibleTargets"
...
```
8) Define `identities` for each ansible controller
```bash
ziti edge create identity device "ansible-controller-1" --role-attributes "ansibleControllers"
ziti edge create identity device "ansible-controller-2" --role-attributes "ansibleControllers"
...
```