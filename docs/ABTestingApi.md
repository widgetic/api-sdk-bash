# ABTestingApi

All URIs are relative to */v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**checkWorkspaceABTestAutoStop**](ABTestingApi.md#checkWorkspaceABTestAutoStop) | **GET** /workspaces/{workspaceId}/ab-tests/{testId}/auto-stop-check | Check Auto-Stop Status in Workspace
[**createWorkspaceABTest**](ABTestingApi.md#createWorkspaceABTest) | **POST** /workspaces/{workspaceId}/ab-tests | Create AB Test in Workspace
[**deleteWorkspaceABTest**](ABTestingApi.md#deleteWorkspaceABTest) | **DELETE** /workspaces/{workspaceId}/ab-tests/{testId} | Delete AB Test from Workspace
[**getAvailableMetrics**](ABTestingApi.md#getAvailableMetrics) | **GET** /metrics/available | Get Available Success Metrics
[**getCompositionABGoalTargets**](ABTestingApi.md#getCompositionABGoalTargets) | **GET** /workspaces/{workspaceId}/compositions/{id}/ab-goal-targets | List the Elements of a Composition That Can Be an A/B Test Goal
[**getWorkspaceABTest**](ABTestingApi.md#getWorkspaceABTest) | **GET** /workspaces/{workspaceId}/ab-tests/{testId} | Get AB Test from Workspace
[**getWorkspaceABTestDiagnosis**](ABTestingApi.md#getWorkspaceABTestDiagnosis) | **GET** /workspaces/{workspaceId}/ab-tests/{testId}/diagnosis | Get AB Test AI Review from Workspace
[**getWorkspaceABTestStatistics**](ABTestingApi.md#getWorkspaceABTestStatistics) | **GET** /workspaces/{workspaceId}/ab-tests/{testId}/statistics | Get AB Test Statistics from Workspace
[**listWorkspaceABTests**](ABTestingApi.md#listWorkspaceABTests) | **GET** /workspaces/{workspaceId}/ab-tests | List AB Tests in Workspace
[**pauseWorkspaceABTest**](ABTestingApi.md#pauseWorkspaceABTest) | **POST** /workspaces/{workspaceId}/ab-tests/{testId}/pause | Pause AB Test in Workspace
[**setWorkspaceABTestDuration**](ABTestingApi.md#setWorkspaceABTestDuration) | **PUT** /workspaces/{workspaceId}/ab-tests/{testId}/duration | Set AB Test Duration in Workspace
[**startWorkspaceABTest**](ABTestingApi.md#startWorkspaceABTest) | **POST** /workspaces/{workspaceId}/ab-tests/{testId}/start | Start AB Test in Workspace
[**stopWorkspaceABTest**](ABTestingApi.md#stopWorkspaceABTest) | **POST** /workspaces/{workspaceId}/ab-tests/{testId}/stop | Stop AB Test in Workspace
[**updateWorkspaceABTest**](ABTestingApi.md#updateWorkspaceABTest) | **PUT** /workspaces/{workspaceId}/ab-tests/{testId} | Update AB Test in Workspace
[**validateWorkspaceGoalTracking**](ABTestingApi.md#validateWorkspaceGoalTracking) | **POST** /workspaces/{workspaceId}/ab-tests/validate-goal-tracking | Validate Goal Tracking in Workspace



## checkWorkspaceABTestAutoStop

Check Auto-Stop Status in Workspace

Checks if an AB test in the specified workspace should automatically stop based on duration, significance, or graduation criteria.
Use the id of the workspace (its organization UUID) as workspaceId.

### Example

```bash
client.sh checkWorkspaceABTestAutoStop workspaceId=value testId=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The id of the workspace (its organization UUID) | [default to null]
 **testId** | **string** | AB test ID | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**CheckWorkspaceABTestAutoStopAnswerResponse**](CheckWorkspaceABTestAutoStopAnswerResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## createWorkspaceABTest

Create AB Test in Workspace

Creates a new AB test in the specified workspace.
Use the id of the workspace (its organization UUID) as workspaceId.

The test is filed in one project, and everyone who can open that project can open the test. Name the project with
'projectId', or leave it out and the test goes in the project of the compositions its versions show: they must all
be in one project, or the call is refused with 400 and 'PROJECT_MISMATCH'. You must be able to edit that project
(403 and 'PROJECT_READ_ONLY' when you can only look at it). A key or a connection given selected projects can create
a test in those projects only (403 and 'PROJECT_OUT_OF_SCOPE').

Called for one managed user ('X-Managed-User-Id' or 'X-Managed-User-External-Id'), the test is filed under that
customer ('managedUserId' in the answer) and every version has to be a composition of that customer: a composition
of another customer, or one that is yours, answers 404 as if it did not exist. A customer may hold only so many
tests ('details.limit' says how many), and a customer that is switched off cannot be given a new one. The
customer comes from the header and nowhere else: a 'managedUserId' in the body is not read.

A test is always made as a draft, and no visitor sees it until it is started with
'POST /workspaces/{workspaceId}/ab-tests/{testId}/start'.

The test is at 'data.data'.

### Example

```bash
client.sh createWorkspaceABTest workspaceId=value Idempotency-Key:value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The id of the workspace (its organization UUID) | [default to null]
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **createABTestRequest** | [**CreateABTestRequest**](CreateABTestRequest.md) |  |
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**ABTestAnswerResponse**](ABTestAnswerResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## deleteWorkspaceABTest

Delete AB Test from Workspace

Deletes an AB test from the specified workspace.
Use the id of the workspace (its organization UUID) as workspaceId.

### Example

```bash
client.sh deleteWorkspaceABTest workspaceId=value testId=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The id of the workspace (its organization UUID) | [default to null]
 **testId** | **string** | AB test ID | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **aBTestRevisionRequest** | [**ABTestRevisionRequest**](ABTestRevisionRequest.md) |  | [optional]

### Return type

[**DeleteWorkspaceABTestResponse**](DeleteWorkspaceABTestResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getAvailableMetrics

Get Available Success Metrics

Lists the goals an A/B test can measure, from the one registry the API validates against: how each goal is
counted ('automatic': the embed SDK recognises it by itself; 'widget-event': the widget has to report it),
whether a version can name the one element of its widget that counts ('supportsElementTarget'), and whether the
goal can be chosen at all ('available', with the reason when it cannot). A test is created with one of the
available goals as its 'primaryMetric'; the embed SDK counts that goal only.

The list is the same for everybody, so the call needs no key and takes no customer header. The goals are at
'data.data'.

### Example

```bash
client.sh getAvailableMetrics
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**GetAvailableMetricsAnswerResponse**](GetAvailableMetricsAnswerResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getCompositionABGoalTargets

List the Elements of a Composition That Can Be an A/B Test Goal

Lists the clickable, submittable and playable elements of the composition's published widget, each with a label a
person recognises and a selector to store as a version's 'goalTarget'. The elements the widget declared for its
goals come first, then elements marked 'data-widgetic-goal': they are the dependable choice.

Also says which goals the widget can be measured on ('goals'), decided when the version was generated.

The rest of the list is read from the page the widget is served as, so elements the widget builds while it runs may
be missing ('complete' is always false); a selector can be typed instead. 'note' says why a list is empty or short.
The elements are at 'data.data'.

### Example

```bash
client.sh getCompositionABGoalTargets workspaceId=value id=value  metric=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The id of the workspace (its organization UUID) | [default to null]
 **id** | **string** | ID of the composition whose widget is read | [default to null]
 **metric** | **string** | Only the elements that can serve this goal (clicks, submissions or plays) | [optional] [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**GetCompositionABGoalTargetsAnswerResponse**](GetCompositionABGoalTargetsAnswerResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getWorkspaceABTest

Get AB Test from Workspace

Retrieves a specific AB test from the specified workspace.
Use the id of the workspace (its organization UUID) as workspaceId.

### Example

```bash
client.sh getWorkspaceABTest workspaceId=value testId=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The id of the workspace (its organization UUID) | [default to null]
 **testId** | **string** | AB test ID | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**ABTestAnswerResponse**](ABTestAnswerResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getWorkspaceABTestDiagnosis

Get AB Test AI Review from Workspace

Returns an AI review of the test: what its versions change, which of the usual levers that is
(urgency, social proof, clarity, pricing, friction, or only looks), and whether the challenger is safe to promote.
It calls another service, so it is slower than the other reads: ask for it only when it is wanted.
A test with fewer than two versions gets a fixed answer that says so.
Use the id of the workspace (its organization UUID) as workspaceId.
The answer is sent once inside the usual '{ success, data }' envelope.

### Example

```bash
client.sh getWorkspaceABTestDiagnosis workspaceId=value testId=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The id of the workspace (its organization UUID) | [default to null]
 **testId** | **string** | AB test ID | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**GetWorkspaceABTestDiagnosis200Response**](GetWorkspaceABTestDiagnosis200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getWorkspaceABTestStatistics

Get AB Test Statistics from Workspace

Returns what an AB test has gathered so far: impressions and conversions overall and for each version,
the statistics that compare each version with the control, and the API's advice on what to do next.
Use the id of the workspace (its organization UUID) as workspaceId.
The answer is sent once inside the usual '{ success, data }' envelope (unlike most AB test routes, which
wrap their data a second time).

### Example

```bash
client.sh getWorkspaceABTestStatistics workspaceId=value testId=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The id of the workspace (its organization UUID) | [default to null]
 **testId** | **string** | AB test ID | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**GetWorkspaceABTestStatistics200Response**](GetWorkspaceABTestStatistics200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## listWorkspaceABTests

List AB Tests in Workspace

Retrieves the AB tests of the specified workspace that the caller can open: the tests of the projects they are part
of. Each test names its project ('projectId'). A key or a connection given selected projects lists the tests of those
projects only. Send 'projectId' to list the tests of one project.
Use the id of the workspace (its organization UUID) as workspaceId.

Called for one managed user ('X-Managed-User-Id' or 'X-Managed-User-External-Id'), it lists that customer's tests
and no others. Called without one, it lists the tests of the projects the caller can open in the workspace. A
customer's tests are filed in that customer's own project, which is not one of those, so only a call made for that
customer lists them. In a partner's own workspace each test says whose it is ('managedUserId',
'managedUserExternalId').

The tests are at 'data.data', and 'data.meta' says how many there are.

### Example

```bash
client.sh listWorkspaceABTests workspaceId=value  status=value  projectId=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The id of the workspace (its organization UUID) | [default to null]
 **status** | **string** | Filter tests by status | [optional] [default to null]
 **projectId** | **string** | List only the tests of this project. Without it the list covers every project of the workspace the caller can open. | [optional] [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**ABTestListAnswerResponse**](ABTestListAnswerResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## pauseWorkspaceABTest

Pause AB Test in Workspace

Pauses an AB test in the specified workspace.
Use the id of the workspace (its organization UUID) as workspaceId.

### Example

```bash
client.sh pauseWorkspaceABTest workspaceId=value testId=value Idempotency-Key:value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The id of the workspace (its organization UUID) | [default to null]
 **testId** | **string** | AB test ID | [default to null]
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **aBTestRevisionRequest** | [**ABTestRevisionRequest**](ABTestRevisionRequest.md) |  | [optional]

### Return type

[**ABTestAnswerResponse**](ABTestAnswerResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## setWorkspaceABTestDuration

Set AB Test Duration in Workspace

Sets the duration for an AB test in the specified workspace, automatically calculating the end date.
Use the id of the workspace (its organization UUID) as workspaceId.

### Example

```bash
client.sh setWorkspaceABTestDuration workspaceId=value testId=value Idempotency-Key:value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The id of the workspace (its organization UUID) | [default to null]
 **testId** | **string** | AB test ID | [default to null]
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **setWorkspaceABTestDurationRequest** | [**SetWorkspaceABTestDurationRequest**](SetWorkspaceABTestDurationRequest.md) |  |
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**SetWorkspaceABTestDurationAnswerResponse**](SetWorkspaceABTestDurationAnswerResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## startWorkspaceABTest

Start AB Test in Workspace

Starts an AB test in the specified workspace.
Use the id of the workspace (its organization UUID) as workspaceId.

### Example

```bash
client.sh startWorkspaceABTest workspaceId=value testId=value Idempotency-Key:value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The id of the workspace (its organization UUID) | [default to null]
 **testId** | **string** | AB test ID | [default to null]
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **aBTestRevisionRequest** | [**ABTestRevisionRequest**](ABTestRevisionRequest.md) |  | [optional]

### Return type

[**ABTestAnswerResponse**](ABTestAnswerResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## stopWorkspaceABTest

Stop AB Test in Workspace

Manually stops a running AB test in the specified workspace, optionally specifying a winning variant.
Use the id of the workspace (its organization UUID) as workspaceId.

### Example

```bash
client.sh stopWorkspaceABTest workspaceId=value testId=value Idempotency-Key:value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The id of the workspace (its organization UUID) | [default to null]
 **testId** | **string** | AB test ID | [default to null]
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **stopWorkspaceABTestRequest** | [**StopWorkspaceABTestRequest**](StopWorkspaceABTestRequest.md) |  | [optional]

### Return type

[**StopWorkspaceABTestAnswerResponse**](StopWorkspaceABTestAnswerResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## updateWorkspaceABTest

Update AB Test in Workspace

Updates an AB test in the specified workspace.
Use the id of the workspace (its organization UUID) as workspaceId.

A 'status' in the body moves the test, and only along the moves a test can make: a draft starts, a running or
paused test can be paused, resumed or ended, and a test that has ended (completed or graduated) stays ended.
Naming the state the test is already in changes nothing, so a retry is safe.

### Example

```bash
client.sh updateWorkspaceABTest workspaceId=value testId=value Idempotency-Key:value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The id of the workspace (its organization UUID) | [default to null]
 **testId** | **string** | AB test ID | [default to null]
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **updateABTestRequest** | [**UpdateABTestRequest**](UpdateABTestRequest.md) |  |
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**ABTestAnswerResponse**](ABTestAnswerResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## validateWorkspaceGoalTracking

Validate Goal Tracking in Workspace

Validates goal tracking capabilities for compositions in the specified workspace.
Use the id of the workspace (its organization UUID) as workspaceId.
The check reads the markup of each composition named, so you must be able to open every one of them (a composition of a
project you are not part of answers 404, one of a project you can only look at is read as usual).
Called for one managed user, every composition named has to be that customer's.
The result is at 'data.data'.

### Example

```bash
client.sh validateWorkspaceGoalTracking workspaceId=value Idempotency-Key:value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The id of the workspace (its organization UUID) | [default to null]
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **validateWorkspaceGoalTrackingRequest** | [**ValidateWorkspaceGoalTrackingRequest**](ValidateWorkspaceGoalTrackingRequest.md) |  |
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**ValidateWorkspaceGoalTrackingAnswerResponse**](ValidateWorkspaceGoalTrackingAnswerResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

