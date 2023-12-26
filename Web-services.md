# /schemelist

This web service provides a list of all schemas i.e. combinations of applications, modules, and versions.
## Request

This is a simple GET request.

No request parameters are needed for this call, as it is designed to fetch a comprehensive list of all schemas without any specific filtering.

## Processing

Upon receiving a `GET` request to this endpoint, the Rigel service performs the following steps:

1. **Query the `etcd` Store:** The service queries the `etcd` store to retrieve all keys that match the schema pattern (e.g., `/remiges/rigel/[AppName]/[ModuleName]/[VersionNumber]/schemas`).
    
2. **Extract Schema Information:** From each key, the service extracts the app name, module name, and version number, compiling this information into a structured format.
    
3. **Create Response Array:** The extracted schema details are assembled into an array. Each element in the array represents a unique combination of app, module, and version.
    
4. **Format and Send Response:** The array is wrapped in a JSON object and sent back as the response to the request.

## Response

```
{
  "schemas": [
    {
      "app": "FinanceApp",
      "module": "PaymentGateway",
      "version": 2
    },
    {
      "app": "FinanceApp",
      "module": "AccountingModule",
      "version": 3
    },
    {
      "app": "SocialApp",
      "module": "UserProfile",
      "version": 1
    }
  ]
}
```
If there are no schemas present an empty array will be sent. 

# /schema get

The `schema_get` call retrieves a specific version of a schema. It returns the complete schema definition in JSON format. 

## Request

**Endpoint:**

`GET /schema`

**Example**: 

`/schema?name=smtpInput&version=3`

**URL Parameters:**

- `schemaName` (string): The name of the schema to be retrieved.
- `version` (integer): The version number of the schema.

No request body required.

## Response

```json
{
    "name": "smtpInput",
    "version": 3,
    "description": "Schema for SMTP input configuration.",
    "fields": [
        {
            "name": "maxEmailSize",
            "type": "integer",
            "description": "Maximum allowed size of an email in bytes."
        },
        {
            "name": "serverName",
            "type": "string",
            "description": "Identifier for the SMTP server."
        }
    ]
}
```

- `name`: string, required. The unique name for the schema. 
- `version`: integer, required. The version number of the schema. 
- `description`: string, optional. A brief explanation for the schema. 
- `fields`: object, required. Field definitions. 
	- `fields.fieldName`: object, required. One field in the schema. 
		- `fields.fieldName.type`: string, required. The data type of the field. One of string, integer, float, bool. 
		- `fields.fieldName.description`: string, required. A brief explanation for the field. 
## Errors
- **SCHEMA_NOT_FOUND**: The specified schema version does not exist.

# /config/setall

Sets multiple configuration values based on a given schema and version. It allows for different configuration instances (`configName`) for a specific schema (`schemaName` and `schemaVersion`).

## Request

`POST /config/setall`

```
{
    "schemaName": "smtpInput",
    "schemaVersion": 3,
    "configName": "smtpInput-india",
    "description": "Config for SMTP input server located in India",
    "values": [
        {
            "field": "maxEmailSize",
            "value": 10
        },
        {
            "field": "serverName",
            "value": "smtp.in.emails.services"
        }
    ]
}
```

- `schemaName`: string, required. Name of the schema for which this config is created. 
- `schemaVersion`: integer, required. Version number of the schema. 
- `configName`: string, required. Unique name of the config. 
- `values`: object, required. Key-value pairs of configuration parameters and their values. These parameters must be present in the schema and the value type must match as per the schema specification. 

## Response

The response will be an empty response in the standard response format. 


## Errors

- `SCHEMA_NOT_FOUND`: Schema with the specified name and version does not exist.
- `INVALID_PARAMETER_NAME`: One or more parameter names do not match the schema. `vals` will contain the name of the invalid parameter
- `INVALID_VALUE`: One or more values do not match the type defined in the schema. `vals` will contain the name of the failed param and value. 

# /config/getall

Retrieves all configuration parameters for a given schema and configuration instance.

## Request

**Endpoint:**
```
GET /config/getall
```

**Query Parameters:**
- `schemaName`: The name of the schema.
- `schemaVersion`: The version number of the schema.
- `configId`: The unique identifier of the configuration instance.


```
GET /config/getall?schemaName=smtpSchema&schemaVersion=1&configName=smtpInputIndia
```

## Response
```json
{
    "schemaName": "smtpInput",
    "schemaVersion": 1,
    "configId": "smtpInputIndia",
    "values": [
        {
            "field": "maxEmailSize",
            "value": 10
        },
        {
            "field": "serverName",
            "value": "smtp.in.emails.services"
        }
    ]
}
```

## Errors

- `SCHEMA_NOT_FOUND`: The specified schema does not exist.
- `VERSION_NOT_FOUND`: The specified schema version does not exist.
- `CONFIG_NOT_FOUND`: The specified configuration instance does not exist.
