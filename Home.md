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
|20017|Provided AS list is less than minimum AS needed (length of "as_id_list" is less than "min_as")||
|20018|Duplicate service ID in data request list||
|20019|Already created an identity for this user||
|20020|An identity for this user could not be found. It may have not been created yet||
|20021|Specified ial exceeds maximum ial capability||
|20022|"min_ial" or "min_aal" too low for some services requested||
|20023|Some arguments is missing||
|20024|Not enough AS (the number of AS offer the service is less than minimum AS needed)||
|20025|Request is already closed||
|20026|Request is already timed out||
|20027|Invalid cipher suite||
|20028|Invalid accessor signature||
|20029|Malformed secret format||
|20030|Duplicate accessor ID||
|20031|Request could not be found / This node has not received the request from message queue||
|20032|Invalid HTTP response status code||
|20033|Cannot parse string to JSON||
|20034|Missing data in AS data response||
|20035|Invalid data type in AS data response. Expected string||
|20036|Body size is too large (greater than limit)||
|20037|Unknown data request (This node may has not yet received data request from RP or the request does not concern this node)||
|20038|Unknown consent request (This node may has not yet received consent request from RP or the request does not concern this node)||
|20039|Service ID could not be found in data request list of the request||
|20040|Invalid or malformed key format||
|20041|Unsupported key type. Only RSA is allowed||
|20042|Key type mismatched. Provided key type does not match with given key.||
|20043|Some AS IDs in some services in data request list do not provide the requested service||
|20044|RSA key length is too short. Must be at least 2048-bit.||
