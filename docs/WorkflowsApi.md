# WorkflowsApi

All URIs are relative to */v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**archiveWorkspaceWorkflow**](WorkflowsApi.md#archiveWorkspaceWorkflow) | **POST** /workspaces/{workspaceId}/workflows/{workflowId}/archive | Archive a Workflow
[**createWorkspaceWorkflow**](WorkflowsApi.md#createWorkspaceWorkflow) | **POST** /workspaces/{workspaceId}/workflows | Create a Workflow
[**createWorkspaceWorkflowFromPreset**](WorkflowsApi.md#createWorkspaceWorkflowFromPreset) | **POST** /workspaces/{workspaceId}/workflows/from-preset | Start a Workflow from a starting point
[**deleteWorkspaceWorkflow**](WorkflowsApi.md#deleteWorkspaceWorkflow) | **DELETE** /workspaces/{workspaceId}/workflows/{workflowId} | Delete a Workflow
[**discardWorkspaceWorkflowChanges**](WorkflowsApi.md#discardWorkspaceWorkflowChanges) | **POST** /workspaces/{workspaceId}/workflows/{workflowId}/discard | Discard the Unpublished Changes of a Workflow
[**duplicateWorkspaceWorkflow**](WorkflowsApi.md#duplicateWorkspaceWorkflow) | **POST** /workspaces/{workspaceId}/workflows/{workflowId}/duplicate | Duplicate a Workflow
[**getWorkspaceWorkflow**](WorkflowsApi.md#getWorkspaceWorkflow) | **GET** /workspaces/{workspaceId}/workflows/{workflowId} | Get a Workflow
[**getWorkspaceWorkflowStats**](WorkflowsApi.md#getWorkspaceWorkflowStats) | **GET** /workspaces/{workspaceId}/workflows/{workflowId}/stats | Get what Visitors Did in a Workflow
[**getWorkspaceWorkflowVersion**](WorkflowsApi.md#getWorkspaceWorkflowVersion) | **GET** /workspaces/{workspaceId}/workflows/{workflowId}/versions/{versionId} | Get a Published Version of a Workflow
[**listWorkspaceWorkflowCompositionOptions**](WorkflowsApi.md#listWorkspaceWorkflowCompositionOptions) | **GET** /workspaces/{workspaceId}/workflows/composition-options | List the compositions a workflow can show, and what each can do
[**listWorkspaceWorkflowPresets**](WorkflowsApi.md#listWorkspaceWorkflowPresets) | **GET** /workspaces/{workspaceId}/workflows/presets | List the starting points for a new Workflow
[**listWorkspaceWorkflowVersions**](WorkflowsApi.md#listWorkspaceWorkflowVersions) | **GET** /workspaces/{workspaceId}/workflows/{workflowId}/versions | List the Published Versions of a Workflow
[**listWorkspaceWorkflows**](WorkflowsApi.md#listWorkspaceWorkflows) | **GET** /workspaces/{workspaceId}/workflows | List the Workflows of a Workspace
[**pauseWorkspaceWorkflow**](WorkflowsApi.md#pauseWorkspaceWorkflow) | **POST** /workspaces/{workspaceId}/workflows/{workflowId}/pause | Pause a Workflow
[**publishWorkspaceWorkflow**](WorkflowsApi.md#publishWorkspaceWorkflow) | **POST** /workspaces/{workspaceId}/workflows/{workflowId}/publish | Publish the Draft of a Workflow
[**removeWorkspaceWorkflowManagedUser**](WorkflowsApi.md#removeWorkspaceWorkflowManagedUser) | **DELETE** /workspaces/{workspaceId}/workflows/{workflowId}/managed-user | Take a Workflow&#39;s Managed User Label Off
[**restoreWorkspaceWorkflowVersion**](WorkflowsApi.md#restoreWorkspaceWorkflowVersion) | **POST** /workspaces/{workspaceId}/workflows/{workflowId}/versions/{versionId}/restore | Restore a Version of a Workflow into the Draft
[**resumeWorkspaceWorkflow**](WorkflowsApi.md#resumeWorkspaceWorkflow) | **POST** /workspaces/{workspaceId}/workflows/{workflowId}/resume | Resume a Paused Workflow
[**saveWorkspaceWorkflow**](WorkflowsApi.md#saveWorkspaceWorkflow) | **PUT** /workspaces/{workspaceId}/workflows/{workflowId} | Save the Draft of a Workflow
[**setWorkspaceWorkflowManagedUser**](WorkflowsApi.md#setWorkspaceWorkflowManagedUser) | **PUT** /workspaces/{workspaceId}/workflows/{workflowId}/managed-user | Move a Workflow to Another Managed User
[**unarchiveWorkspaceWorkflow**](WorkflowsApi.md#unarchiveWorkspaceWorkflow) | **POST** /workspaces/{workspaceId}/workflows/{workflowId}/unarchive | Unarchive a Workflow



## archiveWorkspaceWorkflow

Archive a Workflow

Takes a workflow out of the default list and stops it serving: its embeds show only their first composition,
as when paused. It is kept, with its versions and counts, until it is deleted.
The workspace is named by its UUID. Any active member can archive.

### Example

```bash
client.sh archiveWorkspaceWorkflow workspaceId=value workflowId=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users
('X-Managed-User-Id', or an editor session) always names your partner workspace, the one an editor session
answers with ('workspaceId'): a managed user has no workspace of their own, and the id of any other workspace is
answered 404 ('RESOURCE_WORKSPACE_NOT_FOUND'). | [default to null]
 **workflowId** | **string** | The workflow's id | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**WorkflowResponse**](WorkflowResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## createWorkspaceWorkflow

Create a Workflow

Makes a draft workflow. Give it a composition and the workflow is born with one block, which starts it; without
one it starts empty. A workspace holds up to 500 workflows.

A workflow is made in one project, and you must be allowed to change it. With a composition the workflow is made in
the composition's project; without one, name the project with 'projectId' (400 'PROJECT_REQUIRED' otherwise). When
you name both they must agree (400 'PROJECT_MISMATCH'). A workflow chains only the compositions of its own project.
The workspace is named by its UUID. Any active member can create one.

### Example

```bash
client.sh createWorkspaceWorkflow workspaceId=value Idempotency-Key:value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users
('X-Managed-User-Id', or an editor session) always names your partner workspace, the one an editor session
answers with ('workspaceId'): a managed user has no workspace of their own, and the id of any other workspace is
answered 404 ('RESOURCE_WORKSPACE_NOT_FOUND'). | [default to null]
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **createWorkspaceWorkflowRequest** | [**CreateWorkspaceWorkflowRequest**](CreateWorkspaceWorkflowRequest.md) |  |
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**WorkflowDetailResponse**](WorkflowDetailResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## createWorkspaceWorkflowFromPreset

Start a Workflow from a starting point

Makes your own copy of a starting point ('listWorkspaceWorkflowPresets'): a copy of every widget it chains (an
ordinary private widget that serves the starting point's published code), a composition of your own on each copy
(a draft, with the content, design, embed settings and tables of the original), and a draft workflow wired like the
starting point's live version. The workflow is named as you ask, or after the starting point. Nothing you do to the
copy reaches the starting point, and nothing its offerer changes afterwards reaches your copy. The workflow stays a
draft: publish it when it is ready.

A start takes a few seconds, because each widget is copied. Send an 'Idempotency-Key' so that asking again after
a timeout makes one copy. When a start fails (503 with 'details.reason' 'preset_copy_failed') the compositions it
made are removed again, so asking again is safe; the widget copies it made stay in the workspace as ordinary
widgets. The workspace's limit of workflows is checked before anything is copied.

Everything a start makes is in one project, the one you name with 'projectId' (400 'PROJECT_REQUIRED' when you do
not): the widget copies, the compositions and the workflow. You must be allowed to change that project, and it is
checked before anything is copied.

A starting point that is not offered to you, or that can no longer be started, is 404.
The workspace is named by its UUID. Any active member can start one.

### Example

```bash
client.sh createWorkspaceWorkflowFromPreset workspaceId=value Idempotency-Key:value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users
('X-Managed-User-Id', or an editor session) always names your partner workspace, the one an editor session
answers with ('workspaceId'): a managed user has no workspace of their own, and the id of any other workspace is
answered 404 ('RESOURCE_WORKSPACE_NOT_FOUND'). | [default to null]
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **createWorkspaceWorkflowFromPresetRequest** | [**CreateWorkspaceWorkflowFromPresetRequest**](CreateWorkspaceWorkflowFromPresetRequest.md) |  |
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**WorkflowDetailResponse**](WorkflowDetailResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## deleteWorkspaceWorkflow

Delete a Workflow

Deletes a workflow, in whatever state it is in (draft, live, paused or archived), with all its versions and
counts. It cannot be undone: archive the workflow instead to keep it. The compositions it chained are not
touched, and a page whose embed still names the workflow shows the embed's first composition, as for a paused
one. Asking for a workflow that is already gone is \"not found\".
The workspace is named by its UUID. Any active member can delete.

### Example

```bash
client.sh deleteWorkspaceWorkflow workspaceId=value workflowId=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users
('X-Managed-User-Id', or an editor session) always names your partner workspace, the one an editor session
answers with ('workspaceId'): a managed user has no workspace of their own, and the id of any other workspace is
answered 404 ('RESOURCE_WORKSPACE_NOT_FOUND'). | [default to null]
 **workflowId** | **string** | The workflow's id | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**DeleteWorkspaceWorkflow200Response**](DeleteWorkspaceWorkflow200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## discardWorkspaceWorkflowChanges

Discard the Unpublished Changes of a Workflow

Puts the draft back to the live version (its graph and its time zone). Only for a workflow that has been
published; one that never was has no live version to go back to. Names the 'revision' the editor read.
The workspace is named by its UUID. Any active member can discard.

### Example

```bash
client.sh discardWorkspaceWorkflowChanges workspaceId=value workflowId=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users
('X-Managed-User-Id', or an editor session) always names your partner workspace, the one an editor session
answers with ('workspaceId'): a managed user has no workspace of their own, and the id of any other workspace is
answered 404 ('RESOURCE_WORKSPACE_NOT_FOUND'). | [default to null]
 **workflowId** | **string** | The workflow's id | [default to null]
 **publishWorkspaceWorkflowRequest** | [**PublishWorkspaceWorkflowRequest**](PublishWorkspaceWorkflowRequest.md) |  |
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**WorkflowDetailResponse**](WorkflowDetailResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## duplicateWorkspaceWorkflow

Duplicate a Workflow

Makes a draft copy of a workflow (its draft graph, not its versions or counts), named \"<name> (copy)\".
The workspace is named by its UUID. Any active member can duplicate.

### Example

```bash
client.sh duplicateWorkspaceWorkflow workspaceId=value workflowId=value Idempotency-Key:value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users
('X-Managed-User-Id', or an editor session) always names your partner workspace, the one an editor session
answers with ('workspaceId'): a managed user has no workspace of their own, and the id of any other workspace is
answered 404 ('RESOURCE_WORKSPACE_NOT_FOUND'). | [default to null]
 **workflowId** | **string** | The workflow's id | [default to null]
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**WorkflowDetailResponse**](WorkflowDetailResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getWorkspaceWorkflow

Get a Workflow

Reads a workflow with its draft graph and the version that is live.
The workspace is named by its UUID. Any active member can read it.

### Example

```bash
client.sh getWorkspaceWorkflow workspaceId=value workflowId=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users
('X-Managed-User-Id', or an editor session) always names your partner workspace, the one an editor session
answers with ('workspaceId'): a managed user has no workspace of their own, and the id of any other workspace is
answered 404 ('RESOURCE_WORKSPACE_NOT_FOUND'). | [default to null]
 **workflowId** | **string** | The workflow's id | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**WorkflowDetailResponse**](WorkflowDetailResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getWorkspaceWorkflowStats

Get what Visitors Did in a Workflow

Counts per block and per connection over a range of UTC days (the last 30 days when not given, up to 366), for one
version or for all of them. Only counts: how many visitors reached a block, took a connection, or could not be
moved on, and, where the visitor's browser said why a block could not be shown, how many of those failures had each
reason ('failedReasons': a timeout, an error of the widget, a build that failed, or another reason). No visitor and
no value a visitor typed is ever stored.
The workspace is named by its UUID. Any active member can read.

### Example

```bash
client.sh getWorkspaceWorkflowStats workspaceId=value workflowId=value  versionId=value  from=value  to=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users
('X-Managed-User-Id', or an editor session) always names your partner workspace, the one an editor session
answers with ('workspaceId'): a managed user has no workspace of their own, and the id of any other workspace is
answered 404 ('RESOURCE_WORKSPACE_NOT_FOUND'). | [default to null]
 **workflowId** | **string** | The workflow's id | [default to null]
 **versionId** | **string** | Count one version only | [optional] [default to null]
 **from** | **string** | First UTC day (YYYY-MM-DD) | [optional] [default to null]
 **to** | **string** | Last UTC day (YYYY-MM-DD) | [optional] [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**GetWorkspaceWorkflowStats200Response**](GetWorkspaceWorkflowStats200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getWorkspaceWorkflowVersion

Get a Published Version of a Workflow

One published version with its graph, for the read-only preview and for the Runs view.
The workspace is named by its UUID. Any active member can read.

### Example

```bash
client.sh getWorkspaceWorkflowVersion workspaceId=value workflowId=value versionId=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users
('X-Managed-User-Id', or an editor session) always names your partner workspace, the one an editor session
answers with ('workspaceId'): a managed user has no workspace of their own, and the id of any other workspace is
answered 404 ('RESOURCE_WORKSPACE_NOT_FOUND'). | [default to null]
 **workflowId** | **string** | The workflow's id | [default to null]
 **versionId** | **string** | The id of a published version of the workflow | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**GetWorkspaceWorkflowVersion200Response**](GetWorkspaceWorkflowVersion200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## listWorkspaceWorkflowCompositionOptions

List the compositions a workflow can show, and what each can do

The workspace's compositions as the workflow editor offers them, newest first. For each one: its project
('projectId'), whether it can be shown (its widget has a published version), the websites it may be embedded on,
and which triggers it supports. A workflow chains only the compositions of its own project, so ask for that
project's with 'projectId'; without it, the compositions of every project you may open are listed.

- **Input added** ('inputs') is enabled only for a composition that declares at least one table a visitor's
  entries can be written to. Its 'tables' are all of them; its 'fields' are the columns a rule may read (not
  'id' and 'created_at', not a column that is not text, a number or yes/no, and not one whose name says it holds
  a person's private details, such as an email or a phone number).
- **Action in the widget** ('actions') is enabled only when the published widget version declares at least one
  goal. Its 'items' are the goals a trigger can wait for.

When one of them is not enabled, 'reason' says why ('widget_keeps_no_data', 'widget_reports_no_actions' or
'widget_not_published'), so the editor can show the trigger disabled with an explanation. Publishing checks every
reference again against what the composition can do at that moment.
The workspace is named by its UUID. Any active member can read it.

### Example

```bash
client.sh listWorkspaceWorkflowCompositionOptions workspaceId=value  search=value  projectId=value  ids=value  limit=value  offset=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users
('X-Managed-User-Id', or an editor session) always names your partner workspace, the one an editor session
answers with ('workspaceId'): a managed user has no workspace of their own, and the id of any other workspace is
answered 404 ('RESOURCE_WORKSPACE_NOT_FOUND'). | [default to null]
 **search** | **string** | Text the composition's name must contain | [optional] [default to null]
 **projectId** | **string** | Only the compositions of this project (a UUID). Without it, those of every project you may open. | [optional] [default to null]
 **ids** | **string** | Only these compositions (comma-separated ids, at most 50), those of them you may see. Ask for the
compositions a workflow shows with this, so each is found whatever page it would be on. An id you may not
see is left out, as one that does not exist is. | [optional] [default to null]
 **limit** | **integer** | Page size (1-100, 50 when not given) | [optional] [default to null]
 **offset** | **integer** | How many to skip (0 when not given) | [optional] [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**ListWorkspaceWorkflowCompositionOptions200Response**](ListWorkspaceWorkflowCompositionOptions200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## listWorkspaceWorkflowPresets

List the starting points for a new Workflow

The workflows you can start from in this workspace: published workflows that Widgetic offers or, for one of a
partner's managed users, that the partner offers (a managed user is never shown Widgetic's, and a person is never
shown a partner's). Only what can be started now is listed, in the order the offerer set (smallest 'position'
first, then by 'key'). Each shows what you would get, and none shows who made it or any id of its own.
Start from one with 'createWorkspaceWorkflowFromPreset'.
The workspace is named by its UUID. Any active member can read the list.

### Example

```bash
client.sh listWorkspaceWorkflowPresets workspaceId=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users
('X-Managed-User-Id', or an editor session) always names your partner workspace, the one an editor session
answers with ('workspaceId'): a managed user has no workspace of their own, and the id of any other workspace is
answered 404 ('RESOURCE_WORKSPACE_NOT_FOUND'). | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**ListWorkspaceWorkflowPresets200Response**](ListWorkspaceWorkflowPresets200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## listWorkspaceWorkflowVersions

List the Published Versions of a Workflow

Every version the workflow has had, newest first, with who published it and when. The one visitors get is marked
'isLive'.
The workspace is named by its UUID. Any active member can read.

### Example

```bash
client.sh listWorkspaceWorkflowVersions workspaceId=value workflowId=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users
('X-Managed-User-Id', or an editor session) always names your partner workspace, the one an editor session
answers with ('workspaceId'): a managed user has no workspace of their own, and the id of any other workspace is
answered 404 ('RESOURCE_WORKSPACE_NOT_FOUND'). | [default to null]
 **workflowId** | **string** | The workflow's id | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**ListWorkspaceWorkflowVersions200Response**](ListWorkspaceWorkflowVersions200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## listWorkspaceWorkflows

List the Workflows of a Workspace

Lists the workspace's workflows, newest first unless 'sort' says otherwise. Archived workflows are left out
unless 'status' asks for them ('archived', or 'all').

A workflow is in one project, and every row says which ('projectId'). The list holds the workflows of the projects you
are part of; name one with 'projectId' to list only that project's. A project you are not part of is 404
('PROJECT_NOT_FOUND'), and a key or a connection that covers selected projects lists only those.
The workspace is named by its UUID. Any active member can read the list.

Pass 'managedUserId' (Widgetic's id for one of your managed users) or 'managedUserExternalId' (your own identifier for
the user) to list only the workflows made for that customer. Only a partner has managed users, so this needs an
active partner API key.

### Example

```bash
client.sh listWorkspaceWorkflows workspaceId=value  search=value  projectId=value  managedUserId=value  managedUserExternalId=value  status=value  sort=value  limit=value  offset=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users
('X-Managed-User-Id', or an editor session) always names your partner workspace, the one an editor session
answers with ('workspaceId'): a managed user has no workspace of their own, and the id of any other workspace is
answered 404 ('RESOURCE_WORKSPACE_NOT_FOUND'). | [default to null]
 **search** | **string** | Text the workflow's name must contain | [optional] [default to null]
 **projectId** | **string** | Only the workflows of this project (a UUID). Without it, the workflows of every project you may open. | [optional] [default to null]
 **managedUserId** | **string** | Only the workflows made for this customer of yours (a managed user, by Widgetic's id). Partners only, with an active partner API key. They are in the customer's own project, and the list covers that project when this is sent. Not together with 'managedUserExternalId'. | [optional] [default to null]
 **managedUserExternalId** | **string** | Only the workflows made for the customer you registered with this id of your own (a managed user's 'externalId'). Partners only. They are in the customer's own project, and the list covers that project when this is sent. Not together with 'managedUserId'. | [optional] [default to null]
 **status** | **string** | One state to list ('draft', 'live', 'paused', 'archived'), or 'all' for every state. Without it, the ones in use (draft, live and paused). | [optional] [default to null]
 **sort** | **string** | '<field>:<asc|desc>' where field is createdAt, lastPublishedAt, runsCount or name (or just asc / desc for createdAt). Newest first when not given. | [optional] [default to null]
 **limit** | **integer** | Page size (1-100, 50 when not given) | [optional] [default to null]
 **offset** | **integer** | How many to skip (0 when not given) | [optional] [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**ListWorkspaceWorkflows200Response**](ListWorkspaceWorkflows200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## pauseWorkspaceWorkflow

Pause a Workflow

While a workflow is paused, its embeds show only their first composition (the 'composition-id' of the embed) and no
visitor moves on. The live version is kept, and visitors partway through carry on from where they were when it is
resumed. Only a live workflow can be paused.
The workspace is named by its UUID. Any active member can pause.

### Example

```bash
client.sh pauseWorkspaceWorkflow workspaceId=value workflowId=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users
('X-Managed-User-Id', or an editor session) always names your partner workspace, the one an editor session
answers with ('workspaceId'): a managed user has no workspace of their own, and the id of any other workspace is
answered 404 ('RESOURCE_WORKSPACE_NOT_FOUND'). | [default to null]
 **workflowId** | **string** | The workflow's id | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**WorkflowResponse**](WorkflowResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## publishWorkspaceWorkflow

Publish the Draft of a Workflow

Checks the draft and, when nothing stops it, makes it the next version and the one new visitors get. Versions never
change once published. A visitor already partway through keeps the version they started on (for up to 30 days).
The check reads what each composition can do right now (a table the visitor adds to, a goal the widget reports,
the websites it may be embedded on), so a workflow never goes live pointing at something that has gone.
It is refused with 422 ('BUSINESS_OPERATION_INVALID') when the draft has errors; the 'issues' in the error's
'details' name the blocks to fix: an unconnected trigger, a condition without rules, a composition that is not
published, a field or action that is gone, a composition whose allowed websites exclude the site the workflow
starts on. Nothing is published when the draft has no changes since the live version.
The 'revision' is the one the editor read, and a publish of a draft that has moved on is refused with 409.
The workspace is named by its UUID. Any active member can publish.

### Example

```bash
client.sh publishWorkspaceWorkflow workspaceId=value workflowId=value Idempotency-Key:value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users
('X-Managed-User-Id', or an editor session) always names your partner workspace, the one an editor session
answers with ('workspaceId'): a managed user has no workspace of their own, and the id of any other workspace is
answered 404 ('RESOURCE_WORKSPACE_NOT_FOUND'). | [default to null]
 **workflowId** | **string** | The workflow's id | [default to null]
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **publishWorkspaceWorkflowRequest** | [**PublishWorkspaceWorkflowRequest**](PublishWorkspaceWorkflowRequest.md) |  |
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**PublishWorkspaceWorkflow200Response**](PublishWorkspaceWorkflow200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## removeWorkspaceWorkflowManagedUser

Take a Workflow's Managed User Label Off

Takes a workflow of your partner workspace off the managed user it is filed under, so it is your own again. The
workflow's blocks, versions, state and counts stay as they were (only 'updatedAt' moves), and the compositions it
chains stay with the managed users they are filed under. A workflow that is filed under no one answers the same, so a retry is safe. Your own
workflows count toward the 500 a workspace can hold; one that would go over that is refused ('422').

Only with your own API key, in your partner workspace: a call made for one managed user (an editor session, or the
'X-Managed-User-Id' header) is refused with '403', and so is a workspace that is not your partner workspace. The
API key needs the 'partner:write' and 'content:write' scopes, and the plan must include workflows.

### Example

```bash
client.sh removeWorkspaceWorkflowManagedUser workspaceId=value workflowId=value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users
('X-Managed-User-Id', or an editor session) always names your partner workspace, the one an editor session
answers with ('workspaceId'): a managed user has no workspace of their own, and the id of any other workspace is
answered 404 ('RESOURCE_WORKSPACE_NOT_FOUND'). | [default to null]
 **workflowId** | **string** | The workflow's id | [default to null]

### Return type

[**ManagedUserLabelResponse**](ManagedUserLabelResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## restoreWorkspaceWorkflowVersion

Restore a Version of a Workflow into the Draft

Copies a published version into the draft, so it can be changed and published again. Nothing is published and
nothing visitors see changes: the version stays in the history as it was. Names the 'revision' the editor read.
The workspace is named by its UUID. Any active member can restore.

### Example

```bash
client.sh restoreWorkspaceWorkflowVersion workspaceId=value workflowId=value versionId=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users
('X-Managed-User-Id', or an editor session) always names your partner workspace, the one an editor session
answers with ('workspaceId'): a managed user has no workspace of their own, and the id of any other workspace is
answered 404 ('RESOURCE_WORKSPACE_NOT_FOUND'). | [default to null]
 **workflowId** | **string** | The workflow's id | [default to null]
 **versionId** | **string** | The id of a published version of the workflow | [default to null]
 **publishWorkspaceWorkflowRequest** | [**PublishWorkspaceWorkflowRequest**](PublishWorkspaceWorkflowRequest.md) |  |
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**WorkflowDetailResponse**](WorkflowDetailResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## resumeWorkspaceWorkflow

Resume a Paused Workflow

Makes a paused workflow live again, on the version that was live when it was paused.
The workspace is named by its UUID. Any active member can resume.

### Example

```bash
client.sh resumeWorkspaceWorkflow workspaceId=value workflowId=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users
('X-Managed-User-Id', or an editor session) always names your partner workspace, the one an editor session
answers with ('workspaceId'): a managed user has no workspace of their own, and the id of any other workspace is
answered 404 ('RESOURCE_WORKSPACE_NOT_FOUND'). | [default to null]
 **workflowId** | **string** | The workflow's id | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**WorkflowResponse**](WorkflowResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## saveWorkspaceWorkflow

Save the Draft of a Workflow

Saves the name, the time zone and/or the graph of the draft. Send at least one. The save names the 'revision' the
editor started from and is refused with 409 ('BUSINESS_STATE_CONFLICT') when the draft has moved on, so two
people editing do not overwrite each other without knowing; read the workflow again and apply the change to it.
A save is never refused for what is wrong with the graph (a block with no connection yet is normal in a draft):
only the shape is judged here, and what stops a workflow going live is told when it is published. A graph larger
than 200,000 bytes, or with more than 100 blocks or 300 connections, is refused.
An archived workflow cannot be saved. Saving a live workflow changes the draft only: visitors keep getting the
published version until the changes are published.
The workspace is named by its UUID. Any active member can save.

### Example

```bash
client.sh saveWorkspaceWorkflow workspaceId=value workflowId=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users
('X-Managed-User-Id', or an editor session) always names your partner workspace, the one an editor session
answers with ('workspaceId'): a managed user has no workspace of their own, and the id of any other workspace is
answered 404 ('RESOURCE_WORKSPACE_NOT_FOUND'). | [default to null]
 **workflowId** | **string** | The workflow's id | [default to null]
 **saveWorkspaceWorkflowRequest** | [**SaveWorkspaceWorkflowRequest**](SaveWorkspaceWorkflowRequest.md) |  |
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**WorkflowResponse**](WorkflowResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## setWorkspaceWorkflowManagedUser

Move a Workflow to Another Managed User

Files a workflow of your partner workspace under a managed user, or moves it to another one, after it was made.
Name the managed user by Widgetic's id ('managedUserId') or by your own identifier for the user
('managedUserExternalId'), never both. It must be one of your managed users, and switched on
('409 MANAGED_USER_INACTIVE' otherwise).

The workflow's blocks, its versions, its state (live, paused, archived) and the counts of what visitors did stay as
they were, and a live workflow keeps serving. Only 'updatedAt' moves, as it does for any change. The compositions
it chains are not moved with it: each stays filed under the managed user it has. Sending the managed user the
workflow already has is not an error.

Only with your own API key, in your partner workspace: a call made for one managed user (an editor session, or the
'X-Managed-User-Id' header) is refused with '403', and so is a workspace that is not your partner workspace. The
API key needs the 'partner:write' and 'content:write' scopes, and the plan must include workflows.

### Example

```bash
client.sh setWorkspaceWorkflowManagedUser workspaceId=value workflowId=value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users
('X-Managed-User-Id', or an editor session) always names your partner workspace, the one an editor session
answers with ('workspaceId'): a managed user has no workspace of their own, and the id of any other workspace is
answered 404 ('RESOURCE_WORKSPACE_NOT_FOUND'). | [default to null]
 **workflowId** | **string** | The workflow's id | [default to null]
 **managedUserReference** | [**ManagedUserReference**](ManagedUserReference.md) |  |

### Return type

[**ManagedUserLabelResponse**](ManagedUserLabelResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## unarchiveWorkspaceWorkflow

Unarchive a Workflow

Brings an archived workflow back into the list: as paused when it was ever published (resume it to serve visitors
again), as a draft when it never was.
The workspace is named by its UUID. Any active member can unarchive.

### Example

```bash
client.sh unarchiveWorkspaceWorkflow workspaceId=value workflowId=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users
('X-Managed-User-Id', or an editor session) always names your partner workspace, the one an editor session
answers with ('workspaceId'): a managed user has no workspace of their own, and the id of any other workspace is
answered 404 ('RESOURCE_WORKSPACE_NOT_FOUND'). | [default to null]
 **workflowId** | **string** | The workflow's id | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**WorkflowResponse**](WorkflowResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

