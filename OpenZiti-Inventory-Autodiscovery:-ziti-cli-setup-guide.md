NOTE:
-----
 
Please read through the overview before stepping through this setup guide.

The naming of objects below is required in some cases, and up to the user in others. The overview describes these accordingly.

Steps:
------

1) Define `ansible-target-discovery.v1` config-type:
2) Define `sample-impl-ansible-target-discovery.v1` config:
3) Define `host.v1` config:
4) Define `ansible-ssh` service:
5) Define `ansible-ssh-bind` service-policy:
6) Define `ansible-ssh-dial` service-policy:
7) Define `identities` for each ansible target to match the `inventory_hostname` in ansible
8) Define `identities` for each ansible controller

