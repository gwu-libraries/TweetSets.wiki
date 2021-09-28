## Spark
### Spark loader cannot find file
1. Make sure the NFS mounts for the `dataset_loading` and `tweetset_data/full_datasets` directories are accessible from all nodes in the cluster. The directories need to be mounted **before** starting the Spark Docker containers in order that they be available within said containers. 

### Spark master cannot connect to worker
1. Check `docker logs ts_spark-master_` and (on each worker node) `docker logs ts_spark-worker_1` to look for connection problems. Restarting all the Spark containers may resolve this problem. Workers should be started before the master node.

## Custom datasets
### Determining how many datasets are in progress of being generated
```
cd /storage/datasets
find . -name "generate_tasks.json" | wc -l

```
### Revoking an export
1. `curl -X POST localhost:5555/api/task/revoke/<task-id>?terminate=true`
2. Once revoked, remove the `generate_tasks.json` file. This helps with accurately count in-process datasets later.

## Elasticsearch
Use [ElasticHQ](https://hub.docker.com/r/elastichq/elasticsearch-hq/) locally as a monitoring tool. Runs as a docker container. 
1. `docker run -p 5000:5000 elastichq/elasticsearch-hq`
2. Access with: `http://localhost:5000`
3. Provide TweetSets primary VM address, port 9200, using http not https. 

