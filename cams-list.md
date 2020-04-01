# -cl, --cams-list

List all available cameras in the BlueIris system. 

***

# Example Use

* This will give you information on all cameras in BlueIris system:

#### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password --cams-list

That is what I do get back is:

```
  "data": [
    {
      "optionDisplay": "Front-Watashi",
      "optionValue": "Front-Watashi",
      "active": true,
      "FPS": 20.17,
      "color": 8151097,
      "ptz": true,
      "audio": false,
      "width": 720,
      "height": 1280,
      "newalerts": 150,
      "lastalert": 114179706,
      "alertutc": 1585711632,
      "webcast": true,
      "isEnabled": true,
      "isOnline": true,
      "hidden": false,
      "tempfull": false,
      "type": 4,
      "profile": 1,
      "lock": 0,
      "pause": 0,
      "isPaused": false,
      "isRecording": false,
      "isManRec": false,
      "ManRecElapsed": 0,
      "ManRecLimit": 0,
      "isYellow": false,
      "isMotion": false,
      "isTriggered": false,
      "isNoSignal": false,
      "isAlerting": false,
      "nAlerts": 0,
      "nTriggers": 151,
      "nClips": 214,
      "nNoSignal": 33,
      "error": ""
    },
    {
      "optionDisplay": "Ceiling1",
      "optionValue": "Ceiling1",
      "active": true,
      "FPS": 0.00,
      "color": 8151097,
      "ptz": true,
      "audio": true,
      "width": 2048,
      "height": 1536,
      "newalerts": 0,
      "lastalert": -1,
      "alertutc": 1584856762,
      "webcast": true,
      "isEnabled": false,
      "isOnline": false,
      "hidden": false,
      "tempfull": false,
      "type": 4,
      "profile": -1,
      "lock": 0,
      "pause": 0,
      "isPaused": false,
      "isRecording": false,
      "isManRec": false,
      "ManRecElapsed": 0,
      "ManRecLimit": 0,
      "isYellow": false,
      "isMotion": false,
      "isTriggered": false,
      "isNoSignal": false,
      "isAlerting": false,
      "nAlerts": 0,
      "nTriggers": 0,
      "nClips": 0,
      "nNoSignal": 0,
      "error": ""
    }
  ]

```
