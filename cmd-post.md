# -cmd, --cmd-post  &lt;arg&gt; 

Http Post to BlueIris json API, where &lt;arg&gt; is the BI command name. The app will provide the BI login handshake issuing two 'login' command posts. This app will use your user name, password and create MD5 hash. To see exactly what is happening, set the app log level to debug (-ll debug). 

Your supplied 'cmd', is the third post call being made. You get back the BI response json. You have got to watch out, as sometimes BI response is result: fail, however a good data follows in json data elemnt. If you pass wrong parameters in json with your -cmd, BI will just responds with result: fail. Not much help there, try until your get your parameters correct. After your -cmd call, the app issues the final 'logout' post to BI.

Using just this one --cmd-post command, with the -json option, you can issue all other calls included in this app. You just need to figure out what command to use and what parameters to provide. 

To help you with the syntax, use House Logix website: BI Json API interface description at https://www.houselogix.com/docs/blue-iris/BlueIris/json.htm.

# -j, --json  &lt;arg&gt; 

Json with the parameters to be send with the cmd post.

# Example Use

java -jar target/blueiriscmdj-?.?.??_SNAPSHOT-jar-with-dependencies.jar --host 192.168.1.42:8882 --user admin --password jkab_723570 -cmd alertlist -j '{"startdate":1585587600}'

#### alertlist

1st to get date in seconds:

* -date2sec "2020-04-01 04:26:40"

2nd get the alerts for all the BI cameras:

* -cmd alertlist -j '{"camera":"index","startdate":1585690000}'

#### camconfig

* -cmd camconfig -j '{"camera":"Ceiling1"}'

Pause and un-pause the camera Ceiling1

* -cmd camconfig -j '{"camera":"Ceiling1","pause":-1}'

* -cmd camconfig -j '{"camera":"Ceiling1","pause":0}'

#### camlist

* -cmd camlist 

#### cliplist

* -cmd cliplist -j '{"camera":"index"}'

#### log

* -cmd log

#### ptz

* -cmd ptz -json={"camera":"Front-Watashi", "button":0, "updown":1}

#### status

* -cmd status -json '{"signal":1, "profile":1}'

#### sysconfig

* -cmd sysconfig -json '{"archive":false, "schedule":false}'

#### trigger

* -cmd trigger -json '{"camera":"Front-Watashi"}'

-------------------------------------------------------------------------








