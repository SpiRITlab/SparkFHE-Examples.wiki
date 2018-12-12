You can download these packages and libraries from [our Maven repo](https://github.com/SpiRITlab/SparkFHE-Maven-Repo).

# [Spark Distribution](https://github.com/SpiRITlab/spark)
1. Our code is written based on the Spark 3.0.0-SNAPSHOT with Scala-2.12. Therefore, you will need to use a Spark distribution we released. <br>
[Download Spark-3.0.0-SNAPSHOT Distribution](https://github.com/SpiRITlab/SparkFHE-Maven-Repo/raw/master/spiritlab/sparkfhe/research/spark-3.0.0-SNAPSHOT-bin-SparkFHE.tgz)

2. Unzip the Spark package
```bash
$> tar vxzf spark-3.0.0-SNAPSHOT-bin-SparkFHE.tgz
```

Optionally, you may want to add Spark related scripts to your PATH (assuming you want to install spark to your home folder)
```bash
export PATH=~/spark-3.0.0-SNAPSHOT-bin-SparkFHE/bin:$PATH
```
then
```bash
$> source ~/.bashrc
```
Verify by
```bash
$> spark-submit --version
```
You should see the following output
```
Welcome to
      ____              __
     / __/__  ___ _____/ /__
    _\ \/ _ \/ _ `/ __/  '_/
   /___/ .__/\_,_/_/ /_/\_\   version 3.0.0-SNAPSHOT
      /_/
                        
Using Scala version 2.12.7, Java HotSpot(TM) 64-Bit Server VM, 1.8.0_91
Branch master
Compiled by user ph on 2018-12-12T14:30:06Z
Revision c091f90bfb63651eae9861e024f8a05bbc47dc5d
Url https://github.com/SpiRITlab/spark.git
Type --help for more information.
```



# [SparkFHE-Examples](https://github.com/SpiRITlab/SparkFHE-Examples)
You can download the jar file for SparkFHE examples from [here](https://github.com/SpiRITlab/SparkFHE-Maven-Repo/tree/master/spiritlab/sparkfhe/sparkfhe-examples/1.0-SNAPSHOT). Pick one that looks like 
```bash
sparkfhe-examples-1.0-20181207.083730.jar
```
Put the sparkfhe-examples jar file into spark-3.0.0-SNAPSHOT-bin-SparkFHE/jars/

# [SparkFHE Spark Plugin](https://github.com/SpiRITlab/SparkFHE-Plugin)
You can download the jar file for SparkFHE Spark Plugin from [here](https://github.com/SpiRITlab/SparkFHE-Maven-Repo/tree/master/spiritlab/sparkfhe/spark-fhe_2.12/1.0-SNAPSHOT). Pick one that looks like
```bash
spark-fhe_2.12-1.0-20181211.062907-1.jar
```
Put the spark-fhe jar file into spark-3.0.0-SNAPSHOT-bin-SparkFHE/jars/

# SparkFHE Java API and C++ shared library
For the SparkFHE Java API, you can download the jar file from [here](https://github.com/SpiRITlab/SparkFHE-Maven-Repo/tree/master/spiritlab/sparkfhe/sparkfhe-api/1.0-SNAPSHOT). You need to pick one looks like 
```bash
sparkfhe-api-1.0-20181207.083754.jar
```
Put the sparkfhe-api jar file into spark-3.0.0-SNAPSHOT-bin-SparkFHE/jars/


To download the appropriate SparkFHE shared library, you need to determine your hardware by running
```bash
$> mvn --version
```
you should see something like
```bash
OS name: "mac os x", version: "10.14.1", arch: "x86_64", family: "mac"
```

[MAC OSX (family:mac, arch:x86_64)](https://github.com/SpiRITlab/SparkFHE-Maven-Repo/raw/master/libSparkFHE/libSparkFHE-mac-x86_64.zip)
[Linux (family:unix, arch:amd64)](https://github.com/SpiRITlab/SparkFHE-Maven-Repo/blob/master/libSparkFHE/libSparkFHE-unix-amd64.zip)
