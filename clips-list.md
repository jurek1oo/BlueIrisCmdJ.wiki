# -cll, --clips-list	

List clips for camera short name, startdate, enddate and tiles, passed in --json. All parameters are optional. If you ommit --json option, you get clips for all the cameras in the BlueIris system, for all time from 1970-01-01 00:00:00 till now. 

***

# -ald, --alerts-list-date &lt;arg&gt; 	

List alerts from the date / time (SQL date format) yyyy-mm-dd hh:mm e.g. 2020-03-27 23:05.
Once you specify --list-alerts-date option, you have to provide argument as the date/time parameter. Time part of the argument may be omitted. 00:00 time is assumed. Alerts are listed for camera specified in --list-alerts option.

24 hours clock is used. Your local Java time zone is used. if Blue Iris runs on system with different time zone, you can specify Java time zone on the command line.

#### java -Duser.timezone=EST -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin ...


If you omit the --alerts-list-date option, you get alerts for all the time, in the BlueIris system, restricted by --alerts-list cam-short-name. 

***

## Usage:
* This will give you all alerts for all time and all cameras in BlueIris system:

#### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password --alerts-list

* This will give you alerts for Ceiling1 camera with no time restrictions in BlueIris system:

#### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password --alerts-list Ceiling1

* This will give you alerts for Ceiling1 camera recorded after 11 PM 5 minutes, 2020 March 27.

#### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password --al Ceiling1 -ald "2020-03-27 23:05"

***