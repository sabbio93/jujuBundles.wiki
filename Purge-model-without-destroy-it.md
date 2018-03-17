$ `juju status | grep "jujucharms"| awk -F" " '{print $1}'| while read app; do juju remove-application $app; done`
$ `juju remove-machine --force 2 3 4` (only main machine no lxd)