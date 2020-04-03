# Command Line Arguments
### usage: BluIrisCmdJ 
|                                          Short Version         |
|:----------------------------------------------------------------------------|
| [[-ad](alerts-delete)] [[-al](alerts-list)] [[-ccd <arg>](camconfig-get-set)] [[-ccs <arg>](camconfig-get-set)] [[-cl](cams-list)] [[-cll](clips-list)] [[-cmd](cmd-post)] [[-cr](cams-reset-stats)] [[-h](help)] [[-host <arg>](host)] 
[[-j <arg>](json)] [[-l](logs-list)] [[-lf <arg>](log-file-level)] [[-ll <arg>](log-file-level)] | 
| [[-p <arg>](password)]  [-pl] [[-ptzb <arg>](ptz)] [[-ptzc <arg>](ptz)] [[-schl](schedules-list)] [[-stg](status-get-set)] [[-sts](status-get-set)] [[-t <arg>](trigger)] [[-u <arg>](user)] [[-v](version)] |

***

| command | description |
|:-------------------------------- |:---------------------------------- |
| [-ad, --alerts-delete](alerts-delete)     | Delete all alerts. |
| [-al, --alerts-list](alerts-list) | List alerts. Use --json for parameters. |
| [-ccg, --camconfig-get &lt;arg&gt;](camconfig-get-set)|  Get camera configuration: cam short name. |
| [-ccs, --camconfig-set &lt;arg&gt;](camconfig-get-set)|  Set camera configuration: cam short name. Use --json.|
| [-cl, --cams-list](cams-list)               |  List all available cameras. |
| [-cll, --clips-list](clips-list)            |  List clips in NEW folder. Use -json to specify parameters. |
| [-cmd, --cmd-post &lt;arg&gt;](cmd-post) | Generic command - can replace all others. Use -json to specify parameters. |
| [-cr, --cams-reset-stats](cams-reset-stats) |   Reset statistics of for all cameras. |
| [-h, --help](help)                 | Show help. |
| [-host, --host &lt;arg&gt;](host) | Blue Iris host to connect to. |
| [-j, --json &lt;arg&gt; ](json)| Json for --camconfig-set, --status-set options and --clips-list. |
| [-l, --logs-list](logs-list)|  List BI System log events. Use --json for parameters.|
| [-lf, --log-file  &lt;arg&gt;](log-file-level)|  log file name, eg. /home/jurek/log/BlueIrisCmdJ.log. |
| [-ll, --log-level &lt;arg&gt;](log-file-level)| Log levels: error, info, debug or trace. |
| [-p, --password &lt;arg&gt;](password) | Password to use when connecting. |
| [-pl, --profiles-list](profiles-list)       |  List all available profiles. |
| [-ptzb, --ptz-button &lt;arg&gt; ](ptz) |  PTZ Button Number: ptz-button to send to cam |
| [-ptzc, --ptz-cam &lt;arg&gt; ](ptz)   |     PTZ camera-short-name to send PTZ Button Number: ptz-button to. |
| [-schl, --schedules-list](schedules-list)       |  List all available schedules. |
| [-stg, --status-get](status-get-set)        | Get Blue Iris status: signal, active profile and schedule. |
| [-sts, --status-set](status-get-set)        | Set Blue Iris status: signal, active profile and schedule. Use --json. |
| [-t, --trigger &lt;arg&gt;](trigger) |    Trigger camera: camera-short-name. |
| [-u, --user &lt;arg&gt;](user) |     User to use when connecting. |
| [-v, --version](version)              |     show BlueIrisCmdJ version. |

***
