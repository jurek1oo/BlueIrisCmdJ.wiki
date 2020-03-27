# -cll, --clips-list	

List clips for camera short name, startdate, enddate and tiles, passed in --json. All parameters are optional. If you ommit --json option, you get clips for all the cameras in the BlueIris system, for all time from 1970-01-01 00:00:00 till now. 

***

# -j, --json  &lt;arg&gt; 

Example of json &lt;arg&gt;:

#### '{"camera":"Ceiling1","startdate":"2020-03-01 00:00:00","enddate":"2020-03-27 23:59:59","tiles":false}'

You NEED to have single quotes '' around json. If you do not, the double quotes around element names e.g. "camera" are stripped by cli. This will render json invalid.

You do not need to send all elements in the json. Json with only a few elements (or one) is valid. 

| Element | Value e.g. | Description |
|:-------|:-----------------|:-------------------------|
|camera | "Ceiling1"| camera short name, for all cameras, omit this element or use "index".|
|startdate | "2020-03-01 00:00:00"  | List clips recorded after the date/time. If you omit "startdate", 1970-01-01 is used. |
|enddate | "2020-03-27 22:59:50"  | List clips recorded before the date/time. If you omit "enddate", the current system date / time is used. |
| tiles | false | List only one clip per day. |

# Example Use

* This will give you list of all the clips in BI system:

#### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password --clips-list

* This will give list all the clips for camera Ceiling1 in BI system:

#### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password --clips-list --json '{"camera":"Ceiling1"}'

* This will give list all the clips for camera Ceiling1 in BI system, recorded from "2020-03-01 00:00:00" until now:

#### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password --clips-list --json '{"camera":"Ceiling1", "startdate": "2020-03-01"}'

* This will give list all the clips for camera Ceiling1 in BI system, recorded from "2020-03-01 00:00:00" until  "2020-03-20 18:30:00":

#### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password --clips-list --json '{"camera":"Ceiling1", "startdate": "2020-03-01", "enddate":"2020-03-20 18:30:00"}'

* This will give list all the clips for camera Ceiling1 in BI system, recorded from "2020-03-01 00:00:00" until  "2020-03-20 18:30:00", with one clip per day listed:

#### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password --clips-list --json '{"camera":"Ceiling1", "startdate": "2020-03-01", "enddate":"2020-03-20 18:30:00", "tiles":true}'

### Date / Time Format

The date / time is in SQL date format, yyyy-MM-dd hh:mm:ss e.g. 2020-03-27 23:05:59.
The time part of the argument may be omitted, 00:00:00 time is assumed. Hence valid date/times are:
| value entered | used value |
|:-------|:-----------------|
| 2020-03-27 |  2020-03-27 00:00:00 |
| 2020-03-27 23 |  2020-03-27 23:00:00 |
| 2020-03-27 23:45 |  2020-03-27 23:45:00 |
| 2020-03-27 23:45:15 |  2020-03-27 23:45:15 |

24 hours clock is used. Your local Java time zone is used. if Blue Iris runs on system with different time zone, you can specify Java time zone on the command line.

#### java -Duser.timezone=EST -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin ...


***