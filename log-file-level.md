# -lf, --log-file &lt;arg&gt;

Log file name, it may include directory eg. /home/jurek/log/mylog.log. Default value is blueiriscmdj.log.
Default log is in the application execution directory.

# -ll, --log-level &lt;arg&gt;	

Valid log levels: error, info, debug or trace. Default value is info.

# Example Use

* This will set log level to error, and log file to /home/jurek/log/mylog.log:

#### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password  --log-level error --log-file /home/jurek/log/mylog.log