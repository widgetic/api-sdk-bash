# Widgetic API Gateway Bash client

## Overview

This is a Bash client script for accessing Widgetic API Gateway service.

The script uses cURL underneath for making all REST calls.

## Usage

```shell
# Make sure the script has executable rights
$ chmod u+x client.sh

# Print the list of operations available on the service
$ ./client.sh -h

# Print the service description
$ ./client.sh --about

# Print detailed information about specific operation
$ ./client.sh <operationId> -h

# Make GET request
./client.sh --host http://<hostname>:<port> --accept xml <operationId> <queryParam1>=<value1> <header_key1>:<header_value2>

# Make GET request using arbitrary curl options (must be passed before <operationId>) to an SSL service using username:password
client.sh -k -sS --tlsv1.2 --host https://<hostname> -u <user>:<password> --accept xml <operationId> <queryParam1>=<value1> <header_key1>:<header_value2>

# Make POST request
$ echo '<body_content>' | client.sh --host <hostname> --content-type json <operationId> -

# Make POST request with simple JSON content, e.g.:
# {
#   "key1": "value1",
#   "key2": "value2",
#   "key3": 23
# }
$ echo '<body_content>' | client.sh --host <hostname> --content-type json <operationId> key1==value1 key2=value2 key3:=23 -

# Make POST request with form data
$ client.sh --host <hostname> <operationId> key1:=value1 key2:=value2 key3:=23

# Preview the cURL command without actually executing it
$ client.sh --host http://<hostname>:<port> --dry-run <operationid>

```

## Docker image

You can easily create a Docker image containing a preconfigured environment
for using the REST Bash client including working autocompletion and short
welcome message with basic instructions, using the generated Dockerfile:

```shell
docker build -t my-rest-client .
docker run -it my-rest-client
```

By default you will be logged into a Zsh environment which has much more
advanced auto completion, but you can switch to Bash, where basic autocompletion
is also available.

## Shell completion

### Bash

The generated bash-completion script can be either directly loaded to the current Bash session using:

```shell
source client.sh.bash-completion
```

Alternatively, the script can be copied to the `/etc/bash-completion.d` (or on OSX with Homebrew to `/usr/local/etc/bash-completion.d`):

```shell
sudo cp client.sh.bash-completion /etc/bash-completion.d/client.sh
```

#### OS X

On OSX you might need to install bash-completion using Homebrew:

```shell
brew install bash-completion
```

and add the following to the `~/.bashrc`:

```shell
if [ -f $(brew --prefix)/etc/bash_completion ]; then
  . $(brew --prefix)/etc/bash_completion
fi
```

### Zsh

In Zsh, the generated `_client.sh` Zsh completion file must be copied to one of the folders under `$FPATH` variable.

## Documentation for API Endpoints

All URIs are relative to */v1*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*ABTestingApi* | [**checkWorkspaceABTestAutoStop**](docs/ABTestingApi.md#checkworkspaceabtestautostop) | **GET** /workspaces/{workspaceId}/ab-tests/{testId}/auto-stop-check | Check Auto-Stop Status in Workspace
*ABTestingApi* | [**createWorkspaceABTest**](docs/ABTestingApi.md#createworkspaceabtest) | **POST** /workspaces/{workspaceId}/ab-tests | Create AB Test in Workspace
*ABTestingApi* | [**deleteWorkspaceABTest**](docs/ABTestingApi.md#deleteworkspaceabtest) | **DELETE** /workspaces/{workspaceId}/ab-tests/{testId} | Delete AB Test from Workspace
*ABTestingApi* | [**getAvailableMetrics**](docs/ABTestingApi.md#getavailablemetrics) | **GET** /metrics/available | Get Available Success Metrics
*ABTestingApi* | [**getCompositionABGoalTargets**](docs/ABTestingApi.md#getcompositionabgoaltargets) | **GET** /workspaces/{workspaceId}/compositions/{id}/ab-goal-targets | List the Elements of a Composition That Can Be an A/B Test Goal
*ABTestingApi* | [**getWorkspaceABTest**](docs/ABTestingApi.md#getworkspaceabtest) | **GET** /workspaces/{workspaceId}/ab-tests/{testId} | Get AB Test from Workspace
*ABTestingApi* | [**getWorkspaceABTestDiagnosis**](docs/ABTestingApi.md#getworkspaceabtestdiagnosis) | **GET** /workspaces/{workspaceId}/ab-tests/{testId}/diagnosis | Get AB Test AI Review from Workspace
*ABTestingApi* | [**getWorkspaceABTestStatistics**](docs/ABTestingApi.md#getworkspaceabteststatistics) | **GET** /workspaces/{workspaceId}/ab-tests/{testId}/statistics | Get AB Test Statistics from Workspace
*ABTestingApi* | [**listWorkspaceABTests**](docs/ABTestingApi.md#listworkspaceabtests) | **GET** /workspaces/{workspaceId}/ab-tests | List AB Tests in Workspace
*ABTestingApi* | [**pauseWorkspaceABTest**](docs/ABTestingApi.md#pauseworkspaceabtest) | **POST** /workspaces/{workspaceId}/ab-tests/{testId}/pause | Pause AB Test in Workspace
*ABTestingApi* | [**setWorkspaceABTestDuration**](docs/ABTestingApi.md#setworkspaceabtestduration) | **PUT** /workspaces/{workspaceId}/ab-tests/{testId}/duration | Set AB Test Duration in Workspace
*ABTestingApi* | [**startWorkspaceABTest**](docs/ABTestingApi.md#startworkspaceabtest) | **POST** /workspaces/{workspaceId}/ab-tests/{testId}/start | Start AB Test in Workspace
*ABTestingApi* | [**stopWorkspaceABTest**](docs/ABTestingApi.md#stopworkspaceabtest) | **POST** /workspaces/{workspaceId}/ab-tests/{testId}/stop | Stop AB Test in Workspace
*ABTestingApi* | [**updateWorkspaceABTest**](docs/ABTestingApi.md#updateworkspaceabtest) | **PUT** /workspaces/{workspaceId}/ab-tests/{testId} | Update AB Test in Workspace
*ABTestingApi* | [**validateWorkspaceGoalTracking**](docs/ABTestingApi.md#validateworkspacegoaltracking) | **POST** /workspaces/{workspaceId}/ab-tests/validate-goal-tracking | Validate Goal Tracking in Workspace
*BrandKitApi* | [**deleteBrandKit**](docs/BrandKitApi.md#deletebrandkit) | **DELETE** /brand-kit | Reset the Brand Kit to the default
*BrandKitApi* | [**deleteBrandKitAsset**](docs/BrandKitApi.md#deletebrandkitasset) | **DELETE** /brand-kit/assets/{assetId} | Remove a font or icon from the Brand Kit
*BrandKitApi* | [**getBrandKit**](docs/BrandKitApi.md#getbrandkit) | **GET** /brand-kit | The Brand Kit of the current workspace
*BrandKitApi* | [**patchBrandKit**](docs/BrandKitApi.md#patchbrandkit) | **PATCH** /brand-kit | Change part of the Brand Kit
*BrandKitApi* | [**patchBrandKitAsset**](docs/BrandKitApi.md#patchbrandkitasset) | **PATCH** /brand-kit/assets/{assetId} | Rename an icon or relabel a font variant
*BrandKitApi* | [**postBrandKitFont**](docs/BrandKitApi.md#postbrandkitfont) | **POST** /brand-kit/fonts | Upload a font file to the Brand Kit
*BrandKitApi* | [**postBrandKitIcon**](docs/BrandKitApi.md#postbrandkiticon) | **POST** /brand-kit/icons | Add a named SVG icon to the Brand Kit
*BrandKitApi* | [**putBrandKit**](docs/BrandKitApi.md#putbrandkit) | **PUT** /brand-kit | Save Brand Kit tokens
*CanvasesApi* | [**createCanvas**](docs/CanvasesApi.md#createcanvas) | **POST** /canvases | Create Canvas
*CanvasesApi* | [**deleteCanvas**](docs/CanvasesApi.md#deletecanvas) | **DELETE** /canvases/{id} | Delete Canvas
*CanvasesApi* | [**getAllCanvases**](docs/CanvasesApi.md#getallcanvases) | **GET** /canvases | Get All Canvases
*CanvasesApi* | [**getCanvas**](docs/CanvasesApi.md#getcanvas) | **GET** /canvases/{id} | Get Canvas
*CanvasesApi* | [**updateCanvas**](docs/CanvasesApi.md#updatecanvas) | **PUT** /canvases/{id} | Update Canvas
*CompositionsApi* | [**addAiAnswersKnowledgeDocument**](docs/CompositionsApi.md#addaianswersknowledgedocument) | **POST** /compositions/{id}/adapters/ai-answers/knowledge/documents | Add a document for a widget&#39;s AI to answer from
*CompositionsApi* | [**addAiAnswersKnowledgeFile**](docs/CompositionsApi.md#addaianswersknowledgefile) | **POST** /compositions/{id}/adapters/ai-answers/knowledge/documents/file | Add a text file or a picture of a document (a PDF once PDFs are read) for a widget&#39;s AI to answer from
*CompositionsApi* | [**checkCompositionAccess**](docs/CompositionsApi.md#checkcompositionaccess) | **GET** /compositions/{id}/access | Check Composition Access
*CompositionsApi* | [**createComposition**](docs/CompositionsApi.md#createcomposition) | **POST** /compositions | Create Composition
*CompositionsApi* | [**createCompositionContentItem**](docs/CompositionsApi.md#createcompositioncontentitem) | **POST** /compositions/{id}/content/{list}/items | Add a content list item
*CompositionsApi* | [**createCompositionDatabaseRecord**](docs/CompositionsApi.md#createcompositiondatabaserecord) | **POST** /compositions/{id}/database/{table} | Create Record In Composition Database
*CompositionsApi* | [**deleteComposition**](docs/CompositionsApi.md#deletecomposition) | **DELETE** /compositions/{id} | Delete Composition
*CompositionsApi* | [**deleteCompositionContentItem**](docs/CompositionsApi.md#deletecompositioncontentitem) | **DELETE** /compositions/{id}/content/{list}/items/{itemId} | Delete a content list item
*CompositionsApi* | [**deleteCompositionDataSource**](docs/CompositionsApi.md#deletecompositiondatasource) | **DELETE** /compositions/{id}/data-source | Remove the composition data source binding
*CompositionsApi* | [**deleteCompositionDatabaseRecord**](docs/CompositionsApi.md#deletecompositiondatabaserecord) | **DELETE** /compositions/{id}/database/{table}/{recordId} | Delete Record From Composition Database
*CompositionsApi* | [**deleteCompositionEntryItems**](docs/CompositionsApi.md#deletecompositionentryitems) | **DELETE** /compositions/{id}/entries/{table}/items | Delete composition entry items by id or host context
*CompositionsApi* | [**describeCompositionEntries**](docs/CompositionsApi.md#describecompositionentries) | **GET** /compositions/{id}/entries | Describe What a Composition Keeps
*CompositionsApi* | [**duplicateComposition**](docs/CompositionsApi.md#duplicatecomposition) | **POST** /compositions/{id}/duplicate | Duplicate Composition
*CompositionsApi* | [**exportCompositionEntryItems**](docs/CompositionsApi.md#exportcompositionentryitems) | **GET** /compositions/{id}/entries/{table}/export | Export composition entry items
*CompositionsApi* | [**getAiAnswersKnowledge**](docs/CompositionsApi.md#getaianswersknowledge) | **GET** /compositions/{id}/adapters/ai-answers/knowledge | See the documents a widget&#39;s AI answers from
*CompositionsApi* | [**getAllCompositions**](docs/CompositionsApi.md#getallcompositions) | **GET** /compositions | Get All Compositions
*CompositionsApi* | [**getCompositionById**](docs/CompositionsApi.md#getcompositionbyid) | **GET** /compositions/{id} | Get Composition
*CompositionsApi* | [**getCompositionContent**](docs/CompositionsApi.md#getcompositioncontent) | **GET** /compositions/{id}/content | Get Current Content
*CompositionsApi* | [**getCompositionContentSchema**](docs/CompositionsApi.md#getcompositioncontentschema) | **GET** /compositions/{id}/schema/content | Get Content Schema
*CompositionsApi* | [**getCompositionDataSource**](docs/CompositionsApi.md#getcompositiondatasource) | **GET** /compositions/{id}/data-source | Read the composition data source binding
*CompositionsApi* | [**getCompositionDatabaseRecord**](docs/CompositionsApi.md#getcompositiondatabaserecord) | **GET** /compositions/{id}/database/{table}/{recordId} | Get Record From Composition Database
*CompositionsApi* | [**getCompositionDatabaseRecords**](docs/CompositionsApi.md#getcompositiondatabaserecords) | **GET** /compositions/{id}/database/{table} | Get All Records From Composition Database Table
*CompositionsApi* | [**getCompositionDesign**](docs/CompositionsApi.md#getcompositiondesign) | **GET** /compositions/{id}/design | Get Composition Design
*CompositionsApi* | [**getCompositionDesignSchema**](docs/CompositionsApi.md#getcompositiondesignschema) | **GET** /compositions/{id}/schema/design | Get Design Schema
*CompositionsApi* | [**getCompositionEmbedSchema**](docs/CompositionsApi.md#getcompositionembedschema) | **GET** /compositions/{id}/schema/embed | Get Embed Schema
*CompositionsApi* | [**getCompositionEmbedSettings**](docs/CompositionsApi.md#getcompositionembedsettings) | **GET** /compositions/{id}/embed-settings | Get Composition Embed Settings
*CompositionsApi* | [**getCompositionPreview**](docs/CompositionsApi.md#getcompositionpreview) | **GET** /compositions/{id}/preview | Get Composition Preview
*CompositionsApi* | [**getCompositionVersions**](docs/CompositionsApi.md#getcompositionversions) | **GET** /compositions/{id}/versions | Get Composition Versions
*CompositionsApi* | [**getCompositionsBatch**](docs/CompositionsApi.md#getcompositionsbatch) | **POST** /compositions/batch | Get Compositions Batch
*CompositionsApi* | [**listCompositionEntryItems**](docs/CompositionsApi.md#listcompositionentryitems) | **GET** /compositions/{id}/entries/{table}/items | List composition entry items with paging and filters
*CompositionsApi* | [**patchCompositionContentItem**](docs/CompositionsApi.md#patchcompositioncontentitem) | **PATCH** /compositions/{id}/content/{list}/items/{itemId} | Update a content list item
*CompositionsApi* | [**readCompositionEntries**](docs/CompositionsApi.md#readcompositionentries) | **GET** /compositions/{id}/entries/{table} | Read the Entries of a Composition&#39;s Table
*CompositionsApi* | [**removeAiAnswersKnowledgeDocument**](docs/CompositionsApi.md#removeaianswersknowledgedocument) | **DELETE** /compositions/{id}/adapters/ai-answers/knowledge/documents/{documentId} | Remove a document from a widget&#39;s knowledge base
*CompositionsApi* | [**removeCompositionManagedUser**](docs/CompositionsApi.md#removecompositionmanageduser) | **DELETE** /compositions/{id}/managed-user | Take a Composition&#39;s Managed User Label Off
*CompositionsApi* | [**setCompositionDataSource**](docs/CompositionsApi.md#setcompositiondatasource) | **PUT** /compositions/{id}/data-source | Bind a public JSON data source for embed refresh
*CompositionsApi* | [**setCompositionManagedUser**](docs/CompositionsApi.md#setcompositionmanageduser) | **PUT** /compositions/{id}/managed-user | Move a Composition to Another Managed User
*CompositionsApi* | [**setDynamicContent**](docs/CompositionsApi.md#setdynamiccontent) | **PUT** /compositions/{id}/content | Set Dynamic Content
*CompositionsApi* | [**updateComposition**](docs/CompositionsApi.md#updatecomposition) | **PUT** /compositions/{id} | Update Composition
*CompositionsApi* | [**updateCompositionDatabaseRecord**](docs/CompositionsApi.md#updatecompositiondatabaserecord) | **PUT** /compositions/{id}/database/{table}/{recordId} | Update Record In Composition Database
*CompositionsApi* | [**updateCompositionStatus**](docs/CompositionsApi.md#updatecompositionstatus) | **PUT** /compositions/{id}/status | Update Composition Status
*CompositionsApi* | [**validateCompositionContent**](docs/CompositionsApi.md#validatecompositioncontent) | **POST** /compositions/{id}/content/validate | Validate Content
*CreditsApi* | [**getUserCreditBalance**](docs/CreditsApi.md#getusercreditbalance) | **GET** /credits/user/{userId}/balance | Get an account&#39;s credit balance
*CreditsApi* | [**getUserCreditTransactions**](docs/CreditsApi.md#getusercredittransactions) | **GET** /credits/user/{userId}/transactions | List an account&#39;s credit ledger
*EntitlementsApi* | [**getManagedUserEntitlements**](docs/EntitlementsApi.md#getmanageduserentitlements) | **GET** /entitlements/managed-users/{managedUserId} | Get managed user entitlements
*EntitlementsApi* | [**getPartnerEntitlements**](docs/EntitlementsApi.md#getpartnerentitlements) | **GET** /entitlements/partners/{partnerId} | Get partner entitlements
*InvoicesApi* | [**getInvoicesByPartnerId**](docs/InvoicesApi.md#getinvoicesbypartnerid) | **GET** /invoices/partner/{partnerId} | List a partner&#39;s invoices
*ManagedUsersApi* | [**copyPresetForManagedUser**](docs/ManagedUsersApi.md#copypresetformanageduser) | **POST** /managed-users/{id}/presets/{key}/copy | Give a managed user a copy of one of your presets
*ManagedUsersApi* | [**createCompositionFromPreset**](docs/ManagedUsersApi.md#createcompositionfrompreset) | **POST** /managed-users/{id}/presets/{key}/composition | Create a composition from one of your presets in one call
*ManagedUsersApi* | [**createManagedUser**](docs/ManagedUsersApi.md#createmanageduser) | **POST** /managed-users | Create Managed User
*ManagedUsersApi* | [**createManagedUserEditorSession**](docs/ManagedUsersApi.md#createmanagedusereditorsession) | **POST** /managed-users/{id}/editor-sessions | Create an editor session for a managed user
*ManagedUsersApi* | [**deleteManagedUser**](docs/ManagedUsersApi.md#deletemanageduser) | **DELETE** /managed-users/{id} | Delete Managed User
*ManagedUsersApi* | [**getAllManagedUsers**](docs/ManagedUsersApi.md#getallmanagedusers) | **GET** /managed-users | Get Managed Users
*ManagedUsersApi* | [**getManagedUserById**](docs/ManagedUsersApi.md#getmanageduserbyid) | **GET** /managed-users/{id} | Get Managed User By ID
*ManagedUsersApi* | [**getManagedUserDesignDefaults**](docs/ManagedUsersApi.md#getmanageduserdesigndefaults) | **GET** /managed-users/{id}/design-defaults | Read design defaults for one managed user
*ManagedUsersApi* | [**getManagedUserLimits**](docs/ManagedUsersApi.md#getmanageduserlimits) | **GET** /managed-users/{id}/limits | Read monthly credit cap and usage for one managed user
*ManagedUsersApi* | [**getManagedUserStorageUsage**](docs/ManagedUsersApi.md#getmanageduserstorageusage) | **GET** /managed-users/{id}/storage-usage | Storage used by one managed user&#39;s uploads
*ManagedUsersApi* | [**getManagedUserUsage**](docs/ManagedUsersApi.md#getmanageduserusage) | **GET** /managed-users/{id}/usage | What a managed user&#39;s editor sessions spent
*ManagedUsersApi* | [**getManagedUsersByManagerId**](docs/ManagedUsersApi.md#getmanagedusersbymanagerid) | **GET** /users/{managerId}/managed-users | Get Managed Users By Manager
*ManagedUsersApi* | [**listManagedUserEntries**](docs/ManagedUsersApi.md#listmanageduserentries) | **GET** /managed-users/{id}/entries | List entries across a managed user&#39;s compositions
*ManagedUsersApi* | [**revokeManagedUserEditorSession**](docs/ManagedUsersApi.md#revokemanagedusereditorsession) | **DELETE** /managed-users/{id}/editor-sessions/{sessionId} | End one editor session of a managed user
*ManagedUsersApi* | [**revokeManagedUserEditorSessions**](docs/ManagedUsersApi.md#revokemanagedusereditorsessions) | **DELETE** /managed-users/{id}/editor-sessions | End every editor session of a managed user
*ManagedUsersApi* | [**setManagedUserDesignDefaults**](docs/ManagedUsersApi.md#setmanageduserdesigndefaults) | **PUT** /managed-users/{id}/design-defaults | Set or clear design defaults for one managed user
*ManagedUsersApi* | [**setManagedUserLimits**](docs/ManagedUsersApi.md#setmanageduserlimits) | **PUT** /managed-users/{id}/limits | Set or clear the monthly credit cap for one managed user
*ManagedUsersApi* | [**updateManagedUser**](docs/ManagedUsersApi.md#updatemanageduser) | **PUT** /managed-users/{id} | Update Managed User
*OperationsApi* | [**getOperation**](docs/OperationsApi.md#getoperation) | **GET** /operations/{id} | Get operation status
*OrganizationsApi* | [**addOrganizationDomain**](docs/OrganizationsApi.md#addorganizationdomain) | **POST** /organizations/{orgId}/domains | Add Organization Allowed Domain
*OrganizationsApi* | [**createOrganizationApiKey**](docs/OrganizationsApi.md#createorganizationapikey) | **POST** /organizations/{orgId}/api-keys | Create Organization API Key
*OrganizationsApi* | [**createOrganizationTranslation**](docs/OrganizationsApi.md#createorganizationtranslation) | **POST** /organizations/{orgId}/translations | Create Organization Translation
*OrganizationsApi* | [**deleteOrganizationApiKey**](docs/OrganizationsApi.md#deleteorganizationapikey) | **DELETE** /organizations/{orgId}/api-keys/{keyId} | Delete Organization API Key
*OrganizationsApi* | [**deleteOrganizationDomain**](docs/OrganizationsApi.md#deleteorganizationdomain) | **DELETE** /organizations/{orgId}/domains/{domainId} | Delete Organization Allowed Domain
*OrganizationsApi* | [**getOrganizationApiKeyUsageLogs**](docs/OrganizationsApi.md#getorganizationapikeyusagelogs) | **GET** /organizations/{orgId}/api-keys/{keyId}/logs | Get Organization API Key Usage Logs
*OrganizationsApi* | [**getOrganizationApiKeys**](docs/OrganizationsApi.md#getorganizationapikeys) | **GET** /organizations/{orgId}/api-keys | Get Organization API Keys
*OrganizationsApi* | [**getOrganizationDomains**](docs/OrganizationsApi.md#getorganizationdomains) | **GET** /organizations/{orgId}/domains | Get Organization Allowed Domains
*OrganizationsApi* | [**listOrganizationTranslations**](docs/OrganizationsApi.md#listorganizationtranslations) | **GET** /organizations/{orgId}/translations | List Organization Translations
*OrganizationsApi* | [**updateOrganizationApiKey**](docs/OrganizationsApi.md#updateorganizationapikey) | **PUT** /organizations/{orgId}/api-keys/{keyId} | Update Organization API Key
*OrganizationsApi* | [**updateOrganizationDomain**](docs/OrganizationsApi.md#updateorganizationdomain) | **PUT** /organizations/{orgId}/domains/{domainId} | Update Organization Allowed Domain
*PartnersApi* | [**addPartnerDemoContent**](docs/PartnersApi.md#addpartnerdemocontent) | **POST** /partners/{partnerId}/demo-content | Add a file to the demo content of a partner
*PartnersApi* | [**confirmPartnerAdapterConnection**](docs/PartnersApi.md#confirmpartneradapterconnection) | **POST** /partners/{partnerId}/adapter-connections/{adapterId}/{credentialKey}/confirm | Confirm a partner&#39;s adapter address with the code that was emailed to it
*PartnersApi* | [**createPartnerExtraCreditsInvoice**](docs/PartnersApi.md#createpartnerextracreditsinvoice) | **POST** /partners/{partnerId}/credits/extra-invoice | Buy extra credits for a partner
*PartnersApi* | [**getMyPartners**](docs/PartnersApi.md#getmypartners) | **GET** /partners/mine | Find the partner you administer
*PartnersApi* | [**getPartnerAdapterConnections**](docs/PartnersApi.md#getpartneradapterconnections) | **GET** /partners/{partnerId}/adapter-connections | See which adapter keys a partner has connected
*PartnersApi* | [**getPartnerAnalyticsByManagedUser**](docs/PartnersApi.md#getpartneranalyticsbymanageduser) | **GET** /partners/{partnerId}/analytics/managed-users | What each managed user&#39;s widgets did
*PartnersApi* | [**getPartnerAnalyticsSummary**](docs/PartnersApi.md#getpartneranalyticssummary) | **GET** /partners/{partnerId}/analytics/summary | What was done with a partner&#39;s published widgets
*PartnersApi* | [**getPartnerAnalyticsTimeline**](docs/PartnersApi.md#getpartneranalyticstimeline) | **GET** /partners/{partnerId}/analytics/timeline | What was done with a partner&#39;s widgets, day by day
*PartnersApi* | [**getPartnerAnalyticsTopWidgets**](docs/PartnersApi.md#getpartneranalyticstopwidgets) | **GET** /partners/{partnerId}/analytics/top-widgets | Which widgets were viewed the most
*PartnersApi* | [**getPartnerBillingOverview**](docs/PartnersApi.md#getpartnerbillingoverview) | **GET** /partners/{partnerId}/billing-overview | Get comprehensive partner billing overview
*PartnersApi* | [**getPartnerContract**](docs/PartnersApi.md#getpartnercontract) | **GET** /partners/{partnerId}/contract | Get a partner&#39;s contract
*PartnersApi* | [**getPartnerCreditBalance**](docs/PartnersApi.md#getpartnercreditbalance) | **GET** /partners/{partnerId}/credits/balance | Get partner credit balance
*PartnersApi* | [**getPartnerCreditTransactions**](docs/PartnersApi.md#getpartnercredittransactions) | **GET** /partners/{partnerId}/credits/transactions | Get partner credit transaction history
*PartnersApi* | [**getPartnerDataDatabase**](docs/PartnersApi.md#getpartnerdatadatabase) | **GET** /partners/{partnerId}/data-database | See the Neon database a partner keeps the data of its compositions in
*PartnersApi* | [**getPartnerDesignDefaults**](docs/PartnersApi.md#getpartnerdesigndefaults) | **GET** /partners/{partnerId}/design-defaults | Read partner-wide design defaults
*PartnersApi* | [**getPartnerEntryContextSigning**](docs/PartnersApi.md#getpartnerentrycontextsigning) | **GET** /partners/{partnerId}/entry-context-signing | See how the context of your embeds is signed
*PartnersApi* | [**getPartnerNotificationSettings**](docs/PartnersApi.md#getpartnernotificationsettings) | **GET** /partners/{partnerId}/notifications/settings | Where your notifications go
*PartnersApi* | [**getPartnerStorageDestination**](docs/PartnersApi.md#getpartnerstoragedestination) | **GET** /partners/{partnerId}/storage | Get where a partner&#39;s uploaded files are stored
*PartnersApi* | [**getPartnerStorageUsage**](docs/PartnersApi.md#getpartnerstorageusage) | **GET** /partners/{partnerId}/storage/usage | What a partner&#39;s customers store
*PartnersApi* | [**listPartnerDemoContent**](docs/PartnersApi.md#listpartnerdemocontent) | **GET** /partners/{partnerId}/demo-content | List the demo content a partner sets for its customers&#39; widgets
*PartnersApi* | [**listPartnerNotificationDeliveries**](docs/PartnersApi.md#listpartnernotificationdeliveries) | **GET** /partners/{partnerId}/notifications/deliveries | How your notifications reached you
*PartnersApi* | [**listPartnerNotifications**](docs/PartnersApi.md#listpartnernotifications) | **GET** /partners/{partnerId}/notifications | What your partner account was told
*PartnersApi* | [**listPartnerPresets**](docs/PartnersApi.md#listpartnerpresets) | **GET** /partners/{partnerId}/presets | List the widgets a partner offers as presets
*PartnersApi* | [**listPartnerWorkflowPresets**](docs/PartnersApi.md#listpartnerworkflowpresets) | **GET** /partners/{partnerId}/workflow-presets | List the workflows a partner offers as places to start
*PartnersApi* | [**removePartnerAdapterConnection**](docs/PartnersApi.md#removepartneradapterconnection) | **DELETE** /partners/{partnerId}/adapter-connections/{adapterId}/{credentialKey} | Remove an adapter key from a partner
*PartnersApi* | [**removePartnerDataDatabase**](docs/PartnersApi.md#removepartnerdatadatabase) | **DELETE** /partners/{partnerId}/data-database | Stop keeping the data of a partner&#39;s compositions in its own database
*PartnersApi* | [**removePartnerDemoContent**](docs/PartnersApi.md#removepartnerdemocontent) | **DELETE** /partners/{partnerId}/demo-content/{itemId} | Remove an item from the demo content of a partner
*PartnersApi* | [**removePartnerPreset**](docs/PartnersApi.md#removepartnerpreset) | **DELETE** /partners/{partnerId}/presets/{key} | Take a widget off the partner&#39;s presets
*PartnersApi* | [**removePartnerStorageDestination**](docs/PartnersApi.md#removepartnerstoragedestination) | **DELETE** /partners/{partnerId}/storage | Stop storing a partner&#39;s uploaded files in its own bucket
*PartnersApi* | [**removePartnerWorkflowPreset**](docs/PartnersApi.md#removepartnerworkflowpreset) | **DELETE** /partners/{partnerId}/workflow-presets/{key} | Stop offering a workflow as a place to start
*PartnersApi* | [**replayPartnerNotificationDelivery**](docs/PartnersApi.md#replaypartnernotificationdelivery) | **POST** /partners/{partnerId}/notifications/deliveries/{deliveryId}/replay | Send a webhook delivery again
*PartnersApi* | [**rotatePartnerEntryContextSecret**](docs/PartnersApi.md#rotatepartnerentrycontextsecret) | **POST** /partners/{partnerId}/entry-context-signing/secret | Make a secret to sign the context of your embeds
*PartnersApi* | [**rotatePartnerWebhookSecret**](docs/PartnersApi.md#rotatepartnerwebhooksecret) | **POST** /partners/{partnerId}/notifications/webhook-secret | Make a new secret for your webhook
*PartnersApi* | [**sendPartnerNotificationTestEvent**](docs/PartnersApi.md#sendpartnernotificationtestevent) | **POST** /partners/{partnerId}/notifications/test-event | Send a test event to your webhook
*PartnersApi* | [**setPartnerAdapterConnection**](docs/PartnersApi.md#setpartneradapterconnection) | **PUT** /partners/{partnerId}/adapter-connections/{adapterId}/{credentialKey} | Connect an adapter key to a partner
*PartnersApi* | [**setPartnerDataDatabase**](docs/PartnersApi.md#setpartnerdatadatabase) | **PUT** /partners/{partnerId}/data-database | Keep the data of a partner&#39;s compositions in a Neon database of its own
*PartnersApi* | [**setPartnerDesignDefaults**](docs/PartnersApi.md#setpartnerdesigndefaults) | **PUT** /partners/{partnerId}/design-defaults | Set or clear partner-wide design defaults
*PartnersApi* | [**setPartnerPreset**](docs/PartnersApi.md#setpartnerpreset) | **PUT** /partners/{partnerId}/presets/{key} | Make a widget a preset, or replace a preset
*PartnersApi* | [**setPartnerStorageDestination**](docs/PartnersApi.md#setpartnerstoragedestination) | **PUT** /partners/{partnerId}/storage | Set where a partner&#39;s uploaded files are stored
*PartnersApi* | [**setPartnerWorkflowPreset**](docs/PartnersApi.md#setpartnerworkflowpreset) | **PUT** /partners/{partnerId}/workflow-presets/{key} | Offer a workflow as a place to start, or replace what a key offers
*PartnersApi* | [**updatePartnerDemoContent**](docs/PartnersApi.md#updatepartnerdemocontent) | **PATCH** /partners/{partnerId}/demo-content/{itemId} | Change an item of the demo content of a partner
*PartnersApi* | [**updatePartnerEntryContextSigning**](docs/PartnersApi.md#updatepartnerentrycontextsigning) | **PUT** /partners/{partnerId}/entry-context-signing | Require a signed context, or stop requiring it
*PartnersApi* | [**updatePartnerNotificationSettings**](docs/PartnersApi.md#updatepartnernotificationsettings) | **PUT** /partners/{partnerId}/notifications/settings | Choose where your notifications go
*PartnersApi* | [**verifyPartnerDataDatabase**](docs/PartnersApi.md#verifypartnerdatadatabase) | **POST** /partners/{partnerId}/data-database/verify | Check that a partner&#39;s own database still works
*PartnersApi* | [**verifyPartnerStorageDestination**](docs/PartnersApi.md#verifypartnerstoragedestination) | **POST** /partners/{partnerId}/storage/verify | Check that a partner&#39;s storage destination still works
*PublicEmbedApi* | [**callPublicCompositionAdapter**](docs/PublicEmbedApi.md#callpubliccompositionadapter) | **POST** /embed/compositions/{compositionId}/adapters/{adapterId}/{operation} | Call a gateway operation of an adapter a published widget uses
*PublicEmbedApi* | [**createPublicCompositionEntry**](docs/PublicEmbedApi.md#createpubliccompositionentry) | **POST** /embed/compositions/{compositionId}/entries/{table} | Append a visitor entry through the gateway
*PublicEmbedApi* | [**getPublicCompositionEmbed**](docs/PublicEmbedApi.md#getpubliccompositionembed) | **GET** /embed/compositions/{compositionId} | Resolve a composition UUID to a published widget URL
*PublicEmbedApi* | [**getPublicCompositionIframe**](docs/PublicEmbedApi.md#getpubliccompositioniframe) | **GET** /embed/compositions/{compositionId}/frame | Embed a published composition with its saved values
*PublicEmbedApi* | [**getPublicWorkflow**](docs/PublicEmbedApi.md#getpublicworkflow) | **GET** /embed/workflows/{workflowId} | Read the published Workflow of an embed
*PublicEmbedApi* | [**getPublicWorkflowFrame**](docs/PublicEmbedApi.md#getpublicworkflowframe) | **GET** /embed/workflows/{workflowId}/frame | Show a published Workflow in a page of its own
*PublicEmbedApi* | [**getPublicWorkflowVersion**](docs/PublicEmbedApi.md#getpublicworkflowversion) | **GET** /embed/workflows/{workflowId}/versions/{versionId} | Read one published version of a Workflow
*PublicEmbedApi* | [**postPublicCompositionEmbedStatus**](docs/PublicEmbedApi.md#postpubliccompositionembedstatus) | **POST** /embed/compositions/status | Batch-check whether compositions are currently served for embed
*PublicEmbedApi* | [**reportPublicWorkflowEvents**](docs/PublicEmbedApi.md#reportpublicworkflowevents) | **POST** /embed/workflows/{workflowId}/events | Report what visitors did in a Workflow, as counts
*PublicEmbedApi* | [**uploadPublicCompositionAdapterFile**](docs/PublicEmbedApi.md#uploadpubliccompositionadapterfile) | **PUT** /embed/compositions/{compositionId}/adapters/upload/files/{ticket} | Send the file a visitor chose through the upload adapter of a published widget
*TokensApi* | [**validateToken**](docs/TokensApi.md#validatetoken) | **GET** /tokens/validate | Validate current authentication token
*TranslationsApi* | [**addLanguagesToTranslation**](docs/TranslationsApi.md#addlanguagestotranslation) | **POST** /translations/{id}/languages | Add new languages to translation experiment
*TranslationsApi* | [**deleteTranslation**](docs/TranslationsApi.md#deletetranslation) | **DELETE** /translations/{id} | Delete a translation experiment
*TranslationsApi* | [**getLanguagePresets**](docs/TranslationsApi.md#getlanguagepresets) | **GET** /translations/language-presets | Get language presets for quick selection
*TranslationsApi* | [**getSupportedLanguages**](docs/TranslationsApi.md#getsupportedlanguages) | **GET** /translations/supported-languages | Get supported languages
*TranslationsApi* | [**getTranslation**](docs/TranslationsApi.md#gettranslation) | **GET** /translations/{id} | Get a specific translation experiment
*TranslationsApi* | [**getTranslationAnalytics**](docs/TranslationsApi.md#gettranslationanalytics) | **GET** /translations/{id}/analytics | Get analytics for translation experiment
*TranslationsApi* | [**removeLanguageFromTranslation**](docs/TranslationsApi.md#removelanguagefromtranslation) | **DELETE** /translations/{id}/languages/{languageCode} | Remove a language from translation experiment
*TranslationsApi* | [**retranslateExperiment**](docs/TranslationsApi.md#retranslateexperiment) | **POST** /translations/{id}/retranslate | Retranslate language variants
*TranslationsApi* | [**updateTranslationStatus**](docs/TranslationsApi.md#updatetranslationstatus) | **PUT** /translations/{id}/status | Update translation experiment status
*UploadsApi* | [**deleteUpload**](docs/UploadsApi.md#deleteupload) | **DELETE** /uploads/{id} | Delete an upload
*UploadsApi* | [**getUpload**](docs/UploadsApi.md#getupload) | **GET** /uploads/{id} | Get an upload by id
*UploadsApi* | [**getUploadLimits**](docs/UploadsApi.md#getuploadlimits) | **GET** /uploads/limits | Upload size limits and accepted file types
*UploadsApi* | [**listUploads**](docs/UploadsApi.md#listuploads) | **GET** /uploads | List the files of your projects
*UploadsApi* | [**removeUploadManagedUser**](docs/UploadsApi.md#removeuploadmanageduser) | **DELETE** /uploads/{id}/managed-user | Take an upload&#39;s managed user label off
*UploadsApi* | [**setUploadManagedUser**](docs/UploadsApi.md#setuploadmanageduser) | **PUT** /uploads/{id}/managed-user | Move an upload to another managed user
*UploadsApi* | [**uploadFile**](docs/UploadsApi.md#uploadfile) | **POST** /uploads | Upload a file
*UsersApi* | [**confirmUserAdapterConnection**](docs/UsersApi.md#confirmuseradapterconnection) | **POST** /users/{userId}/adapter-connections/{adapterId}/{credentialKey}/confirm | Confirm an adapter address with the code that was emailed to it
*UsersApi* | [**getUserAdapterConnections**](docs/UsersApi.md#getuseradapterconnections) | **GET** /users/{userId}/adapter-connections | See which adapter keys an account has connected
*UsersApi* | [**removeUserAdapterConnection**](docs/UsersApi.md#removeuseradapterconnection) | **DELETE** /users/{userId}/adapter-connections/{adapterId}/{credentialKey} | Remove an adapter key from an account
*UsersApi* | [**setUserAdapterConnection**](docs/UsersApi.md#setuseradapterconnection) | **PUT** /users/{userId}/adapter-connections/{adapterId}/{credentialKey} | Connect an adapter key to an account
*WidgetsApi* | [**createCompositionFromWidget**](docs/WidgetsApi.md#createcompositionfromwidget) | **POST** /widgets/{id}/composition | Create a composition for a widget in one call
*WidgetsApi* | [**createWidget**](docs/WidgetsApi.md#createwidget) | **POST** /widgets | Create Widget
*WidgetsApi* | [**getWidgets**](docs/WidgetsApi.md#getwidgets) | **GET** /widgets | List Widgets
*WidgetsApi* | [**getWidgetsBatch**](docs/WidgetsApi.md#getwidgetsbatch) | **POST** /widgets/batch | Get Widgets Batch
*WidgetsApi* | [**removeWidgetManagedUser**](docs/WidgetsApi.md#removewidgetmanageduser) | **DELETE** /widgets/{id}/managed-user | Take a Widget&#39;s Managed User Label Off
*WidgetsApi* | [**setWidgetManagedUser**](docs/WidgetsApi.md#setwidgetmanageduser) | **PUT** /widgets/{id}/managed-user | Move a Widget to Another Managed User
*WorkflowsApi* | [**archiveWorkspaceWorkflow**](docs/WorkflowsApi.md#archiveworkspaceworkflow) | **POST** /workspaces/{workspaceId}/workflows/{workflowId}/archive | Archive a Workflow
*WorkflowsApi* | [**createWorkspaceWorkflow**](docs/WorkflowsApi.md#createworkspaceworkflow) | **POST** /workspaces/{workspaceId}/workflows | Create a Workflow
*WorkflowsApi* | [**createWorkspaceWorkflowFromPreset**](docs/WorkflowsApi.md#createworkspaceworkflowfrompreset) | **POST** /workspaces/{workspaceId}/workflows/from-preset | Start a Workflow from a starting point
*WorkflowsApi* | [**deleteWorkspaceWorkflow**](docs/WorkflowsApi.md#deleteworkspaceworkflow) | **DELETE** /workspaces/{workspaceId}/workflows/{workflowId} | Delete a Workflow
*WorkflowsApi* | [**discardWorkspaceWorkflowChanges**](docs/WorkflowsApi.md#discardworkspaceworkflowchanges) | **POST** /workspaces/{workspaceId}/workflows/{workflowId}/discard | Discard the Unpublished Changes of a Workflow
*WorkflowsApi* | [**duplicateWorkspaceWorkflow**](docs/WorkflowsApi.md#duplicateworkspaceworkflow) | **POST** /workspaces/{workspaceId}/workflows/{workflowId}/duplicate | Duplicate a Workflow
*WorkflowsApi* | [**getWorkspaceWorkflow**](docs/WorkflowsApi.md#getworkspaceworkflow) | **GET** /workspaces/{workspaceId}/workflows/{workflowId} | Get a Workflow
*WorkflowsApi* | [**getWorkspaceWorkflowStats**](docs/WorkflowsApi.md#getworkspaceworkflowstats) | **GET** /workspaces/{workspaceId}/workflows/{workflowId}/stats | Get what Visitors Did in a Workflow
*WorkflowsApi* | [**getWorkspaceWorkflowVersion**](docs/WorkflowsApi.md#getworkspaceworkflowversion) | **GET** /workspaces/{workspaceId}/workflows/{workflowId}/versions/{versionId} | Get a Published Version of a Workflow
*WorkflowsApi* | [**listWorkspaceWorkflowCompositionOptions**](docs/WorkflowsApi.md#listworkspaceworkflowcompositionoptions) | **GET** /workspaces/{workspaceId}/workflows/composition-options | List the compositions a workflow can show, and what each can do
*WorkflowsApi* | [**listWorkspaceWorkflowPresets**](docs/WorkflowsApi.md#listworkspaceworkflowpresets) | **GET** /workspaces/{workspaceId}/workflows/presets | List the starting points for a new Workflow
*WorkflowsApi* | [**listWorkspaceWorkflowVersions**](docs/WorkflowsApi.md#listworkspaceworkflowversions) | **GET** /workspaces/{workspaceId}/workflows/{workflowId}/versions | List the Published Versions of a Workflow
*WorkflowsApi* | [**listWorkspaceWorkflows**](docs/WorkflowsApi.md#listworkspaceworkflows) | **GET** /workspaces/{workspaceId}/workflows | List the Workflows of a Workspace
*WorkflowsApi* | [**pauseWorkspaceWorkflow**](docs/WorkflowsApi.md#pauseworkspaceworkflow) | **POST** /workspaces/{workspaceId}/workflows/{workflowId}/pause | Pause a Workflow
*WorkflowsApi* | [**publishWorkspaceWorkflow**](docs/WorkflowsApi.md#publishworkspaceworkflow) | **POST** /workspaces/{workspaceId}/workflows/{workflowId}/publish | Publish the Draft of a Workflow
*WorkflowsApi* | [**removeWorkspaceWorkflowManagedUser**](docs/WorkflowsApi.md#removeworkspaceworkflowmanageduser) | **DELETE** /workspaces/{workspaceId}/workflows/{workflowId}/managed-user | Take a Workflow&#39;s Managed User Label Off
*WorkflowsApi* | [**restoreWorkspaceWorkflowVersion**](docs/WorkflowsApi.md#restoreworkspaceworkflowversion) | **POST** /workspaces/{workspaceId}/workflows/{workflowId}/versions/{versionId}/restore | Restore a Version of a Workflow into the Draft
*WorkflowsApi* | [**resumeWorkspaceWorkflow**](docs/WorkflowsApi.md#resumeworkspaceworkflow) | **POST** /workspaces/{workspaceId}/workflows/{workflowId}/resume | Resume a Paused Workflow
*WorkflowsApi* | [**saveWorkspaceWorkflow**](docs/WorkflowsApi.md#saveworkspaceworkflow) | **PUT** /workspaces/{workspaceId}/workflows/{workflowId} | Save the Draft of a Workflow
*WorkflowsApi* | [**setWorkspaceWorkflowManagedUser**](docs/WorkflowsApi.md#setworkspaceworkflowmanageduser) | **PUT** /workspaces/{workspaceId}/workflows/{workflowId}/managed-user | Move a Workflow to Another Managed User
*WorkflowsApi* | [**unarchiveWorkspaceWorkflow**](docs/WorkflowsApi.md#unarchiveworkspaceworkflow) | **POST** /workspaces/{workspaceId}/workflows/{workflowId}/unarchive | Unarchive a Workflow


## Documentation For Models

 - [ABTest](docs/ABTest.md)
 - [ABTestAnswer](docs/ABTestAnswer.md)
 - [ABTestAnswerResponse](docs/ABTestAnswerResponse.md)
 - [ABTestDiagnosis](docs/ABTestDiagnosis.md)
 - [ABTestListAnswer](docs/ABTestListAnswer.md)
 - [ABTestListAnswerMeta](docs/ABTestListAnswerMeta.md)
 - [ABTestListAnswerResponse](docs/ABTestListAnswerResponse.md)
 - [ABTestRevisionRequest](docs/ABTestRevisionRequest.md)
 - [ABTestStatistics](docs/ABTestStatistics.md)
 - [ABTestStatisticsOverall](docs/ABTestStatisticsOverall.md)
 - [ABTestStatisticsOverallSampleRatioMismatch](docs/ABTestStatisticsOverallSampleRatioMismatch.md)
 - [ABTestStatisticsRecommendation](docs/ABTestStatisticsRecommendation.md)
 - [ABTestStatisticsVariantsInner](docs/ABTestStatisticsVariantsInner.md)
 - [ABTestVariant](docs/ABTestVariant.md)
 - [AccountCreditBalance](docs/AccountCreditBalance.md)
 - [AccountCreditBalanceResponse](docs/AccountCreditBalanceResponse.md)
 - [AccountCreditTransaction](docs/AccountCreditTransaction.md)
 - [AccountCreditTransactionListResponse](docs/AccountCreditTransactionListResponse.md)
 - [AdapterConnection](docs/AdapterConnection.md)
 - [AdapterConnectionListResponse](docs/AdapterConnectionListResponse.md)
 - [AdapterConnectionRemoval](docs/AdapterConnectionRemoval.md)
 - [AdapterConnectionRemovalResponse](docs/AdapterConnectionRemovalResponse.md)
 - [AdapterConnectionResponse](docs/AdapterConnectionResponse.md)
 - [AddAiAnswersKnowledgeDocumentRequest](docs/AddAiAnswersKnowledgeDocumentRequest.md)
 - [AddDomainRequest](docs/AddDomainRequest.md)
 - [AddLanguagesToTranslationAnswer](docs/AddLanguagesToTranslationAnswer.md)
 - [AddLanguagesToTranslationAnswerResponse](docs/AddLanguagesToTranslationAnswerResponse.md)
 - [AddLanguagesToTranslationRequest](docs/AddLanguagesToTranslationRequest.md)
 - [AddOrganizationDomainResponse](docs/AddOrganizationDomainResponse.md)
 - [AddOrganizationDomainResponseData](docs/AddOrganizationDomainResponseData.md)
 - [AddPartnerDemoContentRequest](docs/AddPartnerDemoContentRequest.md)
 - [AiAnswersKnowledge](docs/AiAnswersKnowledge.md)
 - [AiAnswersKnowledgeDocument](docs/AiAnswersKnowledgeDocument.md)
 - [AiAnswersKnowledgeDocumentResponse](docs/AiAnswersKnowledgeDocumentResponse.md)
 - [AiAnswersKnowledgeRemoval](docs/AiAnswersKnowledgeRemoval.md)
 - [AiAnswersKnowledgeTotals](docs/AiAnswersKnowledgeTotals.md)
 - [ApiKeyScope](docs/ApiKeyScope.md)
 - [ApiKeyUsageLog](docs/ApiKeyUsageLog.md)
 - [BrandColor](docs/BrandColor.md)
 - [BrandFont](docs/BrandFont.md)
 - [BrandKitAssetView](docs/BrandKitAssetView.md)
 - [BrandKitFigmaSource](docs/BrandKitFigmaSource.md)
 - [BrandKitTokens](docs/BrandKitTokens.md)
 - [BrandKitTokensFonts](docs/BrandKitTokensFonts.md)
 - [BrandKitView](docs/BrandKitView.md)
 - [BrandKitViewOwner](docs/BrandKitViewOwner.md)
 - [BrandKitViewResponse](docs/BrandKitViewResponse.md)
 - [BrandSpacing](docs/BrandSpacing.md)
 - [BrandTextStyle](docs/BrandTextStyle.md)
 - [Canvas](docs/Canvas.md)
 - [CanvasResponse](docs/CanvasResponse.md)
 - [CheckCompositionAccessResponse](docs/CheckCompositionAccessResponse.md)
 - [CheckCompositionAccessResponseData](docs/CheckCompositionAccessResponseData.md)
 - [CheckWorkspaceABTestAutoStopAnswer](docs/CheckWorkspaceABTestAutoStopAnswer.md)
 - [CheckWorkspaceABTestAutoStopAnswerData](docs/CheckWorkspaceABTestAutoStopAnswerData.md)
 - [CheckWorkspaceABTestAutoStopAnswerResponse](docs/CheckWorkspaceABTestAutoStopAnswerResponse.md)
 - [Composition](docs/Composition.md)
 - [CompositionDataSource](docs/CompositionDataSource.md)
 - [CompositionDataSourceResponse](docs/CompositionDataSourceResponse.md)
 - [CompositionDatabaseRecordResponse](docs/CompositionDatabaseRecordResponse.md)
 - [CompositionEntriesDescription](docs/CompositionEntriesDescription.md)
 - [CompositionEntriesDescriptionResponse](docs/CompositionEntriesDescriptionResponse.md)
 - [CompositionEntriesReading](docs/CompositionEntriesReading.md)
 - [CompositionEntriesReadingResponse](docs/CompositionEntriesReadingResponse.md)
 - [CompositionEntryAggregateTally](docs/CompositionEntryAggregateTally.md)
 - [CompositionEntryAggregatesBlock](docs/CompositionEntryAggregatesBlock.md)
 - [CompositionEntryColumn](docs/CompositionEntryColumn.md)
 - [CompositionEntryDeleteSuccess](docs/CompositionEntryDeleteSuccess.md)
 - [CompositionEntryDeleteSuccessData](docs/CompositionEntryDeleteSuccessData.md)
 - [CompositionEntryItem](docs/CompositionEntryItem.md)
 - [CompositionEntryItemsMeta](docs/CompositionEntryItemsMeta.md)
 - [CompositionEntryItemsPageSuccess](docs/CompositionEntryItemsPageSuccess.md)
 - [CompositionEntryTable](docs/CompositionEntryTable.md)
 - [CompositionEntryTally](docs/CompositionEntryTally.md)
 - [CompositionResponse](docs/CompositionResponse.md)
 - [CompositionVersion](docs/CompositionVersion.md)
 - [ConfirmAdapterConnectionRequest](docs/ConfirmAdapterConnectionRequest.md)
 - [ContentCheckFinding](docs/ContentCheckFinding.md)
 - [ContentItemWriteResult](docs/ContentItemWriteResult.md)
 - [ContentItemWriteResultResponse](docs/ContentItemWriteResultResponse.md)
 - [ContentItemWriteResultValidationResult](docs/ContentItemWriteResultValidationResult.md)
 - [CopyPartnerPresetRequest](docs/CopyPartnerPresetRequest.md)
 - [CreateABTestRequest](docs/CreateABTestRequest.md)
 - [CreateABTestRequestVariantsInner](docs/CreateABTestRequestVariantsInner.md)
 - [CreateCanvasRequest](docs/CreateCanvasRequest.md)
 - [CreateCompositionContentItemRequest](docs/CreateCompositionContentItemRequest.md)
 - [CreateCompositionFromPresetRequest](docs/CreateCompositionFromPresetRequest.md)
 - [CreateCompositionFromWidgetRequest](docs/CreateCompositionFromWidgetRequest.md)
 - [CreateOrganizationApiKeyRequest](docs/CreateOrganizationApiKeyRequest.md)
 - [CreateWidget201Response](docs/CreateWidget201Response.md)
 - [CreateWidget201ResponseData](docs/CreateWidget201ResponseData.md)
 - [CreateWorkspaceTranslationRequest](docs/CreateWorkspaceTranslationRequest.md)
 - [CreateWorkspaceWorkflowFromPresetRequest](docs/CreateWorkspaceWorkflowFromPresetRequest.md)
 - [CreateWorkspaceWorkflowRequest](docs/CreateWorkspaceWorkflowRequest.md)
 - [CreatedOrganizationApiKey](docs/CreatedOrganizationApiKey.md)
 - [CreatedOrganizationApiKeyResponse](docs/CreatedOrganizationApiKeyResponse.md)
 - [DeleteCompositionContentItemResponse](docs/DeleteCompositionContentItemResponse.md)
 - [DeleteCompositionContentItemResponseData](docs/DeleteCompositionContentItemResponseData.md)
 - [DeleteCompositionDataSourceResponse](docs/DeleteCompositionDataSourceResponse.md)
 - [DeleteCompositionDataSourceResponseData](docs/DeleteCompositionDataSourceResponseData.md)
 - [DeleteOrganizationApiKeyResponse](docs/DeleteOrganizationApiKeyResponse.md)
 - [DeleteOrganizationDomainResponse](docs/DeleteOrganizationDomainResponse.md)
 - [DeleteOrganizationDomainResponseData](docs/DeleteOrganizationDomainResponseData.md)
 - [DeleteTranslationResponse](docs/DeleteTranslationResponse.md)
 - [DeleteTranslationResponseData](docs/DeleteTranslationResponseData.md)
 - [DeleteUpload200Response](docs/DeleteUpload200Response.md)
 - [DeleteUpload200ResponseData](docs/DeleteUpload200ResponseData.md)
 - [DeleteWorkspaceABTestResponse](docs/DeleteWorkspaceABTestResponse.md)
 - [DeleteWorkspaceABTestResponseData](docs/DeleteWorkspaceABTestResponseData.md)
 - [DeleteWorkspaceWorkflow200Response](docs/DeleteWorkspaceWorkflow200Response.md)
 - [DesignDefaults](docs/DesignDefaults.md)
 - [DesignDefaultsResponse](docs/DesignDefaultsResponse.md)
 - [DuplicateComposition202Response](docs/DuplicateComposition202Response.md)
 - [DuplicateComposition202ResponseData](docs/DuplicateComposition202ResponseData.md)
 - [DuplicateCompositionRequest](docs/DuplicateCompositionRequest.md)
 - [EditorSession](docs/EditorSession.md)
 - [EditorSessionResponse](docs/EditorSessionResponse.md)
 - [Entitlement](docs/Entitlement.md)
 - [ErrorDetail](docs/ErrorDetail.md)
 - [ErrorResponse](docs/ErrorResponse.md)
 - [ExportCompositionEntryItems200Response](docs/ExportCompositionEntryItems200Response.md)
 - [ExportCompositionEntryItems200ResponseMeta](docs/ExportCompositionEntryItems200ResponseMeta.md)
 - [GetAiAnswersKnowledge200Response](docs/GetAiAnswersKnowledge200Response.md)
 - [GetAllCanvasesResponse](docs/GetAllCanvasesResponse.md)
 - [GetAllCanvasesResponseData](docs/GetAllCanvasesResponseData.md)
 - [GetAllCompositions200Response](docs/GetAllCompositions200Response.md)
 - [GetAllManagedUsers200Response](docs/GetAllManagedUsers200Response.md)
 - [GetAvailableMetricsAnswer](docs/GetAvailableMetricsAnswer.md)
 - [GetAvailableMetricsAnswerDataInner](docs/GetAvailableMetricsAnswerDataInner.md)
 - [GetAvailableMetricsAnswerResponse](docs/GetAvailableMetricsAnswerResponse.md)
 - [GetCompositionABGoalTargetsAnswer](docs/GetCompositionABGoalTargetsAnswer.md)
 - [GetCompositionABGoalTargetsAnswerData](docs/GetCompositionABGoalTargetsAnswerData.md)
 - [GetCompositionABGoalTargetsAnswerDataGoalsInner](docs/GetCompositionABGoalTargetsAnswerDataGoalsInner.md)
 - [GetCompositionABGoalTargetsAnswerDataTargetsInner](docs/GetCompositionABGoalTargetsAnswerDataTargetsInner.md)
 - [GetCompositionABGoalTargetsAnswerResponse](docs/GetCompositionABGoalTargetsAnswerResponse.md)
 - [GetCompositionContentResponse](docs/GetCompositionContentResponse.md)
 - [GetCompositionContentSchemaResponse](docs/GetCompositionContentSchemaResponse.md)
 - [GetCompositionContentSchemaResponseData](docs/GetCompositionContentSchemaResponseData.md)
 - [GetCompositionDataSourceResponse](docs/GetCompositionDataSourceResponse.md)
 - [GetCompositionDatabaseRecords200Response](docs/GetCompositionDatabaseRecords200Response.md)
 - [GetCompositionDesignResponse](docs/GetCompositionDesignResponse.md)
 - [GetCompositionDesignSchemaResponse](docs/GetCompositionDesignSchemaResponse.md)
 - [GetCompositionDesignSchemaResponseData](docs/GetCompositionDesignSchemaResponseData.md)
 - [GetCompositionEmbedSchemaResponse](docs/GetCompositionEmbedSchemaResponse.md)
 - [GetCompositionEmbedSchemaResponseData](docs/GetCompositionEmbedSchemaResponseData.md)
 - [GetCompositionEmbedSettingsResponse](docs/GetCompositionEmbedSettingsResponse.md)
 - [GetCompositionPreviewResponse](docs/GetCompositionPreviewResponse.md)
 - [GetCompositionPreviewResponseData](docs/GetCompositionPreviewResponseData.md)
 - [GetCompositionVersions200Response](docs/GetCompositionVersions200Response.md)
 - [GetCompositionsBatchRequest](docs/GetCompositionsBatchRequest.md)
 - [GetCompositionsBatchResponse](docs/GetCompositionsBatchResponse.md)
 - [GetCompositionsBatchResponseData](docs/GetCompositionsBatchResponseData.md)
 - [GetInvoicesByPartnerId200Response](docs/GetInvoicesByPartnerId200Response.md)
 - [GetLanguagePresetsAnswer](docs/GetLanguagePresetsAnswer.md)
 - [GetLanguagePresetsAnswerData](docs/GetLanguagePresetsAnswerData.md)
 - [GetLanguagePresetsAnswerResponse](docs/GetLanguagePresetsAnswerResponse.md)
 - [GetManagedUserEntitlementsResponse](docs/GetManagedUserEntitlementsResponse.md)
 - [GetManagedUserEntitlementsResponseData](docs/GetManagedUserEntitlementsResponseData.md)
 - [GetManagedUserStorageUsage200Response](docs/GetManagedUserStorageUsage200Response.md)
 - [GetManagedUserStorageUsage200ResponseData](docs/GetManagedUserStorageUsage200ResponseData.md)
 - [GetManagedUserStorageUsage200ResponseDataByPurpose](docs/GetManagedUserStorageUsage200ResponseDataByPurpose.md)
 - [GetManagedUsersByManagerIdResponse](docs/GetManagedUsersByManagerIdResponse.md)
 - [GetManagedUsersByManagerIdResponseData](docs/GetManagedUsersByManagerIdResponseData.md)
 - [GetOperationResponse](docs/GetOperationResponse.md)
 - [GetOperationResponseData](docs/GetOperationResponseData.md)
 - [GetOperationResponseDataMetadata](docs/GetOperationResponseDataMetadata.md)
 - [GetOrganizationApiKeyUsageLogsResponse](docs/GetOrganizationApiKeyUsageLogsResponse.md)
 - [GetOrganizationApiKeyUsageLogsResponseData](docs/GetOrganizationApiKeyUsageLogsResponseData.md)
 - [GetOrganizationApiKeys200Response](docs/GetOrganizationApiKeys200Response.md)
 - [GetOrganizationDomains200Response](docs/GetOrganizationDomains200Response.md)
 - [GetPartnerBillingOverview200Response](docs/GetPartnerBillingOverview200Response.md)
 - [GetPartnerEntitlementsResponse](docs/GetPartnerEntitlementsResponse.md)
 - [GetPartnerEntitlementsResponseData](docs/GetPartnerEntitlementsResponseData.md)
 - [GetPublicCompositionEmbed200Response](docs/GetPublicCompositionEmbed200Response.md)
 - [GetPublicCompositionEmbed200ResponseAdapters](docs/GetPublicCompositionEmbed200ResponseAdapters.md)
 - [GetPublicCompositionEmbed200ResponseAdaptersCaptcha](docs/GetPublicCompositionEmbed200ResponseAdaptersCaptcha.md)
 - [GetPublicCompositionEmbed200ResponseDataSource](docs/GetPublicCompositionEmbed200ResponseDataSource.md)
 - [GetPublicCompositionEmbed200ResponseDirect](docs/GetPublicCompositionEmbed200ResponseDirect.md)
 - [GetPublicCompositionEmbed200ResponseEntries](docs/GetPublicCompositionEmbed200ResponseEntries.md)
 - [GetPublicCompositionEmbed200ResponseMedia](docs/GetPublicCompositionEmbed200ResponseMedia.md)
 - [GetSupportedLanguagesAnswer](docs/GetSupportedLanguagesAnswer.md)
 - [GetSupportedLanguagesAnswerData](docs/GetSupportedLanguagesAnswerData.md)
 - [GetSupportedLanguagesAnswerDataLanguagesValue](docs/GetSupportedLanguagesAnswerDataLanguagesValue.md)
 - [GetSupportedLanguagesAnswerResponse](docs/GetSupportedLanguagesAnswerResponse.md)
 - [GetTranslationAnalyticsAnswer](docs/GetTranslationAnalyticsAnswer.md)
 - [GetTranslationAnalyticsAnswerData](docs/GetTranslationAnalyticsAnswerData.md)
 - [GetTranslationAnalyticsAnswerDataLanguageBreakdownInner](docs/GetTranslationAnalyticsAnswerDataLanguageBreakdownInner.md)
 - [GetTranslationAnalyticsAnswerDataTopPerformingLanguagesInner](docs/GetTranslationAnalyticsAnswerDataTopPerformingLanguagesInner.md)
 - [GetTranslationAnalyticsAnswerResponse](docs/GetTranslationAnalyticsAnswerResponse.md)
 - [GetWidgets200Response](docs/GetWidgets200Response.md)
 - [GetWidgetsBatchRequest](docs/GetWidgetsBatchRequest.md)
 - [GetWidgetsBatchResponse](docs/GetWidgetsBatchResponse.md)
 - [GetWidgetsBatchResponseData](docs/GetWidgetsBatchResponseData.md)
 - [GetWidgetsBatchResponseDataErrorsInner](docs/GetWidgetsBatchResponseDataErrorsInner.md)
 - [GetWorkspaceABTestDiagnosis200Response](docs/GetWorkspaceABTestDiagnosis200Response.md)
 - [GetWorkspaceABTestStatistics200Response](docs/GetWorkspaceABTestStatistics200Response.md)
 - [GetWorkspaceWorkflowStats200Response](docs/GetWorkspaceWorkflowStats200Response.md)
 - [GetWorkspaceWorkflowVersion200Response](docs/GetWorkspaceWorkflowVersion200Response.md)
 - [ListPartnerDemoContent200Response](docs/ListPartnerDemoContent200Response.md)
 - [ListPartnerPresets200Response](docs/ListPartnerPresets200Response.md)
 - [ListPartnerWorkflowPresets200Response](docs/ListPartnerWorkflowPresets200Response.md)
 - [ListUploads200Response](docs/ListUploads200Response.md)
 - [ListWorkspaceWorkflowCompositionOptions200Response](docs/ListWorkspaceWorkflowCompositionOptions200Response.md)
 - [ListWorkspaceWorkflowPresets200Response](docs/ListWorkspaceWorkflowPresets200Response.md)
 - [ListWorkspaceWorkflowVersions200Response](docs/ListWorkspaceWorkflowVersions200Response.md)
 - [ListWorkspaceWorkflows200Response](docs/ListWorkspaceWorkflows200Response.md)
 - [ManagedUser](docs/ManagedUser.md)
 - [ManagedUserContentCounts](docs/ManagedUserContentCounts.md)
 - [ManagedUserEntriesMeta](docs/ManagedUserEntriesMeta.md)
 - [ManagedUserEntriesPageSuccess](docs/ManagedUserEntriesPageSuccess.md)
 - [ManagedUserEntryItem](docs/ManagedUserEntryItem.md)
 - [ManagedUserLabel](docs/ManagedUserLabel.md)
 - [ManagedUserLabelResponse](docs/ManagedUserLabelResponse.md)
 - [ManagedUserLimits](docs/ManagedUserLimits.md)
 - [ManagedUserLimitsResponse](docs/ManagedUserLimitsResponse.md)
 - [ManagedUserOperationUsage](docs/ManagedUserOperationUsage.md)
 - [ManagedUserReference](docs/ManagedUserReference.md)
 - [ManagedUserRemoval](docs/ManagedUserRemoval.md)
 - [ManagedUserRemovalResponse](docs/ManagedUserRemovalResponse.md)
 - [ManagedUserResponse](docs/ManagedUserResponse.md)
 - [ManagedUserUsage](docs/ManagedUserUsage.md)
 - [ManagedUserUsageResponse](docs/ManagedUserUsageResponse.md)
 - [ManagedUserUsageTotals](docs/ManagedUserUsageTotals.md)
 - [MyPartner](docs/MyPartner.md)
 - [MyPartners](docs/MyPartners.md)
 - [MyPartnersResponse](docs/MyPartnersResponse.md)
 - [MyPartnership](docs/MyPartnership.md)
 - [NewComposition](docs/NewComposition.md)
 - [NewEditorSession](docs/NewEditorSession.md)
 - [NewManagedUser](docs/NewManagedUser.md)
 - [NewWidget](docs/NewWidget.md)
 - [OfferWorkflowPresetRequest](docs/OfferWorkflowPresetRequest.md)
 - [OfferedWorkflowPreset](docs/OfferedWorkflowPreset.md)
 - [OfferedWorkflowPresetList](docs/OfferedWorkflowPresetList.md)
 - [OfferedWorkflowPresetWidget](docs/OfferedWorkflowPresetWidget.md)
 - [OrganizationApiKey](docs/OrganizationApiKey.md)
 - [OrganizationApiKeyResponse](docs/OrganizationApiKeyResponse.md)
 - [OrganizationDomain](docs/OrganizationDomain.md)
 - [PartnerAnalyticsByManagedUser](docs/PartnerAnalyticsByManagedUser.md)
 - [PartnerAnalyticsByManagedUserResponse](docs/PartnerAnalyticsByManagedUserResponse.md)
 - [PartnerAnalyticsOfDay](docs/PartnerAnalyticsOfDay.md)
 - [PartnerAnalyticsOfManagedUser](docs/PartnerAnalyticsOfManagedUser.md)
 - [PartnerAnalyticsOfWidget](docs/PartnerAnalyticsOfWidget.md)
 - [PartnerAnalyticsSummary](docs/PartnerAnalyticsSummary.md)
 - [PartnerAnalyticsSummaryResponse](docs/PartnerAnalyticsSummaryResponse.md)
 - [PartnerAnalyticsTimeline](docs/PartnerAnalyticsTimeline.md)
 - [PartnerAnalyticsTimelineResponse](docs/PartnerAnalyticsTimelineResponse.md)
 - [PartnerAnalyticsTopWidgets](docs/PartnerAnalyticsTopWidgets.md)
 - [PartnerAnalyticsTopWidgetsResponse](docs/PartnerAnalyticsTopWidgetsResponse.md)
 - [PartnerBillingOverview](docs/PartnerBillingOverview.md)
 - [PartnerBillingOverviewBillingIntegration](docs/PartnerBillingOverviewBillingIntegration.md)
 - [PartnerBillingOverviewOperationalCredits](docs/PartnerBillingOverviewOperationalCredits.md)
 - [PartnerBillingOverviewPartner](docs/PartnerBillingOverviewPartner.md)
 - [PartnerContract](docs/PartnerContract.md)
 - [PartnerContractResponse](docs/PartnerContractResponse.md)
 - [PartnerCustomization](docs/PartnerCustomization.md)
 - [PartnerDataDatabase](docs/PartnerDataDatabase.md)
 - [PartnerDataDatabaseRemoval](docs/PartnerDataDatabaseRemoval.md)
 - [PartnerDataDatabaseRemovalResponse](docs/PartnerDataDatabaseRemovalResponse.md)
 - [PartnerDataDatabaseResponse](docs/PartnerDataDatabaseResponse.md)
 - [PartnerDemoContent](docs/PartnerDemoContent.md)
 - [PartnerDemoContentRemoval](docs/PartnerDemoContentRemoval.md)
 - [PartnerDemoFile](docs/PartnerDemoFile.md)
 - [PartnerDemoItem](docs/PartnerDemoItem.md)
 - [PartnerDemoItemResponse](docs/PartnerDemoItemResponse.md)
 - [PartnerDemoKind](docs/PartnerDemoKind.md)
 - [PartnerDemoPoster](docs/PartnerDemoPoster.md)
 - [PartnerEntryContextSecret](docs/PartnerEntryContextSecret.md)
 - [PartnerEntryContextSecretResponse](docs/PartnerEntryContextSecretResponse.md)
 - [PartnerEntryContextSigning](docs/PartnerEntryContextSigning.md)
 - [PartnerEntryContextSigningResponse](docs/PartnerEntryContextSigningResponse.md)
 - [PartnerExtraCreditsInvoice](docs/PartnerExtraCreditsInvoice.md)
 - [PartnerExtraCreditsInvoiceResponse](docs/PartnerExtraCreditsInvoiceResponse.md)
 - [PartnerInvoice](docs/PartnerInvoice.md)
 - [PartnerNotification](docs/PartnerNotification.md)
 - [PartnerNotificationDefaultRecipients](docs/PartnerNotificationDefaultRecipients.md)
 - [PartnerNotificationDelivery](docs/PartnerNotificationDelivery.md)
 - [PartnerNotificationDeliveryLog](docs/PartnerNotificationDeliveryLog.md)
 - [PartnerNotificationDeliveryLogResponse](docs/PartnerNotificationDeliveryLogResponse.md)
 - [PartnerNotificationDeliveryResponse](docs/PartnerNotificationDeliveryResponse.md)
 - [PartnerNotificationEvent](docs/PartnerNotificationEvent.md)
 - [PartnerNotificationEventType](docs/PartnerNotificationEventType.md)
 - [PartnerNotificationPage](docs/PartnerNotificationPage.md)
 - [PartnerNotificationPageResponse](docs/PartnerNotificationPageResponse.md)
 - [PartnerNotificationSettings](docs/PartnerNotificationSettings.md)
 - [PartnerNotificationSettingsChange](docs/PartnerNotificationSettingsChange.md)
 - [PartnerNotificationSettingsChangeResponse](docs/PartnerNotificationSettingsChangeResponse.md)
 - [PartnerNotificationSettingsResponse](docs/PartnerNotificationSettingsResponse.md)
 - [PartnerNotificationTestEventRequest](docs/PartnerNotificationTestEventRequest.md)
 - [PartnerNotificationTestEventResult](docs/PartnerNotificationTestEventResult.md)
 - [PartnerNotificationTestEventResultResponse](docs/PartnerNotificationTestEventResultResponse.md)
 - [PartnerPreset](docs/PartnerPreset.md)
 - [PartnerPresetCopy](docs/PartnerPresetCopy.md)
 - [PartnerPresetCopyResponse](docs/PartnerPresetCopyResponse.md)
 - [PartnerPresetRemoval](docs/PartnerPresetRemoval.md)
 - [PartnerPresetRemovalResponse](docs/PartnerPresetRemovalResponse.md)
 - [PartnerPresetResponse](docs/PartnerPresetResponse.md)
 - [PartnerReportPage](docs/PartnerReportPage.md)
 - [PartnerReportPeriod](docs/PartnerReportPeriod.md)
 - [PartnerStorageDestination](docs/PartnerStorageDestination.md)
 - [PartnerStorageDestinationResponse](docs/PartnerStorageDestinationResponse.md)
 - [PartnerStorageRemoval](docs/PartnerStorageRemoval.md)
 - [PartnerStorageRemovalResponse](docs/PartnerStorageRemovalResponse.md)
 - [PartnerStorageUsage](docs/PartnerStorageUsage.md)
 - [PartnerStorageUsageOfManagedUser](docs/PartnerStorageUsageOfManagedUser.md)
 - [PartnerStorageUsageResponse](docs/PartnerStorageUsageResponse.md)
 - [PartnerStorageUsageTotals](docs/PartnerStorageUsageTotals.md)
 - [PatchBrandKitAssetRequest](docs/PatchBrandKitAssetRequest.md)
 - [PatchBrandKitRequest](docs/PatchBrandKitRequest.md)
 - [PatchBrandKitRequestFonts](docs/PatchBrandKitRequestFonts.md)
 - [PatchBrandKitRequestSpacing](docs/PatchBrandKitRequestSpacing.md)
 - [PostBrandKitIconRequest](docs/PostBrandKitIconRequest.md)
 - [PostPublicCompositionEmbedStatus200Response](docs/PostPublicCompositionEmbedStatus200Response.md)
 - [PostPublicCompositionEmbedStatus200ResponseData](docs/PostPublicCompositionEmbedStatus200ResponseData.md)
 - [PostPublicCompositionEmbedStatusRequest](docs/PostPublicCompositionEmbedStatusRequest.md)
 - [PublicAdapterCallError](docs/PublicAdapterCallError.md)
 - [PublicAdapterCallRequest](docs/PublicAdapterCallRequest.md)
 - [PublicAdapterCallResult](docs/PublicAdapterCallResult.md)
 - [PublicAdapterCallResultData](docs/PublicAdapterCallResultData.md)
 - [PublicAdapterFileResult](docs/PublicAdapterFileResult.md)
 - [PublicAdapterFileResultData](docs/PublicAdapterFileResultData.md)
 - [PublicAdapterFileResultDataFile](docs/PublicAdapterFileResultDataFile.md)
 - [PublicCompositionEntryCreated](docs/PublicCompositionEntryCreated.md)
 - [PublicCompositionEntryCreatedData](docs/PublicCompositionEntryCreatedData.md)
 - [PublicCompositionEntryRequest](docs/PublicCompositionEntryRequest.md)
 - [PublicEmbedFailure](docs/PublicEmbedFailure.md)
 - [PublicEmbedFailureDetails](docs/PublicEmbedFailureDetails.md)
 - [PublicEmbedFailureError](docs/PublicEmbedFailureError.md)
 - [PublicWorkflow](docs/PublicWorkflow.md)
 - [PublicWorkflowEventsAccepted](docs/PublicWorkflowEventsAccepted.md)
 - [PublicWorkflowEventsRequest](docs/PublicWorkflowEventsRequest.md)
 - [PublicWorkflowEventsRequestEventsInner](docs/PublicWorkflowEventsRequestEventsInner.md)
 - [PublicWorkflowEventsRequestHeightsInner](docs/PublicWorkflowEventsRequestHeightsInner.md)
 - [PublicWorkflowResponse](docs/PublicWorkflowResponse.md)
 - [PublicWorkflowTranslation](docs/PublicWorkflowTranslation.md)
 - [PublishWorkspaceWorkflow200Response](docs/PublishWorkspaceWorkflow200Response.md)
 - [PublishWorkspaceWorkflowRequest](docs/PublishWorkspaceWorkflowRequest.md)
 - [PurposeStorageBucket](docs/PurposeStorageBucket.md)
 - [PutBrandKitRequest](docs/PutBrandKitRequest.md)
 - [RemoveAiAnswersKnowledgeDocument200Response](docs/RemoveAiAnswersKnowledgeDocument200Response.md)
 - [RemoveLanguageFromTranslationAnswer](docs/RemoveLanguageFromTranslationAnswer.md)
 - [RemoveLanguageFromTranslationAnswerResponse](docs/RemoveLanguageFromTranslationAnswerResponse.md)
 - [RemovePartnerDemoContent200Response](docs/RemovePartnerDemoContent200Response.md)
 - [RemovePartnerWorkflowPreset200Response](docs/RemovePartnerWorkflowPreset200Response.md)
 - [ReportPublicWorkflowEvents200Response](docs/ReportPublicWorkflowEvents200Response.md)
 - [RequestExtraCredits](docs/RequestExtraCredits.md)
 - [ResponseMeta](docs/ResponseMeta.md)
 - [RetranslateExperimentRequest](docs/RetranslateExperimentRequest.md)
 - [RetranslateExperimentResponse](docs/RetranslateExperimentResponse.md)
 - [RevokeManagedUserEditorSessionsResponse](docs/RevokeManagedUserEditorSessionsResponse.md)
 - [RevokeManagedUserEditorSessionsResponseData](docs/RevokeManagedUserEditorSessionsResponseData.md)
 - [SaveWorkspaceWorkflowRequest](docs/SaveWorkspaceWorkflowRequest.md)
 - [SetAdapterConnectionRequest](docs/SetAdapterConnectionRequest.md)
 - [SetCompositionDataSourceRequest](docs/SetCompositionDataSourceRequest.md)
 - [SetDynamicContentRequest](docs/SetDynamicContentRequest.md)
 - [SetDynamicContentResponse](docs/SetDynamicContentResponse.md)
 - [SetDynamicContentResponseData](docs/SetDynamicContentResponseData.md)
 - [SetDynamicContentResponseDataValidationResult](docs/SetDynamicContentResponseDataValidationResult.md)
 - [SetManagedUserLimitsRequest](docs/SetManagedUserLimitsRequest.md)
 - [SetPartnerDataDatabaseRequest](docs/SetPartnerDataDatabaseRequest.md)
 - [SetPartnerDesignDefaultsRequest](docs/SetPartnerDesignDefaultsRequest.md)
 - [SetPartnerPresetRequest](docs/SetPartnerPresetRequest.md)
 - [SetPartnerStorageDestinationRequest](docs/SetPartnerStorageDestinationRequest.md)
 - [SetPartnerWorkflowPreset200Response](docs/SetPartnerWorkflowPreset200Response.md)
 - [SetWorkspaceABTestDurationAnswer](docs/SetWorkspaceABTestDurationAnswer.md)
 - [SetWorkspaceABTestDurationAnswerResponse](docs/SetWorkspaceABTestDurationAnswerResponse.md)
 - [SetWorkspaceABTestDurationRequest](docs/SetWorkspaceABTestDurationRequest.md)
 - [StopWorkspaceABTestAnswer](docs/StopWorkspaceABTestAnswer.md)
 - [StopWorkspaceABTestAnswerResponse](docs/StopWorkspaceABTestAnswerResponse.md)
 - [StopWorkspaceABTestRequest](docs/StopWorkspaceABTestRequest.md)
 - [SuccessResponse](docs/SuccessResponse.md)
 - [Translation](docs/Translation.md)
 - [TranslationAnswer](docs/TranslationAnswer.md)
 - [TranslationAnswerResponse](docs/TranslationAnswerResponse.md)
 - [TranslationListResponse](docs/TranslationListResponse.md)
 - [TranslationListResponseData](docs/TranslationListResponseData.md)
 - [TranslationRevisionRequest](docs/TranslationRevisionRequest.md)
 - [TranslationVariant](docs/TranslationVariant.md)
 - [TranslationWithMessageResponse](docs/TranslationWithMessageResponse.md)
 - [TranslationWithMessageResponseData](docs/TranslationWithMessageResponseData.md)
 - [UpdateABTestRequest](docs/UpdateABTestRequest.md)
 - [UpdateABTestRequestVariantsInner](docs/UpdateABTestRequestVariantsInner.md)
 - [UpdateCanvasRequest](docs/UpdateCanvasRequest.md)
 - [UpdateComposition](docs/UpdateComposition.md)
 - [UpdateCompositionStatusRequest](docs/UpdateCompositionStatusRequest.md)
 - [UpdateDomainRequest](docs/UpdateDomainRequest.md)
 - [UpdateManagedUser](docs/UpdateManagedUser.md)
 - [UpdateOrganizationApiKeyRequest](docs/UpdateOrganizationApiKeyRequest.md)
 - [UpdateOrganizationDomainResponse](docs/UpdateOrganizationDomainResponse.md)
 - [UpdatePartnerDemoContentRequest](docs/UpdatePartnerDemoContentRequest.md)
 - [UpdatePartnerEntryContextSigningRequest](docs/UpdatePartnerEntryContextSigningRequest.md)
 - [UpdatePartnerNotificationSettingsRequest](docs/UpdatePartnerNotificationSettingsRequest.md)
 - [UpdateTranslationStatusAnswer](docs/UpdateTranslationStatusAnswer.md)
 - [UpdateTranslationStatusAnswerResponse](docs/UpdateTranslationStatusAnswerResponse.md)
 - [UpdateTranslationStatusRequest](docs/UpdateTranslationStatusRequest.md)
 - [Upload](docs/Upload.md)
 - [UploadLimits](docs/UploadLimits.md)
 - [UploadLimitsResponse](docs/UploadLimitsResponse.md)
 - [UploadResponse](docs/UploadResponse.md)
 - [ValidateCompositionContentResponse](docs/ValidateCompositionContentResponse.md)
 - [ValidateCompositionContentResponseData](docs/ValidateCompositionContentResponseData.md)
 - [ValidateToken200Response](docs/ValidateToken200Response.md)
 - [ValidateToken200ResponseData](docs/ValidateToken200ResponseData.md)
 - [ValidateToken200ResponseDataProjectsInner](docs/ValidateToken200ResponseDataProjectsInner.md)
 - [ValidateToken200ResponseDataWorkspace](docs/ValidateToken200ResponseDataWorkspace.md)
 - [ValidateWorkspaceGoalTrackingAnswer](docs/ValidateWorkspaceGoalTrackingAnswer.md)
 - [ValidateWorkspaceGoalTrackingAnswerData](docs/ValidateWorkspaceGoalTrackingAnswerData.md)
 - [ValidateWorkspaceGoalTrackingAnswerDataIssuesInner](docs/ValidateWorkspaceGoalTrackingAnswerDataIssuesInner.md)
 - [ValidateWorkspaceGoalTrackingAnswerResponse](docs/ValidateWorkspaceGoalTrackingAnswerResponse.md)
 - [ValidateWorkspaceGoalTrackingRequest](docs/ValidateWorkspaceGoalTrackingRequest.md)
 - [ValidateWorkspaceGoalTrackingRequestVariantsInner](docs/ValidateWorkspaceGoalTrackingRequestVariantsInner.md)
 - [Widget](docs/Widget.md)
 - [Workflow](docs/Workflow.md)
 - [WorkflowCompositionAction](docs/WorkflowCompositionAction.md)
 - [WorkflowCompositionField](docs/WorkflowCompositionField.md)
 - [WorkflowCompositionOption](docs/WorkflowCompositionOption.md)
 - [WorkflowCompositionOptionActions](docs/WorkflowCompositionOptionActions.md)
 - [WorkflowCompositionOptionInputs](docs/WorkflowCompositionOptionInputs.md)
 - [WorkflowCompositionOptions](docs/WorkflowCompositionOptions.md)
 - [WorkflowConditionCase](docs/WorkflowConditionCase.md)
 - [WorkflowConditionTest](docs/WorkflowConditionTest.md)
 - [WorkflowCounter](docs/WorkflowCounter.md)
 - [WorkflowDetail](docs/WorkflowDetail.md)
 - [WorkflowDetailAllOfLastEditedBy](docs/WorkflowDetailAllOfLastEditedBy.md)
 - [WorkflowDetailResponse](docs/WorkflowDetailResponse.md)
 - [WorkflowEdge](docs/WorkflowEdge.md)
 - [WorkflowFailureReason](docs/WorkflowFailureReason.md)
 - [WorkflowFailureReasonCounter](docs/WorkflowFailureReasonCounter.md)
 - [WorkflowFieldReference](docs/WorkflowFieldReference.md)
 - [WorkflowGraph](docs/WorkflowGraph.md)
 - [WorkflowIssue](docs/WorkflowIssue.md)
 - [WorkflowList](docs/WorkflowList.md)
 - [WorkflowNode](docs/WorkflowNode.md)
 - [WorkflowNodePosition](docs/WorkflowNodePosition.md)
 - [WorkflowPresetChoice](docs/WorkflowPresetChoice.md)
 - [WorkflowPresetChoices](docs/WorkflowPresetChoices.md)
 - [WorkflowPresetRemoval](docs/WorkflowPresetRemoval.md)
 - [WorkflowPresetWidget](docs/WorkflowPresetWidget.md)
 - [WorkflowPublishResult](docs/WorkflowPublishResult.md)
 - [WorkflowRemoved](docs/WorkflowRemoved.md)
 - [WorkflowResponse](docs/WorkflowResponse.md)
 - [WorkflowSchedule](docs/WorkflowSchedule.md)
 - [WorkflowStats](docs/WorkflowStats.md)
 - [WorkflowStatus](docs/WorkflowStatus.md)
 - [WorkflowTrigger](docs/WorkflowTrigger.md)
 - [WorkflowTriggerValuesInner](docs/WorkflowTriggerValuesInner.md)
 - [WorkflowVersion](docs/WorkflowVersion.md)
 - [WorkflowVersionDetail](docs/WorkflowVersionDetail.md)
 - [WorkflowVersionList](docs/WorkflowVersionList.md)
 - [WorkflowVersionPublishedBy](docs/WorkflowVersionPublishedBy.md)


## Documentation For Authorization


## apiKeyAuth


- **Type**: HTTP Bearer Token authentication (JWT)

## bearerAuth


- **Type**: HTTP Bearer Token authentication (JWT)

## BearerAuth


- **Type**: HTTP Bearer Token authentication (JWT)

## ApiKeyAuth


- **Type**: API key
- **API key parameter name**: Authorization
- **Location**: HTTP header

## webhookSignature


- **Type**: API key
- **API key parameter name**: X-Webhook-Signature
- **Location**: HTTP header

