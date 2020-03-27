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
|startdate | "2020-03-01 00:00:00"  | List clips recorded after the [date/time](date-time-format). If you omit "startdate", 1970-01-01 00:00:00 is used. |
|enddate | "2020-03-27 22:59:50"  | List clips recorded before the [date/time](date-time-format). If you omit "enddate", the current system date / time is used. |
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

### [Check Date / Time Format](date-time-format)

* An example output:
```
{
"camera":"Front-Watashi"
"path":"@112890754.bvr"
"offset":0
"date":1585128548
"localdatetime":2020-03-25T16:29:08
"color":8151097
"flags":0
"res":"720x1280"
"msec":10284
"filesize":"11sec (1.17M)"
"filetype":"bvr H264 Stored"
}
,
{
"camera":"Front-Watashi"
"path":"@112884127.bvr"
"offset":0
"date":1585128541
"localdatetime":2020-03-25T16:29:01
"color":8151097
"flags":0
"res":"720x1280"
"msec":604
"filesize":"01sec (115K)"
"filetype":"bvr H264 Stored"
}
```
The "localdatetime":2020-03-25T16:29:01 is the app translation of the epoch seconds from 1970-01-01 00:00:00 to the system local timezone date.

# Comment

This is another strange one. Somehow BI returns all clips, despite the limit of startdate and enddate in the request json parameters. To solve the issue, I check in the app, the clip creation date and if it is not within the period, I ignore it. 

***