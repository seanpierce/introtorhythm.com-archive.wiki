# live.introtorhtyhm.com

[live.introtorhythm.com:8000/stream](http://live.introtorhythm.com:8000/stream) is the url that points to Intro To Rhythm's live stream. Streams are managed using [icecast2](http://icecast.org/) installed on an Ubuntu server, separate from the server that hosts introtorhtyhm.com. The streaming url opens an audio player in-browser and launches the stream automatically.

Streaming to this server requires a application called [butt](https://danielnoethen.de/). butt can be configured to allow a connection to the server. When a streamer is ready to stream, they'll begin the stream from this application, which will update the status of the stream on the server and commence real-time streaming.

### icecast and ezstream
* restart icecast service: `sudo /etc/init.d/icecast2 restart`
* stop and start: replace "restart" with "stop" or "start" in the previous command
* start an ezstream service ([see docs](http://www.dataparadis.net/osp/gnu-linux-server/audio-gnu-linux-server/ezstream-icecast2-headless-audio-server/)):
    * `ezstream -c /path/to/config.xml &` (will run in the background forever - damn near impossible to stop)
    * `ezstream -c /path/to/config.xml` (will run for the duration of the terminal's life)

The status of the stream can be called by parsing the json response from [http://live.introtorhythm.com:8000/status-json.xsl](http://live.introtorhythm.com:8000/status-json.xsl).

### TOODs
* Create a front-end method which calls the streaming url at some interval to check for the status of the live stream.
    * if a live stream is available, indicate that to the user by displaying some call-to-action, ie: "Now Live!"
    * Allow the user to click through to the streaming url from the aforementioned call-to-action
    * if the stream is not active, take no action
* butt allows for the entry of track names. Consider adding track names to the site in real time.
* purchase single-domain SSL certificate for live.introtorhythm.com