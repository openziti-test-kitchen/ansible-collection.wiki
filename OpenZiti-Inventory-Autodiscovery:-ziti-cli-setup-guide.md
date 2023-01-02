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
Quickstart Script:
==================

You can use the following quickstart script to get started. It defaults to the conventions listed above, however, you can override object names via the environment as follows:

```bash
export ANSIBLE_SERVICE_NAME='my-service-name'
```

Note: For now, you have to create your identities separately (steps #7 and #8).

```bash
#!/usr/bin/env bash
set -o xtrace
set -o nounset
set -o errexit
set -o pipefail
shopt -s expand_aliases
alias ziti='/opt/netfoundry/ziti/ziti'

: "${ANSIBLE_TARGET_DISCOVERY_V1_CONFIG_NAME:=ansible-ssh-ansible-target-discovery.v1}"
: "${HOST_V1_CONFIG_NAME:=ansible-ssh-host.v1}"
: "${ANSIBLE_SERVICE_NAME:=ansible-ssh}"
: "${ANSIBLE_SERVICE_ROLE_ATTRIBUTE:=ansibleSSH}"
: "${ANSIBLE_TARGET_IDENTITY_ROLE_ATTRIBUTE:=ansibleTargets}"
: "${ANSIBLE_CONTROLLER_IDENTITY_ROLE_ATTRIBUTE:=ansibleControllers}"

ANSIBLE_TARGET_DISCOVERY_V1_SCHEMA=$(cat <<'EOF'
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
EOF
)

ANSIBLE_TARGET_DISCOVERY_V1_IMPL=$(cat <<EOF
{
  "connection_plugin": "paramiko"
}
EOF
)

HOST_V1_IMPL=$(cat <<EOF
{
  "address": "localhost",
  "port": 22,
  "protocol": "tcp",
  "listenOptions": {
  	"bindUsingEdgeIdentity": true
   }
}
EOF
)

declare -a configs

# 1. Define ansible-target-discovery.v1 config-type:
ziti edge create config-type \
	'ansible-target-discovery.v1'\
	"$ANSIBLE_TARGET_DISCOVERY_V1_SCHEMA"

# 2. Define ansible-ssh-ansible-target-discovery.v1 config:
configs+=($(ziti edge create config \
	   "$ANSIBLE_TARGET_DISCOVERY_V1_CONFIG_NAME" \
	   'ansible-target-discovery.v1' \
	   "$ANSIBLE_TARGET_DISCOVERY_V1_IMPL" \
	   --output-json | jq -r '.data.id'))

# 3. Define ansible-ssh-host.v1 config:
configs+=($(ziti edge create config \
	   "$HOST_V1_CONFIG_NAME" \
	   'host.v1' \
	   "$HOST_V1_IMPL" \
	   --output-json | jq -r '.data.id'))

# 4. Define ansible-ssh service
ziti edge create service \
	--configs "$(IFS=,; echo "${configs[*]}")" \
	--role-attributes "$ANSIBLE_SERVICE_ROLE_ATTRIBUTE" \
	--terminator-strategy "smartrouting" \
	"$ANSIBLE_SERVICE_NAME"

# 5. Define ansible-ssh-bind service-policy:
ziti edge create service-policy \
	"${ANSIBLE_SERVICE_NAME}-bind" \
	"Bind" \
	--identity-roles "#$ANSIBLE_TARGET_IDENTITY_ROLE_ATTRIBUTE" \
	--service-roles "#$ANSIBLE_SERVICE_ROLE_ATTRIBUTE" \
	--semantic "AllOf"
# 6. Define ansible-ssh-dial service-policy:
ziti edge create service-policy \
	"${ANSIBLE_SERVICE_NAME}-dial" \
	"Dial" \
	--identity-roles "#$ANSIBLE_CONTROLLER_IDENTITY_ROLE_ATTRIBUTE" \
	--service-roles "#$ANSIBLE_SERVICE_ROLE_ATTRIBUTE" \
	--semantic "AllOf"
```