# check&clean unused resources
As when you delete VMs, the created NIC or disks may not be deleted.

https://docs.microsoft.com/en-us/azure/virtual-machines/linux/find-unattached-disks

https://docs.microsoft.com/en-us/azure/virtual-machines/linux/find-unattached-nics

## how to script

# Audit
check who create the resources, search the resource Name, and check Event initiated by
https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/view-activity-logs
