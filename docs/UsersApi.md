# UsersApi

All URIs are relative to */v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**confirmUserAdapterConnection**](UsersApi.md#confirmUserAdapterConnection) | **POST** /users/{userId}/adapter-connections/{adapterId}/{credentialKey}/confirm | Confirm an adapter address with the code that was emailed to it
[**getUserAdapterConnections**](UsersApi.md#getUserAdapterConnections) | **GET** /users/{userId}/adapter-connections | See which adapter keys an account has connected
[**removeUserAdapterConnection**](UsersApi.md#removeUserAdapterConnection) | **DELETE** /users/{userId}/adapter-connections/{adapterId}/{credentialKey} | Remove an adapter key from an account
[**setUserAdapterConnection**](UsersApi.md#setUserAdapterConnection) | **PUT** /users/{userId}/adapter-connections/{adapterId}/{credentialKey} | Connect an adapter key to an account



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

