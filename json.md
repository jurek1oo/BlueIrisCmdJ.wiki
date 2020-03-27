# -j, --json  &lt;arg&gt; 

Json with parameters for other options like:, --camconfig-set, --clips-list and others. Example of json &lt;arg&gt; for --camconfig-set:

#### '{"reset":false,"enable":true,"pause":0,"motion":true,"schedule":true,"ptzcycle":true, "ptzevents":true,"alerts":0"record":2}'

You NEED to have single quotes '' around json. If you do not, the double quotes around element names e.g. "reset" are stripped by cli. This will render json invalid.

You do not need to send all elements in the json. Json with only a few elements (or one) is valid. The commands using --json option will make assumptions about missing elements.

# Example Use

* This will give you camconfig for camera Ceiling1:

#### java -jar blueiriscmdj-?.?.?_SNAPSHOT-jar-with-dependencies.jar -host 192.168.1.42:8882 -u admin -p password --camconfig-get Ceiling1



