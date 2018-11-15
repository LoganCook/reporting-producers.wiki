You can extend the producer to support more types of data. This can be done in two ways:

* write your own input class.
* use an existing generic input type, and write your own parser.

It is expected that in most cases a new parser rather than a new input is needed. Inputs can normally be normalised and added as a generic purpose one.

Normally a new extension is placed in _plugins_ folder. It is very useful to read exiting code as examples.

## Writing a parser
All parser class extends reporting.parsers.IParser. It is optional to have arguments. The input is a string. If the string has multiple lines, it can be split by '\n'. The output is a dict object in python. It must have _hostname_ and _timestamp_.
```
from reporting.parsers import IParser
from reporting.utilities import getLogger, get_hostname
import time
class AnotherParser(IParser):
    def __init__(self, one_argument):
        self.__one_argument=one_argument
    def parse(self, data):
        lines=data.split('\n')
        result=[]
        for line in lines:
            ... do your parsing here
        output = {}
        output['your-data'] = result
        output['timestamp'] = int(time.time())
        output['hostname'] = get_hostname()
        return output
```

### Writing an input
All input class extends reporting.collectors.IDataSource. It is optional to have arguments. You can also pass in arguments to its _get_data_ method. You don't need another parser if you can return data in the desired format.
```
class AnotherInput(IDataSource):
    def get_data(self, **kwargs):
        data={}
        ... add your data here
        data['timestamp'] = int(time.time())
        data['hostname'] = get_hostname()
        return data
```