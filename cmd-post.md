# -cmd, --cmd-post  &lt;arg&gt; 

Http Post to BlueIris json API, where &lt;arg&gt; is the BI command name. The app will provide the BI login handshake issuing two 'login' command posts. The 'cmd' is the third call being made. The last is the final 'logout' post to BI.

Using just this one --cmd-post command, and the following -json option, you can issue all the calls included in this app. You just need to figure out what command to use and what -json elements to provide. 

To help you with the syntax, use House Logix website: BI Json API interface description at https://www.houselogix.com/docs/blue-iris/BlueIris/json.htm.

# -j, --json  &lt;arg&gt; 

Json with the parameters to be send with the cmd post.

Examples:


# Example Use

java -jar target/blueiriscmdj-1.2.20_SNAPSHOT-jar-with-dependencies.jar --host 192.168.1.42:8882 --user admin --password jkab_723570 -cmd alertlist -j '{"startdate":1585587600}'

#### alertlist

1st to get date in seconds:

-date2sec "2020-03-31"

2nd get thealerts:

-cmd alertlist -j '{"startdate":1585587600}'

#### alertlist

2nd get thealerts:

-cmd alertlist -j '{"startdate":1585587600}'
