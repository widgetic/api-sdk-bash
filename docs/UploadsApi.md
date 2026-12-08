# UploadsApi

All URIs are relative to */v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**deleteUpload**](UploadsApi.md#deleteUpload) | **DELETE** /uploads/{id} | Delete an upload
[**getUpload**](UploadsApi.md#getUpload) | **GET** /uploads/{id} | Get an upload by id
[**getUploadLimits**](UploadsApi.md#getUploadLimits) | **GET** /uploads/limits | Upload size limits and accepted file types
[**listUploads**](UploadsApi.md#listUploads) | **GET** /uploads | List the files of your projects
[**removeUploadManagedUser**](UploadsApi.md#removeUploadManagedUser) | **DELETE** /uploads/{id}/managed-user | Take an upload&#39;s managed user label off
[**setUploadManagedUser**](UploadsApi.md#setUploadManagedUser) | **PUT** /uploads/{id}/managed-user | Move an upload to another managed user
[**uploadFile**](UploadsApi.md#uploadFile) | **POST** /uploads | Upload a file



## deleteUpload

Delete an upload

Removes the stored file and the upload row. A file in Widgetic's own storage gives back the space it took from
the storage allowance it was charged to (the team's shared space for a file uploaded in a team workspace); a file in
your own bucket is removed from your bucket. Deleting an upload that is already gone succeeds the same way as the
first delete. A file in a project can be deleted by everyone who can change what is in that project, whoever uploaded
it: you cannot delete a file in a project you can only look at (403 and 'PROJECT_READ_ONLY'), and a key or connection
that does not cover the project is refused with 403 and 'PROJECT_OUT_OF_SCOPE'. A file in a project you are not part
of is not found. A brand kit file, which is in no project, is deleted by the person who uploaded it and by the
workspace's owner, admins and members.
If the storage cannot be reached the call fails and nothing is marked deleted, so it can be repeated.

### Example

```bash
client.sh deleteUpload id=value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** |  | [default to null]

### Return type

[**DeleteUpload200Response**](DeleteUpload200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getUpload

Get an upload by id

The details of one file in a project the caller can open. A file in a project the caller is not part of is not found. A key or a connection that does not cover the file's project is refused with 403 and 'PROJECT_OUT_OF_SCOPE'.

### Example

```bash
client.sh getUpload id=value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | The upload to read | [default to null]

### Return type

[**UploadResponse**](UploadResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getUploadLimits

Upload size limits and accepted file types

The size limit and the accepted file types of the upload endpoints. Read them from here rather than hard-coding thresholds: they are configuration and can change. The limits are the same for every account, whatever its plan: 'multipart_max_bytes' for a file sent in one request (10 MB) and 'tus_max_bytes' for a resumable upload (250 MB).

### Example

```bash
client.sh getUploadLimits
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**UploadLimitsResponse**](UploadLimitsResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## listUploads

List the files of your projects

The files in the projects the caller can open, newest first, whoever uploaded them and including those of people who have since left. Each file names its project ('project_id'). Send 'projectId' for the files of one project: a project the caller cannot open, or that is in another workspace than the one they work in, is 404 and 'PROJECT_NOT_FOUND', and one their key or connection does not cover is 403 and 'PROJECT_OUT_OF_SCOPE'. The workspace is the one a person signed in on widgetic.com switched to, or the one an API key or a connection belongs to. A key or a connection given selected projects lists the files of those projects only. A partner's customer keeps its files in its own project, which is not one of the projects the list covers on its own: name the customer with 'managedUserId' or 'managedUserExternalId' and the list covers that customer's project too (and holds that customer's files only). Deleted files are not listed. Returns at most 'limit' files and has no further pages: a client that needs more narrows the list instead, for example to one managed user's files with 'managedUserId' or 'managedUserExternalId' (only a partner has managed users, so those two need an active partner API key). The files that visitors sent through a widget's upload adapter ('source' is 'widget-visitor-upload') are not part of this list, so that a popular widget does not push the account's own files out of it; naming one widget with 'widgetId' lists what visitors sent to that widget as well.

### Example

```bash
client.sh listUploads  limit=value  projectId=value  managedUserId=value  managedUserExternalId=value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **integer** | Maximum number of files to return | [optional] [default to 50]
 **projectId** | **string** | List only the files of this project. Without it the list covers every project the caller can open in the workspace. | [optional] [default to null]
 **managedUserId** | **string** | List only the files uploaded for this managed user (Widgetic's id for the user), which are in the customer's own project; the list covers that project when this is sent. Partners only, with an active partner API key. Send this or 'managedUserExternalId', not both. | [optional] [default to null]
 **managedUserExternalId** | **string** | List only the files uploaded for the managed user you registered with this 'externalId' (your own identifier for the user), which are in the customer's own project; the list covers that project when this is sent. Partners only. Send this or 'managedUserId', not both. | [optional] [default to null]

### Return type

[**ListUploads200Response**](ListUploads200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## removeUploadManagedUser

Take an upload's managed user label off

Takes an upload off the managed user it is filed under, so it is your own again. Nothing else about the file
changes. An upload that is filed under no one answers the same, so a retry is safe.

Only an upload your own account made can be changed ('404' for any other, and for one that was deleted), and only
with your own API key: a call made for one managed user (an editor session, or the 'X-Managed-User-Id' header) is
refused with '403'. The API key needs the 'partner:write' and 'content:write' scopes. This answer names its fields
in camelCase, whatever the other answers of the uploads routes do.

### Example

```bash
client.sh removeUploadManagedUser id=value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | The upload | [default to null]

### Return type

[**ManagedUserLabelResponse**](ManagedUserLabelResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## setUploadManagedUser

Move an upload to another managed user

Files an upload your account made under a managed user, or moves it to another one, after it was uploaded. Name the
managed user by Widgetic's id ('managedUserId') or by your own identifier for the user ('managedUserExternalId'),
never both. It must be one of your managed users, and switched on ('409 MANAGED_USER_INACTIVE' otherwise).

It changes whose file this is and nothing else: the file, its address and the storage it is charged to stay as they
were. The storage report groups uploads by the managed user they are filed under when it is asked for, so the file
counts for its new managed user from then on. Sending the managed user it already has is not an error.

Only an upload your own account made can be moved ('404' for any other, and for one that was deleted), and only with
your own API key: a call made for one managed user (an editor session, or the 'X-Managed-User-Id' header) is refused
with '403'. The API key needs the 'partner:write' and 'content:write' scopes. This answer names its fields in
camelCase, whatever the other answers of the uploads routes do.

### Example

```bash
client.sh setUploadManagedUser id=value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | The upload to move | [default to null]
 **managedUserReference** | [**ManagedUserReference**](ManagedUserReference.md) |  |

### Return type

[**ManagedUserLabelResponse**](ManagedUserLabelResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## uploadFile

Upload a file

Stores one file for the account and returns its public address. This is how a user's own images,
video and PDFs reach a widget's content.

Send a 'multipart/form-data' request with the file in the field named 'file'. Every file is filed in one project,
and everyone who can open that project can read it: name the project with 'projectId', or name the widget
('widgetId') or the conversation ('conversationId') the file is for and it is filed in that item's project (a
'projectId' that names another project is refused with 400 and 'PROJECT_MISMATCH'). A key or a connection that
covers exactly one project files into it when the call names none. A call that gives no way to tell is refused with
400 and 'PROJECT_REQUIRED'. You must be able to change what is in the project: a project you cannot open, or that is
in another workspace than the one the file is stored in, is 404 and 'PROJECT_NOT_FOUND'; one you can only look at is
403 and 'PROJECT_READ_ONLY'; one your key or connection does not cover is 403 and 'PROJECT_OUT_OF_SCOPE'. The file
counts against the storage of the workspace it is uploaded in, and a full workspace is refused with 413 and
'QUOTA_STORAGE_EXCEEDED'. An API key always uploads to the workspace it was made for, and so does a
Shopify store's session; a person signed in on widgetic.com uploads to the workspace they are currently
working in. The storage of one workspace never adds to another's, and one never lends room to the other.
A file over the size limit is refused with 413 and 'UPLOAD_TOO_LARGE', and a
type that is not accepted with 415 and 'UPLOAD_UNSUPPORTED_TYPE'; 'getUploadLimits' lists the size
limit and the accepted types.

A file is judged by what is in it, not by the type it is sent as. A file that is not the type it claims (a
web page sent as 'image/png') is refused with 415 and 'UPLOAD_UNSUPPORTED_TYPE', and a picture sent under
the wrong picture type is stored under the type it really is, which 'mime_type' in the answer says. An SVG
is rewritten as it is stored: script, 'foreignObject', animation and references to other addresses are
taken out, it must be UTF-8 and at most 2 MB, and the stored file can be larger or smaller than the one
sent. Anything that is not an image, audio or video (a PDF, for example) is served as a download rather
than shown in a page.

When the full storage is a Shopify store's team's, extra storage cannot be added through Shopify yet, so the
message ends by saying so and what to do instead: delete files, or contact support. On a Solo plan it names
the Teams plan (which holds more) and 'error.details.planPageUrl' is the address of the plan page on Shopify.
'error.suggestedAction' says the same in a few words, instead of the usual \"upgrade your storage plan\". Any
other workspace gets the shorter message.

To upload the file for one of your managed users, send 'managedUserId' (Widgetic's id for the user) or
'managedUserExternalId' (your own identifier for the user), not both. Only a partner has managed users, so
this needs an active partner API key. The file stays in your account and counts against its allowance; the
tag lets you list one user's files with 'listUploads'. The managed user must be yours and active: one that is not yours, or does not exist, is refused with 404 and
'MANAGED_USER_NOT_FOUND', and one that is switched off with 409 and 'MANAGED_USER_INACTIVE', before the
file is stored. The tag is set here and does not change afterwards.

Called with an editor session ('createManagedUserEditorSession'), the file is always filed for the
session's own managed user and is always media for widget content: naming another managed user is
refused with 403 and 'MANAGED_USER_SESSION_MISMATCH', and 'contextType', 'source', 'widgetId' and
'conversationId' are ignored. A full storage allowance is refused with the same 413 and
'QUOTA_STORAGE_EXCEEDED', but the message only says that it is not available right now (not how much is
stored: that is the partner's business) and 'error.details.limit' is 'storage'.

An account that administers a partner with a storage destination ('setPartnerStorageDestination') has
its files stored in the partner's own bucket instead. Such a file takes none of the allowance, its 'url'
is served from the partner's public address, and its 'storage_key' is the key in the partner's bucket.
The file is never stored with Widgetic instead: when the destination cannot be used the upload is refused
with 503 and 'STORAGE_DESTINATION_UNAVAILABLE', and when the partner's storage rejects the file with
502 and 'STORAGE_DESTINATION_WRITE_FAILED'.

Partner storage is not optional, and it does not depend on how the file arrives. A partner's own uploads (with
its API key, an SDK token, or from the Widgetic website, the resumable route and the media library alike)
and the uploads of its customers' editor sessions are kept in the partner's own storage or not at all, so a
partner with no destination (or one that removed it after the session was made) has them refused with 409
and 'PARTNER_STORAGE_REQUIRED'; they are never stored with Widgetic. An editor session's browser is only
told that the feature is not available right now.

### Example

```bash
client.sh uploadFile
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **file** | **binary** | The file to store | [default to null]
 **contextType** | **string** | What the file is for. Send 'content-property' for media that becomes widget content (images, video and PDF); the other values are used by Widgetic's own editor. | [optional] [default to content-property]
 **source** | **string** | Which part of the product, or which client, the file comes from | [optional] [default to file-browser-upload]
 **projectId** | **string** | The project to file the file in. Not needed when 'widgetId' or 'conversationId' names the item the file is for, or when your key or connection covers one project only. | [optional] [default to null]
 **widgetId** | **string** | The widget the file is for. The file is filed in the widget's project. | [optional] [default to null]
 **conversationId** | **string** | The conversation the file is for. The file is filed in the project of the conversation's widget. | [optional] [default to null]
 **managedUserId** | **string** | Upload the file for one of your managed users, by Widgetic's id for the user. Partners only, with an active partner API key. Send this or 'managedUserExternalId', not both. | [optional] [default to null]
 **managedUserExternalId** | **string** | The same, by your own identifier for the user, the 'externalId' you gave when you created the managed user. Partners only. Send this or 'managedUserId', not both. | [optional] [default to null]
 **purpose** | **string** | Where in your product you use the file. It is kept with the file, so that a customer's storage can be counted by purpose ('getManagedUserStorageUsage'). Optional; any other value is refused with 400 and 'UPLOAD_INVALID_PURPOSE'. | [optional] [default to null]

### Return type

[**UploadResponse**](UploadResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: multipart/form-data
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

