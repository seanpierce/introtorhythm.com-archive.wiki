# live.introtorhtyhm.com

[live.introtorhythm.com:8000/stream](http://live.introtorhythm.com:8000/stream) and [live.introtorhythm.com:8433/stream](https://live.introtorhythm.com:8433/stream) are the urls that points to Intro To Rhythm's live stream. Port `8443` is the secure streaming url that should be used in all cases. Streams are managed using [icecast2](http://icecast.org/) installed on an Ubuntu server, separate from the server that hosts introtorhtyhm.com. The streaming urls opens an audio player in-browser and launches the stream automatically.

Streaming to this server requires applications:
1. [butt](https://danielnoethen.de/) can be configured to allow a connection to the server. When a streamer is ready to stream, they'll begin the stream from this application, which will update the status of the stream on the server and commence real-time streaming.
2. [ezstream](http://icecast.org/ezstream/) can be configured to stream a playlist directly to an icecast server through the command line (see below).

### icecast and ezstream
* restart icecast service: `sudo /etc/init.d/icecast2 restart`
* stop and start: replace "restart" with "stop" or "start" in the previous command
* start an ezstream service ([see docs](http://www.dataparadis.net/osp/gnu-linux-server/audio-gnu-linux-server/ezstream-icecast2-headless-audio-server/)):
    * `ezstream -c /path/to/config.xml &` (will run in the background forever - damn near impossible to stop)
    * `ezstream -c /path/to/config.xml` (will run for the duration of the terminal's life)

Stop an ezstream process in the terminal by finding the process' PID `$ ps -eaf | grep ezstream` then `$ kill [the PID]`

The status of the stream can be called by parsing the json response from [live.introtorhythm.com:8000/status-json.xsl](http://live.introtorhythm.com:8000/status-json.xsl) and [live.introtorhythm.com:8443/status-json.xsl](https://live.introtorhythm.com:8443/status-json.xsl) respectively.

More ezstream documentation can be found [here](https://www.mankier.com/1/ezstream).

### TOODs
N/A