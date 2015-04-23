check status cat /proc/mdstat && mdadm --detail/md12*

check disk if its available fdisk -l /dev/sd*

Faster rebuild echo * (speed in kb/s) > /sys/block/md0/md/sync_speed_min