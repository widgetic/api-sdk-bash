# TokensApi

All URIs are relative to */v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**validateToken**](TokensApi.md#validateToken) | **GET** /tokens/validate | Validate current authentication token



## validateToken

Validate current authentication token

Describes the credential the request was made with: how it signs in ('tokenType'), what it may do ('scopes'), the
account it belongs to ('userId') and the workspace it works in ('workspace'). An API key works in the one workspace it
was made for, whichever workspace its owner is looking at on widgetic.com; a signed-in session names none ('workspace'
is null), and follows the workspace the person has chosen. A credential that belongs to the platform itself, and not to
a customer's account, is held to no scope: it is answered with 'tokenType' 'service_key', 'scopes' '[\"*:*\"]', no 'userId'
and no 'workspace'.

### Example

```bash
client.sh validateToken
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**ValidateToken200Response**](ValidateToken200Response.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

