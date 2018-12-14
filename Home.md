Recommended:
- Ubuntu 18.04 LTS

Prerequisites: 
- Maven (version >= 3.3.9)
- openjdk-8-jdk and oracle-java8-installer
- unzip libz-dev git vim build-essential m4 libpcre3-dev gcc-8 g++-8 cmake gradle python-dev 

For Linux users, you can run this script
```bash
wget https://raw.githubusercontent.com/SpiRITlab/SparkFHE-Examples/master/scripts/pre_install_debian.bash
bash pre_install_debian.bash
```
Mac OSX users can install these packages using Homebrew.

Install shared libraries
```bash
wget https://raw.githubusercontent.com/SpiRITlab/SparkFHE-Examples/master/scripts/install_shared_libraries.bash
bash install_shared_libraries.bash
```

Run the following commands
```bash
wget https://github.com/SpiRITlab/SparkFHE-Maven-Repo/raw/master/TestDrive.bash
bash TestDrive.bash
```

When this script finished, you should see a folder like "spark-3.0.0-SNAPSHOT-bin-SparkFHE". Then
```bash
cd spark-3.0.0-SNAPSHOT-bin-SparkFHE/scripts
bash mySparkSubmit.bash
```

This script will generate key pair and example ciphertexts. Then, the script will perform two sets of FHE operations over encrypted data.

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