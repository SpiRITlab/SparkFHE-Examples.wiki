Prerequisites: 
- Maven (version >= 3.3.9)
- Java8 (version >= jdk1.8.0_91.jdk)

For Linux users, you can run this script
```bash
https://raw.githubusercontent.com/SpiRITlab/SparkFHE-Examples/master/scripts/pre_install_debian.bash
```

Run the following commands
```bash
wget https://raw.githubusercontent.com/SpiRITlab/SparkFHE-Maven-Repo/master/TestDrive.bash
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