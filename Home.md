# Error response
**Example response:**
```
{
  "error": {
    "code": 0,
    "message": "string"
  }
}
```
**Error codes and message are sent to clients**

| Code        | Message           | API  |
| ------------- |-------------| -----|
| 20002      | Query string validation failed |  |
| 20003      | Body validation failed      |  |
| 20004 | Provided IdP list is less than minimum IdP needed (length of "idp_id_list" is less than "min_idp")|/identity|
|20005|No IdP found|/identity|
|20006|Not enough IdP (the number of IdPs found is less than minimum IdP needed)|/identity|
|20007|Unable to parse body|/identity|
|20008|External service: Sign with node key test failed|/identity|
|20009|External service: Sign with node master key test failed|/identity|
|20010|External service: Decrypt with node key test failed|/identity|
|20011|Accessor public key for the input accessor ID could not be found|/identity|
|20012|Request ID could not be found|/identity|
|20013|This namespace is not registered by NDID|/identity|
|20014|"accessor_id" is required for mode 3|/identity|
|20015|"secret" is required for mode 3|/identity|
|20016|"idp_id_list" is required for mode 1|/identity|
|20015|"secret" is required for mode 3|/identity|
|20015|"secret" is required for mode 3|/identity|
|20015|"secret" is required for mode 3|/identity|
|20015|"secret" is required for mode 3|/identity|
|20015|"secret" is required for mode 3|/identity|

```
{ error: { code: 20003, message: 'Body validation failed' },
  details:
   { valid: false,
     errors:
      [ { keyword: 'pattern',
          dataPath: '.error_url',
          schemaPath: 'defs#/definitions/url/pattern',
          params: { pattern: '^(https?)://' },
          message: 'should match pattern "^(https?)://"' },
        { keyword: 'format',
          dataPath: '.error_url',
          schemaPath: 'defs#/definitions/url/format',
          params: { format: 'uri' },
          message: 'should match format "uri"' } ] } }
```
**Resolution:** This can mean that a required field or parameter has not been provided, the value supplied is invalid. Please check your request body to ensure the value is not malformed

***

**Response error :** Service ID could not be found (25018)

**Response Message:**
```
{ type: 'add_or_update_service_result',
  success: false,
  reference_id: 'c21ad122-f3d7-4653-b376-b103265e8319',
  error: { code: 25018, message: 'Service ID could not be found' } }
```
**Resolution:** This can mean that a required field or parameter has not been provided, the value supplied is invalid. Please check your request body to ensure the value is not malformed
