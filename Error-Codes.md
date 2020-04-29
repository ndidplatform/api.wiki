# Error response

***Please note that error codes listed here might be outdated. You can also look at the [source code](https://github.com/ndidplatform/api/blob/master/ndid-error/type.js) for an always up-to-date list ***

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
|20007|Unable to parse body.|/service/{service_id}|
|20008|External service: Sign with node key test failed. Node public key could not be found. This node may have not been registered with NDID.|/node/register_callback (API v1)<br>/node/callback|
|20009|External service: Sign with node master key test failed. Node master public key could not be found. This node may have not been registered with NDID.|/node/register_callback_master (API v1)<br>/node/callback|
|20010|External service: Decrypt with node key test failed. Node public key could not be found. This node may have not been registered with NDID.|/node/register_callback (API v1)<br>/node/callback|
|20011|Accessor public key for the input accessor ID could not be found.|/idp/response|
|20012|Request ID could not be found.|/idp/response<br>/as/data/{request_id}/{service_id}|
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
|20025|Request is already closed.|/idp/response<br>/as/data/{request_id}/{service_id}|
|20026|Request is already timed out.|/idp/response<br>/as/data/{request_id}/{service_id}|
|20027|Invalid cipher suite.|/identity|
|20028|Invalid accessor signature.|/idp/response|
|20029|Malformed secret format.|/idp/response|
|20030|Duplicate accessor ID.|/identity|
|20031|Request could not be found / This node has not received the request from message queue.|/idp/response|
|20036|Body size is too large (greater than limit).||
|20037|Unknown data request (This node may has not yet received data request from RP or the request does not concern this node).|/as/data/{request_id}/{service_id}|
|20038|Unknown consent request (This node may has not yet received consent request from RP or the request does not concern this node).|/idp/response|
|20039|Service ID could not be found in data request list of the request.|/as/data/{request_id}/{service_id}|
|20040|Invalid or malformed key format.|/identity<br>/node/update|
|20041|Unsupported key type. Only RSA is allowed.|/identity<br>/node/update|
|20042|Key type mismatched. Provided key type does not match with given key.|/identity<br>/node/update|
|20043|Some AS IDs in some services in data request list do not provide the requested service.|/rp/requests/{namespace}/{identifier}|
|20044|RSA key length is too short. Must be at least 2048-bit.|/identity<br>/node/update|
|20045|Request for this reference ID is in progress.|/identity<br>/rp/requests/{namespace}/{identifier}|
|20046|External service: Receive mismatched message after decrypt|/node/register_callback (API v1)<br>/node/register_callback_master (API v1)<br>/node/callback|
|20047|External service: Cannot connect to external decrypt service or receive malform response|/node/register_callback (API v1)<br>/node/register_callback_master (API v1)<br>/node/callback|
|20048|External service: Cannot parse JSON response (Decrypted Message)|/node/register_callback (API v1)<br>/node/register_callback_master (API v1)<br>/node/callback|
|20049|External service: Receive invalid signature|/node/register_callback (API v1)<br>/node/callback|
|20050|External service: Cannot connect to external sign service or receive malform response|/node/register_callback (API v1)<br>/node/callback|
|20051|External service: Cannot parse JSON response (Signature node key) |/node/register_callback (API v1)<br>/node/callback|
|20052|External service: Receive invalid signature for master|/node/register_callback_master (API v1)<br>/node/callback|
|20053|External service: Cannot connect to external master sign service or receive malform response|/node/register_callback_master (API v1)<br>/node/callback|
|20054|External service: Cannot parse JSON response (Signature master key)|/node/register_callback_master (API v1)<br>/node/callback|
|20055|IAL is less than request's minimum IAL|/idp/response|
|20056|AAL is less than request's minimum AAL|/idp/response|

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
**Error codes and message are sent to clients**
<table>
  <thead>
    <tr>
      <th>Type</th>
      <th>Code</th>
      <th>Message</th>
      <th>API</th>
    </tr>
  </thead>
  <tbody>
    <!-- create_request_result -->
    <tr>
      <td>create_request_result</td>
      <td>25007</td>
      <td>Not enough token to make a transaction</td>
      <td>/rp/requests/{namespace}/{identifier}</td>
    </tr>
    <!-- close_request_result -->
    <tr>
      <td>close_request_result</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <!-- create_identity_request_result -->
    <tr>
      <td>create_identity_request_result</td>
      <td>10014</td>
      <td>Cannot sign with accessor key by callback</td>
      <td>/identity</td>
    </tr>
    <!-- response_result -->
    <tr>
      <td>response_result</td>
      <td>20025<br>20026</td>
      <td>Request is already closed.<br>Request is already timed out.</td>
      <td>/idp/response</td>
    </tr>
    <!-- add_or_update_service_result -->
    <tr>
      <td>add_or_update_service_result</td>
      <td>25018<br>25028</td>
      <td>Service ID could not be found.<br>Unauthorized to register a service (NDID may have not granted you the right to register this service).</td>
      <td>/as/service/{service_id}</td>
    </tr>
    <!-- send_data_result -->
    <tr>
      <td>send_data_result</td>
      <td>20025<br>20026</td>
      <td>Request is already closed.<br>Request is already timed out.</td>
      <td>/as/data/{request_id}/{service_id}</td>
    </tr>
    <!-- error (RP) -->
    <tr>
      <td>error (RP)</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <!-- error (IdP) -->
    <tr>
      <td>error (IdP)</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <!-- error (AS) -->
    <tr>
      <td rowspan=2>error (AS)</td>
      <td>20032</td>
      <td>Invalid HTTP response status code.</td>
      <td>AS client response invalid HTTP status code from /service/{service_id}</td>
    </tr>
    <tr>
      <td>20033<br>20034<br>20035</td>
      <td>Cannot parse string to JSON.<br>Missing data in AS data response.<br>Invalid data type in AS data response. Expected string.</td>
      <td>AS client response HTTP status code 200 with data from /service/{service_id}</td>
    </tr>
    <!-- update_node_result -->
    <tr>
      <td>update_node_result</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <!-- update_ial_result -->
    <tr>
      <td>update_ial_result</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <!-- add_accessor_request_result-->
    <tr>
      <td>add_accessor_request_result</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <!-- create_identity_result v1 only-->
    <tr>
      <td>create_identity_result (API v1 only)</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <!-- add_accessor_result v1 only-->
    <tr>
      <td>add_accessor_result (API v1 only)</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>