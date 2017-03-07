## Transporter commands

* [init](#init) - Configure Transporter
* [about](#about) - List available adaptors
* [list](#list) - List all configured nodes
* [run](#run) - Run Transporter
* [test](#test) - Test Transporter configuration
* [eval](#eval) - Run Transporter with inline JavaScript (depracated)

See also [command line switches](#switches)

### init

```
transporter init [source adaptor name] [sink adaptor name]
```

Generates a basic `transporter.yaml` and `pipeline.js` file in the current directory.

_Example_ 
```
$ transporter init mongodb elasticsearch
$ cat transporter.yaml
nodes:
  source:
    type: mongodb
    uri: ${MONGODB_URI} 
    # timeout: 30s
    # tail: false
    # ssl: false
    # cacerts: ["/path/to/cert.pem"]
    # wc: 1
    # fsync: false
    # bulk: false
  sink:
    type: elasticsearch
    uri: https://username:password@hostname:port
    # timeout: 10s # defaults to 30s
    # aws_access_key: XXX # used for signing requests to AWS Elasticsearch service
    # aws_access_secret: XXX # used for signing requests to AWS Elasticsearch service
$ cat pipeline.js`
Source({name:"source", namespace:"test./.*/"}).save({name:"sink", namespace:"test./.*/"})
$
```

Edit the `transporter.yaml` file to configure the source and sink nodes. The `pipeline.js` file will
also need to be edited to set the namespace.

### list

```
transporter list [--config transporterconfig.yaml]
```

List prints the currently configured nodes in the transporter.yaml file.

_Example_
```
Name                 Type            URI
sink                 elasticsearch   https://username:password@hostname:port
source               mongodb         
```

### about

`transporter about`

Lists all the adaptors currently available.

_Example_
```
elasticsearch - an elasticsearch sink adaptor
file - an adaptor that reads / writes files
mongodb - a mongodb adaptor that functions as both a source and a sink
postgres - a postgres adaptor that functions as both a source and a sink
rethinkdb - a rethinkdb adaptor that functions as both a source and a sink
transformer - an adaptor that transforms documents using a javascript function
```

### run

```
transporter run [--config transporterconfig.yaml] [-log.level "info"] <application.js>
```

Runs the pipeline script file which has its name given as the final parameter. 

### test

```
transporter test [--config transporterconfig.yaml] [-log.level "info"] <application.js>
```

Evaluates and connects the pipeline, sources and sinks. Establishes connections but does not run.
Prints out the state of connections at the end. Useful for debugging new configurations.

### eval

```
transporter test [--config transporterconfig.yaml] [-log.level "info"] 'JavaScript'
```

Runs the pipeline script found in the final parameter string. It needs to be a single string and properly escaped.

Note: This command is depracated and will be removed post version 0.2.0.


### switches

`-config transporterconfig.yaml` - overrides the `transporter.yaml` default for the configuration file.

`-log.level "info"` - sets the logging level. Default is info; can be debug or error.