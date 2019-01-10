# Installation
Run the following commands
```bash
wget https://github.com/SpiRITlab/SparkFHE-Maven-Repo/raw/master/TestDrive.bash
bash TestDrive.bash all
```
When this script finished, you should see a folder like "spark-3.0.0-SNAPSHOT-bin-SparkFHE". Then run the following commands to install all build tools. 
```bash
cd spark-3.0.0-SNAPSHOT-bin-SparkFHE/SparkFHE-Addon/setup/scripts
bash pre_install_debian.bash
```
We recommend the following OS and Prerequisites. Mac OSX users can install these packages using Homebrew.
- Mac OSX and Ubuntu 18.04 LTS
- Maven (version >= 3.3.9)
- openjdk-8-jdk and oracle-java8-installer
- unzip libz-dev git build-essential m4 libpcre3-dev gcc-8 g++-8 cmake python-dev 


After, we need to install shared libraries as dependencies (Boost, GoogleTest, GMP, NTL, HELib, etc)
```bash
cd setup
bash install_shared_libraries.bash
```

# Run Demo code
After installed all dependencies, run the following command:
```bash
cd spark
bash mySparkSubmitLocal.bash
```

This script will generate key pair and example ciphertexts. Then, the script will perform two sets of FHE operations over encrypted data.

# Test Outputs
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