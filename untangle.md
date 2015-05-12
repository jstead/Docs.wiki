Logs

uvm.log


Change IP address of eth0

not in couch

cd /etc/xen/sx  
grep "znetmgr" *  
vi Filename  
change eth0  
192.168.100.*  
gw 192.168.100.00  
sn 255.255.255.0  

Then run dom0xs.sh



Add alisas to interface

sudo ip a a 173.194.66.147/32 dev eth1

add ip 193.194.66.147 to eth1