# date and time format	

SQL date format is used with 24 hours clock.

#### yyyy-MM-dd hh:mm:ss e.g. "2020-03-27 23:05:59"

The time part of the argument may be omitted, 00:00:00 time is assumed. Hence the valid date/times are:

| value entered | used value |
|:-------|:-----------------|
| 2020-03-27 |  2020-03-27 00:00:00 |
| 2020-03-27 23 |  2020-03-27 23:00:00 |
| 2020-03-27 23:45 |  2020-03-27 23:45:00 |
| 2020-03-27 23:45:15 |  2020-03-27 23:45:15 |
| 2020-03 |  Not valid. You get error message: date has to be 10 chars long. |
| 2020-3-1 |  Not valid. You get error message: date has to be 10 chars long. |

Your local Java default time zone is used. If Blue Iris runs on system with different time zone, you can specify Java time zone on the command line.

#### java -Duser.timezone=EST -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin ...


***