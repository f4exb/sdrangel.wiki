# Introduction
Starting with version 4 (v4.0.0) it is a fully implemented feature with support of nearly all plugins:

* Channel Rx: AM, BFM, DSD, NFM, SSB, WFM demodulators and UDP source.
* Channel Tx: AM, ATV, NFM, SSB, WFM modulators and UDP sink.
* Sample sources: Airspy, AirspyHF, BladeRF, FCDPro, FCDPro+, File source, HackRF, LimeSDR, Perseus, PlutoSDR, RTL-SDR, SDRdaemon, SDRPlay, Test source (that's all of them)
* Sample sinks: BladeRF, File sink, HackRF, LimeSDR, PlutoSDR, SDRdaemon (that's all of them also)

The most graphical plugins: Channel analyzer and ATV related demods are not part of the deal but they are also very unlikely to be useful in a server. However for DATV support could be added in the future with a proper implementation of TS communication.

It is implemented as a new binary `sdrangelsrv` that is similar to `sdrangel` but does not fire up a GUI. This server mode binary has therefore no dependency on Qt Widgets nor OpenGL. Since it has no GUI its control is left entirely up to the web REST API interface. It also uses a different set of plugins with their GUI parts removed. These are placed in the `lib/pluginssrv` directory.

The main motivations are:

* open to third party development for custom GUI implementation thanks to the REST API.
* be able to run SDRangel on hardware without graphics (server).
* be used in sophisticated remote transponders or repeaters in a headless server configuration.
* possibility to use Docker technology to host SDRangel server instances in a distributed environment.
* using SDRdaemon for the RF device interface even more distributed architectures can be supported to share workload in a cluster.

This is distributed only in Linux packages.

# Controlling the process with supervisor

Supervisor is a Python package that makes it very easy to manage processes using a simple web interface

## In OpenSUSE

This was tested on a Raspberry Pi 3B under OpenSUSE LEAP 15.0

### Install supervisor

<pre>
sudo zypper in python2-pip
sudo pip install supervisor
</pre>

This creates `/usr/bin/supervisorctl` and `/usr/bin/supervisord` and is only the bare minimum.

### Create the service

Create `/etc/init.d/supervisord` with this content:

<pre>
#!/bin/sh
### BEGIN INIT INFO
# Provides:        supervisord
# Required-Start:  $network $syslog
# Required-Stop:   $network $syslog
# Default-Start:   2 3 4 5
# Default-Stop:    0 1 6
# Short-Description: Supervisor daemon
### END INIT INFO
# Do 'sudo systemctl daemon-reload' to implement and after each change to this file

. /lib/lsb/init-functions
DAEMON=/usr/bin/supervisord
PIDFILE=/var/run/supervisord.pid
CONF_FILE=/etc/supervisor/supervisord.conf
test -x $DAEMON || exit 5
test -f ${CONF_FILE} || exit 5

case $1 in
    start)
        echo -n "Starting supervisor service" "supervisord"
        /sbin/startproc $DAEMON -n -c ${CONF_FILE}
        rc_status -v
        ;;
    stop)
        echo -n "Stopping supervisor service" "supervisord"
        /sbin/killproc -TERM $DAEMON
        rc_status -v
        ;;
    restart|force-reload)
        $0 stop && sleep 2 && $0 start
        rc_status
        ;;
    status)
        /sbin/checkproc $DAEMON
        rc_status -v
        ;;
    *)
        echo "Usage: $0 {start|stop|restart|force-reload|status}"
        exit2
        ;;
esac
</pre>

give it execution permission:
<pre>
sudo chmod +x /etc/init.d/supervisord
</pre>

Setup the service
<pre>
sudo mkdir /var/log/supervisor
sudo systemctl enable supervisord
</pre>

### Configuration:

`sudo mkdir -p /etc/supervisor/conf.d`

Create `/etc/supervisor/supervisord.conf` with this content:
<pre>
; supervisor config file

[unix_http_server]
file=/var/run/supervisor.sock   ; (the path to the socket file)
chmod=0700                       ; sockef file mode (default 0700)

[supervisord]
user=root
logfile=/var/log/supervisor/supervisord.log ; (main log file;default $CWD/supervisord.log)
pidfile=/var/run/supervisord.pid ; (supervisord pidfile;default supervisord.pid)
childlogdir=/var/log/supervisor            ; ('AUTO' child log dir, default $TEMP)
logfile_maxbytes = 10MB
logfile_backups = 3
loglevel = info

[inet_http_server]
port = *:9001
;username = admin
;password = admin

[supervisorctl]
serverurl=unix:///var/run/supervisor.sock ; use a unix:// URL  for a unix socket

; the below section must remain in the config file for RPC
; (supervisorctl/web interface) to work, additional interfaces may be
; added by defining them in separate rpcinterface: sections
[rpcinterface:supervisor]
supervisor.rpcinterface_factory = supervisor.rpcinterface:make_main_rpcinterface

; The [include] section can just contain the "files" setting.  This
; setting can list multiple files (separated by whitespace or
; newlines).  It can also contain wildcards.  The filenames are
; interpreted as relative to this file.  Included files *cannot*
; include files themselves.

[include]
files = /etc/supervisor/conf.d/sdrangelsrv.conf
</pre>