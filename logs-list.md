# -l, --logs-list	

List BI System log events. Use startdate passed in --json to limit log size. Json parameters are optional. If you ommit --json option, you get all log events, for all time from 1970-01-01 00:00:00 till now. 

***

# -j, --json  &lt;arg&gt; 

Example of json &lt;arg&gt;:

#### '{"startdate":"2020-03-27 00:00:00"}'

Check [--json](json) and [date / time format](date-time-format) for examples.

| Element | Value e.g. | Description |
|:-------|:-----------------|:-------------------------|
|startdate | "2020-03-01 00:00:00"  | Events logged after the [date/time](date-time-format). If you omit "startdate", 1970-01-02 00:00:00 is used. |

# Example Use

* This will give you list of all the log events in BI system:

#### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password --logs-list

* This will give list all the log events in BI system, logged from "2020-03-01 00:00:00" until now:

#### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password --logs-list --json '{"startdate": "2020-03-01"}'

### [Check Date / Time Format](date-time-format)

* An example output:
```
[
{
    "date":1585298640
    "localdatetime":2020-03-27T15:44
    "count":"568"
    "level":"10"
    "obj":"admin"
    "msg":"192.168.1.36: Logout, 0:00"
}
,
{
    "date":1585298639
    "localdatetime":2020-03-27T15:43:59
    "count":"4"
    "level":"0"
    "obj":"App"
    "msg":"Current schedule: Default"
}
{
    "date":1585279231
    "localdatetime":2020-03-27T10:20:31
    "level":"3"
    "obj":"Ceiling1"
    "msg":"EXTERNAL"
}
,
{
    "date":1585278204
    "localdatetime":2020-03-27T10:03:24
    "count":"11"
    "level":"1"
    "obj":"Clips"
    "msg":"MoveFile 2: C:\Users\Jurek\Dropbox\BI\New\Front-Watashi.20200325_155001.bvr"
}
]
```
The "localdatetime":2020-03-27T10:03:24 is the app translation of the epoch seconds 1585278204 to the system local timezone date.

# Comment

BI returns all events, and is not using startdate. I check in the app, the event log date and if it is not within the period, I ignore it. 

***