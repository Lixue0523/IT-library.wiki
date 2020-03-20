# Background
If you already have an application running in the cloud (AWS), in order to embrace the cloud-native Kubernetes like EKS, you may need to migrate to cloud-native Kubernetes platforms.

# Process
To migrate a production environment with minimal downtime, you can separate the whole migrations to two-phase.
phase1: migrate the main data when old env running. It will take much time for the first migration, but as your old env is still running. Gradually move the incremental data from the old environment to the new environment. Meanwhile, perform all possible testing, validation, and troubleshooting.
phase2: shutdown your product env, to make the last cycle of retore. -aim to keep the data consistency. You may only have a small amount of data to migrate, so the downtime is minimal. 
## RDS data
You back up your AWS RDS and EFS resources at the same time using "AWS Backup."
You can configure backup rules and resource assignment for both RDS and EFS in the same plan: 

You can configure backup rules according to your backup schedule, backup window, and lifecycle rules.
You can use resource assignments to specify resources to be backed up by the backup plan. Add your RDS and EFS to the assignments.

## NFS data
 
### mount old envs data to certain server.

#mount old environment efs content to current env's  /opt/src_share 
 mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2 <old environment efs dns>:/ /opt/src_share 

So it the new environment can access old env, you can mount the old NFS files to new env directly.

Sync using commands: rsync (can support breakpoint resume)

nohup rsync -avz /opt/src/data1/ /opt/des/data1/ --progress & 





# tips
## sed usage
|sed 's/PASS=//g'
