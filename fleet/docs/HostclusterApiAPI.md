# \HostclusterApiAPI

All URIs are relative to *https://api.omnistrate.cloud*

Method | HTTP request | Description
------------- | ------------- | -------------
[**HostclusterApiAdoptHostCluster**](HostclusterApiAPI.md#HostclusterApiAdoptHostCluster) | **Post** /2022-09-01-00/fleet/host-cluster/adopt | AdoptHostCluster hostcluster-api
[**HostclusterApiApplyPendingChangesToHostCluster**](HostclusterApiAPI.md#HostclusterApiApplyPendingChangesToHostCluster) | **Post** /2022-09-01-00/fleet/host-cluster/{id}/apply-pending-changes | ApplyPendingChangesToHostCluster hostcluster-api
[**HostclusterApiCancelHostClusterDeployment**](HostclusterApiAPI.md#HostclusterApiCancelHostClusterDeployment) | **Post** /2022-09-01-00/fleet/host-cluster/{id}/cancel-deployment | CancelHostClusterDeployment hostcluster-api
[**HostclusterApiDebugHostCluster**](HostclusterApiAPI.md#HostclusterApiDebugHostCluster) | **Get** /2022-09-01-00/fleet/host-cluster/{id}/debug | DebugHostCluster hostcluster-api
[**HostclusterApiDeleteEntity**](HostclusterApiAPI.md#HostclusterApiDeleteEntity) | **Delete** /2022-09-01-00/fleet/host-cluster/{hostClusterID}/entityType/{entityType}/entityID/{entityID} | DeleteEntity hostcluster-api
[**HostclusterApiDeleteHostCluster**](HostclusterApiAPI.md#HostclusterApiDeleteHostCluster) | **Delete** /2022-09-01-00/fleet/host-cluster/{id} | DeleteHostCluster hostcluster-api
[**HostclusterApiDescribeDeploymentCellWorkflow**](HostclusterApiAPI.md#HostclusterApiDescribeDeploymentCellWorkflow) | **Get** /2022-09-01-00/fleet/host-cluster/{hostClusterID}/workflow/{workflowID} | DescribeDeploymentCellWorkflow hostcluster-api
[**HostclusterApiDescribeHostCluster**](HostclusterApiAPI.md#HostclusterApiDescribeHostCluster) | **Get** /2022-09-01-00/fleet/host-cluster/{id} | DescribeHostCluster hostcluster-api
[**HostclusterApiDescribeHostClusterEntity**](HostclusterApiAPI.md#HostclusterApiDescribeHostClusterEntity) | **Get** /2022-09-01-00/fleet/host-cluster/{hostClusterID}/entityType/{entityType}/entityID/{entityID} | DescribeHostClusterEntity hostcluster-api
[**HostclusterApiGenerateTokenForHostClusterDashboard**](HostclusterApiAPI.md#HostclusterApiGenerateTokenForHostClusterDashboard) | **Post** /2022-09-01-00/fleet/host-cluster/{id}/dashboard/token | GenerateTokenForHostClusterDashboard hostcluster-api
[**HostclusterApiGetDeploymentCellWorkflowEvents**](HostclusterApiAPI.md#HostclusterApiGetDeploymentCellWorkflowEvents) | **Get** /2022-09-01-00/fleet/host-cluster/{hostClusterID}/workflow/{workflowID}/events | GetDeploymentCellWorkflowEvents hostcluster-api
[**HostclusterApiKubeConfigHostCluster**](HostclusterApiAPI.md#HostclusterApiKubeConfigHostCluster) | **Get** /2022-09-01-00/fleet/host-cluster/{id}/kubeconfig | KubeConfigHostCluster hostcluster-api
[**HostclusterApiListDeploymentCellWorkflows**](HostclusterApiAPI.md#HostclusterApiListDeploymentCellWorkflows) | **Get** /2022-09-01-00/fleet/host-cluster/{hostClusterID}/workflows | ListDeploymentCellWorkflows hostcluster-api
[**HostclusterApiListHostClusterEntities**](HostclusterApiAPI.md#HostclusterApiListHostClusterEntities) | **Get** /2022-09-01-00/fleet/host-cluster/{hostClusterID}/entityType/{entityType} | ListHostClusterEntities hostcluster-api
[**HostclusterApiListHostClusters**](HostclusterApiAPI.md#HostclusterApiListHostClusters) | **Get** /2022-09-01-00/fleet/host-clusters | ListHostClusters hostcluster-api
[**HostclusterApiRestartHostClusterDeployment**](HostclusterApiAPI.md#HostclusterApiRestartHostClusterDeployment) | **Post** /2022-09-01-00/fleet/host-cluster/{id}/restart-deployment | RestartHostClusterDeployment hostcluster-api
[**HostclusterApiSetNodePoolProperty**](HostclusterApiAPI.md#HostclusterApiSetNodePoolProperty) | **Patch** /2022-09-01-00/fleet/host-cluster/{hostClusterID}/node-pool/{nodePoolName} | SetNodePoolProperty hostcluster-api
[**HostclusterApiTerminateDeploymentCellWorkflow**](HostclusterApiAPI.md#HostclusterApiTerminateDeploymentCellWorkflow) | **Delete** /2022-09-01-00/fleet/host-cluster/{hostClusterID}/workflow/{workflowID} | TerminateDeploymentCellWorkflow hostcluster-api
[**HostclusterApiUpdateDeploymentCellWorkflow**](HostclusterApiAPI.md#HostclusterApiUpdateDeploymentCellWorkflow) | **Patch** /2022-09-01-00/fleet/host-cluster/{hostClusterID}/workflow/{workflowID} | UpdateDeploymentCellWorkflow hostcluster-api
[**HostclusterApiUpdateHostCluster**](HostclusterApiAPI.md#HostclusterApiUpdateHostCluster) | **Patch** /2022-09-01-00/fleet/host-cluster/{id} | UpdateHostCluster hostcluster-api



## HostclusterApiAdoptHostCluster

> AdoptHostClusterResult HostclusterApiAdoptHostCluster(ctx).AdoptHostClusterRequest2(adoptHostClusterRequest2).Execute()

AdoptHostCluster hostcluster-api



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/omnistrate-oss/omnistrate-sdk-go/fleet"
)

func main() {
	adoptHostClusterRequest2 := *openapiclient.NewAdoptHostClusterRequest2("aws|azure|gcp|nebius|oci|byoc-onprem|all", "My Adopted Host Cluster", "Voluptatibus aut neque est.", "us-east-1") // AdoptHostClusterRequest2 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostclusterApiAPI.HostclusterApiAdoptHostCluster(context.Background()).AdoptHostClusterRequest2(adoptHostClusterRequest2).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostclusterApiAPI.HostclusterApiAdoptHostCluster``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostclusterApiAdoptHostCluster`: AdoptHostClusterResult
	fmt.Fprintf(os.Stdout, "Response from `HostclusterApiAPI.HostclusterApiAdoptHostCluster`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiHostclusterApiAdoptHostClusterRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **adoptHostClusterRequest2** | [**AdoptHostClusterRequest2**](AdoptHostClusterRequest2.md) |  | 

### Return type

[**AdoptHostClusterResult**](AdoptHostClusterResult.md)

### Authorization

[api_key_header_Authorization](../README.md#api_key_header_Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/vnd.goa.error

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostclusterApiApplyPendingChangesToHostCluster

> HostclusterApiApplyPendingChangesToHostCluster(ctx, id).Execute()

ApplyPendingChangesToHostCluster hostcluster-api

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/omnistrate-oss/omnistrate-sdk-go/fleet"
)

func main() {
	id := "hc-12345678" // string | ID of the host cluster to apply pending changes to

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.HostclusterApiAPI.HostclusterApiApplyPendingChangesToHostCluster(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostclusterApiAPI.HostclusterApiApplyPendingChangesToHostCluster``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | ID of the host cluster to apply pending changes to | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostclusterApiApplyPendingChangesToHostClusterRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[api_key_header_Authorization](../README.md#api_key_header_Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/vnd.goa.error

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostclusterApiCancelHostClusterDeployment

> HostclusterApiCancelHostClusterDeployment(ctx, id).Execute()

CancelHostClusterDeployment hostcluster-api

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/omnistrate-oss/omnistrate-sdk-go/fleet"
)

func main() {
	id := "hc-12345678" // string | ID of the host cluster where the deployment is located

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.HostclusterApiAPI.HostclusterApiCancelHostClusterDeployment(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostclusterApiAPI.HostclusterApiCancelHostClusterDeployment``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | ID of the host cluster where the deployment is located | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostclusterApiCancelHostClusterDeploymentRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[api_key_header_Authorization](../README.md#api_key_header_Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/vnd.goa.error

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostclusterApiDebugHostCluster

> DebugHostClusterResult HostclusterApiDebugHostCluster(ctx, id).IncludeAmenitiesInstallationLogs(includeAmenitiesInstallationLogs).Execute()

DebugHostCluster hostcluster-api



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/omnistrate-oss/omnistrate-sdk-go/fleet"
)

func main() {
	id := "hc-12345678" // string | ID of the host cluster to debug
	includeAmenitiesInstallationLogs := true // bool | Include the installation logs of the amenities in the host cluster (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostclusterApiAPI.HostclusterApiDebugHostCluster(context.Background(), id).IncludeAmenitiesInstallationLogs(includeAmenitiesInstallationLogs).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostclusterApiAPI.HostclusterApiDebugHostCluster``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostclusterApiDebugHostCluster`: DebugHostClusterResult
	fmt.Fprintf(os.Stdout, "Response from `HostclusterApiAPI.HostclusterApiDebugHostCluster`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | ID of the host cluster to debug | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostclusterApiDebugHostClusterRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **includeAmenitiesInstallationLogs** | **bool** | Include the installation logs of the amenities in the host cluster | 

### Return type

[**DebugHostClusterResult**](DebugHostClusterResult.md)

### Authorization

[api_key_header_Authorization](../README.md#api_key_header_Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/vnd.goa.error

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostclusterApiDeleteEntity

> HostclusterApiDeleteEntity(ctx, hostClusterID, entityType, entityID).Execute()

DeleteEntity hostcluster-api



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/omnistrate-oss/omnistrate-sdk-go/fleet"
)

func main() {
	hostClusterID := "hc-12345abcd" // string | ID of the host cluster to which the entity belongs
	entityType := "NAMESPACE" // string | Type of the entity (e.g., NAMESPACE, SERVICE, POD, etc.)
	entityID := "namespace-12345" // string | Unique identifier of the entity to delete

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.HostclusterApiAPI.HostclusterApiDeleteEntity(context.Background(), hostClusterID, entityType, entityID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostclusterApiAPI.HostclusterApiDeleteEntity``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**hostClusterID** | **string** | ID of the host cluster to which the entity belongs | 
**entityType** | **string** | Type of the entity (e.g., NAMESPACE, SERVICE, POD, etc.) | 
**entityID** | **string** | Unique identifier of the entity to delete | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostclusterApiDeleteEntityRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------




### Return type

 (empty response body)

### Authorization

[api_key_header_Authorization](../README.md#api_key_header_Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/vnd.goa.error

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostclusterApiDeleteHostCluster

> HostclusterApiDeleteHostCluster(ctx, id).Execute()

DeleteHostCluster hostcluster-api



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/omnistrate-oss/omnistrate-sdk-go/fleet"
)

func main() {
	id := "hc-12345678" // string | ID of the host cluster to delete

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.HostclusterApiAPI.HostclusterApiDeleteHostCluster(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostclusterApiAPI.HostclusterApiDeleteHostCluster``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | ID of the host cluster to delete | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostclusterApiDeleteHostClusterRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[api_key_header_Authorization](../README.md#api_key_header_Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/vnd.goa.error

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostclusterApiDescribeDeploymentCellWorkflow

> DescribeDeploymentCellWorkflowResult HostclusterApiDescribeDeploymentCellWorkflow(ctx, hostClusterID, workflowID).Execute()

DescribeDeploymentCellWorkflow hostcluster-api



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/omnistrate-oss/omnistrate-sdk-go/fleet"
)

func main() {
	hostClusterID := "hc-abcdefgh" // string | ID of the Host Cluster
	workflowID := "redeploy-hc-abcdefgh" // string | ID of the Deployment Cell Workflow

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostclusterApiAPI.HostclusterApiDescribeDeploymentCellWorkflow(context.Background(), hostClusterID, workflowID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostclusterApiAPI.HostclusterApiDescribeDeploymentCellWorkflow``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostclusterApiDescribeDeploymentCellWorkflow`: DescribeDeploymentCellWorkflowResult
	fmt.Fprintf(os.Stdout, "Response from `HostclusterApiAPI.HostclusterApiDescribeDeploymentCellWorkflow`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**hostClusterID** | **string** | ID of the Host Cluster | 
**workflowID** | **string** | ID of the Deployment Cell Workflow | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostclusterApiDescribeDeploymentCellWorkflowRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**DescribeDeploymentCellWorkflowResult**](DescribeDeploymentCellWorkflowResult.md)

### Authorization

[api_key_header_Authorization](../README.md#api_key_header_Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/vnd.goa.error

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostclusterApiDescribeHostCluster

> HostCluster HostclusterApiDescribeHostCluster(ctx, id).Execute()

DescribeHostCluster hostcluster-api

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/omnistrate-oss/omnistrate-sdk-go/fleet"
)

func main() {
	id := "hc-12345678" // string | ID of the host cluster to describe

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostclusterApiAPI.HostclusterApiDescribeHostCluster(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostclusterApiAPI.HostclusterApiDescribeHostCluster``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostclusterApiDescribeHostCluster`: HostCluster
	fmt.Fprintf(os.Stdout, "Response from `HostclusterApiAPI.HostclusterApiDescribeHostCluster`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | ID of the host cluster to describe | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostclusterApiDescribeHostClusterRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**HostCluster**](HostCluster.md)

### Authorization

[api_key_header_Authorization](../README.md#api_key_header_Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/vnd.goa.error

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostclusterApiDescribeHostClusterEntity

> Entity HostclusterApiDescribeHostClusterEntity(ctx, hostClusterID, entityType, entityID).Execute()

DescribeHostClusterEntity hostcluster-api



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/omnistrate-oss/omnistrate-sdk-go/fleet"
)

func main() {
	hostClusterID := "hc-12345abcd" // string | ID of the host cluster to which the entity belongs
	entityType := "NAMESPACE" // string | Type of the entity (e.g., NAMESPACE, SERVICE, POD, etc.)
	entityID := "namespace-12345" // string | Unique identifier of the entity to describe

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostclusterApiAPI.HostclusterApiDescribeHostClusterEntity(context.Background(), hostClusterID, entityType, entityID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostclusterApiAPI.HostclusterApiDescribeHostClusterEntity``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostclusterApiDescribeHostClusterEntity`: Entity
	fmt.Fprintf(os.Stdout, "Response from `HostclusterApiAPI.HostclusterApiDescribeHostClusterEntity`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**hostClusterID** | **string** | ID of the host cluster to which the entity belongs | 
**entityType** | **string** | Type of the entity (e.g., NAMESPACE, SERVICE, POD, etc.) | 
**entityID** | **string** | Unique identifier of the entity to describe | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostclusterApiDescribeHostClusterEntityRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------




### Return type

[**Entity**](Entity.md)

### Authorization

[api_key_header_Authorization](../README.md#api_key_header_Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/vnd.goa.error

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostclusterApiGenerateTokenForHostClusterDashboard

> GenerateTokenForHostClusterDashboardResult HostclusterApiGenerateTokenForHostClusterDashboard(ctx, id).Execute()

GenerateTokenForHostClusterDashboard hostcluster-api

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/omnistrate-oss/omnistrate-sdk-go/fleet"
)

func main() {
	id := "hc-12345678" // string | ID of the host cluster to delete

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostclusterApiAPI.HostclusterApiGenerateTokenForHostClusterDashboard(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostclusterApiAPI.HostclusterApiGenerateTokenForHostClusterDashboard``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostclusterApiGenerateTokenForHostClusterDashboard`: GenerateTokenForHostClusterDashboardResult
	fmt.Fprintf(os.Stdout, "Response from `HostclusterApiAPI.HostclusterApiGenerateTokenForHostClusterDashboard`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | ID of the host cluster to delete | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostclusterApiGenerateTokenForHostClusterDashboardRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**GenerateTokenForHostClusterDashboardResult**](GenerateTokenForHostClusterDashboardResult.md)

### Authorization

[api_key_header_Authorization](../README.md#api_key_header_Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/vnd.goa.error

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostclusterApiGetDeploymentCellWorkflowEvents

> GetDeploymentCellWorkflowEventsResult HostclusterApiGetDeploymentCellWorkflowEvents(ctx, hostClusterID, workflowID).Execute()

GetDeploymentCellWorkflowEvents hostcluster-api



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/omnistrate-oss/omnistrate-sdk-go/fleet"
)

func main() {
	hostClusterID := "hc-abcdefgh" // string | ID of the Host Cluster
	workflowID := "redeploy-hc-abcdefgh" // string | ID of the Deployment Cell Workflow

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostclusterApiAPI.HostclusterApiGetDeploymentCellWorkflowEvents(context.Background(), hostClusterID, workflowID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostclusterApiAPI.HostclusterApiGetDeploymentCellWorkflowEvents``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostclusterApiGetDeploymentCellWorkflowEvents`: GetDeploymentCellWorkflowEventsResult
	fmt.Fprintf(os.Stdout, "Response from `HostclusterApiAPI.HostclusterApiGetDeploymentCellWorkflowEvents`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**hostClusterID** | **string** | ID of the Host Cluster | 
**workflowID** | **string** | ID of the Deployment Cell Workflow | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostclusterApiGetDeploymentCellWorkflowEventsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**GetDeploymentCellWorkflowEventsResult**](GetDeploymentCellWorkflowEventsResult.md)

### Authorization

[api_key_header_Authorization](../README.md#api_key_header_Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/vnd.goa.error

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostclusterApiKubeConfigHostCluster

> KubeConfigHostClusterResult HostclusterApiKubeConfigHostCluster(ctx, id).Role(role).Execute()

KubeConfigHostCluster hostcluster-api



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/omnistrate-oss/omnistrate-sdk-go/fleet"
)

func main() {
	id := "hc-12345678" // string | ID of the host cluster to get the kubeconfig for
	role := "cluster-admin|cluster-reader" // string | The role of the service account to use for the kubeconfig (optional) (default to "cluster-reader")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostclusterApiAPI.HostclusterApiKubeConfigHostCluster(context.Background(), id).Role(role).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostclusterApiAPI.HostclusterApiKubeConfigHostCluster``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostclusterApiKubeConfigHostCluster`: KubeConfigHostClusterResult
	fmt.Fprintf(os.Stdout, "Response from `HostclusterApiAPI.HostclusterApiKubeConfigHostCluster`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | ID of the host cluster to get the kubeconfig for | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostclusterApiKubeConfigHostClusterRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **role** | **string** | The role of the service account to use for the kubeconfig | [default to &quot;cluster-reader&quot;]

### Return type

[**KubeConfigHostClusterResult**](KubeConfigHostClusterResult.md)

### Authorization

[api_key_header_Authorization](../README.md#api_key_header_Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/vnd.goa.error

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostclusterApiListDeploymentCellWorkflows

> ListDeploymentCellWorkflowsResult HostclusterApiListDeploymentCellWorkflows(ctx, hostClusterID).StartDate(startDate).EndDate(endDate).NextPageToken(nextPageToken).PageSize(pageSize).Execute()

ListDeploymentCellWorkflows hostcluster-api



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/omnistrate-oss/omnistrate-sdk-go/fleet"
)

func main() {
	hostClusterID := "hc-abcdefgh" // string | The host cluster ID to filter by
	startDate := time.Now() // time.Time | Start date of the workflows (optional)
	endDate := time.Now() // time.Time | End date of the workflows (optional)
	nextPageToken := "token" // string |  (optional)
	pageSize := int64(10) // int64 |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostclusterApiAPI.HostclusterApiListDeploymentCellWorkflows(context.Background(), hostClusterID).StartDate(startDate).EndDate(endDate).NextPageToken(nextPageToken).PageSize(pageSize).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostclusterApiAPI.HostclusterApiListDeploymentCellWorkflows``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostclusterApiListDeploymentCellWorkflows`: ListDeploymentCellWorkflowsResult
	fmt.Fprintf(os.Stdout, "Response from `HostclusterApiAPI.HostclusterApiListDeploymentCellWorkflows`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**hostClusterID** | **string** | The host cluster ID to filter by | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostclusterApiListDeploymentCellWorkflowsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **startDate** | **time.Time** | Start date of the workflows | 
 **endDate** | **time.Time** | End date of the workflows | 
 **nextPageToken** | **string** |  | 
 **pageSize** | **int64** |  | 

### Return type

[**ListDeploymentCellWorkflowsResult**](ListDeploymentCellWorkflowsResult.md)

### Authorization

[api_key_header_Authorization](../README.md#api_key_header_Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/vnd.goa.error

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostclusterApiListHostClusterEntities

> ListEntitiesResult HostclusterApiListHostClusterEntities(ctx, hostClusterID, entityType).Execute()

ListHostClusterEntities hostcluster-api



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/omnistrate-oss/omnistrate-sdk-go/fleet"
)

func main() {
	hostClusterID := "hc-12345abcd" // string | ID of the host cluster whose entities are to be listed
	entityType := "NAMESPACE" // string | Type of entities to list (e.g., NAMESPACE, SERVICE, POD, etc.)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostclusterApiAPI.HostclusterApiListHostClusterEntities(context.Background(), hostClusterID, entityType).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostclusterApiAPI.HostclusterApiListHostClusterEntities``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostclusterApiListHostClusterEntities`: ListEntitiesResult
	fmt.Fprintf(os.Stdout, "Response from `HostclusterApiAPI.HostclusterApiListHostClusterEntities`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**hostClusterID** | **string** | ID of the host cluster whose entities are to be listed | 
**entityType** | **string** | Type of entities to list (e.g., NAMESPACE, SERVICE, POD, etc.) | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostclusterApiListHostClusterEntitiesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**ListEntitiesResult**](ListEntitiesResult.md)

### Authorization

[api_key_header_Authorization](../README.md#api_key_header_Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/vnd.goa.error

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostclusterApiListHostClusters

> ListHostClustersResult HostclusterApiListHostClusters(ctx).AccountConfigId(accountConfigId).RegionId(regionId).IncludeProvisionerClusters(includeProvisionerClusters).CustomerEmail(customerEmail).ExcludeAmenities(excludeAmenities).Execute()

ListHostClusters hostcluster-api

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/omnistrate-oss/omnistrate-sdk-go/fleet"
)

func main() {
	accountConfigId := "ac-12345678" // string | The account config ID of the host cluster (optional)
	regionId := "region-12345678" // string | The region ID of the host cluster (optional)
	includeProvisionerClusters := true // bool | Whether to include provisioner clusters in the response; defaults to false (optional)
	customerEmail := "admin@example.com" // string | The email of the customer to filter host clusters by (optional)
	excludeAmenities := false // bool | Whether to exclude amenities from the response; defaults to false (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostclusterApiAPI.HostclusterApiListHostClusters(context.Background()).AccountConfigId(accountConfigId).RegionId(regionId).IncludeProvisionerClusters(includeProvisionerClusters).CustomerEmail(customerEmail).ExcludeAmenities(excludeAmenities).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostclusterApiAPI.HostclusterApiListHostClusters``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostclusterApiListHostClusters`: ListHostClustersResult
	fmt.Fprintf(os.Stdout, "Response from `HostclusterApiAPI.HostclusterApiListHostClusters`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiHostclusterApiListHostClustersRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **accountConfigId** | **string** | The account config ID of the host cluster | 
 **regionId** | **string** | The region ID of the host cluster | 
 **includeProvisionerClusters** | **bool** | Whether to include provisioner clusters in the response; defaults to false | 
 **customerEmail** | **string** | The email of the customer to filter host clusters by | 
 **excludeAmenities** | **bool** | Whether to exclude amenities from the response; defaults to false | 

### Return type

[**ListHostClustersResult**](ListHostClustersResult.md)

### Authorization

[api_key_header_Authorization](../README.md#api_key_header_Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/vnd.goa.error

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostclusterApiRestartHostClusterDeployment

> HostclusterApiRestartHostClusterDeployment(ctx, id).Execute()

RestartHostClusterDeployment hostcluster-api

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/omnistrate-oss/omnistrate-sdk-go/fleet"
)

func main() {
	id := "hc-12345678" // string | ID of the host cluster where the deployment is located

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.HostclusterApiAPI.HostclusterApiRestartHostClusterDeployment(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostclusterApiAPI.HostclusterApiRestartHostClusterDeployment``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | ID of the host cluster where the deployment is located | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostclusterApiRestartHostClusterDeploymentRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[api_key_header_Authorization](../README.md#api_key_header_Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/vnd.goa.error

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostclusterApiSetNodePoolProperty

> HostclusterApiSetNodePoolProperty(ctx, hostClusterID, nodePoolName).SetNodePoolPropertyRequest2(setNodePoolPropertyRequest2).Execute()

SetNodePoolProperty hostcluster-api



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/omnistrate-oss/omnistrate-sdk-go/fleet"
)

func main() {
	hostClusterID := "hc-12345abcd" // string | ID of the host cluster to which the entity belongs
	nodePoolName := "nodepool-1" // string | Unique identifier of the node pool to update
	setNodePoolPropertyRequest2 := *openapiclient.NewSetNodePoolPropertyRequest2(int64(10)) // SetNodePoolPropertyRequest2 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.HostclusterApiAPI.HostclusterApiSetNodePoolProperty(context.Background(), hostClusterID, nodePoolName).SetNodePoolPropertyRequest2(setNodePoolPropertyRequest2).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostclusterApiAPI.HostclusterApiSetNodePoolProperty``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**hostClusterID** | **string** | ID of the host cluster to which the entity belongs | 
**nodePoolName** | **string** | Unique identifier of the node pool to update | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostclusterApiSetNodePoolPropertyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **setNodePoolPropertyRequest2** | [**SetNodePoolPropertyRequest2**](SetNodePoolPropertyRequest2.md) |  | 

### Return type

 (empty response body)

### Authorization

[api_key_header_Authorization](../README.md#api_key_header_Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/vnd.goa.error

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostclusterApiTerminateDeploymentCellWorkflow

> DeploymentCellWorkflow HostclusterApiTerminateDeploymentCellWorkflow(ctx, hostClusterID, workflowID).Execute()

TerminateDeploymentCellWorkflow hostcluster-api



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/omnistrate-oss/omnistrate-sdk-go/fleet"
)

func main() {
	hostClusterID := "hc-abcdefgh" // string | ID of the Host Cluster
	workflowID := "redeploy-hc-abcdefgh" // string | ID of the Deployment Cell Workflow

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostclusterApiAPI.HostclusterApiTerminateDeploymentCellWorkflow(context.Background(), hostClusterID, workflowID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostclusterApiAPI.HostclusterApiTerminateDeploymentCellWorkflow``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostclusterApiTerminateDeploymentCellWorkflow`: DeploymentCellWorkflow
	fmt.Fprintf(os.Stdout, "Response from `HostclusterApiAPI.HostclusterApiTerminateDeploymentCellWorkflow`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**hostClusterID** | **string** | ID of the Host Cluster | 
**workflowID** | **string** | ID of the Deployment Cell Workflow | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostclusterApiTerminateDeploymentCellWorkflowRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**DeploymentCellWorkflow**](DeploymentCellWorkflow.md)

### Authorization

[api_key_header_Authorization](../README.md#api_key_header_Authorization)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/vnd.goa.error

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostclusterApiUpdateDeploymentCellWorkflow

> DeploymentCellWorkflow HostclusterApiUpdateDeploymentCellWorkflow(ctx, hostClusterID, workflowID).UpdateDeploymentCellWorkflowRequest2(updateDeploymentCellWorkflowRequest2).Execute()

UpdateDeploymentCellWorkflow hostcluster-api



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/omnistrate-oss/omnistrate-sdk-go/fleet"
)

func main() {
	hostClusterID := "hc-abcdefgh" // string | ID of the Host Cluster
	workflowID := "redeploy-hc-abcdefgh" // string | ID of the Deployment Cell Workflow
	updateDeploymentCellWorkflowRequest2 := *openapiclient.NewUpdateDeploymentCellWorkflowRequest2("pause|resume|retry") // UpdateDeploymentCellWorkflowRequest2 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.HostclusterApiAPI.HostclusterApiUpdateDeploymentCellWorkflow(context.Background(), hostClusterID, workflowID).UpdateDeploymentCellWorkflowRequest2(updateDeploymentCellWorkflowRequest2).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostclusterApiAPI.HostclusterApiUpdateDeploymentCellWorkflow``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `HostclusterApiUpdateDeploymentCellWorkflow`: DeploymentCellWorkflow
	fmt.Fprintf(os.Stdout, "Response from `HostclusterApiAPI.HostclusterApiUpdateDeploymentCellWorkflow`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**hostClusterID** | **string** | ID of the Host Cluster | 
**workflowID** | **string** | ID of the Deployment Cell Workflow | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostclusterApiUpdateDeploymentCellWorkflowRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **updateDeploymentCellWorkflowRequest2** | [**UpdateDeploymentCellWorkflowRequest2**](UpdateDeploymentCellWorkflowRequest2.md) |  | 

### Return type

[**DeploymentCellWorkflow**](DeploymentCellWorkflow.md)

### Authorization

[api_key_header_Authorization](../README.md#api_key_header_Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/vnd.goa.error

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## HostclusterApiUpdateHostCluster

> HostclusterApiUpdateHostCluster(ctx, id).UpdateHostClusterRequest2(updateHostClusterRequest2).Execute()

UpdateHostCluster hostcluster-api

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/omnistrate-oss/omnistrate-sdk-go/fleet"
)

func main() {
	id := "hc-12345678" // string | ID of the host cluster to update
	updateHostClusterRequest2 := *openapiclient.NewUpdateHostClusterRequest2() // UpdateHostClusterRequest2 | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.HostclusterApiAPI.HostclusterApiUpdateHostCluster(context.Background(), id).UpdateHostClusterRequest2(updateHostClusterRequest2).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `HostclusterApiAPI.HostclusterApiUpdateHostCluster``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | ID of the host cluster to update | 

### Other Parameters

Other parameters are passed through a pointer to a apiHostclusterApiUpdateHostClusterRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateHostClusterRequest2** | [**UpdateHostClusterRequest2**](UpdateHostClusterRequest2.md) |  | 

### Return type

 (empty response body)

### Authorization

[api_key_header_Authorization](../README.md#api_key_header_Authorization)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/vnd.goa.error

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

