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

| Code | Message | API |
| ---- | ------- | --- |
|20002| Query string validation failed.||
|20003| Body validation failed.||
|20004| Provided IdP list is less than minimum IdP needed (length of "idp_id_list" is less than "min_idp").|/rp/requests/{namespace}/{identifier}|
|20005|No IdP found.|/rp/requests/{namespace}/{identifier}|
|20006|Not enough IdP (the number of IdPs found is less than minimum IdP needed).|/rp/requests/{namespace}/{identifier}|
|20007|Unable to parse body.||
|20008|External service: Sign with node key test failed.||
|20009|External service: Sign with node master key test failed.||
|20010|External service: Decrypt with node key test failed.||
|20011|Accessor public key for the input accessor ID could not be found.|/idp/response|
|20012|Request ID could not be found.||
|20013|This namespace is not registered by NDID.|/identity|
|20014|"accessor_id" is required for mode 3.|/idp/response|
|20015|"secret" is required for mode 3.|/idp/response|
|20016|"idp_id_list" is required for mode 1.|/rp/requests/{namespace}/{identifier}|
|20017|Provided AS list is less than minimum AS needed (length of "as_id_list" is less than "min_as").|/rp/requests/{namespace}/{identifier}|
|20018|Duplicate service ID in data request list.|/rp/requests/{namespace}/{identifier}|
|20019|Already created an identity for this user.|/identity|
|20020|An identity for this user could not be found. It may have not been created yet.|/identity/{namespace}/{identifier}/accessors <br> /identity/{namespace}/{identifier}/ial|
|20021|Specified ial exceeds maximum ial capability.|/identity <br> /identity/{namespace}/{identifier}/ial|
|20022|"min_ial" or "min_aal" too low for some services requested.|/rp/requests/{namespace}/{identifier}|
|20023|Some arguments is missing.|/as/service/{service_id}|
|20024|Not enough AS (the number of AS offer the service is less than minimum AS needed).|/rp/requests/{namespace}/{identifier}|
|20025|Request is already closed.||
|20026|Request is already timed out.||
|20027|Invalid cipher suite.||
|20028|Invalid accessor signature.|/idp/response <br> response from /idp/accessor/sign with Invalid accessor signature?|
|20029|Malformed secret format.|/idp/response|
|20030|Duplicate accessor ID.|/identity|
|20031|Request could not be found / This node has not received the request from message queue.|/idp/response|
|20032|Invalid HTTP response status code.|response status code 200 from /service/{service_id} ?|
|20033|Cannot parse string to JSON.|response status code 200 from /service/{service_id} ?|
|20034|Missing data in AS data response.|response status code 200 from /service/{service_id} ?|
|20035|Invalid data type in AS data response. Expected string.|response status code 200 from /service/{service_id} ?|
|20036|Body size is too large (greater than limit).||
|20037|Unknown data request (This node may has not yet received data request from RP or the request does not concern this node).|/as/data/{request_id}/{service_id}|
|20038|Unknown consent request (This node may has not yet received consent request from RP or the request does not concern this node).|/idp/response|
|20039|Service ID could not be found in data request list of the request.|/as/data/{request_id}/{service_id}|
|20040|Invalid or malformed key format.||
|20041|Unsupported key type. Only RSA is allowed.||
|20042|Key type mismatched. Provided key type does not match with given key.||
|20043|Some AS IDs in some services in data request list do not provide the requested service.|/rp/requests/{namespace}/{identifier}|
|20044|RSA key length is too short. Must be at least 2048-bit.||


# Error from callback response
**Example callback response:**
```
{
  "type": "string",
  "reference_id": "string",
  "success":boolean,
  "error": {
    "code": 0,
    "message": "string"
  }
}
```

| Type | Code | Message | API |
| ---- | ---- | ------- | --- |
|response_result|20025<br>20026| Request is already closed.<br>Request is already timed out.|/idp/response|
|send_data_result|20025<br>20026| Request is already closed.<br>Request is already timed out.|/as/data/{request_id}/{service_id}|
|create_identity_request_result|10014| Cannot sign with accessor key by callback |/identity|
|error (AS)|20032| Invalid HTTP response status code |response status code 200 from /service/{service_id}|

