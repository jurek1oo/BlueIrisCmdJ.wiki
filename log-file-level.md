# -lf, --log-file &lt;arg&gt;

Log file name, it may include directory eg. /home/jurek/log/blueiriscmdj.log. Default value is blueiriscmdj.log in the directory you execute the application i.e ./blueiriscmdj.log.
You can omit this option and use the one in [config.properties](config-properties) file. 
The file has to be placed in the directory where the executable jar is located and executed.

# -ll, --log-level &lt;arg&gt;	

Valid log levels: error, info, debug or trace. Default value is info.
You can omit this option and use the one in [config.properties](config-properties) file. 
The file has to be placed in the directory where the executable jar is located and executed.

# Example Use

* This will set log level to error, and log file to /home/jurek/log/mylog.log:

#### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password  --log-level error --log-file /home/jurek/log/blueiriscmdj.log