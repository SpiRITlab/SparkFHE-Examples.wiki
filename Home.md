# Installation
Prerequisite: 
 - Mac OSX: Homebrew (see https://brew.sh) and wget ($> brew install wget)

Run the following commands
```bash
wget https://github.com/SpiRITlab/SparkFHE-Maven-Repo/raw/master/TestDrive.bash
bash TestDrive.bash all
```
When this script finished, you should see a folder like "spark-3.0.0-SNAPSHOT-bin-SparkFHE". Then run the following commands to install all shared libraries as dependencies (Boost, GoogleTest, GMP, NTL, HELib, etc). Note, the "install_shared_libraries.bash" will take a while. 
```bash
cd spark-3.0.0-SNAPSHOT-bin-SparkFHE/SparkFHE-Addon/scripts/setup
bash install_shared_libraries.bash
```

# Run Demo code
After installed all dependencies, run the following command:
```bash
cd ../spark
bash mySparkSubmitLocal.bash
```

This script will generate key pair and example ciphertexts. Then, the script will perform two sets of FHE operations over encrypted data.



# Test Outputs
Note, you have to find these outputs from all the spark messages. If you don't care about the spark outputs, you may use "2 >/dev/null" to redirect them to the null device. 
* Basic FHE arithmetic over two encrypted numbers
```bash
enc(1) + enc(0)
enc(1) * enc(0)
enc(1) - enc(0)
```
You should be able to see the following from Spark's output:
```bash
Homomorphic Addition:1
Homomorphic Multiplication:0
Homomorphic Subtraction:1
```


* Dot-Product of two vectors of encrypted numbers
```bash
vec_a: (0,1,2,3,4) 
vec_b: (4,3,2,1,0)
```
You should be able to see the following from Spark's output:
```bash
Dot product: 10
```

# Run Demo in Clustered Environment 
If you would like to explore the option of running the above test example in a clustered environment, please go to the following [page](https://github.com/SpiRITlab/SparkFHE-Addon/blob/master/scripts/cluster/mesos_cluster_setup/README.md). 