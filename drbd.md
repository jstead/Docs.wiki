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



WFconnection 

follow instructions on github, if not syncing because of WFconnection on a cluster after potential split brain

on bad side disconnect the resource and then attempt to connect on the good side

if above doesn't work, then disconnect resource and use drbdadm connect --discard-my-data on bad side then connect on good side

if above doesn't work may need to down the resource then use create-md to recreate the meta data







