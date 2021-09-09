The TweetSets loader (`tweetsets_loader.py`), when run with the `spark-create` command in a cluster installation, uses Apache Spark to load data to Elasticsearch and to create extracts of the full dataset. A shared filesystem is necessary for persisting data to disk from a Spark cluster. 

To set up an NFS between the nodes of the cluster, assuming the nodes are running the Ubuntu OS, you can use the following method (adapted from [these instructions](https://www.digitalocean.com/community/tutorials/how-to-set-up-an-nfs-mount-on-ubuntu-20-04)). Before starting you'll need the IP addresses of all nodes in the cluster.

1. Install the NFS server package on the primary node (henceforth the NFS **server**):
      ```
      sudo apt update
      sudo apt install nfs-kernel-server
      ```
2. Configure the directory to be exported. The following example usess a directory on the `/storage` volume.  
     a. Create a directory to share: `sudo mkdir /storage/dataset_loading`.  
     b. Set yourself as the directory's owner: `sudo chown usergroup:username /storage/dataset_loading`.  
     c. Edit the `/etc/exports` file: `sudo nano /etc/exports`.  
     d. Add a line at the bottom mapping a directory on the server to the client nodes, using the **client nodes' IP addresses**. The `no_root_squash` parameter is important; it will allow a Spark job, running as `root` on another node, to read/write from this directory.
    ```
    /storage/dataset_loading         xxx.xx.xx.xxx(rw,sync,no_root_squash,no_subtree_check)
    ```
3. Restart the NFS server: `sudo systemctl restart nfs-kernel-server`. (If you get an error from this command, you can view the service log by running `sudo journalctl -u nfs-server.service`).  

4. On each of the client nodes, install the `nfs-common` package: 
   ```
   sudo apt update
   sudo apt install nfs-common
   ```
5. Create a mount point on each client node  and mount the NFS directory (from the server) to that directory. In this case, I'm mounting the `dataset_loading` directory on the server node to the same directory on a client. (This operation will overwrite any data in the local directory if it exists.) Note that the IP address here is that of the **server** node.  
   ```
   sudo mkdir /storage/dataset_loading
   sudo mount xxx.xx.xx.xxx:/storage/dataset_loading /storage/dataset_loading
   ```
6. To persist this change on reboot, add the following line to the `/etc/fstab` file on each client node:
   ```
   xxx.xx.xx.xxx:/storage/dataset_loading      /storage/dataset_loading    nfs auto,nofail,noatime,nolock,intr,tcp,actimeo=1800 0 0
   ```