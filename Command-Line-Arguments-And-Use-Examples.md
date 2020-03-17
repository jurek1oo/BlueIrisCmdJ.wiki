# Command Line Arguments And Use Examples
### usage: BluIrisCmdJ 
       [-cd <arg>] [-ce <arg>] [-debug] [-gcc <arg>] [-gs] [-h]
       [-host <arg>] [-la <arg>] [-lad <arg>] [-lc] [-lf <arg>] [-ll <arg>]
       [-lp] [-lsch] [-p <arg>] [-ptzbutton <arg>] [-ptzcam <arg>] [-sch <arg>]
       [-sp <arg>] [-ss <arg>] [-t <arg>] [-u <arg>] [-v]

***

| command | description |
|:-------------------------------- |:-------------------------------------------------- |
| -cd, --cam-disable &lt;arg&gt; | Camera disable: camera-short-name. |
| -ce, --cam-enable <arg>  | Camera enable: camera-short-name. |
| -debug, --debug          | Debug Log level - to be compatible with BlueIrisCmd. sets -ll debug. |
| -gcc, --get-camconfig <arg> |  Get camera configuration: cam short name. |
| -gs, --get-status         | Get Blue Iris status: signal, active profile and schedule. |
| -h, --help                 | Show help. |
| -host, --host <arg>        | Blue Iris host to connect to. |
| [-la, --list-alerts <arg>](list-alerts) | List alerts for camera short name. All cameras if arg is omitted. |
| [-lad, --list-alerts-date <arg>](list-alerts) | List alerts from date (sql type) yyyy-mm-dd hh:mm e.g. 2020-03-27 23:05 |
| -lc, --list-cams               |  List all available cameras. |
| -lf, --log-file <arg>          |  log file name, eg. /home/jurek/biLog.log. |
| -ll, --log-level <arg>         | Log level: error, info, debug or trace. |
| -lp, --list-profiles           |  List all available profiles. |
| -lsch, --list-schedules        |  List all available schedules. |
| -p, --password <arg>            | Password to use when connecting. |
| [-ptzbutton, --ptz-button](ptz-cam) |  PTZ Button Number: ptz-button to send to cam |
| [-ptzcam, --ptz-cam](ptz-cam)   |     PTZ camera-short-name to send PTZ Button Number: ptz-button to. |
| -sch, --set-schedule <arg>   |    Set current schedule: schedule name. |
| -sp, --set-profile <arg>    |     Set current profile: profile name. |
| -ss, --set-signal <arg>     |     Set current signal. |
| -t, --trigger <arg>          |    Trigger camera: camera-short-name. |
| -u, --user <arg>            |     User to use when connecting. |sql
| -v, --version               |     show BlueIrisCmdJ version. |sql

***




