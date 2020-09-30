# Instructions for Cloudlab.us
There are two parts to prepare a cloudlab.us cluster and run examples on this cluster. 
* Part 1 (on your laptop) is to initialize the cluster nodes according to these instructions, https://github.com/SpiRITlab/SparkFHE-Addon/tree/master/scripts/cluster/cloudlab
* Part 2 (on the master node in cloudlab) is to upload the crypto parameter files to HDFS and submit spark jobs.

## Part 1: On your laptop 
- make sure you have upload your public key to cloudlab.us. All operations are performed in password-less mode.
- git clone [SparkFHE-Addon](https://github.com/SpiRITlab/SparkFHE-Addon) to your laptop. 
- `cd SparkFHE-Addon/scripts/cluster/cloudlab`
Note, make sure the version of Spark used in the script is the same as the one in all VMs in the following scripts. Verify the installed Spark version on VMs in /. Typically, the current Spark version is given in the experiment profile description.
> - [init_cluster_nodes.bash](https://github.com/SpiRITlab/SparkFHE-Addon/blob/master/scripts/cluster/cloudlab/init_cluster_nodes.bash)     
> - [restart_cluster_nodes.bash](https://github.com/SpiRITlab/SparkFHE-Addon/blob/master/scripts/cluster/cloudlab/restart_cluster_nodes.bash)
> - [reset_cluster_nodes.bash](https://github.com/SpiRITlab/SparkFHE-Addon/blob/master/scripts/cluster/cloudlab/reset_cluster_nodes.bash)
- create "myUserName.txt" (only need to be created once) and update/create  "Manifest.xml" in `SparkFHE-Addon/scripts/cluster/cloudlab`; **Note**, NEVER commit these files into the repository.
- initialize the cluster nodes by ```bash init_cluster_nodes.bash```
> Optional:
>> - If you reboot the cluster nodes, you need to run ```bash restart_cluster_nodes.bash```
>> - If you want to reset HDFS folder on the cluster nodes, you can run ```bash reset_cluster_nodes.bash```


## Part 2: On the Master node in your experiment 
Note, we use Spark version `3.1.0-SNAPSHOT` as an example.
- ssh into the master node
- `cd /spark-3.1.0-SNAPSHOT-bin-SparkFHE/SparkFHE-Addon/scripts/spark-submit/cluster`
- upload crypto parameter files to Hadoop distributed file system within your cluster, ```sudo bash uploadSparkFHEaddon.bash```
- ```bash mySparkSubmitMesosCluster.bash <MasterNodeFullHostname or MasterNodeIpAddress>```
- Note, you need wait for KeyGenExample and then EncDecExample finished before proceeding to other examples.