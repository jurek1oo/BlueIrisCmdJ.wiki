# -al, --alerts-list &lt;arg&gt; 	

List alerts for camera short name passed as argument. Optional argument is cam-short-name. If camera name argument is omitted, you get alerts for all the cameras in the BlueIris system. 

***

# -j, --json  &lt;arg&gt; 

Example of json &lt;arg&gt;:

#### '{"camera":"Ceiling1","startdate":"2020-03-27 23:05:00"}'

Check [--json](jspn) for format info.

| Element | Value e.g. | Description |
|:-------|:-----------------|:-------------------------|
|camera | "Ceiling1"| camera short name, for all cameras, omit this element or use "index".|
|startdate | "2020-03-27 23:05:00"  | List clips recorded after the [date/time](date-time-format). If you omit "startdate", 1970-01-01 00:00:00 is used. |

List alerts from the [date / time SQL date format](date-time-format) e.g. 2020-03-27 23:05:00.
Alerts are listed for camera specified in --json option.

If you omit the --json, you get alerts for all the time for all cameras in the BlueIris system. 

***

## Usage:
* This will give you all alerts for all the time and all the cameras in BlueIris system:

#### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password --alerts-list

* This will give you alerts for Ceiling1 camera with no time restrictions in BlueIris system:

#### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password --alerts-list --json '{"camera":"Ceiling1"}'

* This will give you alerts for Ceiling1 camera recorded after 11 PM 5 minutes, 2020 March 27.

#### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password --al Ceiling1 -ald "2020-03-27 23:05:00"

***