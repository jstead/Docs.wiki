/etc/drbd.d

grep "server1" *

Delete/Create new disk size single node

find disk to be reduced lvs |grep *servername*

e.g might be *servername-1-cfg/dat

change all drbd resources to secondary - make_vm_drbd_resources_secondary.sh z***

This will display the drbd disk id's

Down the disk that size is to be changes - drbdadm down *********-*-dat/cfg

lvremove /dev/diskconvm/servername-1-dat/cfg

zlvcreate -n *servername*-*-dat/cfg -LsizeG diskconvm

see if disk has been created lvs|grep servername

create metadata drbdadm create-md **disk id-*-dat/cgf

do drbdoverview and check disk is there 

Change the resources to primary ****_primary.sh z*** & check drbd overview 


If drbd-overview shows Unconfigured . . . . for all resources

/zyn/config then mv done_diskdd_init done_diskdd_init.bak

start drbd

change init.bak to init

start the zyn-synch-vm-status service



