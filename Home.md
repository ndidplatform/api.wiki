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
| 20004 | Provided IdP list is less than minimum IdP needed (length of "idp_id_list" is less than "min_idp")||
|20005|No IdP found||
|20006|Not enough IdP (the number of IdPs found is less than minimum IdP needed)||
|20007|Unable to parse body||
|20008|External service: Sign with node key test failed||
|20009|External service: Sign with node master key test failed||
|20010|External service: Decrypt with node key test failed||
|20011|Accessor public key for the input accessor ID could not be found||
|20012|Request ID could not be found||
|20013|This namespace is not registered by NDID||
|20014|"accessor_id" is required for mode 3||
|20015|"secret" is required for mode 3||
|20016|"idp_id_list" is required for mode 1||