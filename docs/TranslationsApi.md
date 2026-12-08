# TranslationsApi

All URIs are relative to */v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**addLanguagesToTranslation**](TranslationsApi.md#addLanguagesToTranslation) | **POST** /translations/{id}/languages | Add new languages to translation experiment
[**deleteTranslation**](TranslationsApi.md#deleteTranslation) | **DELETE** /translations/{id} | Delete a translation experiment
[**getLanguagePresets**](TranslationsApi.md#getLanguagePresets) | **GET** /translations/language-presets | Get language presets for quick selection
[**getSupportedLanguages**](TranslationsApi.md#getSupportedLanguages) | **GET** /translations/supported-languages | Get supported languages
[**getTranslation**](TranslationsApi.md#getTranslation) | **GET** /translations/{id} | Get a specific translation experiment
[**getTranslationAnalytics**](TranslationsApi.md#getTranslationAnalytics) | **GET** /translations/{id}/analytics | Get analytics for translation experiment
[**removeLanguageFromTranslation**](TranslationsApi.md#removeLanguageFromTranslation) | **DELETE** /translations/{id}/languages/{languageCode} | Remove a language from translation experiment
[**retranslateExperiment**](TranslationsApi.md#retranslateExperiment) | **POST** /translations/{id}/retranslate | Retranslate language variants
[**updateTranslationStatus**](TranslationsApi.md#updateTranslationStatus) | **PUT** /translations/{id}/status | Update translation experiment status



## addLanguagesToTranslation

Add new languages to translation experiment

Add new languages to an existing translation experiment and start translation. The translation is found by its id, in the workspace it belongs to: you must be a member of that workspace (and, with an API key, the key must belong to it), otherwise the answer is 404.
Called for one managed user ('X-Managed-User-Id' or 'X-Managed-User-External-Id'), it reaches only that customer's translations: one of another customer, or one made for your own account, answers 404 as if it did not exist. The copies for the new languages are filed under the same customer, so a customer that is switched off cannot add any ('409' 'MANAGED_USER_INACTIVE').
The translation is at 'data.data', and 'data.message' says what was done.

### Example

```bash
client.sh addLanguagesToTranslation id=value Idempotency-Key:value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | Translation experiment ID | [default to null]
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **addLanguagesToTranslationRequest** | [**AddLanguagesToTranslationRequest**](AddLanguagesToTranslationRequest.md) |  |
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**AddLanguagesToTranslationAnswerResponse**](AddLanguagesToTranslationAnswerResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## deleteTranslation

Delete a translation experiment

Delete a translation experiment and all its variants. The translation is found by its id, in the workspace it belongs to: you must be a member of that workspace (and, with an API key, the key must belong to it), otherwise the answer is 404.
Called for one managed user ('X-Managed-User-Id' or 'X-Managed-User-External-Id'), it reaches only that customer's translations: one of another customer, or one made for your own account, answers 404 as if it did not exist.

### Example

```bash
client.sh deleteTranslation id=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | Translation experiment ID | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **translationRevisionRequest** | [**TranslationRevisionRequest**](TranslationRevisionRequest.md) |  | [optional]

### Return type

[**DeleteTranslationResponse**](DeleteTranslationResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getLanguagePresets

Get language presets for quick selection

Get the predefined groups of languages (EU, APAC, and so on) that can be chosen in one go. The list is the same for
everybody, so the call needs no key and takes no customer header.

The groups are at 'data.data.presets'.

### Example

```bash
client.sh getLanguagePresets
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**GetLanguagePresetsAnswerResponse**](GetLanguagePresetsAnswerResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getSupportedLanguages

Get supported languages

Get all the languages a translation experiment can be made in. The list is the same for everybody, so the call needs
no key and takes no customer header.

The languages are at 'data.data.languages', one entry for each language code, and the ones that are chosen by default
at 'data.data.preselected'.

### Example

```bash
client.sh getSupportedLanguages
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**GetSupportedLanguagesAnswerResponse**](GetSupportedLanguagesAnswerResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getTranslation

Get a specific translation experiment

Get details of a specific translation experiment. The translation is found by its id, in the workspace it belongs to: you must be a member of that workspace (and, with an API key, the key must belong to it), otherwise the answer is 404.
Called for one managed user ('X-Managed-User-Id' or 'X-Managed-User-External-Id'), it reaches only that customer's translations: one of another customer, or one made for your own account, answers 404 as if it did not exist.
The translation is at 'data.data'.

### Example

```bash
client.sh getTranslation id=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | Translation experiment ID | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**TranslationAnswerResponse**](TranslationAnswerResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getTranslationAnalytics

Get analytics for translation experiment

Get comparative analytics across all language variants in a translation experiment. The translation is found by its id, in the workspace it belongs to: you must be a member of that workspace (and, with an API key, the key must belong to it), otherwise the answer is 404.
Called for one managed user ('X-Managed-User-Id' or 'X-Managed-User-External-Id'), it reaches only that customer's translations: one of another customer, or one made for your own account, answers 404 as if it did not exist.
The figures are at 'data.data'.

### Example

```bash
client.sh getTranslationAnalytics id=value  period=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | Translation experiment ID | [default to null]
 **period** | **string** | Time period for analytics | [optional] [default to 30d]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**GetTranslationAnalyticsAnswerResponse**](GetTranslationAnalyticsAnswerResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## removeLanguageFromTranslation

Remove a language from translation experiment

Remove a specific language from a translation experiment. The translation is found by its id, in the workspace it belongs to: you must be a member of that workspace (and, with an API key, the key must belong to it), otherwise the answer is 404.
Called for one managed user ('X-Managed-User-Id' or 'X-Managed-User-External-Id'), it reaches only that customer's translations: one of another customer, or one made for your own account, answers 404 as if it did not exist.
The translation is at 'data.data', and 'data.message' says what was done.

### Example

```bash
client.sh removeLanguageFromTranslation id=value languageCode=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | Translation experiment ID | [default to null]
 **languageCode** | **string** | Language code to remove (e.g., 'es', 'fr') | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **translationRevisionRequest** | [**TranslationRevisionRequest**](TranslationRevisionRequest.md) |  | [optional]

### Return type

[**RemoveLanguageFromTranslationAnswerResponse**](RemoveLanguageFromTranslationAnswerResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## retranslateExperiment

Retranslate language variants

Redo translations for existing language variants. The translation is found by its id, in the workspace it belongs to: you must be a member of that workspace (and, with an API key, the key must belong to it), otherwise the answer is 404.
Called for one managed user ('X-Managed-User-Id' or 'X-Managed-User-External-Id'), it reaches only that customer's translations: one of another customer, or one made for your own account, answers 404 as if it did not exist.

### Example

```bash
client.sh retranslateExperiment id=value Idempotency-Key:value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | Translation experiment ID | [default to null]
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **retranslateExperimentRequest** | [**RetranslateExperimentRequest**](RetranslateExperimentRequest.md) |  | [optional]

### Return type

[**RetranslateExperimentResponse**](RetranslateExperimentResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## updateTranslationStatus

Update translation experiment status

Update the status of a translation experiment (active, paused, draft, completed). The translation is found by its id, in the workspace it belongs to: you must be a member of that workspace (and, with an API key, the key must belong to it), otherwise the answer is 404.
Called for one managed user ('X-Managed-User-Id' or 'X-Managed-User-External-Id'), it reaches only that customer's translations: one of another customer, or one made for your own account, answers 404 as if it did not exist.
The translation is at 'data.data', and 'data.message' says what was done.

### Example

```bash
client.sh updateTranslationStatus id=value Idempotency-Key:value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | Translation experiment ID | [default to null]
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **updateTranslationStatusRequest** | [**UpdateTranslationStatusRequest**](UpdateTranslationStatusRequest.md) |  |
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**UpdateTranslationStatusAnswerResponse**](UpdateTranslationStatusAnswerResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

