# UsersApi

All URIs are relative to */v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**confirmUserAdapterConnection**](UsersApi.md#confirmUserAdapterConnection) | **POST** /users/{userId}/adapter-connections/{adapterId}/{credentialKey}/confirm | Confirm an adapter address with the code that was emailed to it
[**createUserApiKey**](UsersApi.md#createUserApiKey) | **POST** /users/{id}/keys | Create an API key
[**deleteUserApiKey**](UsersApi.md#deleteUserApiKey) | **DELETE** /users/{id}/keys/{keyId} | Delete an API key
[**getUserAdapterConnections**](UsersApi.md#getUserAdapterConnections) | **GET** /users/{userId}/adapter-connections | See which adapter keys an account has connected
[**getUserApiKeyUsageLogs**](UsersApi.md#getUserApiKeyUsageLogs) | **GET** /users/{id}/api-keys/{keyId}/logs | Read what an API key was used for
[**getUserApiKeys**](UsersApi.md#getUserApiKeys) | **GET** /users/{id}/keys | List the API keys of an account
[**removeUserAdapterConnection**](UsersApi.md#removeUserAdapterConnection) | **DELETE** /users/{userId}/adapter-connections/{adapterId}/{credentialKey} | Remove an adapter key from an account
[**setUserAdapterConnection**](UsersApi.md#setUserAdapterConnection) | **PUT** /users/{userId}/adapter-connections/{adapterId}/{credentialKey} | Connect an adapter key to an account
[**updateUserApiKey**](UsersApi.md#updateUserApiKey) | **PUT** /users/{id}/keys/{keyId} | Rename an API key, or switch it off or on



## confirmUserAdapterConnection

Confirm an adapter address with the code that was emailed to it

Some credentials are an email address Widgetic sends a widget's messages to ('confirmation: email_code' in
'getUserAdapterConnections'). Saving one with 'setUserAdapterConnection' emails a six-digit code to it; this gives
the code back. Only then is the address used: until it is confirmed, the widgets that need it are not charged and
their visitors are told the feature is unavailable.

The code works for 30 minutes and for five wrong tries. After that, save the address again and a new code is
emailed (not sooner than a minute after the last one). A code that is not made of digits is refused without
counting as a try.

Confirming an address that is already confirmed answers 200 with the same state, so a retry of a request that
went through is harmless. Saving a different address, or the same one before it was confirmed, starts again.

This needs an API key with full access. The caller must be the account itself or a Widgetic administrator.

### Example

```bash
client.sh confirmUserAdapterConnection userId=value adapterId=value credentialKey=value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userId** | **string** | The account that keeps the address. For your own, your own user id | [default to null]
 **adapterId** | **string** | The adapter the address is for | [default to null]
 **credentialKey** | **string** | The credential's name within the adapter | [default to null]
 **confirmAdapterConnectionRequest** | [**ConfirmAdapterConnectionRequest**](ConfirmAdapterConnectionRequest.md) |  |

### Return type

[**AdapterConnectionResponse**](AdapterConnectionResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## createUserApiKey

Create an API key

Makes a new API key for a partner (or staff) account and returns its secret in 'key'. That is the only time the secret is shown: Widgetic keeps a hash, so a key that was not stored cannot be recovered, only replaced. To rotate a key, make the new one, switch the integration over to it, then delete the old one.
A customer account does not make personal keys: a customer's keys are workspace keys, made in Settings, under API keys, for one workspace. They take the same presets and scopes as the ones below. A request for a customer account is refused with 403 and the code 'PERSONAL_API_KEY_RETIRED'. A personal key a customer made before workspace keys replaced them keeps working until it is deleted or expires, and can still be listed, renamed, switched off and deleted here.
Only a person signed in on widgetic.com can make a key: a request made with an API key, or with an SDK token, is refused with 403. That way a leaked key cannot be used to make a second one that survives its revocation. Make keys from the dashboard; a key can still list, rename, switch off and delete keys.
An 'Idempotency-Key' header is required (8 to 50 characters: letters, digits, '-' and '_'). A retry with the same header and the same body returns the same answer instead of making a second key, and the same header with a different body is refused with 422. Make keys one at a time: two requests for the same account that run at the same moment can overwrite each other.
A key can be limited to what it needs. Send a 'preset' ('read_only', 'content' or 'full_access') or a list of 'scopes', never both. Send neither for a key that can do everything its owner can, as every key made before scopes existed. A limited key is refused with 403 and the code 'API_KEY_SCOPE_MISSING' on anything outside its scopes, so a key held by a build server or by a partner's backend can be given only the part of the API it uses. The scopes of a key are fixed when it is made: to widen one, make a new key and delete the old one. A limited key cannot make, change or delete keys, exchange tokens or reach the administration routes. The list of scopes is in the 'ApiKeyScope' schema.
A partner or staff account has no limit on how many keys it holds, and its keys name no workspace: they act as the account.

### Example

```bash
client.sh createUserApiKey id=value Idempotency-Key:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | The account the key is for. For your own, your own user id | [default to null]
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **createUserApiKeyRequest** | [**CreateUserApiKeyRequest**](CreateUserApiKeyRequest.md) |  |

### Return type

[**CreatedUserApiKeyResponse**](CreatedUserApiKeyResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## deleteUserApiKey

Delete an API key

Deletes a key and the record of what it was used for. The key stops working at once on the server that took the request and within a minute on the others, and cannot be brought back: make a new one instead. To stop a key without losing it, switch it off with 'updateUserApiKey'.

### Example

```bash
client.sh deleteUserApiKey id=value keyId=value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | The account the key belongs to | [default to null]
 **keyId** | **string** | The 'keyId' of the key, as the list shows it | [default to null]

### Return type

[**DeleteUserApiKeyResponse**](DeleteUserApiKeyResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getUserAdapterConnections

See which adapter keys an account has connected

Widget adapters are capabilities a widget can use, and some of them act through a service the owner has an
account with: an adapter that sends email needs the owner's email provider key, one that sends texts needs the
owner's SMS provider key. This lists every key an adapter takes from an owner and whether this account has
connected it, so a settings page can show what is missing.

An empty list means no adapter takes a key from an owner at the moment. The list never contains a key: only
whether one is connected and when it was last set.

Connect a key with 'setUserAdapterConnection'; take it away with 'removeUserAdapterConnection'. The widgets of
customers a partner manages use the partner's keys instead ('getPartnerAdapterConnections').

The caller must be the account itself (an API key of that account works, with the 'account:read' scope), or a
Widgetic administrator.

### Example

```bash
client.sh getUserAdapterConnections userId=value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userId** | **string** | The account whose adapter keys to list. For your own, your own user id | [default to null]

### Return type

[**AdapterConnectionListResponse**](AdapterConnectionListResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getUserApiKeyUsageLogs

Read what an API key was used for

Lists the calls made with one key, newest first: when, which path and method, and the status each ended with. Use it to see whether a key is still in use before deleting it, or to see what a key that should not be in use has been doing.

### Example

```bash
client.sh getUserApiKeyUsageLogs id=value keyId=value  limit=value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | The account the key belongs to | [default to null]
 **keyId** | **string** | The 'keyId' of the key, as the list shows it | [default to null]
 **limit** | **integer** | How many calls to return, newest first | [optional] [default to 500]

### Return type

[**GetUserApiKeyUsageLogsResponse**](GetUserApiKeyUsageLogsResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getUserApiKeys

List the API keys of an account

Lists the API keys of an account, in the order they were made: name, the first characters of the key, when it was made, when it expires, when it was last used, whether it is switched on and what it is limited to ('scopes' and 'preset'). The secret of a key is never part of the list. A caller can list its own account's keys; Widgetic staff can list any account's.

### Example

```bash
client.sh getUserApiKeys id=value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | The account the keys belong to. For your own keys, your own user id | [default to null]

### Return type

[**GetUserApiKeys200Response**](GetUserApiKeys200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## removeUserAdapterConnection

Remove an adapter key from an account

Removes a key an adapter was given. The adapter stops working for the widgets that need it: their visitors are
told the feature is unavailable. Nothing else of the widgets changes, and connecting a key again brings them
back.

Removing a key that is not connected answers 200 with 'removed: false': the state asked for is the state it is
in. A key of an adapter that has since been retired from the catalog can still be removed.

This needs an API key with full access. The caller must be the account itself or a Widgetic administrator.

### Example

```bash
client.sh removeUserAdapterConnection userId=value adapterId=value credentialKey=value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userId** | **string** | The account that keeps the key. For your own, your own user id | [default to null]
 **adapterId** | **string** | The adapter the key is for | [default to null]
 **credentialKey** | **string** | The key's name within the adapter | [default to null]

### Return type

[**AdapterConnectionRemovalResponse**](AdapterConnectionRemovalResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## setUserAdapterConnection

Connect an adapter key to an account

Gives an adapter the key it needs to act through a service you have an account with, for the widgets you made.
Take the 'adapterId' and 'credentialKey' from 'getUserAdapterConnections'. Saving a key that is already
connected replaces it.

**What Widgetic does with it.** The key is stored encrypted, bound to this account, this adapter and this
credential, so that a stored value cannot be moved to another. It is never returned, never logged and never
shown to a visitor of a widget. A server of Widgetic opens it for the one call a widget makes through the
adapter, uses it to call the provider on your behalf, and discards it. To cut that off, remove the key here, or
revoke it with the provider.

**What is checked.** That the adapter exists and takes this credential, that an owner may keep it (some are
for a partner only) and that the text is one line of at most 2048 characters. Whether the provider accepts
the key is not checked here: it shows the first time a widget uses it, and the widget tells its owner.

**An address that has to be confirmed.** Some credentials are not a key but the email address Widgetic sends a
widget's messages to ('confirmation: email_code' in 'getUserAdapterConnections'). Saving one checks that it is one
email address and emails a six-digit code to it; the answer says 'awaitingConfirmation: true', and nothing is sent
to the address until the code is given back with 'confirmUserAdapterConnection'. Saving the same address again
before it is confirmed emails a new code (not sooner than a minute after the last); saving the address that is
already confirmed changes nothing. If the code cannot be emailed, nothing is saved.

A widget whose adapter has no key connected, or whose address is not confirmed yet, is not charged and does not
run that adapter: its visitors are told the feature is unavailable, and the owner is told once a day what to do.

This needs an API key with full access. The caller must be the account itself or a Widgetic administrator. A
retry is harmless: saving the same key twice only refreshes when it was set.

### Example

```bash
client.sh setUserAdapterConnection userId=value adapterId=value credentialKey=value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userId** | **string** | The account that keeps the key. For your own, your own user id | [default to null]
 **adapterId** | **string** | The adapter the key is for | [default to null]
 **credentialKey** | **string** | The key's name within the adapter | [default to null]
 **setAdapterConnectionRequest** | [**SetAdapterConnectionRequest**](SetAdapterConnectionRequest.md) |  |

### Return type

[**AdapterConnectionResponse**](AdapterConnectionResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## updateUserApiKey

Rename an API key, or switch it off or on

Renames a key, or switches it off ('isActive: false') or back on. A key that is switched off is refused at once by the server that took the request and within a minute by the others, and can be switched on again; deleting is for a key that is not coming back. The secret, the expiry and the scopes of a key cannot be changed. Only a key with full access can make these requests: a key limited to some scopes is refused with 403 and the code 'API_KEY_SCOPE_MISSING'.
Renaming and switching off can be done with an API key. Switching a key on needs a person signed in on widgetic.com: a request that asks for it with an API key or an SDK token is refused with 403, so a leaked key cannot bring a dormant key back to life.

### Example

```bash
client.sh updateUserApiKey id=value keyId=value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | The account the key belongs to | [default to null]
 **keyId** | **string** | The 'keyId' of the key, as the list shows it | [default to null]
 **updateUserApiKeyRequest** | [**UpdateUserApiKeyRequest**](UpdateUserApiKeyRequest.md) |  |

### Return type

[**UserApiKeyResponse**](UserApiKeyResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

