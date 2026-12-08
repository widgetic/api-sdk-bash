# WidgetsApi

All URIs are relative to */v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createCompositionFromWidget**](WidgetsApi.md#createCompositionFromWidget) | **POST** /widgets/{id}/composition | Create a composition for a widget in one call
[**createWidget**](WidgetsApi.md#createWidget) | **POST** /widgets | Create Widget
[**getWidgets**](WidgetsApi.md#getWidgets) | **GET** /widgets | List Widgets
[**getWidgetsBatch**](WidgetsApi.md#getWidgetsBatch) | **POST** /widgets/batch | Get Widgets Batch
[**removeWidgetManagedUser**](WidgetsApi.md#removeWidgetManagedUser) | **DELETE** /widgets/{id}/managed-user | Take a Widget&#39;s Managed User Label Off
[**setWidgetManagedUser**](WidgetsApi.md#setWidgetManagedUser) | **PUT** /widgets/{id}/managed-user | Move a Widget to Another Managed User



## createCompositionFromWidget

Create a composition for a widget in one call

After a managed user publishes a widget from the creator, call this with the widget id, the customer's
managed user (when the widget is not already filed under one), and optional content, design, embed settings
and locale. Every input is validated before a single insert; a failure never leaves a half-made composition.

When the widget is already tagged with a managed user, you may omit 'managedUserId'. When you send it, it
must match that tag. Only a partner has managed users, so 'managedUserId' needs an active partner API key.

A widget that keeps what visitors send (a form, a vote, a rating) declares its tables in its own source
('src/lib/meta/database.json'); they are made for the composition here, in a schema of its own, as the widget
was when it was last published. A widget that keeps nothing leaves the composition without tables. If the
tables cannot be made just now, or the widget's file cannot be used, the composition is still created ('201')
and 'meta.warnings' says why; the tables are made the next time the widget is generated.

The widget must be published. The 'Idempotency-Key' header is required.

### Example

```bash
client.sh createCompositionFromWidget id=value Idempotency-Key:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | The widget id | [default to null]
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **createCompositionFromWidgetRequest** | [**CreateCompositionFromWidgetRequest**](CreateCompositionFromWidgetRequest.md) |  |

### Return type

[**CompositionResponse**](CompositionResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## createWidget

Create Widget

Creates a widget for your account: a named record with a type and some starting content, on a canvas of
its own (or on an empty canvas of yours that you name: a canvas holds one widget, and one that already has a
widget is refused with 409 and 'CANVAS_ALREADY_HAS_WIDGET'). It costs no credits and has no code yet; the code is generated for
it afterwards. The new widget is yours, and you can list it with 'getWidgets'. A widget is a draft until
you say otherwise ('isDraft: false').

If a step after the widget was saved does not go through, the widget is still created, and
'data.warnings' says what did not. Read it before relying on the widget.

A widget can be placed on one of your canvases ('canvasId'), in a project you can edit ('projectId') or in a
workspace where you may create widgets ('organizationId'). Naming anything you cannot use is refused
with 403, and the answer is the same whether it exists or not. Leave 'projectId' out and a key or a connection that
reaches exactly one project files the widget in that project.

Every widget belongs to one workspace. It goes where its project is; with no project, in the workspace you
name ('organizationId'); and when you name neither, in the workspace the call works in (the one your API key
or connection belongs to, or the one you last chose on widgetic.com). A project of one workspace together with
the id of another is refused with 400. A person who belongs to no workspace yet is told so (403
'NO_WORKSPACE'), and a call that acts for no person (an internal service) must name the workspace.

To make the widget for one of your managed users, send 'managedUserId' or 'managedUserExternalId'. Only a
partner has managed users, so this needs an active partner API key. The widget stays in your account and is
yours to edit; the tag lets you list one user's widgets with 'getWidgets'. The managed user must be yours
and active: one that is not yours, or does not exist, is answered with 404 and 'MANAGED_USER_NOT_FOUND',
and one that is switched off with 409 and 'MANAGED_USER_INACTIVE'. The tag is set here and does not change
afterwards.

This call has a limit of its own: 120 per minute for each account (ask Widgetic if you need more). Past
that the call is answered with 429 and a 'Retry-After'. A widget has no database of its own: what the
visitors of a composition leave is kept in the tables of that composition, made when the composition is.
The 'Idempotency-Key' header is required; send the same key when you retry, so one widget is created, not
two.

### Example

```bash
client.sh createWidget Idempotency-Key:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **idempotencyKey** | **string** | A unique value (a UUID is fine) that makes a retry of this request safe. | [default to null]
 **newWidget** | [**NewWidget**](NewWidget.md) |  |

### Return type

[**CreateWidget201Response**](CreateWidget201Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getWidgets

List Widgets

Lists the widgets your account owns, newest first. A widget is the reusable piece a composition is made
from; this is your own library, not a catalogue of Widgetic's widgets.

Pass 'page' (counting from 1) and 'size' (1 to 100, 20 when left out) to read the list one page at a time.
'meta' then carries 'total', 'hasNextPage' and 'hasPreviousPage', so a client can walk the list to its end.
A page past the end is an empty list. Without 'page' and 'size' the call returns the whole list in one
response, which only suits an account with a few widgets.

Pass 'canvasId' to find the widget on one of your canvases. A canvas holds one widget, so that list has one
widget, or none while the canvas is empty. It is always returned whole, whatever 'page' and 'size' say.

Pass 'managedUserId' (Widgetic's id for one of your managed users) or 'managedUserExternalId' (your own
identifier for the user) to list only the widgets made for that managed user. Only a partner has managed
users, so this needs an active partner API key. The widgets of your other managed users, and your own, are
left out. It combines with 'page', 'size' and 'canvasId'. A managed user that is not yours, or does not
exist, is answered with 404 and 'MANAGED_USER_NOT_FOUND'.

### Example

```bash
client.sh getWidgets  page=value  size=value  canvasId=value  managedUserId=value  managedUserExternalId=value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **integer** | Page to return, counting from 1. Giving 'page' or 'size' turns paging on. | [optional] [default to null]
 **size** | **integer** | How many widgets a page holds (20 when 'page' is given without it). Giving 'page' or 'size' turns paging on. | [optional] [default to null]
 **canvasId** | **string** | Find the widget on this canvas. A canvas holds one widget, so the list has one widget, or none while the canvas is empty. The list is returned whole. | [optional] [default to null]
 **managedUserId** | **string** | List only the widgets made for this managed user (Widgetic's id for the user). Partners only, with an active partner API key. Send this or 'managedUserExternalId', not both. | [optional] [default to null]
 **managedUserExternalId** | **string** | List only the widgets made for the managed user you registered with this 'externalId' (your own identifier for the user). Partners only. Send this or 'managedUserId', not both. | [optional] [default to null]

### Return type

[**GetWidgets200Response**](GetWidgets200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getWidgetsBatch

Get Widgets Batch

Retrieves multiple widgets by their IDs in a single request. An id that is not found, or that is not yours, is reported in 'errors' exactly like one that does not exist. Called with an editor session, only the widgets made for the session's managed user are returned.

### Example

```bash
client.sh getWidgetsBatch
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **getWidgetsBatchRequest** | [**GetWidgetsBatchRequest**](GetWidgetsBatchRequest.md) |  |

### Return type

[**GetWidgetsBatchResponse**](GetWidgetsBatchResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## removeWidgetManagedUser

Take a Widget's Managed User Label Off

Takes a widget off the managed user it is filed under, so it is your own again. Its canvas comes off the managed
user with it. The compositions made from the widget keep the managed user each one is filed under. A widget that
is filed under no one answers the same, so a retry is safe.

Only the account that made the widget can do this ('404' for any other), and only with your own API key: a call
made for one managed user (an editor session, or the 'X-Managed-User-Id' header) is refused with '403'.
The API key needs the 'partner:write' and 'content:write' scopes.

### Example

```bash
client.sh removeWidgetManagedUser id=value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | Widget ID | [default to null]

### Return type

[**ManagedUserLabelResponse**](ManagedUserLabelResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## setWidgetManagedUser

Move a Widget to Another Managed User

Files a widget you made under a managed user, or moves it to another one, after it was created. Name the managed
user by Widgetic's id ('managedUserId') or by your own identifier for the user ('managedUserExternalId'), never
both. It must be one of your managed users, and switched on ('409 MANAGED_USER_INACTIVE' otherwise).

The widget's canvas moves with it, because a widget made without a canvas of its own gets one filed under the same
managed user. The compositions made from the widget do not move: each keeps the managed user it is filed under,
so a widget can stay shared by compositions of several of your customers. Nothing else about the widget changes.
Reports read who something is filed under when they are asked for, so the widget counts for its new managed user
from then on. Sending the managed user it already has is not an error.

Only the account that made the widget can do this ('404' for any other), and only with your own API key: a call
made for one managed user (an editor session, or the 'X-Managed-User-Id' header) is refused with '403'.
The API key needs the 'partner:write' and 'content:write' scopes.

### Example

```bash
client.sh setWidgetManagedUser id=value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | Widget ID | [default to null]
 **managedUserReference** | [**ManagedUserReference**](ManagedUserReference.md) |  |

### Return type

[**ManagedUserLabelResponse**](ManagedUserLabelResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

