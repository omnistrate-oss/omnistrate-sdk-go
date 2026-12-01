# ServiceProviderControlPlaneAPI

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CreatedAt** | Pointer to **time.Time** |  | [optional] 
**Hostname** | Pointer to **string** | The provider-wide custom hostname. It does not restrict API access to an environment. | [optional] 
**Id** | Pointer to **string** |  | [optional] 
**LastOperationId** | Pointer to **string** |  | [optional] 
**Placement** | Pointer to [**ControlPlaneAPIPlacement**](ControlPlaneAPIPlacement.md) |  | [optional] 
**Status** | Pointer to **string** | The status of an operation | [optional] 
**TrafficDns** | Pointer to [**ControlPlaneAPITrafficDNS**](ControlPlaneAPITrafficDNS.md) |  | [optional] 
**TxtChallenge** | Pointer to [**ControlPlaneAPITXTChallenge**](ControlPlaneAPITXTChallenge.md) |  | [optional] 
**UpdatedAt** | Pointer to **time.Time** |  | [optional] 
**Version** | Pointer to **int64** | Version used to serialize management changes. | [optional] 

## Methods

### NewServiceProviderControlPlaneAPI

`func NewServiceProviderControlPlaneAPI() *ServiceProviderControlPlaneAPI`

NewServiceProviderControlPlaneAPI instantiates a new ServiceProviderControlPlaneAPI object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewServiceProviderControlPlaneAPIWithDefaults

`func NewServiceProviderControlPlaneAPIWithDefaults() *ServiceProviderControlPlaneAPI`

NewServiceProviderControlPlaneAPIWithDefaults instantiates a new ServiceProviderControlPlaneAPI object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCreatedAt

`func (o *ServiceProviderControlPlaneAPI) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ServiceProviderControlPlaneAPI) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ServiceProviderControlPlaneAPI) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *ServiceProviderControlPlaneAPI) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetHostname

`func (o *ServiceProviderControlPlaneAPI) GetHostname() string`

GetHostname returns the Hostname field if non-nil, zero value otherwise.

### GetHostnameOk

`func (o *ServiceProviderControlPlaneAPI) GetHostnameOk() (*string, bool)`

GetHostnameOk returns a tuple with the Hostname field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHostname

`func (o *ServiceProviderControlPlaneAPI) SetHostname(v string)`

SetHostname sets Hostname field to given value.

### HasHostname

`func (o *ServiceProviderControlPlaneAPI) HasHostname() bool`

HasHostname returns a boolean if a field has been set.

### GetId

`func (o *ServiceProviderControlPlaneAPI) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ServiceProviderControlPlaneAPI) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ServiceProviderControlPlaneAPI) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *ServiceProviderControlPlaneAPI) HasId() bool`

HasId returns a boolean if a field has been set.

### GetLastOperationId

`func (o *ServiceProviderControlPlaneAPI) GetLastOperationId() string`

GetLastOperationId returns the LastOperationId field if non-nil, zero value otherwise.

### GetLastOperationIdOk

`func (o *ServiceProviderControlPlaneAPI) GetLastOperationIdOk() (*string, bool)`

GetLastOperationIdOk returns a tuple with the LastOperationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastOperationId

`func (o *ServiceProviderControlPlaneAPI) SetLastOperationId(v string)`

SetLastOperationId sets LastOperationId field to given value.

### HasLastOperationId

`func (o *ServiceProviderControlPlaneAPI) HasLastOperationId() bool`

HasLastOperationId returns a boolean if a field has been set.

### GetPlacement

`func (o *ServiceProviderControlPlaneAPI) GetPlacement() ControlPlaneAPIPlacement`

GetPlacement returns the Placement field if non-nil, zero value otherwise.

### GetPlacementOk

`func (o *ServiceProviderControlPlaneAPI) GetPlacementOk() (*ControlPlaneAPIPlacement, bool)`

GetPlacementOk returns a tuple with the Placement field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlacement

`func (o *ServiceProviderControlPlaneAPI) SetPlacement(v ControlPlaneAPIPlacement)`

SetPlacement sets Placement field to given value.

### HasPlacement

`func (o *ServiceProviderControlPlaneAPI) HasPlacement() bool`

HasPlacement returns a boolean if a field has been set.

### GetStatus

`func (o *ServiceProviderControlPlaneAPI) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ServiceProviderControlPlaneAPI) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ServiceProviderControlPlaneAPI) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *ServiceProviderControlPlaneAPI) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetTrafficDns

`func (o *ServiceProviderControlPlaneAPI) GetTrafficDns() ControlPlaneAPITrafficDNS`

GetTrafficDns returns the TrafficDns field if non-nil, zero value otherwise.

### GetTrafficDnsOk

`func (o *ServiceProviderControlPlaneAPI) GetTrafficDnsOk() (*ControlPlaneAPITrafficDNS, bool)`

GetTrafficDnsOk returns a tuple with the TrafficDns field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrafficDns

`func (o *ServiceProviderControlPlaneAPI) SetTrafficDns(v ControlPlaneAPITrafficDNS)`

SetTrafficDns sets TrafficDns field to given value.

### HasTrafficDns

`func (o *ServiceProviderControlPlaneAPI) HasTrafficDns() bool`

HasTrafficDns returns a boolean if a field has been set.

### GetTxtChallenge

`func (o *ServiceProviderControlPlaneAPI) GetTxtChallenge() ControlPlaneAPITXTChallenge`

GetTxtChallenge returns the TxtChallenge field if non-nil, zero value otherwise.

### GetTxtChallengeOk

`func (o *ServiceProviderControlPlaneAPI) GetTxtChallengeOk() (*ControlPlaneAPITXTChallenge, bool)`

GetTxtChallengeOk returns a tuple with the TxtChallenge field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTxtChallenge

`func (o *ServiceProviderControlPlaneAPI) SetTxtChallenge(v ControlPlaneAPITXTChallenge)`

SetTxtChallenge sets TxtChallenge field to given value.

### HasTxtChallenge

`func (o *ServiceProviderControlPlaneAPI) HasTxtChallenge() bool`

HasTxtChallenge returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *ServiceProviderControlPlaneAPI) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *ServiceProviderControlPlaneAPI) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *ServiceProviderControlPlaneAPI) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *ServiceProviderControlPlaneAPI) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetVersion

`func (o *ServiceProviderControlPlaneAPI) GetVersion() int64`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *ServiceProviderControlPlaneAPI) GetVersionOk() (*int64, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *ServiceProviderControlPlaneAPI) SetVersion(v int64)`

SetVersion sets Version field to given value.

### HasVersion

`func (o *ServiceProviderControlPlaneAPI) HasVersion() bool`

HasVersion returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


