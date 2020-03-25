# -ccg, --camconfig-get  &lt;arg&gt; 

Get camera configuration, where &lt;arg&gt; is camera short name.

# -ccs, --camconfig-set  &lt;arg&gt; 

Set camconfig for given &lt;arg&gt; camera short name. Json with parameters need to be provide with --json option.

# -j, --json  &lt;arg&gt; 

Json with parameters to be set as well, if you using --camconfig-set option. Example of json &lt;arg&gt;:

#### '{"reset":false,"enable":true,"pause":0,"motion":true,"schedule":true,"ptzcycle":true, "ptzevents":true,"alerts":0"record":2}'

"reset" can be set to true or 1, or false - 0. Both numbers and text work. The same with "enable" and "motion" elements.

You NEED to have single quotes '' around json. If you do not, the double quotes around element names e.g. "reset" are stripped by cli. This will render json invalid.

You do not need to send all elements in the json. Json with only a few elements (or one) is valid. 

| Element | Value | Description |
|:-------|:-----------------|:-------------------------|
|reset | true | reset the camera |
|enable | true or false  | enable or disable the camera |
|pause | n  | sends a pause command, and returns a value in seconds |
|  | -1 | pause indefinitely |
|  |  0 | un-pause |
|  | 1..3 |  add 30 seconds, 1 minute, 1 hour to the pause time |
|motion | true or false enable or disable the motion detector |
|schedule | true or false enable or disable the camera's custom schedule |
|ptzcycle | true or false enable or disable the preset-cycle feature |
|ptzevents | true or false enable or disable the PTZ event schedule |
|alerts | n sets the corresponding alert function |
|record | n sets the corresponding record function |

# Example Use

* This will give you camconfig for camera Ceiling1:

#### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password --camconfig-get Ceiling1

* This will disable camera Ceiling1:

#### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password --camconfig-set Ceiling1 --json {"enable":false}

# Comment

This is a strange one. You can set camera enable status to 0 or 1 (false and true). How ever you do not get enable status in returning json (camconfig-get). On BI screen you can see the set command works, as the cam is disabled/enabled. I still have to figure out, how to get this info via http.

Here is what you get from BI after you send '{"enable": 1}' json:
{
  "result": "success",
  "session": "3b2873501b1d685863782e5072d46882",
  "data": {
    "profile": 0,
    "lock": 0,
    "pause": 0,
    "push": false,
    "audio": true,
    "motion": true,
    "schedule": false,
    "ptzcycle": false,
    "ptzevents": false,
    "alerts": 0,
    "output": false,
    "setmotion": {
      "audio_trigger": false,
      "audio_sense": 10000,
      "usemask": true,
      "sense": 10480,
      "contrast": 40,
      "showmotion": 2,
      "shadows": true,
      "luminance": false,
      "objects": true,
      "maketime": 10,
      "breaktime": 100
    },
    "record": 2
  }
}

