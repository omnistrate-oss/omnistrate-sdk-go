# ListHostClustersRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountConfigId** | Pointer to **string** | ID of an Account Config | [optional] 
**CustomerEmail** | Pointer to **string** | Email of the customer to filter host clusters by (optional) | [optional] 
**ExcludeAmenities** | Pointer to **bool** | Exclude amenities from the response. When true, the amenities and pendingAmenities lists are omitted for each host cluster; summary fields such as hasPendingChanges and isInSyncWithOrgTemplate are still returned. Use DescribeHostCluster to fetch amenities for a single host cluster. Defaults to false, which returns amenities. | [optional] 
**IncludeProvisionerClusters** | Pointer to **bool** | Explicitly include provisioner clusters in the response. Provisioner clusters may also be included automatically based on organization feature access. | [optional] 
**RegionId** | Pointer to **string** | ID of a Region | [optional] 
**Token** | **string** | JWT token used to perform authorization | 

## Methods

### NewListHostClustersRequest

`func NewListHostClustersRequest(token string, ) *ListHostClustersRequest`

NewListHostClustersRequest instantiates a new ListHostClustersRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListHostClustersRequestWithDefaults

`func NewListHostClustersRequestWithDefaults() *ListHostClustersRequest`

NewListHostClustersRequestWithDefaults instantiates a new ListHostClustersRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountConfigId

`func (o *ListHostClustersRequest) GetAccountConfigId() string`

GetAccountConfigId returns the AccountConfigId field if non-nil, zero value otherwise.

### GetAccountConfigIdOk

`func (o *ListHostClustersRequest) GetAccountConfigIdOk() (*string, bool)`

GetAccountConfigIdOk returns a tuple with the AccountConfigId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountConfigId

`func (o *ListHostClustersRequest) SetAccountConfigId(v string)`

SetAccountConfigId sets AccountConfigId field to given value.

### HasAccountConfigId

`func (o *ListHostClustersRequest) HasAccountConfigId() bool`

HasAccountConfigId returns a boolean if a field has been set.

### GetCustomerEmail

`func (o *ListHostClustersRequest) GetCustomerEmail() string`

GetCustomerEmail returns the CustomerEmail field if non-nil, zero value otherwise.

### GetCustomerEmailOk

`func (o *ListHostClustersRequest) GetCustomerEmailOk() (*string, bool)`

GetCustomerEmailOk returns a tuple with the CustomerEmail field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomerEmail

`func (o *ListHostClustersRequest) SetCustomerEmail(v string)`

SetCustomerEmail sets CustomerEmail field to given value.

### HasCustomerEmail

`func (o *ListHostClustersRequest) HasCustomerEmail() bool`

HasCustomerEmail returns a boolean if a field has been set.

### GetExcludeAmenities

`func (o *ListHostClustersRequest) GetExcludeAmenities() bool`

GetExcludeAmenities returns the ExcludeAmenities field if non-nil, zero value otherwise.

### GetExcludeAmenitiesOk

`func (o *ListHostClustersRequest) GetExcludeAmenitiesOk() (*bool, bool)`

GetExcludeAmenitiesOk returns a tuple with the ExcludeAmenities field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExcludeAmenities

`func (o *ListHostClustersRequest) SetExcludeAmenities(v bool)`

SetExcludeAmenities sets ExcludeAmenities field to given value.

### HasExcludeAmenities

`func (o *ListHostClustersRequest) HasExcludeAmenities() bool`

HasExcludeAmenities returns a boolean if a field has been set.

### GetIncludeProvisionerClusters

`func (o *ListHostClustersRequest) GetIncludeProvisionerClusters() bool`

GetIncludeProvisionerClusters returns the IncludeProvisionerClusters field if non-nil, zero value otherwise.

### GetIncludeProvisionerClustersOk

`func (o *ListHostClustersRequest) GetIncludeProvisionerClustersOk() (*bool, bool)`

GetIncludeProvisionerClustersOk returns a tuple with the IncludeProvisionerClusters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludeProvisionerClusters

`func (o *ListHostClustersRequest) SetIncludeProvisionerClusters(v bool)`

SetIncludeProvisionerClusters sets IncludeProvisionerClusters field to given value.

### HasIncludeProvisionerClusters

`func (o *ListHostClustersRequest) HasIncludeProvisionerClusters() bool`

HasIncludeProvisionerClusters returns a boolean if a field has been set.

### GetRegionId

`func (o *ListHostClustersRequest) GetRegionId() string`

GetRegionId returns the RegionId field if non-nil, zero value otherwise.

### GetRegionIdOk

`func (o *ListHostClustersRequest) GetRegionIdOk() (*string, bool)`

GetRegionIdOk returns a tuple with the RegionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegionId

`func (o *ListHostClustersRequest) SetRegionId(v string)`

SetRegionId sets RegionId field to given value.

### HasRegionId

`func (o *ListHostClustersRequest) HasRegionId() bool`

HasRegionId returns a boolean if a field has been set.

### GetToken

`func (o *ListHostClustersRequest) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *ListHostClustersRequest) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *ListHostClustersRequest) SetToken(v string)`

SetToken sets Token field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


