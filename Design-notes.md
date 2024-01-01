# Notes

## Schema

Schema will be statically loaded into Rigel using a `schema_load()` web service call, with a schema name and integer version number as parameters. (One Rigel service can have many schema.) Typically, the precise schema needed by an application will be an attribute of the application itself. New releases of an application can require new schema. By "new schema" we mean the same schema name, typically, but a different version number. Schema will have an integer version number, specified by the developer of the application.

Typically, the developer who modifies the source code of the application will also manually maintain the schema as a JSON file using a text editor. He will edit and increment the version number of the schema every time he edits it. He will also set a name for the schema. Rigel will provide a Linux command-line tool which will take a schema file, make the `schema_load()` call, and load the schema into the Rigel service. The service will see if an earlier schema of the same name and same version exists. If it does, it will replace the old schema with the new one, and discard all config key-value pairs associated with that version of that schema.

Internally, the `etcd` store is used for storing each schema and config parameter. The key for each schema in the `etcd` store reflects the hierarchy, in the format `/remiges/rigel/AppName/ModuleName/VersionNumber`. A schema represents a combination of `app`, `module`, and `version`. There is no distinct entity named 'schema' in the data model -- the schema is implicitly defined by this tuple.

Rigel will maintain multiple versions of a schema simultaneously. There is absolutely no similarity in the content of two versions of a schema -- they can be totally disjoint sets of parameters. The facility of version is just to allow the clients of Rigel to get their config settings from a specific version of their schema.

If the Rigel service is restarted, it will look for and load all the schema keys as needed. It will also look for and load all config parameters from the `etcd` store.

### Schema object

Example: 

```
{
  "app": "FinanceApp",
  "module": "PaymentGateway",
  "version": 2,
  "fields": [
    {
      "name": "transactionTimeout",
      "type": "int",
      "constraints": {
        "min": 1,
        "max": 60
      }
    },
    {
      "name": "defaultCurrency",
      "type": "string",
      "constraints": {
        "enum": ["USD", "EUR", "JPY"]
      }
    }
  ],
  "description": "Configuration for the Payment Gateway module of FinanceApp"
}


```
* `app`: A top-level identifier for an application. Each app can contain multiple modules.

* `module`: A subdivision within an app, representing a specific functional unit or component of the application.

* `version`: Each module within an app will have its versioning, to track changes and updates specific to the schema (app+module combination). It is an integer.

* `fields`: An array of `field` objects. Each Field represents a specific configuration parameter, defined by its name and type. For example, a web server schema might include fields for host, port, logLevel, etc. The type of these fields can vary, including data types like string, int, bool, etc. Currently, only these three are supported.

* `constraints`: constraints provide a means to specify validation rules or restrictions on the values that fields in the schema can accept. Currently, Rigel supports `min`, `max` and `enum` constraints.  

* `description`: A string providing a brief explanation of what the schema is for. This is useful for documentation and clarity purposes, helping developers and users understand the purpose and context of the schema.


# Config

The concept of a named config within the context of app-module-version hierarchy can have various practical applications. For example,

- Deployment environments like dev, uat, prod
- Region specific config for compliance, language, etc like europe, asia 
- Feature flags or A/B testing related different configs used by different instances of an app
- Client specific config for multi-tenant apps
- Device specific config like desktop, server, rpi, etc. 

## Config key-value pairs

### Keys

Keys for config parameters will be of the form `/remiges/rigel/[AppName]/[ModuleName]/[VersionNumber]/config/[NamedConfig]/[ParameterName]` For example,  `/remiges/rigel/FinanceApp/PaymentGateway/2/config/Prod/TRANSACTION_TIMEOUT`  where
- `FinanceApp` is the name of the app.
- `PaymentGateway` is the name of the module within the app.
- `2` is the version number of the Payment Gateway module.
- `Prod` is the named config, representing the production environment settings.
- `TRANSACTION_TIMEOUT` is the name of the configuration parameter.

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