# Configuration

The configuration file is in yaml format and has several sections. A full example is in config.yaml.example.

## Global

The global section includes global settings.

* hostname: this is used to set the _hostname_ attribute in _data_ section of the message.

## Collector

### Common attributes

* type: the type of this input. Its values can be **file**,**command**,**http**,**tailer**,**class**
* frequency: how often the input is run to collect data, in seconds.

### Type-specific attributes

These attributes are only needed by a certain type.

#### File type

* path: the path of the file to read

#### Command type

* source: the command to run, full path is needed.

#### Http type

* url: the url to query
* header: optional. can put in authentication information, accept type, etc.
* auth: optional. It has two attributes: username/password for basic authentication.

#### Tailer type

It relies on *tailer* (see below).

* path: path of the log files. It can be all files in a directory (/path/to/logs/*) (such as pbs logs) or a particular file (/path/to/log/file) which is log rotated (such as apache log).
* collect_history_data: Boolean, default is false. In initiation, it decides the starting position of logs. If it is true, the collector starts from line 1 of the oldest file, which means it reads all existing logs. If it is false, the collector starts from the last line of the newest file, which means it only reads any log generated from the time it is started, just like the tail command.

#### Class type

This uses a custom-made class as input.

* name: class name.
* arguments: the arguments to be passed in to the ```__init__``` method.

## Parser

### Common attributes

* type: the type of this parser. It can be **class**, **match**, **split**, **json**

### Type-specific attributes

These attributes are only needed by a certain type.

#### Class type

* name: the name of the class.
* arguments: the arguments to be passed in to the ```__init__``` method.

#### match type

* pattern: The regexp pattern used by python's re.match()
* transform: output format, used by python's string.format(). It uses {0}, {1}, etc to reference the match groups.

#### split type

* delimiter: the delimiter to split the input
* transform: output format, used by python's string.format(). It uses {0}, {1}, etc to reference the elements after splitting.

#### json type

If the input is a Json string, this parser is used to extract a portion and construct the desired output.

* pattern: the query string to retrieve value(s).
* list_name: If the retrieved values are a list, it will be put in the output with _list_name_ as its key.

## Tailer

This is required if any tailer type is used above. It will initiate a tracker to keep track of the tailer inputs as of their current location in the log file.

* db_path: full path of the tracker db. It is a sqlite3 database. Each record corresponds to an input.
* max_line_number: the max line number to tail every time.
* stats_on: if set to True it will write stats, e.g. number of messages success/invalid/failed, to log file at info level.

## Output

Any message passed to output must conform to the requirement format.

### kafka-http output

The kafka HTTP server output.

* url: HTTP server URL. e.g. https://collector.dyn.ersa.edu.au/v1/topic/emu
* username: username
* token: token

### buffer output

This is local cache that holds data temporarily before pushing to server.

* directory: location of local cache
* size: the storage that is allowed to used.

### file output
Writes all message to a single file. It is useful for testing.

* path: The full path of the file

## pusher

This is the child process that pushes local cache to the output

* directory: location of the local cache
* output: the output to push data to

## logging

logging of this producer

* log_level: 0 (error), 1 (warning), 2 (info) ,3 (debug)
* log_location: full path of log file
* log_format: log format defined by python logging. e.g. ```"%(asctime)s - %(levelname)s - %(processName)s - %(threadName)s - %(message)s"```
* log_max_size: the maximum size a log file can be, if it goes over that it will be rotated.