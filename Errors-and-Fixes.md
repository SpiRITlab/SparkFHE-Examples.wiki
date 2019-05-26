## Errors on Linux

## Errors on Mac OS X
#### Failed to install the Boost package
```
Failed to build Boost. Build build engine
Consult 'bootstrap.log' for more details"
rm -rf $BOOST" command failed with exit code 1.
```
Refer to bootstrap.log file which can be found in: ```/Deps/Boost/```

If you see the following log output:cc: error: unable to find utility "clang", not a developer tool or in PATH
Then run
```
sudo xcode-select --switch /Library/Developer/CommandLineTools
```

#### Failed to run the demo due to wrong reference to libstdc++ library
```
Symbol not found: __ZNKSt7__cxx1115basic_stringbufIcSt11char_traitsIcESaIcEE3strEv Referenced from: /SparkFHE/spark-3.0.0-SNAPSHOT-bin-SparkFHE/libSparkFHE/lib/libSparkFHE.dylib Expected in: /usr/lib/libstdc++.6.dylib
```

Run the commands:
```
export LD_LIBRARY_PATH=/usr/local/lib:/usr/lib
sudo cp /usr/local/opt/gcc\@8/lib/gcc/8/libstdc++.6.dylib /usr/lib
```
In mac due to Apple System Integrity Protection /usr/lib is not editable.
So, to make it editable go to recovery mode and execute ```csrutil disable``` on terminal. 