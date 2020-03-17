# -la, --list-alerts &lt;arg&gt; 	

List alerts for camera short name passed as argument. Optional argument is cam-short-name. If camera name argument is omitted, you get alerts for all the cameras in the BlueIris system. 

***

# -lad, --list-alerts-date &lt;arg&gt; 	

List alerts from the date / time (SQL date format) yyyy-mm-dd hh:mm e.g. 2020-03-27 23:05.
Once you specify --list-alerts-date option, you have to provide argument as the date/time parameter. Time part of the argument may be omitted. 00:00 time is assumed. Alerts are listed for camera specified in --list-alerts option.

24 hours clock is used. Your local Java time zone is used. if Blue Iris runs on system with different time zone, you can specify Java time zone on the command line.

java -Duser.timezone=EST -jar blueiriscmdj-1.1.50_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin ...


If you omit the --list-alerts-date option, you get alerts for all the time, in the BlueIris system, restricted by --list-alerts cam-short-name. 

***

## Usage:
* This will give you all alerts for all time and all cameras in BlueIris system:

java -Duser.timezone=EST -jar blueiriscmdj-1.1.50_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password --list-alerts

* This will give you alerts for Ceiling1 camera with no time restrictions in BlueIris system:

java -Duser.timezone=EST -jar blueiriscmdj-1.1.50_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password --list-alerts Ceiling1

* This will give you alerts for Ceiling1 camera recorded after 11 PM 5minutes, 2020 March 27.

java -Duser.timezone=EST -jar blueiriscmdj-1.1.50_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password --la Ceiling1 -lad "2020-03-27 23:05"

***



