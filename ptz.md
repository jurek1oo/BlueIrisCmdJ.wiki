# -ptzcam, --ptz-cam <arg>

PTZ camera to send PTZ Button Number: ptz-button to it. Mandatory argument is the camera-short-name.

# -ptzbutton, --ptz-button <arg> 
Mandatory argument is the button number.
Both options (--ptz-cam and --ptz-button) need to be present, if one of them is present, on the command line.

| Button Number | Description |
|:------ |:--------- |
|  #0: | Pan left |
|  #1: | Pan right |
|  #2: | Tilt up |
|  #3: | Tilt down |
|  #4: | Center or home (if supported by camera) |
|  #5: | Zoom in |
|  #6: | Zoom out |
|  #8..10: | Power mode, 50, 60, or outdoor |
|  #11..26: | Brightness 0-15 |
|  #27..33: | Contrast 0-6 |
|  #34..35: | IR on, off |
|  #101..120: | Go to preset position 1..20 |


# Example Use

* This will pan camera Ceiling1 left:

#### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password --ptz-cam Ceiling1 --ptz-button 0

