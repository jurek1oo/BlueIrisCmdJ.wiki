# -stg, --status-get 

Get status: signal, active profile, active schedule.

# -sts, --status-set 

Set signal, active profile, active schedule, with parameters in json. Use --json option.

# -j, --json  &lt;arg&gt; 

Json with parameters to be set by --status-set option. Example of json &lt;arg&gt;:

#### '{"signal":1,"profile":1,"schedule":"Default"}'

* Signal 0 - red, 1 - green, 2 - yellow.
* Profile 0-7 (in my BI system: 1 - AtHome, 2 - OnTheRoad).
* Schedule - Default, plus any new names you added to BI System.

You NEED to have single quotes ' ' around json. If you do not, the double quotes around element names .g. "signal" are stripped by cli. 

You do not need to send all elements in the json. Json with only a few elements (or one) is valid as well. 

# Example Use

* This will give you system status json result.

#### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password --status-get

* This will set system active profile to 1:

#### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password --status-set -j '{"profile":1}'

