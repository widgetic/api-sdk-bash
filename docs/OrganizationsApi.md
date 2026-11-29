# OrganizationsApi

All URIs are relative to */v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**addOrganizationDomain**](OrganizationsApi.md#addOrganizationDomain) | **POST** /organizations/{orgId}/domains | Add Organization Allowed Domain
[**deleteOrganizationDomain**](OrganizationsApi.md#deleteOrganizationDomain) | **DELETE** /organizations/{orgId}/domains/{domainId} | Delete Organization Allowed Domain
[**getOrganizationDomains**](OrganizationsApi.md#getOrganizationDomains) | **GET** /organizations/{orgId}/domains | Get Organization Allowed Domains
[**updateOrganizationDomain**](OrganizationsApi.md#updateOrganizationDomain) | **PUT** /organizations/{orgId}/domains/{domainId} | Update Organization Allowed Domain



## addOrganizationDomain

Add Organization Allowed Domain

Adds a new domain to the workspace's allowed domains list for widget embedding restrictions. The list of an ordinary workspace holds at most 50 websites (a 409 says so); the home workspace of a partner has no limit, because a partner adds its customers' websites by code.

### Example

```bash
client.sh addOrganizationDomain orgId=value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **orgId** | **string** | Organization ID | [default to null]
 **addDomainRequest** | [**AddDomainRequest**](AddDomainRequest.md) |  |

### Return type

[**AddOrganizationDomainResponse**](AddOrganizationDomainResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## deleteOrganizationDomain

Delete Organization Allowed Domain

Removes a domain from the organization's allowed domains list

### Example

```bash
client.sh deleteOrganizationDomain orgId=value domainId=value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **orgId** | **string** | Organization ID | [default to null]
 **domainId** | **string** | Domain ID | [default to null]

### Return type

[**DeleteOrganizationDomainResponse**](DeleteOrganizationDomainResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## getOrganizationDomains

Get Organization Allowed Domains

Lists the websites on a workspace's own list, newest first. It is the list Widgetic checks when a widget of the workspace is embedded: when it holds at least one website, the widget is shown on those websites (and on Widgetic's own) and nowhere else; when it is empty, the widget can be shown anywhere. A partner's home workspace also has the websites set on the partner record by Widgetic added to its list, and those are not in this answer. The answer holds the whole list, however long it is: a partner's list has no limit.

### Example

```bash
client.sh getOrganizationDomains orgId=value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **orgId** | **string** | Organization ID | [default to null]

### Return type

[**GetOrganizationDomains200Response**](GetOrganizationDomains200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not Applicable
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## updateOrganizationDomain

Update Organization Allowed Domain

Updates an existing domain in the organization's allowed domains list

### Example

```bash
client.sh updateOrganizationDomain orgId=value domainId=value
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **orgId** | **string** | Organization ID | [default to null]
 **domainId** | **string** | Domain ID | [default to null]
 **updateDomainRequest** | [**UpdateDomainRequest**](UpdateDomainRequest.md) |  |

### Return type

[**UpdateOrganizationDomainResponse**](UpdateOrganizationDomainResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

