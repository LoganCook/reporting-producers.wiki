# Manual Installation

To install a producer, 

* clone a desired version of this github repository. Normally it should go to /opt/producers. Or download the tar ball of that version and extract it to /opt/producers
* copy scripts/initd-script to /etc/init.d/reporting-producer
* create a directory /etc/reporting-producer and put config.yaml in there

Then we can use that init.d script to start/stop the producer.

### overwriting default variables

If you want to overwrite variables in init.d script, create a file 

* /etc/sysconfig/reporting-producer for redhat/centos
* /etc/default/reporting-producer for ubuntu

The following variables can be changed:
```
CONFIG_FILE="/etc/reporting-producer/config.yaml"
PRODUCER_LOCATION="/opt/producers"
RUN_AS="producer"
```
# Manual run

Under the hood, the producer is started by producer.py script. We can run that manually to do some testing.

```
Usage: ./producer.py [OPTIONS]

Reporting Producer v1.0.0 manages local producers and buffer/pusher.

Options:
    -b                   start in background
    -f                   start in foreground
    -k                   kill a background instance
    -v                   verbose level: -v, warning; -vv, info; -vvv, debug. It will be overwritten by the setting in config file.
    -p <FILE>            pidfile path. default: /tmp/daemon-producer.pid
    -c <FILE>            configuration file path. default: config.yaml
    -h, --help           display this help message
    -V, --version        print the version
```

To run it in foreground, execute
```
./producer.py -c config-1.yaml -f -vvv
```
It writes all debug information to stdout, which is useful for debug, e.g. to see what data is collected.
To run it in background, execute
```
./producer.py -c config-1.yaml -b
```
To kill a producer running in background.
```
./producer.py -c config-1.yaml -k
```
or
```
kill -s TERM [pid of main process]
```
### Client
The producer has a client program ```client.py``` that can output stats and config.
```
Usage: 
client.py show [collector-name] [-d]
If collector-name or -d are not present, it shows all collectors in a table.
If collector-name is present, it shows the details of this collector.
If -d is present, it shows all data collected by this collector in the last collection; otherwise it will show the first 256 characters of the data.

client.py config
Show all configs.
```
### Nagios Checks
Two things need to be checked by nagios.

* the main process. Find out the process ID from pid file, and check if that process is running.
* the disk usage of local cache (if applicable). Normally tens of MBs should be enough. If the cache is building up to almost full then 
  * the pusher process may not be running, or
  * the HTTP server is not reachable due to network issue or the server is dead

An example script is scripts/check_producer.sh