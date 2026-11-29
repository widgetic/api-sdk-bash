# CreditsApi

All URIs are relative to */v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getUserCreditBalance**](CreditsApi.md#getUserCreditBalance) | **GET** /credits/user/{userId}/balance | Get an account&#39;s credit balance
[**getUserCreditTransactions**](CreditsApi.md#getUserCreditTransactions) | **GET** /credits/user/{userId}/transactions | List an account&#39;s credit ledger



## getUserCreditBalance

Get an account's credit balance

Returns the credits an account holds in the workspace the request acts in: the balance, and how much of
it is reserved by operations that are still running. A credential that belongs to a team acts in that
team, a person signed in on widgetic.com acts in the workspace they last switched to, and any other
credential acts in the person's default workspace (the oldest workspace they own, and for the person who
administers a partner, the partner's own workspace).

An account reads its own balance; with a partner's API key, that is the account of the person who
administers the partner. Widgetic administrators can read any account's, and read all of it (the credits
of every workspace of that account together). An account that has never held credits reads a balance of
0. 'getPartnerCreditBalance' reads the balance of the partner's workspace by partner id.

### Example

```bash
client.sh getUserCreditBalance userId=value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userId** | **string** | The account whose balance to read | [default to null]

### Return type

[**AccountCreditBalanceResponse**](AccountCreditBalanceResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getUserCreditTransactions

List an account's credit ledger

Lists the entries of an account's credit ledger in the workspace the request acts in, newest first: the
entries a team's allowance and spending wrote when it is a team's workspace, the rest when it is the
person's own. A credential that belongs to a team acts in that team, a person signed in on widgetic.com
acts in the workspace they last switched to, and any other credential acts in the person's own workspace.
This is also how an account's usage is read: every operation that spends credits is a 'debit' entry, so
summing the 'debit' entries over a period gives the credits consumed in it in that workspace, and the
other types give what was added to it.

An account reads its own ledger; with a partner's API key, that is the account of the person who
administers the partner. Widgetic administrators can read any account's, and read all of it (the entries
of every workspace of that account together). 'getPartnerCreditTransactions' reads the whole ledger of
that account by partner id.

The page is always bounded: 'limit' defaults to 100 and is capped at 500, 'offset' defaults to 0.

### Example

```bash
client.sh getUserCreditTransactions userId=value  transactionType=value  limit=value  offset=value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userId** | **string** | The account whose ledger to read | [default to null]
 **transactionType** | **string** | Only entries of this type, for instance 'debit' for the credits spent. The types are listed on 'AccountCreditTransaction'. | [optional] [default to null]
 **limit** | **integer** | Maximum number of entries to return | [optional] [default to 100]
 **offset** | **integer** | Number of entries to skip | [optional] [default to 0]

### Return type

[**AccountCreditTransactionListResponse**](AccountCreditTransactionListResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

