# -al, --alerts-list &lt;arg&gt; 	

List alerts for camera short name passed as argument. Optional argument is cam-short-name. If camera name argument is omitted, you get alerts for all the cameras in the BlueIris system. 

***

# -ald, --alerts-list-date &lt;arg&gt; 	

List alerts from the [date / time SQL date format](date-time-format) e.g. 2020-03-27 23:05:00.
Once you specify --list-alerts-date option, you have to provide argument as the date/time parameter. Alerts are listed for camera specified in --list-alerts option.

If you omit the --alerts-list-date option, you get alerts for all the time, in the BlueIris system, restricted by --alerts-list cam-short-name. 

***

## Usage:
* This will give you all alerts for all time and all cameras in BlueIris system:

#### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password --alerts-list

* This will give you alerts for Ceiling1 camera with no time restrictions in BlueIris system:

#### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password --alerts-list Ceiling1

* This will give you alerts for Ceiling1 camera recorded after 11 PM 5 minutes, 2020 March 27.

#### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password --al Ceiling1 -ald "2020-03-27 23:05:00"

***