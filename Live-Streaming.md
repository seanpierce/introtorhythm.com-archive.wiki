# live.introtorhtyhm.com

[live.introtorhythm.com/stream](http://live.introtorhythm.com/stream) points to Intro To Rhythm's live stream. Streams are managed using [icecast2](http://icecast.org/) installed on an Ubuntu server, separate from the server that hosts introtorhtyhm.com. The streaming URL opens an audio player in-browser which launches the stream automatically.

Streaming to this server requires one of two applications:
1. [butt](https://danielnoethen.de/) can be configured to allow a connection to the server. When a streamer is ready to stream, they'll begin the stream from this application, which will update the status of the stream on the server and commence real-time audio streaming.
2. [ezstream](http://icecast.org/ezstream/) can be configured to stream a playlist directly to an Icecast server through the command line (see below).

## Setting up Icecast2 on Ubuntu

### Installation

```shell
sudo apt-get update
sudo apt-get install icecast2
# step through the icecast2 setup wizard
```

### Configuring the process to run on privileged ports

```shell
sudo nano /etc/icecast2/icecast.xml
```

Find the <security> section. Uncomment the <changeowner> section inside and make the following changes:

```xml
<security>
    <chroot>0</chroot>
    <changeowner>
        <user>icecast2</user>
        <group>icecast</group>
    </changeowner>
</security>
``` 

Set the operating system to launch icecast2 as the root user.

Open the service file:

```shell
sudo nano /etc/default/icecast2
```

Modify the USERID and GROUPID options so they match the following:

```config
USERID=root
GROUPID=root
```

### Starting and stopping icecast2

```shell
sudo systemctl start icecast2
sudo systemctl restart icecast2
sudo systemctl stop icecast2
```

## Using ezstream

### Installation

```shell
sudo apt-get install -y ezstream
```

### Basic usage

* start an ezstream service ([see docs](http://www.dataparadis.net/osp/gnu-linux-server/audio-gnu-linux-server/ezstream-icecast2-headless-audio-server/)):
    * `ezstream -c /path/to/config.xml &` (will run in the background forever - see below)
    * `ezstream -c /path/to/config.xml` (will run for the duration of the terminal's life)

Stop an ezstream process in the terminal by finding the process' PID `$ ps -eaf | grep ezstream` then `$ kill [the PID]`

The status of the stream can be called by parsing the JSON response from [live.introtorhythm.com:8000/status-json.xsl](http://live.introtorhythm.com:8000/status-json.xsl) and [live.introtorhythm.com:8443/status-json.xsl](https://live.introtorhythm.com:8443/status-json.xsl) respectively.

More ezstream documentation can be found [here](https://www.mankier.com/1/ezstream).