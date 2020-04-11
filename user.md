# -u, --user	

User name setup on BlueIris (BI) system, to have access to BI web HTTP interface. 

You can omit this option and use the one in [config.properties](config-properties) file. 
The file has to be placed in the directory where the executable jar is located and executed.

***

# Example Use

* This will give you all profiles in BlueIris system:

#### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password --profiles-list