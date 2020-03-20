# mount disks
## VM startup 
save your mount info to the configuration faile /etc/fstab, so when VM restart the mount point will not lost。
echo "/dev/sdc1     /var/lib/pgsql   xfs    defaults     0 0" >> /etc/fstab
