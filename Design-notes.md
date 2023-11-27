# Notes

## Schema

Schema will be statically loaded into Rigel using a `schema_load()` web service call, with a schema name and integer version number as parameters. (One Rigel service can have many schema.) Typically, the precise schema needed by an application will be an attribute of the application itself. New releases of an application can require new schema. By "new schema" we mean the same schema name, typically, but a different version number. Schema will have an integer version number, specified by the developer of the application.

Typically, the developer who modifies the source code of the application will also manually maintain the schema as a JSON file using a text editor. He will edit and increment the version number of the schema every time he edits it. He will also set a name for the schema. Rigel will provide a Linux command-line tool which will take a schema file, make the `schema_load()` call, and load the schema into the Rigel service. The service will see if an earlier schema of the same name and same version exists. If it does, it will replace the old schema with the new one, and discard all config key-value pairs associated with that version of that schema.

Internally, the Rigel service will use the `etcd` store to store each schema, and to store each config parameter. Each schema will be the value of a single key in the `etcd` store -- five schemas on a Rigel service will mean five (possibly long) JSON blocks attached to five keys. The keys will be of the form `/remiges/rigel/schema/corebanking/29` where
* `schema` is the prefix for all schema keys,
* `corebanking` is the name of the schema,
* `29` is the version of this schema.

Rigel will maintain multiple versions of a schema simultaneously. There is absolutely no similarity in the content of two versions of a schema -- they can be totally disjoint sets of parameters. The facility of version is just to allow the clients of Rigel to get their config settings from a specific version of their schema.

If the Rigel service is restarted, it will look for and load all the schema keys as needed. It will also look for and load all config parameters from the `etcd` store.

### Schema object

Example: 

```
{
  "name": "webServer",
  "version": 1,
  "fields": [
    {"name": "host", "type": "string"},
    {"name": "port", "type": "int"},
    {"name": "logLevel", "type": "string"},
    {"name": "maxConnections", "type": "int"},
    {"name": "enableHttps", "type": "bool"},
    {"name": "sslCertPath", "type": "string"}
  ],
  "description": "Configuration for a web server application"
}
```

* `name`: A string identifier for the schema. It uniquely names the schema, such as "webServer" in the given example.

* `version`: An integer representing the version of the schema. 

* `fields`: An array of `field` objects. Each Field represents a specific configuration parameter, defined by its name and type. For example, a web server schema might include fields for host, port, logLevel, etc. The type of these fields can vary, including data types like string, int, bool, etc. Currently, only these three are supported.

* `description`: A string providing a brief explanation of what the schema is for. This is useful for documentation and clarity purposes, helping developers and users understand the purpose and context of the schema.


## Config key-value pairs

### Keys

Keys for config parameters will be of the form `/remiges/rigel/conf/corebanking/29/NEWACCT_MAXDAYS` where
* `conf` is the reserved prefix which indicates that whatever follows is a config parameter
* `corebanking` indicates the schema name
* `29` is the version number of the schema with which this parameter is associated
* `NEWACCT_MAXDAYS` is the name of the parameter.

### Values

Each value will be a JSON block of the following structure
``` json
{
    "val": 35,
    "ver": 6,
    "when": "13-05-2023T10:29:34Z",
}
```
The system will receive, say, a `config_set()` request which will only specify the data to be put in the `"val"` attribute. The system will increment the previous version and set the `"ver"` to the next value, and will set `"when"` from the current system time.

## Web service calls

### `schema_load()`

### `schema_get()`

Gets me exactly the JSON which I can send back in a `schema_load()` call

### `config_set()`

Takes a schema name and version number, and sets the value of one configuration parameter. This call will check against the schema to ensure that the parameter name is present and the type of the value matches what the schema says.

### `config_setall()`

Takes a schema name and version number, and sets a whole set of config parameters and their values from a single JSON object. This is a useful call for initialising a namespace of config parameters for a new version of a schema, typically when deploying a new release of the application with its own set of config parameters.

### `config_get()`

Takes a schema name, version number, and parameter name and gets the value of one parameter, indicates error if no value has been set for that parameter or if that parameter is not part of the schema. These two conditions will return different errors.

### `config_getall()`

Takes a schema name and version number, and gets all the parameters and their values in the exact JSON format needed for a `config_setall()` call.