# Command Line Arguments
### usage: BluIrisCmdJ 
|                                          Short Version                                              |
|:-----------------------------------------------------------------------------------------------------:|
|[[-da](alerts-delete)] [[-gcc <arg>](camconfig-get-set)] [-gs] [-h] [-host <arg>] [[-j <arg>](camconfig-get-set)] [[-la <arg>](alerts-list)] [[-lad <arg>](alerts-list)] [-lc] [[-lf <arg>](log-file-level)] [[-ll <arg>](log-file-level)] [-lp] |
|[-lsch] [-p <arg>] [[-ptzbutton <arg>](ptz)] [[-ptzcam <arg>](ptz)] [-rct] [[-scc <arg>](camconfig-get-set)] [-sch <arg>] [-sp <arg>] [-ss <arg>] [-t <arg>] [-u <arg>] [-v] |

***

| command | description |
|:-------------------------------- |:---------------------------------- |
| [-da, --delete-alerts](alerts-delete)     | Delete all alerts. |
| [-gcc, --get-camconfig &lt;arg&gt;](camconfig-get-set)|  Get camera configuration: cam short name. |
| -gs, --get-status         | Get Blue Iris status: signal, active profile and schedule. |
| -h, --help                 | Show help. |
| -host, --host &lt;arg&gt; | Blue Iris host to connect to. |
| [-j, --jason &lt;arg&gt; ](camconfig-get-set)| Json for set-camconfig option. |
| [-la, --list-alerts &lt;arg&gt; ](alerts-list) | List alerts for camera short name. All cameras if arg is omitted. |
| [-lad, --list-alerts-date &lt;arg&gt; ](alerts-list) | List alerts from date (sql type) yyyy-mm-dd hh:mm e.g. 2020-03-27 23:05 |
| -lc, --list-cams               |  List all available cameras. |
| [-lf, --log-file  &lt;arg&gt;](log-file-level)|  log file name, eg. /home/jurek/log/myLog.log. |
| [-ll, --log-level &lt;arg&gt;](log-file-level)| Log levels: error, info, debug or trace. |
| -lp, --list-profiles           |  List all available profiles. |
| -lsch, --list-schedules        |  List all available schedules. |
| -p, --password &lt;arg&gt; | Password to use when connecting. |
| [-ptzbutton, --ptz-button &lt;arg&gt; ](ptz) |  PTZ Button Number: ptz-button to send to cam |
| [-ptzcam, --ptz-cam &lt;arg&gt; ](ptz)   |     PTZ camera-short-name to send PTZ Button Number: ptz-button to. |
| -rct, --reset-cams-stats  &lt;arg&gt; |    Reset statistics of for all cameras. |
| [-scc, --set-camconfig &lt;arg&gt; ](camconfig-get-set)|   Set camera configuration: cam short name. Use with --json option. |
| -sch, --set-schedule  &lt;arg&gt; |    Set current schedule: schedule name. |
| -sp, --set-profile &lt;arg&gt; |     Set current profile: profile name. |
| -ss, --set-signal &lt;arg&gt; |     Set current signal. |
| -t, --trigger &lt;arg&gt; |    Trigger camera: camera-short-name. |
| -u, --user &lt;arg&gt; |     User to use when connecting. |sql
| -v, --version               |     show BlueIrisCmdJ version. |sql

***
