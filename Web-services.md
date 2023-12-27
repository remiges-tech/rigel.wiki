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

```json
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

# /schemaget

The `/schemaget` web service call is designed to retrieve detailed information about a specific schema within the Rigel service. This call provides the structure and attributes of the schema for a given app, module, and version.

## Request

1. **App Name (required):** The name of the application.
2. **Module Name (required):** The name of the module within the application.
3. **Version Number (required):** The version number of the module.

The request would typically be structured as a query string attached to the endpoint URL.

### Example Request URL
```
GET /api/v1/schemaget?app=FinanceApp&module=PaymentGateway&version=2
```

## Processing

Upon receiving a request, the Rigel service:

1. **Validates Parameters:** Checks if the provided app, module, and version parameters are valid and not empty.
    
2. **Fetches Schema Details:** Retrieves the schema details for the specified app, module, and version from the `etcd` store.
    
3. **Formats the Response:** Organizes the fetched schema data into the response structure and sends it back to the client.

## Response

The response will be a JSON object representing the schema's structure, including field definitions and metadata such as a description or creation/update timestamps.

```json
{
  "app": "FinanceApp",
  "module": "PaymentGateway",
  "version": 2,
  "fields": [
    {"name": "transactionTimeout", "type": "int"},
    {"name": "currencyType", "type": "string"},
  ],
  "description": "Configuration schema for version 2 of the PaymentGateway module in FinanceApp."
}

```
## Errors

- `SCHEMA_NOT_FOUND`: The specified schema does not exist.


# /configupdate

Sets multiple configuration values based on a given schema and version. It allows for different configuration instances (`configName`) for a specific schema (`appName` and `moduleName` combination).

## Request

`POST /configupdate`

```json
{
    "appName": "FinanceApp",
    "moduleName": "PaymentGateway",
    "versionNumber": 2,
    "configName": "ProdConfig",
    "description": "Configuration schema for version 2 of the PaymentGateway module in FinanceApp.",
    "values": [
      {"name": "transactionTimeout", "value": 5},
      {"name": "currencyType", "value": "USD"},
    ]
}
```

- `appName`: The name of the application.
- `moduleName`: The name of the module within the application.
- `versionNumber`: The version number of the schema.
- `configName`: The name of the specific configuration instance (e.g., `UAT`, `Europe`).
- `values`: object, required. Key-value pairs of configuration parameters and their values. These parameters must be present in the schema and the value type must match as per the schema specification. 

## Response

The response will be an empty response in the standard response format. 


## Errors

- `SCHEMA_NOT_FOUND`: Schema with the specified name and version does not exist.
- `INVALID_PARAMETER_NAME`: One or more parameter names do not match the schema. `vals` will contain the name of the invalid parameter
- `INVALID_VALUE`: One or more values do not match the type defined in the schema. `vals` will contain the name of the failed param and value. 

# /configlist

This web service provides a list of all configurations for a schema (app, module and version combination). 

## Request

```
GET /configlist
```
This web service will expect appName, moduleName and versionNumber in the query string. All the fields are mandatory. 

Example:

```
GET /configlist?appName=FinanceApp&moduleName=PaymentGateway&versionNumber=2
```

## Processing

Upon receiving a `GET` request to this endpoint, the Rigel service performs the following steps:

- Retrieve Configurations
   - Fetches all named configurations from the `etcd` store.
   - The keys are expected to be structured as `/remiges/rigel/[AppName]/[ModuleName]/[VersionNumber]/[ConfigName]`

## Response

```json
{
    "configurations": [
        {
            "appName": "FinanceApp",
            "moduleName": "PaymentGateway",
            "versionNumber": 2,
            "configName": "ProdConfig",
            "description": "Configuration for production environment for version 2 of the PaymentGateway module in FinanceApp.",
        },
        {
            "appName": "FinanceApp",
            "moduleName": "PaymentGateway",
            "versionNumber": 2,
            "configName": "TestConfig",
            "description": "Configuration for test environment for version 1 of the FinanceApp module in TestConfig.",
        },
    ]
}
```

## Errors

- `APP_NOT_FOUND`: The specified application does not exist.
- `MODULE_NOT_FOUND`: The specified module does not exist within the application.
- `VERSION_NOT_FOUND`: The specified version of the module does not exist.

# /configget

Retrieves all configuration parameters for a given schema and configuration instance.

## Request

**Endpoint:**
```
GET /configget
```

**Query Parameters:**
- `appName`: The name of the application.
- `moduleName`: The name of the module within the application.
- `versionNumber`: The version number of the schema.
- `configName`: The name of the specific configuration instance (e.g., `UAT`, `Europe`).


```
GET /configget?appName=FinanceApp&moduleName=PaymentGateway&versionNumber=2&configName=ProdConfig
```

## Processing

Upon receiving a GET request to this endpoint, the Rigel service performs the following steps:

- Validate that all required query parameters (appName, moduleName, versionNumber, namedConfig) are provided and correctly formatted.
Existence Check:

- Check if the specified application, module, and version exist in the system.
Verify that the configuration (e.g., ProdConfig) exists for the given app-module-version tuple.
Data Retrieval:

- Retrieve the configuration data from the etcd store, using a key structured as `/remiges/rigel/[AppName]/[ModuleName]/[VersionNumber]/[ConfigName]`.

- Format the retrieved data into a structured JSON response, listing each configuration field and its value.
Error Handling:

If any of the checks or retrieval steps fail, return an appropriate error code and message (e.g., APP_NOT_FOUND, MODULE_NOT_FOUND).

## Response
```json
{
    "appName": "FinanceApp",
    "moduleName": "PaymentGateway",
    "versionNumber": 2,
    "configName": "ProdConfig",
    "description": "Configuration for prod config for version 2 of the PaymentGateway module in FinanceApp.",
    "values": [
        {
            "name": "transactionTimeout",
            "value": 30
        },
        {
            "name": "defaultCurrency",
            "value": "USD"
        }
    ]
}
```

## Errors

- `APP_NOT_FOUND`: The specified application does not exist.
- `MODULE_NOT_FOUND`: The specified module does not exist within the application.
- `VERSION_NOT_FOUND`: The specified version of the module does not exist.
- `CONFIG_NOT_FOUND`: The specified configuration instance does not exist.
