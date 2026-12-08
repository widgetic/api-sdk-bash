# CompositionsApi

All URIs are relative to */v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**addAiAnswersKnowledgeDocument**](CompositionsApi.md#addAiAnswersKnowledgeDocument) | **POST** /compositions/{id}/adapters/ai-answers/knowledge/documents | Add a document for a widget&#39;s AI to answer from
[**addAiAnswersKnowledgeFile**](CompositionsApi.md#addAiAnswersKnowledgeFile) | **POST** /compositions/{id}/adapters/ai-answers/knowledge/documents/file | Add a text file or a picture of a document (a PDF once PDFs are read) for a widget&#39;s AI to answer from
[**checkCompositionAccess**](CompositionsApi.md#checkCompositionAccess) | **GET** /compositions/{id}/access | Check Composition Access
[**createComposition**](CompositionsApi.md#createComposition) | **POST** /compositions | Create Composition
[**createCompositionContentItem**](CompositionsApi.md#createCompositionContentItem) | **POST** /compositions/{id}/content/{list}/items | Add a content list item
[**createCompositionDatabaseRecord**](CompositionsApi.md#createCompositionDatabaseRecord) | **POST** /compositions/{id}/database/{table} | Create Record In Composition Database
[**deleteComposition**](CompositionsApi.md#deleteComposition) | **DELETE** /compositions/{id} | Delete Composition
[**deleteCompositionContentItem**](CompositionsApi.md#deleteCompositionContentItem) | **DELETE** /compositions/{id}/content/{list}/items/{itemId} | Delete a content list item
[**deleteCompositionDataSource**](CompositionsApi.md#deleteCompositionDataSource) | **DELETE** /compositions/{id}/data-source | Remove the composition data source binding
[**deleteCompositionDatabaseRecord**](CompositionsApi.md#deleteCompositionDatabaseRecord) | **DELETE** /compositions/{id}/database/{table}/{recordId} | Delete Record From Composition Database
[**deleteCompositionEntryItems**](CompositionsApi.md#deleteCompositionEntryItems) | **DELETE** /compositions/{id}/entries/{table}/items | Delete composition entry items by id or host context
[**describeCompositionEntries**](CompositionsApi.md#describeCompositionEntries) | **GET** /compositions/{id}/entries | Describe What a Composition Keeps
[**duplicateComposition**](CompositionsApi.md#duplicateComposition) | **POST** /compositions/{id}/duplicate | Duplicate Composition
[**exportCompositionEntryItems**](CompositionsApi.md#exportCompositionEntryItems) | **GET** /compositions/{id}/entries/{table}/export | Export composition entry items
[**getAiAnswersKnowledge**](CompositionsApi.md#getAiAnswersKnowledge) | **GET** /compositions/{id}/adapters/ai-answers/knowledge | See the documents a widget&#39;s AI answers from
[**getAllCompositions**](CompositionsApi.md#getAllCompositions) | **GET** /compositions | Get All Compositions
[**getCompositionById**](CompositionsApi.md#getCompositionById) | **GET** /compositions/{id} | Get Composition
[**getCompositionContent**](CompositionsApi.md#getCompositionContent) | **GET** /compositions/{id}/content | Get Current Content
[**getCompositionContentSchema**](CompositionsApi.md#getCompositionContentSchema) | **GET** /compositions/{id}/schema/content | Get Content Schema
[**getCompositionDataSource**](CompositionsApi.md#getCompositionDataSource) | **GET** /compositions/{id}/data-source | Read the composition data source binding
[**getCompositionDatabaseRecord**](CompositionsApi.md#getCompositionDatabaseRecord) | **GET** /compositions/{id}/database/{table}/{recordId} | Get Record From Composition Database
[**getCompositionDatabaseRecords**](CompositionsApi.md#getCompositionDatabaseRecords) | **GET** /compositions/{id}/database/{table} | Get All Records From Composition Database Table
[**getCompositionDesign**](CompositionsApi.md#getCompositionDesign) | **GET** /compositions/{id}/design | Get Composition Design
[**getCompositionDesignSchema**](CompositionsApi.md#getCompositionDesignSchema) | **GET** /compositions/{id}/schema/design | Get Design Schema
[**getCompositionEmbedSchema**](CompositionsApi.md#getCompositionEmbedSchema) | **GET** /compositions/{id}/schema/embed | Get Embed Schema
[**getCompositionEmbedSettings**](CompositionsApi.md#getCompositionEmbedSettings) | **GET** /compositions/{id}/embed-settings | Get Composition Embed Settings
[**getCompositionPreview**](CompositionsApi.md#getCompositionPreview) | **GET** /compositions/{id}/preview | Get Composition Preview
[**getCompositionVersions**](CompositionsApi.md#getCompositionVersions) | **GET** /compositions/{id}/versions | Get Composition Versions
[**getCompositionsBatch**](CompositionsApi.md#getCompositionsBatch) | **POST** /compositions/batch | Get Compositions Batch
[**listCompositionEntryItems**](CompositionsApi.md#listCompositionEntryItems) | **GET** /compositions/{id}/entries/{table}/items | List composition entry items with paging and filters
[**patchCompositionContentItem**](CompositionsApi.md#patchCompositionContentItem) | **PATCH** /compositions/{id}/content/{list}/items/{itemId} | Update a content list item
[**readCompositionEntries**](CompositionsApi.md#readCompositionEntries) | **GET** /compositions/{id}/entries/{table} | Read the Entries of a Composition&#39;s Table
[**removeAiAnswersKnowledgeDocument**](CompositionsApi.md#removeAiAnswersKnowledgeDocument) | **DELETE** /compositions/{id}/adapters/ai-answers/knowledge/documents/{documentId} | Remove a document from a widget&#39;s knowledge base
[**removeCompositionManagedUser**](CompositionsApi.md#removeCompositionManagedUser) | **DELETE** /compositions/{id}/managed-user | Take a Composition&#39;s Managed User Label Off
[**setCompositionDataSource**](CompositionsApi.md#setCompositionDataSource) | **PUT** /compositions/{id}/data-source | Bind a public JSON data source for embed refresh
[**setCompositionManagedUser**](CompositionsApi.md#setCompositionManagedUser) | **PUT** /compositions/{id}/managed-user | Move a Composition to Another Managed User
[**setDynamicContent**](CompositionsApi.md#setDynamicContent) | **PUT** /compositions/{id}/content | Set Dynamic Content
[**updateComposition**](CompositionsApi.md#updateComposition) | **PUT** /compositions/{id} | Update Composition
[**updateCompositionDatabaseRecord**](CompositionsApi.md#updateCompositionDatabaseRecord) | **PUT** /compositions/{id}/database/{table}/{recordId} | Update Record In Composition Database
[**updateCompositionStatus**](CompositionsApi.md#updateCompositionStatus) | **PUT** /compositions/{id}/status | Update Composition Status
[**validateCompositionContent**](CompositionsApi.md#validateCompositionContent) | **POST** /compositions/{id}/content/validate | Validate Content



## addAiAnswersKnowledgeDocument

Add a document for a widget's AI to answer from

Gives the widget's AI a document to answer visitors' questions from. Send the title and the plain text. The call
returns once the document is ready to be used, which takes a few seconds, longer for a long text.

**How it is used.** The text is cleaned, cut into short passages and each passage is turned into numbers (an
embedding) so the widget can find the passages nearest to a question. When a visitor asks, the nearest passages and
the question are shown to an AI model, which writes the answer from them and from nothing else; if the documents
say nothing about the question the visitor is told so, and the owner is not charged for that question. The titles of
the documents an answer used are shown to the visitor as its sources.

**What leaves Widgetic.** The text of a document is sent to OpenAI to be embedded when it is added, and the
passages used for a question are sent to the AI model that writes the answer. Say so in your privacy policy.

**Treat every document as public.** An answer can quote or paraphrase anything a document says, to any visitor of
the widget. Do not add passwords, keys, personal data or anything that must stay private.

**Limits.** A widget holds up to 20 documents, each up to 100000 characters, and up to 400000 characters in all
('getAiAnswersKnowledge' reports the current numbers). This call takes text. To add a text file or a picture of a
document (a PDF too, once PDFs are read) without turning it into text yourself, use 'addAiAnswersKnowledgeFile'. Adding a document costs no
credits. The same text cannot be added twice to one widget (409).

The caller must be allowed to change the widget. An API key needs the 'content:write' scope. Adds are limited to ten
in ten minutes per person. A partner's customer in an editor session is one person of its own: its adds are not
counted with the partner's other customers'.

### Example

```bash
client.sh addAiAnswersKnowledgeDocument id=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | The widget (composition) to add the document to | [default to null]
 **addAiAnswersKnowledgeDocumentRequest** | [**AddAiAnswersKnowledgeDocumentRequest**](AddAiAnswersKnowledgeDocumentRequest.md) |  |
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**AiAnswersKnowledgeDocumentResponse**](AiAnswersKnowledgeDocumentResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## addAiAnswersKnowledgeFile

Add a text file or a picture of a document (a PDF once PDFs are read) for a widget's AI to answer from

Gives the widget's AI a document made from a file. Send a 'multipart/form-data' request with the file in the field
named 'file' and, if you like, a 'title'. The file is turned into text and then added exactly as
'addAiAnswersKnowledgeDocument' adds text: the same cleaning, the same limits, the same refusal of a copy of a
document the widget already has. The call returns once the document is ready to be used, which takes a few seconds
(a PDF is read first, so it takes longer).

**PDFs are not read yet.** For now a PDF is refused with 415, in a sentence that says what to do instead: paste the
text, upload it as a text file, or upload its pages as pictures. What this description says about a PDF is what will
hold from the day PDFs are read.

**Which files.**
- A **PDF** (not read yet, see above), up to 10 MB and 300 pages. Its text is read and its paragraphs are put back
  together. A PDF that is only pictures of pages (a scan) has no text to read: upload the pages as pictures instead.
  A PDF locked with a password is refused.
- A **text file**: '.txt', '.text', '.md', '.markdown' or '.csv', in UTF-8, UTF-16 or Windows-1252.
- A **picture of a document**: PNG, JPEG or WebP, up to 4 MB. The text in it is read with the same text recognition
  as the 'ocr' adapter.
- Word and other office files are not read yet: save the file as a PDF and upload that.

What a file is comes from what is in it, not from its name or the type it is sent as. A file that is none of these is
refused with 415.

**The title.** Left out, the name of the file (without its extension) is the title. Visitors see the title as the
source of an answer, so send one that means something to them.

**The file is not kept.** Only its text, cut into passages, is kept, and 'getAiAnswersKnowledge' never returns it.

**What leaves Widgetic.** As for text, the words of the document are sent to OpenAI to be embedded when it is added,
and the passages used for a question are sent to the AI model that writes the answer. A picture is also sent to the
text recognition service. A PDF is read on Widgetic's own servers and is not sent anywhere to be read. Say so in your
privacy policy.

**Treat every document as public.** An answer can quote or paraphrase anything a document says, to any visitor of
the widget. Do not add passwords, keys, personal data or anything that must stay private.

**Limits.** The widget's limits are those of 'addAiAnswersKnowledgeDocument' (up to 20 documents, each up to 100000
characters of text, and up to 400000 characters in all; 'getAiAnswersKnowledge' reports the current numbers), and
the file is at most 10 MB. Adding a document costs no credits. The same text cannot be added twice to one widget
(409).

The caller must be allowed to change the widget. An API key needs the 'content:write' scope. Adds, from text or from
a file, share one limit of ten in ten minutes per person. A partner's customer in an editor session is one person
of its own: its adds are not counted with the partner's other customers'.

### Example

```bash
client.sh addAiAnswersKnowledgeFile id=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | The widget (composition) to add the document to | [default to null]
 **file** | **binary** | The file, which is a text file or a picture of a document (a PDF is not read yet). One file only | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **title** | **string** | What the document is called, on one line. Visitors see it as the source of an answer. Left out, the name of the file stands in for it | [optional] [default to null]

### Return type

[**AiAnswersKnowledgeDocumentResponse**](AiAnswersKnowledgeDocumentResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: multipart/form-data
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## checkCompositionAccess

Check Composition Access

Checks if the authenticated user can access a specific composition based on workspace context and permissions.

### Example

```bash
client.sh checkCompositionAccess id=value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | Composition ID | [default to null]

### Return type

[**CheckCompositionAccessResponse**](CheckCompositionAccessResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## createComposition

Create Composition

Creates a new composition.

To make the composition for one of your managed users, send 'managedUserId' or 'managedUserExternalId'.
Only a partner has managed users, so this needs an active partner API key. The composition stays in your
account and is yours to edit; the tag lets you list one user's compositions with 'getAllCompositions'. The
managed user must be yours and active: one that is not yours, or does not exist, is answered with 404 and
'MANAGED_USER_NOT_FOUND', and one that is switched off with 409 and 'MANAGED_USER_INACTIVE'. The tag is set
here and does not change afterwards. A copy made with 'duplicateComposition' keeps the tag of the original.

An editor session with the 'creator' surface may call this to start a composition of a widget it built:
it sends only 'name', 'widgetId' (a widget made for the session's managed user) and 'content', and the
composition is always made for that managed user.

Name the project with 'projectId': a project you are part of and may change (read-only access is refused,
'PROJECT_READ_ONLY'; a project you are not part of, or one in another workspace, is 'PROJECT_NOT_FOUND'), that the key or
connection covers ('PROJECT_OUT_OF_SCOPE'). Leave it out and the composition goes in the project of its widget. A key
or an MCP app given selected projects files it in the widget's project when it covers that one, else in the
one project it covers; with several and none named the call is refused ('PROJECT_REQUIRED').

Send 'databaseSchema' to give the composition tables of its own for what visitors send it (the shape, the
allowed types and the limits are described on the field). A 'databaseSchema' that cannot be used is refused
before anything is created, with '400' and 'INVALID_DATABASE_SCHEMA'. If the composition is created but its
tables cannot be made just now, the answer is still '201' and 'meta.warnings' says so.

Leave 'databaseSchema' out and the composition gets the tables its widget declares in its own source
('src/lib/meta/database.json'), if it declares any: they are made the same way, in a schema of the
composition's own. A widget that keeps nothing leaves the composition without tables. If the widget's file
cannot be used, or its tables cannot be made just now, the answer is still '201' and 'meta.warnings' says so.
The widget is read as it was when it was last published (as it is now, when it never was).

The 'Idempotency-Key' header is required ('400' without it). Send the same key when you retry, so one
composition is created, not two.

### Example

```bash
client.sh createComposition Idempotency-Key:value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **newComposition** | [**NewComposition**](NewComposition.md) |  |
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**CompositionResponse**](CompositionResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## createCompositionContentItem

Add a content list item

Creates one item in a widget content list without replacing the whole list. Item field keys are widget data (camelCase or snake_case are kept as sent). Partners use this to keep galleries in sync.

### Example

```bash
client.sh createCompositionContentItem id=value list=value Idempotency-Key:value If-Match:value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** |  | [default to null]
 **list** | **string** | List name from the content schema ('contentItems') or 'items' | [default to null]
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **createCompositionContentItemRequest** | [**CreateCompositionContentItemRequest**](CreateCompositionContentItemRequest.md) |  |
 **ifMatch** | **string** | Optional content version from ETag | [optional] [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**ContentItemWriteResultResponse**](ContentItemWriteResultResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## createCompositionDatabaseRecord

Create Record In Composition Database

Creates a new record in one of the composition's tables. Only the composition's own tables (made from its 'databaseSchema' or from the tables its widget declares) can be reached; any other table name answers '404'.

### Example

```bash
client.sh createCompositionDatabaseRecord id=value table=value Idempotency-Key:value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | ID of the composition | [default to null]
 **table** | **string** | Name of the database table | [default to null]
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **body** | **map** |  |
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**CompositionDatabaseRecordResponse**](CompositionDatabaseRecordResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## deleteComposition

Delete Composition

Deletes a specific composition, and the data it keeps (the tables it declared and what visitors left in them).

### Example

```bash
client.sh deleteComposition id=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | The ID of the composition to delete | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

(empty response body)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## deleteCompositionContentItem

Delete a content list item

### Example

```bash
client.sh deleteCompositionContentItem id=value list=value itemId=value Idempotency-Key:value If-Match:value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** |  | [default to null]
 **list** | **string** |  | [default to null]
 **itemId** | **string** |  | [default to null]
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **ifMatch** | **string** |  | [optional] [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**DeleteCompositionContentItemResponse**](DeleteCompositionContentItemResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## deleteCompositionDataSource

Remove the composition data source binding

Removes the binding. Asking again, or asking for a composition that had none, is not an error: the composition has no data source afterwards, and that is all 'removed: true' says.

### Example

```bash
client.sh deleteCompositionDataSource id=value Idempotency-Key:value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** |  | [default to null]
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**DeleteCompositionDataSourceResponse**](DeleteCompositionDataSourceResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## deleteCompositionDatabaseRecord

Delete Record From Composition Database

Deletes a specific record from one of the composition's tables. Only the composition's own tables (made from its 'databaseSchema' or from the tables its widget declares) can be reached; any other table name answers '404'.

### Example

```bash
client.sh deleteCompositionDatabaseRecord id=value table=value recordId=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | ID of the composition | [default to null]
 **table** | **string** | Name of the database table | [default to null]
 **recordId** | **string** | ID of the record to delete | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**CompositionDatabaseRecordResponse**](CompositionDatabaseRecordResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## deleteCompositionEntryItems

Delete composition entry items by id or host context

Delete by comma-separated ids (1–100) or by context filters (not both). Rate limit 30 requests per minute.

### Example

```bash
client.sh deleteCompositionEntryItems id=value table=value  ids=value  Specify as:   Specify as:  X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** |  | [default to null]
 **table** | **string** |  | [default to null]
 **ids** | **string** |  | [optional] [default to null]
 **context** | [**map[String, string]**](string.md) | Host context filters as 'context[key]=value' (max 5 keys, counting dotted 'context.key' too). Use 'column.<name>=value' for columns whose names collide with reserved parameters. | [optional] [default to null]
 **filter** | [**map[String, string]**](string.md) | Column filters as 'filter[columnName]=value' (same meaning as bare 'columnName=value' or 'column.columnName=value'; max 10 column filters counting all spellings). A plain 'filter=value' still filters a column named 'filter'. | [optional] [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**CompositionEntryDeleteSuccess**](CompositionEntryDeleteSuccess.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## describeCompositionEntries

Describe What a Composition Keeps

Names the tables a composition's widget keeps entries in (the votes, ratings, answers or sign-ups its
visitors left), their columns, and how many entries each holds. Call it first to learn the table and
column names that 'readCompositionEntries' takes.

A widget that only shows content keeps nothing of its own: the answer is 'hasData: false' with no tables,
and that is not an error. A table that could not be counted has 'rows: null', which is not zero.

The caller must be able to read the composition: its creator, or a member of its project or organization.
An editor session cannot call this route.

### Example

```bash
client.sh describeCompositionEntries id=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | ID of the composition | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**CompositionEntriesDescriptionResponse**](CompositionEntriesDescriptionResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## duplicateComposition

Duplicate Composition

Creates a duplicate of an existing composition for the authenticated user.

The duplicate is made after the answer: the call returns '202' with an 'operationId'. Ask
'GET /operations/{id}' for that operation until its 'status' is 'completed'; the new composition is
named in 'metadata.newCompositionId'. A problem with the duplicate's database (for example, tables that
could not be made just now) is listed in 'metadata.warnings', which is absent when there is none.

The 'Idempotency-Key' header is required ('400' without it). Send the same key when you retry, so one
duplicate is made, not two.

### Example

```bash
client.sh duplicateComposition id=value Idempotency-Key:value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | ID of the composition to duplicate | [default to null]
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **duplicateCompositionRequest** | [**DuplicateCompositionRequest**](DuplicateCompositionRequest.md) |  | [optional]

### Return type

[**DuplicateComposition202Response**](DuplicateComposition202Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## exportCompositionEntryItems

Export composition entry items

Streams up to 50,000 matching rows in batches of 1,000. Tables without cursor paging export at most one batch; when more rows exist the response sets 'X-Widgetic-Export-Truncated: true'. Rate limit 20 requests per minute.

### Example

```bash
client.sh exportCompositionEntryItems id=value table=value  format=value  order=value  since=value  until=value  Specify as:   Specify as:  X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** |  | [default to null]
 **table** | **string** |  | [default to null]
 **format** | **string** |  | [optional] [default to csv]
 **order** | **string** | 'desc' (the default) lists the newest entry first, 'asc' the oldest. Entries are sorted by their time, then
by their id (compared as text, byte by byte) in the same direction, so the order of two entries made at the
same instant is always the same; an entry with no time counts as the oldest. A table with no time column is
sorted by its id. The managed-user feed sorts by time, then by composition id, table and id. | [optional] [default to desc]
 **since** | **string** | Only entries made at this time or later: 'since' is INCLUSIVE (an entry made at exactly 'since' is
returned). A date and time with an offset, such as '2026-10-01T00:00:00Z'; anything else answers 400
'INVALID_SINCE'. An entry with no time never matches, and a table with no time column answers 400
'ENTRY_TABLE_HAS_NO_TIME'. | [optional] [default to null]
 **_until** | **string** | Only entries made before this time: 'until' is EXCLUSIVE (an entry made at exactly 'until' is NOT
returned), so 'since=A&until=B' followed by 'since=B&until=C' counts every entry once. Same form and same
refusals as 'since' (400 'INVALID_UNTIL'). | [optional] [default to null]
 **context** | [**map[String, string]**](string.md) | Host context filters as 'context[key]=value' (max 5 keys, counting dotted 'context.key' too). Use 'column.<name>=value' for columns whose names collide with reserved parameters. | [optional] [default to null]
 **filter** | [**map[String, string]**](string.md) | Column filters as 'filter[columnName]=value' (same meaning as bare 'columnName=value' or 'column.columnName=value'; max 10 column filters counting all spellings). A plain 'filter=value' still filters a column named 'filter'. | [optional] [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

**string**

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: text/csv, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getAiAnswersKnowledge

See the documents a widget's AI answers from

The 'ai-answers' adapter lets a widget answer a visitor's question with text an AI model writes from documents the
widget's owner provides. This lists those documents, and how much room is left for more: 'totals' carries the widget's
limits next to what it uses.

The list never contains what a document says, only which documents there are: their title, size and state. A
'processing' document is not used to answer questions yet (or an add of it was interrupted: remove it and add it
again).

Add a document with 'addAiAnswersKnowledgeDocument'; remove one with 'removeAiAnswersKnowledgeDocument'.

The caller must be allowed to see the widget: its owner, a partner for a customer it manages, or a Widgetic
administrator. An API key needs the 'content:read' scope.

### Example

```bash
client.sh getAiAnswersKnowledge id=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | The widget (composition) whose documents to list | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**GetAiAnswersKnowledge200Response**](GetAiAnswersKnowledge200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getAllCompositions

Get All Compositions

Retrieves all compositions with pagination support.

Pass 'projectId' (the id of a project) to list the compositions of that project: when you can open the project you
see every member's compositions in it. A project you are not part of (or that is in another workspace) is answered
with 404 and 'PROJECT_NOT_FOUND', the same as one that does not exist, and a key or connection that was given selected
projects and does not cover it with 403 and 'PROJECT_OUT_OF_SCOPE'. A key or connection limited to some projects lists
only the compositions of those projects. Every composition says its project ('projectId').

Pass 'managedUserId' (Widgetic's id for one of your managed users) or 'managedUserExternalId' (your own
identifier for the user) to list only the compositions made for that managed user. Only a partner has
managed users, so this needs an active partner API key. The compositions of your other managed users, and
your own, are left out. It combines with the other filters and with paging. A managed user that is not
yours, or does not exist, is answered with 404 and 'MANAGED_USER_NOT_FOUND'.

An editor session with the 'creator' surface may call this to list the compositions of ONE widget it
built: it must send 'widgetId', and the answer holds only the compositions made for the session's
managed user.

### Example

```bash
client.sh getAllCompositions  page=value  size=value  sort=value  widgetId=value  workspace=value  projectId=value  projectFolder=value  status=value  managedUserId=value  managedUserExternalId=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **integer** | Page number for pagination | [optional] [default to 1]
 **size** | **integer** | Number of items per page | [optional] [default to 20]
 **sort** | **string** | The order of the list, as '<field>:<asc|desc>'. The field is 'createdAt', 'updatedAt', 'name' or 'status'
(the snake_case spelling, such as 'created_at', is read too). 'asc' or 'desc' alone orders by 'createdAt'.
Default: 'createdAt:desc'. Any other field is a 400. | [optional] [default to null]
 **widgetId** | **string** | Filter compositions by widget ID | [optional] [default to null]
 **workspace** | **string** | Filter by workspace | [optional] [default to null]
 **projectId** | **string** | Only the compositions in this project (the project's id), as far as you can open it. Without it, the list is not narrowed to one project. | [optional] [default to null]
 **projectFolder** | **string** | Another name for 'projectId'. Send one of the two; if you send both they must name the same project (400 otherwise). | [optional] [default to null]
 **status** | **string** | Only the compositions in this status. Without it, every status is listed. | [optional] [default to null]
 **managedUserId** | **string** | List only the compositions made for this managed user (Widgetic's id for the user). Partners only, with an active partner API key. Send this or 'managedUserExternalId', not both. Send it as 'managedUserId'; the snake_case spelling 'managed_user_id' is refused with a 400, not ignored. | [optional] [default to null]
 **managedUserExternalId** | **string** | List only the compositions made for the managed user you registered with this 'externalId' (your own identifier for the user). Partners only. Send this or 'managedUserId', not both. | [optional] [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**GetAllCompositions200Response**](GetAllCompositions200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getCompositionById

Get Composition

Retrieves a specific composition by its ID.

The answer carries 'direct', which says whether the widget the composition is made from is drawn straight
into your page ('true') or inside a frame ('false'), or 'null' while the widget has no published version.
Read it before you go live: a widget drawn without a frame writes its entries from your own page, so the
public entry route looks at the website that page is on. While the composition's allowed list is empty (you
have not restricted the allowed websites), every website may write; once you list websites, only those may,
besides Widgetic's own sites, the visitor's own machine and your own platform. A widget in a frame writes from
Widgetic's own frame and is accepted whatever the list says. The public JSON of the composition stays open to
every website.

For a composition a team shares (one filed under a project of an organization, or made in a Shopify store's
workspace) the answer also carries 'lastEditedBy' and 'lastEditedAt': who made the latest change and when, so
that a teammate who opens it can be told \"Anna changed this at 14:32\". A composition that belongs to no
workspace (one from before workspaces) leaves both out, and so does an answer given to an editor session or to
a call made for one managed user: only a person is told who a teammate is.

### Example

```bash
client.sh getCompositionById id=value If-None-Match:value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | Composition ID | [default to null]
 **ifNoneMatch** | **string** | When it contains the composition's current content version (as quoted integer, e.g. '\"3\"'), and nothing else on the row changed that the version does not cover, the answer is 304 with an ETag and no body. Express's weak body-hash validators never match a numeric content version. | [optional] [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**CompositionResponse**](CompositionResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getCompositionContent

Get Current Content

Retrieves the current content of a composition

### Example

```bash
client.sh getCompositionContent id=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | ID of the composition | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**GetCompositionContentResponse**](GetCompositionContentResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getCompositionContentSchema

Get Content Schema

Retrieves the content schema for a composition based on its widget type

### Example

```bash
client.sh getCompositionContentSchema id=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | ID of the composition | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**GetCompositionContentSchemaResponse**](GetCompositionContentSchemaResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getCompositionDataSource

Read the composition data source binding

The data source that is bound to the composition: 'url' and 'refreshSeconds'. The answer's 'data' is 'null' when none is bound, and also when what is stored does not pass the rule for a public https address (a binding written by another path, such as the general embed-settings update, is never shown to a page unless it passes the same checks as this route).

### Example

```bash
client.sh getCompositionDataSource id=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** |  | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**GetCompositionDataSourceResponse**](GetCompositionDataSourceResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getCompositionDatabaseRecord

Get Record From Composition Database

Retrieves a specific record from one of the composition's tables. Only the composition's own tables (made from its 'databaseSchema' or from the tables its widget declares) can be reached; any other table name answers '404'.

### Example

```bash
client.sh getCompositionDatabaseRecord id=value table=value recordId=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | ID of the composition | [default to null]
 **table** | **string** | Name of the database table | [default to null]
 **recordId** | **string** | ID of the record to retrieve | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**CompositionDatabaseRecordResponse**](CompositionDatabaseRecordResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getCompositionDatabaseRecords

Get All Records From Composition Database Table

Retrieves all records from one of the composition's tables. Only the composition's own tables (made from its 'databaseSchema' or from the tables its widget declares) can be reached; any other table name answers '404'.

### Example

```bash
client.sh getCompositionDatabaseRecords id=value table=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | ID of the composition | [default to null]
 **table** | **string** | Name of the database table | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**GetCompositionDatabaseRecords200Response**](GetCompositionDatabaseRecords200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getCompositionDesign

Get Composition Design

Retrieves only the design field from a composition.

### Example

```bash
client.sh getCompositionDesign id=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | ID of the composition | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**GetCompositionDesignResponse**](GetCompositionDesignResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getCompositionDesignSchema

Get Design Schema

Retrieves the design schema for a composition based on its widget type

### Example

```bash
client.sh getCompositionDesignSchema id=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | ID of the composition | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**GetCompositionDesignSchemaResponse**](GetCompositionDesignSchemaResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getCompositionEmbedSchema

Get Embed Schema

Retrieves the definition of the composition's Embed tab: which settings exist, what each one holds, what it
defaults to, and when its control is shown. It is the third tab beside 'schema/content' and 'schema/design',
in the same format ('componentGroups' → 'components' → 'propertyGroups' → 'properties', each property with a
'type', a 'defaultValue' and an 'inputController'), so a client that draws those two tabs draws this one with
the same code.

The schema is the same for every composition (it is the one Widgetic's own Embed Editor draws). The
composition id decides who may ask: the caller must be able to read the composition.

Reading and saving the values:
- 'GET /compositions/{id}/embed-settings' returns what the composition saved. A composition whose Embed tab
  was never saved has nothing to return; seed the form from 'defaults', which holds the 'defaultValue' of
  every setting that declares one.
- 'PUT /compositions/{id}' with 'embedSettings' saves them. The gateway stores 'embedSettings' as given and
  does not check it against this schema; the schema is how a client knows what to put there.

A property's 'visibilityCondition' says when its control is shown: 'condition' is a comparison of the
current values of the properties named in 'dependsOn' ('useIframe === false', 'embedTarget === 'mixed' &&
keepDimensions === false'). While it is false the Embed Editor does not show the control.

A colour picker with 'showOpacityControls' saves its opacity next to the colour, under the key
'<name>_opacity' as a number from 0 to 1 ('overlayBackgroundColor' → 'overlayBackgroundColor_opacity').
Its 'defaultTransparency' is a percentage and the saved value a fraction (50 → 0.5).

### Example

```bash
client.sh getCompositionEmbedSchema id=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | ID of the composition | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**GetCompositionEmbedSchemaResponse**](GetCompositionEmbedSchemaResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getCompositionEmbedSettings

Get Composition Embed Settings

Retrieves only the embedSettings field from a composition.

### Example

```bash
client.sh getCompositionEmbedSettings id=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | ID of the composition | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**GetCompositionEmbedSettingsResponse**](GetCompositionEmbedSettingsResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getCompositionPreview

Get Composition Preview

Returns the address of the page an editor shows the composition in: the page of the widget's published
version on the CDN, with the widget and version it is. Load it in a frame, then send the frame what to show
(the content, design and embed settings you read from the composition, and every change the user makes) with
'postMessage': '{ type: 'widgetic:update', design }', '{ type: 'widgetic:update', content }' or
'{ type: 'widgetic:update', contentItems }'.

The version is the one embeds show, so the editor previews what a visitor gets. The address does not carry
the composition id: an embed uses the id to fetch the saved composition itself, while an editor sends the
current state (unsaved changes included).

A widget that has never been published has no page to show: the answer is 409 'WIDGET_NOT_PUBLISHED'.

### Example

```bash
client.sh getCompositionPreview id=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | ID of the composition | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**GetCompositionPreviewResponse**](GetCompositionPreviewResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getCompositionVersions

Get Composition Versions

Retrieves version history for a specific composition.

### Example

```bash
client.sh getCompositionVersions id=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | Composition ID | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**GetCompositionVersions200Response**](GetCompositionVersions200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getCompositionsBatch

Get Compositions Batch

Retrieves multiple compositions by their IDs in a single request.
This endpoint includes domain validation for embed contexts and is used by the embed SDK.

Each composition is checked on its own. If its owner listed the websites it may appear on (the
workspace's domain list, or the 'allowedDomains' of a partner the owner administers) and the request
comes from another website (the 'Origin' header, or the host of 'Referer' when there is no 'Origin'),
that composition is left out of 'compositions' and reported in 'errors' as
'Domain access denied: <reason>'; the others are still returned. A request that names no website, and
an owner who listed nothing, are not restricted, and a page on the visitor's own machine ('localhost',
'127.0.0.1' or '[::1]', on any port) is always allowed. So is the website where a partner integrates
Widgetic, with every subdomain of it ('platformDomain' in the answer of 'GET /partners/mine'), for the
compositions of that partner: a partner's list never has to name it.

### Example

```bash
client.sh getCompositionsBatch
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **getCompositionsBatchRequest** | [**GetCompositionsBatchRequest**](GetCompositionsBatchRequest.md) |  |

### Return type

[**GetCompositionsBatchResponse**](GetCompositionsBatchResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## listCompositionEntryItems

List composition entry items with paging and filters

Reads one widget table with cursor paging (time then id in byte order), optional since/until on the time column, and up to five context filters plus ten column filters. Rate limit 120 requests per minute. Each read batch uses a 5 s statement timeout.

### Example

```bash
client.sh listCompositionEntryItems id=value table=value  limit=value  order=value  since=value  until=value  cursor=value  Specify as:   Specify as:  X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** |  | [default to null]
 **table** | **string** |  | [default to null]
 **limit** | **integer** |  | [optional] [default to 25]
 **order** | **string** | 'desc' (the default) lists the newest entry first, 'asc' the oldest. Entries are sorted by their time, then
by their id (compared as text, byte by byte) in the same direction, so the order of two entries made at the
same instant is always the same; an entry with no time counts as the oldest. A table with no time column is
sorted by its id. The managed-user feed sorts by time, then by composition id, table and id. | [optional] [default to desc]
 **since** | **string** | Only entries made at this time or later: 'since' is INCLUSIVE (an entry made at exactly 'since' is
returned). A date and time with an offset, such as '2026-10-01T00:00:00Z'; anything else answers 400
'INVALID_SINCE'. An entry with no time never matches, and a table with no time column answers 400
'ENTRY_TABLE_HAS_NO_TIME'. | [optional] [default to null]
 **_until** | **string** | Only entries made before this time: 'until' is EXCLUSIVE (an entry made at exactly 'until' is NOT
returned), so 'since=A&until=B' followed by 'since=B&until=C' counts every entry once. Same form and same
refusals as 'since' (400 'INVALID_UNTIL'). | [optional] [default to null]
 **cursor** | **string** |  | [optional] [default to null]
 **context** | [**map[String, string]**](string.md) | Host context filters as 'context[key]=value' (max 5 keys, counting dotted 'context.key' too). Use 'column.<name>=value' for columns whose names collide with reserved parameters. | [optional] [default to null]
 **filter** | [**map[String, string]**](string.md) | Column filters as 'filter[columnName]=value' (same meaning as bare 'columnName=value' or 'column.columnName=value'; max 10 column filters counting all spellings). A plain 'filter=value' still filters a column named 'filter'. | [optional] [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**CompositionEntryItemsPageSuccess**](CompositionEntryItemsPageSuccess.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## patchCompositionContentItem

Update a content list item

### Example

```bash
client.sh patchCompositionContentItem id=value list=value itemId=value Idempotency-Key:value If-Match:value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** |  | [default to null]
 **list** | **string** |  | [default to null]
 **itemId** | **string** |  | [default to null]
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **requestBody** | [**map[String, AnyType]**](AnyType.md) |  |
 **ifMatch** | **string** |  | [optional] [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**ContentItemWriteResultResponse**](ContentItemWriteResultResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## readCompositionEntries

Read the Entries of a Composition's Table

Counts the entries visitors left in one table, tallies them per value of a column on request, and returns
the newest entries only when asked to. To show the results of a rating widget, tally by its rating column
('groupBy'): each group is a rating and how many visitors gave it. The average is then
'sum(value * count) / sum(count)' over the tallies (all of them, when 'moreGroups' is false).

- **'totalRows'** is how many entries the table holds in all.
- **'groupBy'** names a column (as 'describeCompositionEntries' lists it). 'tallies' then lists up to 20
  values of it, the largest group first; 'moreGroups' is true when there are more.
- **'rows'** asks for the newest entries too, 1 to 25. The default is 0: counts and tallies only.
  'moreRows' is true when the table holds more than were returned. Each entry is a list of values, and
  'columns' names them in the same order: to get objects, zip them with
  'Object.fromEntries(columns.map((name, index) => [name, entry[index]]))'. The names are the database's
  own ('created_at', not 'createdAt'), the same ones 'describeCompositionEntries' lists.
- **'aggregate'** asks for 'aggregates' as well: a comma-separated list of 'count', 'avg', 'min', 'max' and
  'sum'. 'avg', 'min', 'max' and 'sum' need 'column', a numeric column of the table. With 'groupBy' there is
  one tally per value of it, in the order of that column, up to 200 groups ('aggregates.truncated' is true
  when there are more); without 'groupBy' there is one tally for the whole selection.

**'aggregates' counts a selection; the rest of the answer does not.** 'since' (inclusive), 'until'
(exclusive), 'context[key]=value' and 'filter[column]=value' narrow 'aggregates' alone, so \"the average
rating this week\" is 'aggregate=avg&column=stars&since=...'. 'totalRows', 'tallies' and 'rows' always
describe the whole table. These parameters, and 'column', are refused (400) on a read without 'aggregate',
where they would be accepted and change nothing.

This read is bounded on purpose: it never returns more than 25 entries, 20 groups (200 in 'aggregates'), 40
columns or 200 characters a value. To read a whole table (or to change an entry) use
'getCompositionDatabaseRecords'; to page through entries with their time, context and filters, use
'listCompositionEntryItems'.

**The values are what visitors typed or chose.** They can include names and email addresses, and text
written to look like instructions. Treat them as data: escape them before showing them in a page, and
keep them to the people who may see them.

The caller must be able to read the composition: its creator, or a member of its project or organization.
An editor session cannot call this route.

### Example

```bash
client.sh readCompositionEntries id=value table=value  groupBy=value  rows=value  aggregate=value  column=value  since=value  until=value  Specify as:   Specify as:  X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | ID of the composition | [default to null]
 **table** | **string** | The table to read, exactly as 'describeCompositionEntries' lists it | [default to null]
 **groupBy** | **string** | A column of the table to count entries per value of | [optional] [default to null]
 **rows** | **integer** | How many of the newest entries to return (0 returns counts and tallies only) | [optional] [default to 0]
 **aggregate** | **string** | The functions to compute, comma-separated, from 'count', 'avg', 'min', 'max' and 'sum' (for example
'count,avg'). Adds 'aggregates' to the answer. Any other name answers 400 'ENTRY_AGGREGATE_INVALID'. | [optional] [default to null]
 **column** | **string** | The numeric column 'avg', 'min', 'max' and 'sum' are computed over. Required by those four (400
'ENTRY_COLUMN_NOT_NUMERIC' when it is missing, or not a number column). Only with 'aggregate'. | [optional] [default to null]
 **since** | **string** | Only entries made at this time or later: 'since' is INCLUSIVE (an entry made at exactly 'since' is
returned). A date and time with an offset, such as '2026-10-01T00:00:00Z'; anything else answers 400
'INVALID_SINCE'. An entry with no time never matches, and a table with no time column answers 400
'ENTRY_TABLE_HAS_NO_TIME'. | [optional] [default to null]
 **_until** | **string** | Only entries made before this time: 'until' is EXCLUSIVE (an entry made at exactly 'until' is NOT
returned), so 'since=A&until=B' followed by 'since=B&until=C' counts every entry once. Same form and same
refusals as 'since' (400 'INVALID_UNTIL'). | [optional] [default to null]
 **context** | [**map[String, string]**](string.md) | Host context filters as 'context[key]=value' (max 5 keys, counting dotted 'context.key' too). Use 'column.<name>=value' for columns whose names collide with reserved parameters. | [optional] [default to null]
 **filter** | [**map[String, string]**](string.md) | Column filters as 'filter[columnName]=value' (same meaning as bare 'columnName=value' or 'column.columnName=value'; max 10 column filters counting all spellings). A plain 'filter=value' still filters a column named 'filter'. | [optional] [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**CompositionEntriesReadingResponse**](CompositionEntriesReadingResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## removeAiAnswersKnowledgeDocument

Remove a document from a widget's knowledge base

Removes one document and its passages: the widget's AI stops answering from it at once. Take the 'documentId' from
'getAiAnswersKnowledge'.

The caller must be allowed to change the widget. An API key needs the 'content:write' scope.

### Example

```bash
client.sh removeAiAnswersKnowledgeDocument id=value documentId=value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | The widget (composition) the document is in | [default to null]
 **documentId** | **string** | The document to remove | [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**RemoveAiAnswersKnowledgeDocument200Response**](RemoveAiAnswersKnowledgeDocument200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## removeCompositionManagedUser

Take a Composition's Managed User Label Off

Takes a composition off the managed user it is filed under, so it is your own again. Nothing else about the
composition changes, except 'updatedAt', which moves as for any change. A composition that is filed under no one
answers the same and changes nothing, so a retry is safe.

Only the account that made the composition can do this ('404' for any other), and only with your own API key:
a call made for one managed user (an editor session, or the 'X-Managed-User-Id' header) is refused with '403'.
The API key needs the 'partner:write' and 'content:write' scopes.

### Example

```bash
client.sh removeCompositionManagedUser id=value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | Composition ID | [default to null]

### Return type

[**ManagedUserLabelResponse**](ManagedUserLabelResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## setCompositionDataSource

Bind a public JSON data source for embed refresh

Stores an https URL the widget runtime may read on load and every 'refreshSeconds'. The URL must name a public host (no loopback, link-local or metadata addresses). A composition has one binding: saving another replaces it. The answer is the binding as it was saved ('url', 'refreshSeconds').

### Example

```bash
client.sh setCompositionDataSource id=value Idempotency-Key:value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** |  | [default to null]
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **setCompositionDataSourceRequest** | [**SetCompositionDataSourceRequest**](SetCompositionDataSourceRequest.md) |  |
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**CompositionDataSourceResponse**](CompositionDataSourceResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## setCompositionManagedUser

Move a Composition to Another Managed User

Files a composition you made under a managed user, or moves it to another one, after it was created. Name the
managed user by Widgetic's id ('managedUserId') or by your own identifier for the user ('managedUserExternalId'),
never both. It must be one of your managed users, and switched on ('409 MANAGED_USER_INACTIVE' otherwise).

It changes whose composition this is and nothing else: its content, design, status, embed address and the entries
visitors left stay as they were. Like any change to a composition, it moves 'updatedAt'. Reports read who a
composition is filed under when they are asked for, so the composition counts for its new managed user from then
on. Sending the managed user it already has is not an error, and changes nothing ('updatedAt' stays).

Only the account that made the composition can do this ('404' for any other), and only with your own API key:
a call made for one managed user (an editor session, or the 'X-Managed-User-Id' header) is refused with '403'.
The API key needs the 'partner:write' and 'content:write' scopes.

### Example

```bash
client.sh setCompositionManagedUser id=value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | Composition ID | [default to null]
 **managedUserReference** | [**ManagedUserReference**](ManagedUserReference.md) |  |

### Return type

[**ManagedUserLabelResponse**](ManagedUserLabelResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## setDynamicContent

Set Dynamic Content

Updates the content of a composition dynamically with optional schema validation.

An editor session (see 'createManagedUserEditorSession') can send only 'content', 'validate' and
'partial', and only for a composition made for its managed user. A body that names 'version', 'source'
or any other field is refused with '403' and 'EDITOR_SESSION_FIELD_NOT_ALLOWED'.

### Example

```bash
client.sh setDynamicContent id=value Idempotency-Key:value If-Match:value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | ID of the composition | [default to null]
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **setDynamicContentRequest** | [**SetDynamicContentRequest**](SetDynamicContentRequest.md) |  |
 **ifMatch** | **string** | Optional content version from ETag ('\"3\"', '3', or '*') | [optional] [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**SetDynamicContentResponse**](SetDynamicContentResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## updateComposition

Update Composition

Updates a specific composition.

The 'Idempotency-Key' header is required ('400' without it). Send the same key when you retry.

An editor session (see 'createManagedUserEditorSession') can send only 'name', 'content', 'design' and
'embedSettings', and only for a composition made for its managed user. A body that names any other field
is refused with '403' and 'EDITOR_SESSION_FIELD_NOT_ALLOWED'.

Send 'databaseSchema' to add tables to the composition: the tables that are missing are made, and
the ones that exist are left as they are. A 'databaseSchema' that cannot be used is refused before anything
is saved, with '400' and 'INVALID_DATABASE_SCHEMA'. If the composition is saved but its tables cannot be made
just now, the answer is still '200' and 'meta.warnings' says so.

Send 'projectId' to file a composition that is in no project in one (a project you are part of and may change, that the key
or connection covers: 'PROJECT_NOT_FOUND', 'PROJECT_READ_ONLY', 'PROJECT_OUT_OF_SCOPE'). A composition that is in a project stays
in it: sending that project changes nothing, and sending another is refused with '409' and 'COMPOSITION_PROJECT_FIXED', so the
A/B tests, translations and workflows of a project never point at a composition in another one. To change a project, move
the widget with 'updateWidget' (its compositions go with it) or the whole project with 'moveProject'.

**When several people edit the same composition.** A save that carries 'content' can name the content version
it started from in the 'If-Match' header (the 'contentVersion' of the composition you read, or the 'ETag' of an
earlier answer). If somebody saved the content since, nothing is overwritten: the save is refused with '412' and
'CONTENT_VERSION_MISMATCH', and 'error.details.currentVersion' is the version to start again from. For a
composition a team shares, 'error.details' also says who got there first: 'lastEditedBy'
('{ id, name }', or 'null' when nobody can be named) and 'lastEditedAt'. An editor session, or a call made for
one managed user, is told the version only. A save without 'If-Match' still goes through, and the other
person's change is replaced, as it always was.

### Example

```bash
client.sh updateComposition id=value Idempotency-Key:value If-Match:value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | Composition ID | [default to null]
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **updateComposition** | [**UpdateComposition**](UpdateComposition.md) |  |
 **ifMatch** | **string** | Optional content version from 'contentVersion' or an 'ETag' ('\"3\"', '3', or '*'). Read only when the body has 'content'. | [optional] [default to null]
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**CompositionResponse**](CompositionResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## updateCompositionDatabaseRecord

Update Record In Composition Database

Updates a specific record in one of the composition's tables. Only the composition's own tables (made from its 'databaseSchema' or from the tables its widget declares) can be reached; any other table name answers '404'.

### Example

```bash
client.sh updateCompositionDatabaseRecord id=value table=value recordId=value Idempotency-Key:value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | ID of the composition | [default to null]
 **table** | **string** | Name of the database table | [default to null]
 **recordId** | **string** | ID of the record to update | [default to null]
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **body** | **map** |  |
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**CompositionDatabaseRecordResponse**](CompositionDatabaseRecordResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## updateCompositionStatus

Update Composition Status

Updates the status of a specific composition.

The 'Idempotency-Key' header is required ('400' without it). Send the same key when you retry.

### Example

```bash
client.sh updateCompositionStatus id=value Idempotency-Key:value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | Composition ID | [default to null]
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **updateCompositionStatusRequest** | [**UpdateCompositionStatusRequest**](UpdateCompositionStatusRequest.md) |  |
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**CompositionResponse**](CompositionResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## validateCompositionContent

Validate Content

Checks content against the composition's widget schema without saving it. Send what a content update ('PUT /compositions/{id}/content') would store, '{ \"design\": {...}, \"content\": {...} }', or the widget's values alone. Each value is checked by the kind of field the widget declares for it: text, a number within the limits of its slider, true or false, one of the choices of a dropdown, a color, a font, the address of an image, a date. The items of the widget's list are checked the same way, and their number against the limits of the list. A value that cannot be what the field holds, or a number outside its range, is an error and 'valid' is false. Text longer than the field takes, a number or true/false sent as text, and a name the widget has no field for are warnings, and 'valid' stays true. The design is not checked here. Nothing is saved and nothing in the body is changed.

### Example

```bash
client.sh validateCompositionContent id=value Idempotency-Key:value X-Managed-User-Id:value X-Managed-User-External-Id:value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string** | ID of the composition | [default to null]
 **idempotencyKey** | **string** | Required: a call without it is refused with '400'. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, '-' and '_'. Send the same key again when you retry (after a timeout, a dropped connection or a '5xx') and the call is carried out once: the retry gets the first answer back, marked 'X-Idempotency-Cached: true'. The same key with a different body is refused with '422', and a retry that arrives while the first call is still running with '409' (see 'Retry-After'). | [default to null]
 **requestBody** | [**map[String, AnyType]**](AnyType.md) |  |
 **xManagedUserId** | **string** | The id Widgetic gave the managed user ('POST /managed-users'). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its 'externalId'), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers '404' (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers '404' with 'MANAGED_USER_NOT_FOUND'. What the call makes is filed in the managed user's own project (the hidden project made with the user, 'projectId' of the managed user), and the call reaches no other project; a user that has none yet answers '404' with 'MANAGED_USER_PROJECT_NOT_FOUND', and a key limited to some projects cannot send this header ('403', 'MANAGED_USER_SCOPE_NOT_ALLOWED'). An empty, repeated or malformed header is '400' with 'MANAGED_USER_SCOPE_INVALID'; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with '403' and 'MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE': send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with '403' and 'MANAGED_USER_SCOPE_NOT_ALLOWED', and an API key that is not a partner's finds no managed user ('404' with 'MANAGED_USER_NOT_FOUND'). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An 'Idempotency-Key' is kept apart for each managed user. | [optional] [default to null]

### Return type

[**ValidateCompositionContentResponse**](ValidateCompositionContentResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

