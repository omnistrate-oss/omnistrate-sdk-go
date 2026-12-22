# \ManagedArtifactApiAPI

All URIs are relative to *https://api.omnistrate.cloud*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ManagedArtifactApiDescribeManagedArtifactRelease**](ManagedArtifactApiAPI.md#ManagedArtifactApiDescribeManagedArtifactRelease) | **Get** /2022-09-01-00/managed-artifact/releases/{bundleVersion} | DescribeManagedArtifactRelease managed-artifact-api
[**ManagedArtifactApiDescribeManagedArtifactReleasePolicy**](ManagedArtifactApiAPI.md#ManagedArtifactApiDescribeManagedArtifactReleasePolicy) | **Get** /2022-09-01-00/managed-artifact/release-policy/{environmentType}/{cloudProvider} | DescribeManagedArtifactReleasePolicy managed-artifact-api
[**ManagedArtifactApiDescribeManagedArtifactSync**](ManagedArtifactApiAPI.md#ManagedArtifactApiDescribeManagedArtifactSync) | **Get** /2022-09-01-00/managed-artifact/syncs/{id} | DescribeManagedArtifactSync managed-artifact-api
[**ManagedArtifactApiListManagedArtifactReleases**](ManagedArtifactApiAPI.md#ManagedArtifactApiListManagedArtifactReleases) | **Get** /2022-09-01-00/managed-artifact/releases | ListManagedArtifactReleases managed-artifact-api
[**ManagedArtifactApiListManagedArtifactSyncs**](ManagedArtifactApiAPI.md#ManagedArtifactApiListManagedArtifactSyncs) | **Get** /2022-09-01-00/managed-artifact/syncs | ListManagedArtifactSyncs managed-artifact-api
[**ManagedArtifactApiReconcileManagedArtifactSync**](ManagedArtifactApiAPI.md#ManagedArtifactApiReconcileManagedArtifactSync) | **Post** /2022-09-01-00/managed-artifact/syncs/{id}:reconcile | ReconcileManagedArtifactSync managed-artifact-api
[**ManagedArtifactApiRefreshManagedArtifactSyncStatus**](ManagedArtifactApiAPI.md#ManagedArtifactApiRefreshManagedArtifactSyncStatus) | **Post** /2022-09-01-00/managed-artifact/syncs/{id}:refresh-status | RefreshManagedArtifactSyncStatus managed-artifact-api
[**ManagedArtifactApiUpdateManagedArtifactReleasePolicy**](ManagedArtifactApiAPI.md#ManagedArtifactApiUpdateManagedArtifactReleasePolicy) | **Put** /2022-09-01-00/managed-artifact/release-policy/{environmentType}/{cloudProvider} | UpdateManagedArtifactReleasePolicy managed-artifact-api



## ManagedArtifactApiDescribeManagedArtifactRelease

> ManagedArtifactRelease ManagedArtifactApiDescribeManagedArtifactRelease(ctx, bundleVersion).Execute()

DescribeManagedArtifactRelease managed-artifact-api



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/omnistrate-oss/omnistrate-sdk-go/v1"
)

func main() {
	bundleVersion := "r0000020" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ManagedArtifactApiAPI.ManagedArtifactApiDescribeManagedArtifactRelease(context.Background(), bundleVersion).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ManagedArtifactApiAPI.ManagedArtifactApiDescribeManagedArtifactRelease``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ManagedArtifactApiDescribeManagedArtifactRelease`: ManagedArtifactRelease
	fmt.Fprintf(os.Stdout, "Response from `ManagedArtifactApiAPI.ManagedArtifactApiDescribeManagedArtifactRelease`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**bundleVersion** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiManagedArtifactApiDescribeManagedArtifactReleaseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ManagedArtifactRelease**](ManagedArtifactRelease.md)

### Authorization

[api_key_header_Authorization](../README.md#api_key_header_Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/vnd.goa.error

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ManagedArtifactApiDescribeManagedArtifactReleasePolicy

> ManagedArtifactReleasePolicy ManagedArtifactApiDescribeManagedArtifactReleasePolicy(ctx, environmentType, cloudProvider).Execute()

DescribeManagedArtifactReleasePolicy managed-artifact-api



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/omnistrate-oss/omnistrate-sdk-go/v1"
)

func main() {
	environmentType := "PROD|PRIVATE|CANARY|STAGING|QA|DEV|GLOBAL" // string | 
	cloudProvider := "aws|azure|gcp|nebius|oci|byoc-onprem|all" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ManagedArtifactApiAPI.ManagedArtifactApiDescribeManagedArtifactReleasePolicy(context.Background(), environmentType, cloudProvider).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ManagedArtifactApiAPI.ManagedArtifactApiDescribeManagedArtifactReleasePolicy``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ManagedArtifactApiDescribeManagedArtifactReleasePolicy`: ManagedArtifactReleasePolicy
	fmt.Fprintf(os.Stdout, "Response from `ManagedArtifactApiAPI.ManagedArtifactApiDescribeManagedArtifactReleasePolicy`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**environmentType** | **string** |  | 
**cloudProvider** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiManagedArtifactApiDescribeManagedArtifactReleasePolicyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**ManagedArtifactReleasePolicy**](ManagedArtifactReleasePolicy.md)

### Authorization

[api_key_header_Authorization](../README.md#api_key_header_Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/vnd.goa.error

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ManagedArtifactApiDescribeManagedArtifactSync

> ManagedArtifactSync ManagedArtifactApiDescribeManagedArtifactSync(ctx, id).Execute()

DescribeManagedArtifactSync managed-artifact-api



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/omnistrate-oss/omnistrate-sdk-go/v1"
)

func main() {
	id := "spabs-O" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ManagedArtifactApiAPI.ManagedArtifactApiDescribeManagedArtifactSync(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ManagedArtifactApiAPI.ManagedArtifactApiDescribeManagedArtifactSync``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ManagedArtifactApiDescribeManagedArtifactSync`: ManagedArtifactSync
	fmt.Fprintf(os.Stdout, "Response from `ManagedArtifactApiAPI.ManagedArtifactApiDescribeManagedArtifactSync`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiManagedArtifactApiDescribeManagedArtifactSyncRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ManagedArtifactSync**](ManagedArtifactSync.md)

### Authorization

[api_key_header_Authorization](../README.md#api_key_header_Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/vnd.goa.error

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ManagedArtifactApiListManagedArtifactReleases

> ListManagedArtifactReleasesResult ManagedArtifactApiListManagedArtifactReleases(ctx).BundleVersion(bundleVersion).ReleasedAfter(releasedAfter).ReleasedBefore(releasedBefore).Limit(limit).NextPageToken(nextPageToken).Execute()

ListManagedArtifactReleases managed-artifact-api



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/omnistrate-oss/omnistrate-sdk-go/v1"
)

func main() {
	bundleVersion := "r6729953" // string |  (optional)
	releasedAfter := time.Now() // time.Time | Only releases published at or after this RFC3339 instant (optional)
	releasedBefore := time.Now() // time.Time | Only releases published before this RFC3339 instant. Must be later than releasedAfter (optional)
	limit := int64(7) // int64 |  (optional) (default to 20)
	nextPageToken := "blj" // string | Opaque token returned by the previous list response. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ManagedArtifactApiAPI.ManagedArtifactApiListManagedArtifactReleases(context.Background()).BundleVersion(bundleVersion).ReleasedAfter(releasedAfter).ReleasedBefore(releasedBefore).Limit(limit).NextPageToken(nextPageToken).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ManagedArtifactApiAPI.ManagedArtifactApiListManagedArtifactReleases``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ManagedArtifactApiListManagedArtifactReleases`: ListManagedArtifactReleasesResult
	fmt.Fprintf(os.Stdout, "Response from `ManagedArtifactApiAPI.ManagedArtifactApiListManagedArtifactReleases`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiManagedArtifactApiListManagedArtifactReleasesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bundleVersion** | **string** |  | 
 **releasedAfter** | **time.Time** | Only releases published at or after this RFC3339 instant | 
 **releasedBefore** | **time.Time** | Only releases published before this RFC3339 instant. Must be later than releasedAfter | 
 **limit** | **int64** |  | [default to 20]
 **nextPageToken** | **string** | Opaque token returned by the previous list response. | 

### Return type

[**ListManagedArtifactReleasesResult**](ListManagedArtifactReleasesResult.md)

### Authorization

[api_key_header_Authorization](../README.md#api_key_header_Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/vnd.goa.error

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ManagedArtifactApiListManagedArtifactSyncs

> ListManagedArtifactSyncsResult ManagedArtifactApiListManagedArtifactSyncs(ctx).RegistryType(registryType).DestinationAccountId(destinationAccountId).BundleVersion(bundleVersion).Status(status).TargetId(targetId).UpdatedAfter(updatedAfter).UpdatedBefore(updatedBefore).Limit(limit).NextPageToken(nextPageToken).Execute()

ListManagedArtifactSyncs managed-artifact-api



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/omnistrate-oss/omnistrate-sdk-go/v1"
)

func main() {
	registryType := "PRIVATE_ECR|PUBLIC_ECR" // string | Registry kind to list; omitted selects PRIVATE_ECR for existing clients. (optional)
	destinationAccountId := "919250130825" // string | Optional destination AWS account filter for PRIVATE_ECR or PUBLIC_ECR; not an execution host-cluster ID. Combined with targetId, both filters must match. (optional)
	bundleVersion := "r3076035" // string |  (optional)
	status := "PENDING|IN_PROGRESS|READY|FAILED|SKIPPED|MANUAL" // string |  (optional)
	targetId := "r" // string |  (optional)
	updatedAfter := time.Now() // time.Time | Only syncs updated at or after this RFC3339 instant (optional)
	updatedBefore := time.Now() // time.Time | Only syncs updated before this RFC3339 instant. Must be later than updatedAfter (optional)
	limit := int64(9) // int64 |  (optional) (default to 20)
	nextPageToken := "lak" // string | Opaque token returned by the previous list response. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ManagedArtifactApiAPI.ManagedArtifactApiListManagedArtifactSyncs(context.Background()).RegistryType(registryType).DestinationAccountId(destinationAccountId).BundleVersion(bundleVersion).Status(status).TargetId(targetId).UpdatedAfter(updatedAfter).UpdatedBefore(updatedBefore).Limit(limit).NextPageToken(nextPageToken).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ManagedArtifactApiAPI.ManagedArtifactApiListManagedArtifactSyncs``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ManagedArtifactApiListManagedArtifactSyncs`: ListManagedArtifactSyncsResult
	fmt.Fprintf(os.Stdout, "Response from `ManagedArtifactApiAPI.ManagedArtifactApiListManagedArtifactSyncs`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiManagedArtifactApiListManagedArtifactSyncsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **registryType** | **string** | Registry kind to list; omitted selects PRIVATE_ECR for existing clients. | 
 **destinationAccountId** | **string** | Optional destination AWS account filter for PRIVATE_ECR or PUBLIC_ECR; not an execution host-cluster ID. Combined with targetId, both filters must match. | 
 **bundleVersion** | **string** |  | 
 **status** | **string** |  | 
 **targetId** | **string** |  | 
 **updatedAfter** | **time.Time** | Only syncs updated at or after this RFC3339 instant | 
 **updatedBefore** | **time.Time** | Only syncs updated before this RFC3339 instant. Must be later than updatedAfter | 
 **limit** | **int64** |  | [default to 20]
 **nextPageToken** | **string** | Opaque token returned by the previous list response. | 

### Return type

[**ListManagedArtifactSyncsResult**](ListManagedArtifactSyncsResult.md)

### Authorization

[api_key_header_Authorization](../README.md#api_key_header_Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/vnd.goa.error

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ManagedArtifactApiReconcileManagedArtifactSync

> ManagedArtifactSync ManagedArtifactApiReconcileManagedArtifactSync(ctx, id).Execute()

ReconcileManagedArtifactSync managed-artifact-api



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/omnistrate-oss/omnistrate-sdk-go/v1"
)

func main() {
	id := "spabs-l" // string | Private MANUAL, FAILED, SKIPPED, or READY managed artifact sync to copy and verify through one explicit platform-managed attempt. Its provisioner target must be eligible and not pending, and automatic private publication must not be explicitly disabled in the target's applied account settings, and the target's Base Amenities template must not request manualSync. A failed MANUAL, FAILED, or SKIPPED attempt restores the previous status, artifact results, and error. READY remains READY throughout and is unchanged on failure.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ManagedArtifactApiAPI.ManagedArtifactApiReconcileManagedArtifactSync(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ManagedArtifactApiAPI.ManagedArtifactApiReconcileManagedArtifactSync``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ManagedArtifactApiReconcileManagedArtifactSync`: ManagedArtifactSync
	fmt.Fprintf(os.Stdout, "Response from `ManagedArtifactApiAPI.ManagedArtifactApiReconcileManagedArtifactSync`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | Private MANUAL, FAILED, SKIPPED, or READY managed artifact sync to copy and verify through one explicit platform-managed attempt. Its provisioner target must be eligible and not pending, and automatic private publication must not be explicitly disabled in the target&#39;s applied account settings, and the target&#39;s Base Amenities template must not request manualSync. A failed MANUAL, FAILED, or SKIPPED attempt restores the previous status, artifact results, and error. READY remains READY throughout and is unchanged on failure. | 

### Other Parameters

Other parameters are passed through a pointer to a apiManagedArtifactApiReconcileManagedArtifactSyncRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ManagedArtifactSync**](ManagedArtifactSync.md)

### Authorization

[api_key_header_Authorization](../README.md#api_key_header_Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/vnd.goa.error

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ManagedArtifactApiRefreshManagedArtifactSyncStatus

> ManagedArtifactSync ManagedArtifactApiRefreshManagedArtifactSyncStatus(ctx, id).Execute()

RefreshManagedArtifactSyncStatus managed-artifact-api



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/omnistrate-oss/omnistrate-sdk-go/v1"
)

func main() {
	id := "spabs-9" // string | Private MANUAL or FAILED managed artifact sync whose customer-populated destination should be verified without starting a platform copy.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ManagedArtifactApiAPI.ManagedArtifactApiRefreshManagedArtifactSyncStatus(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ManagedArtifactApiAPI.ManagedArtifactApiRefreshManagedArtifactSyncStatus``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ManagedArtifactApiRefreshManagedArtifactSyncStatus`: ManagedArtifactSync
	fmt.Fprintf(os.Stdout, "Response from `ManagedArtifactApiAPI.ManagedArtifactApiRefreshManagedArtifactSyncStatus`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | Private MANUAL or FAILED managed artifact sync whose customer-populated destination should be verified without starting a platform copy. | 

### Other Parameters

Other parameters are passed through a pointer to a apiManagedArtifactApiRefreshManagedArtifactSyncStatusRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ManagedArtifactSync**](ManagedArtifactSync.md)

### Authorization

[api_key_header_Authorization](../README.md#api_key_header_Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/vnd.goa.error

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ManagedArtifactApiUpdateManagedArtifactReleasePolicy

> ManagedArtifactReleasePolicy ManagedArtifactApiUpdateManagedArtifactReleasePolicy(ctx, environmentType, cloudProvider).UpdateManagedArtifactReleasePolicyRequest2(updateManagedArtifactReleasePolicyRequest2).Execute()

UpdateManagedArtifactReleasePolicy managed-artifact-api



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/omnistrate-oss/omnistrate-sdk-go/v1"
)

func main() {
	environmentType := "PROD|PRIVATE|CANARY|STAGING|QA|DEV|GLOBAL" // string | 
	cloudProvider := "aws|azure|gcp|nebius|oci|byoc-onprem|all" // string | 
	updateManagedArtifactReleasePolicyRequest2 := *openapiclient.NewUpdateManagedArtifactReleasePolicyRequest2(false) // UpdateManagedArtifactReleasePolicyRequest2 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ManagedArtifactApiAPI.ManagedArtifactApiUpdateManagedArtifactReleasePolicy(context.Background(), environmentType, cloudProvider).UpdateManagedArtifactReleasePolicyRequest2(updateManagedArtifactReleasePolicyRequest2).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ManagedArtifactApiAPI.ManagedArtifactApiUpdateManagedArtifactReleasePolicy``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ManagedArtifactApiUpdateManagedArtifactReleasePolicy`: ManagedArtifactReleasePolicy
	fmt.Fprintf(os.Stdout, "Response from `ManagedArtifactApiAPI.ManagedArtifactApiUpdateManagedArtifactReleasePolicy`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**environmentType** | **string** |  | 
**cloudProvider** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiManagedArtifactApiUpdateManagedArtifactReleasePolicyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **updateManagedArtifactReleasePolicyRequest2** | [**UpdateManagedArtifactReleasePolicyRequest2**](UpdateManagedArtifactReleasePolicyRequest2.md) |  | 

### Return type

[**ManagedArtifactReleasePolicy**](ManagedArtifactReleasePolicy.md)

### Authorization

[api_key_header_Authorization](../README.md#api_key_header_Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/vnd.goa.error

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

