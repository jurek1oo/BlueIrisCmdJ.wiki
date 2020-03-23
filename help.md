# -h, --help

List Help for all commands. 

***

# Example Use

* This will help:

#### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password --help

***************** This listing may not be up to date *******************************

usage: BluIrisCmdJ [-ad] [-al <arg>] [-ald <arg>] [-ccg <arg>] [-ccs <arg>]
       [-cl] [-cr] [-h] [-host <arg>] [-j <arg>] [-lf <arg>] [-ll <arg>] [-p
       <arg>] [-pl] [-ptzb <arg>] [-ptzc <arg>] [-schl] [-stg] [-sts] [-t <arg>]
       [-u <arg>] [-v]
----------------------------------
 -ad,--alerts-delete             Delete all alerts.
 -al,--alerts-list <arg>         List alerts for camera short name, optional.
 -ald,--alerts-list-date <arg>   List alerts from date (sql type) yyyy-mm-dd
                                 hh:mm e.g. 2020-03-27 23:05
 -ccg,--camconfig-get <arg>      Get camera configuration: cam short name.
 -ccs,--camconfig-set <arg>      Get camera configuration: cam short name. Use
                                 -json.
 -cl,--cams-list                 List all avaiable cameras.
 -cr,--cams-reset-stats          Reset statistics of for all cameras.
 -h,--help                       show help.
 -host,--host <arg>              Blue Iris host to connect to.
 -j,--json <arg>                 Json for options: -camconfig-set or
                                 -status-set. Check project Github wiki for
                                 help.
 -lf,--log-file <arg>            log file name, eg. /temp/BlueIrisCmdJ.log.
 -ll,--log-level <arg>           Log level: error, info, debug or trace.
 -p,--password <arg>             Password to use when connecting.
 -pl,--profiles-list             List all available profiles.
 -ptzb,--ptz-button <arg>        PTZ Button Number: ptz-button to send to cam
 -ptzc,--ptz-cam <arg>           PTZ camera-short-name to send PTZ Button
                                 Number: ptz-button to.
 -schl,--schedules-list          List all avaiable schedules.
 -stg,--status-get               Get Blue Iris status: signal, active profile
                                 and schedule
 -sts,--status-set               Set Blue Iris status: signal, active profile
                                 or/and schedule. Use -json.
 -t,--trigger <arg>              Trigger camera: camera-short-name.
 -u,--user <arg>                 User to use when connecting.
 -v,--version                    show BlueIrisCmdJ version.

----------------------------------

PTZ Numbers:
#0: Pan left#1: Pan right
#2: Tilt up
#3: Tilt down
#4: Center or home (if supported by camera)
#5: Zoom in
#6: Zoom out
#8..10: Power mode, 50, 60, or outdoor
#11..26: Brightness 0-15
#27..33: Contrast 0-6
#34..35: IR on, off
#101..120: Go to preset position 1..20

***************** This listing may not be up to date *******************************


