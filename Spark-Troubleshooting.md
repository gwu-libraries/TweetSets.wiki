#### Spark loader cannot find file
1. Make sure the NFS mounts for the `dataset_loading` and `tweetset_data/full_datasets` directories are accessible from all nodes in the cluster. The directories need to be mounted **before** starting the Spark Docker containers in order that they be available within said containers. 

#### Spark master cannot connect to worker
1. Check `docker logs ts_spark-master_` and (on each worker node) `docker logs ts_spark-worker_1` to look for connection problems. Restarting all the Spark containers may resolve this problem. Workers should be started before the master node.