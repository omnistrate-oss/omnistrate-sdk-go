# ManagedArtifactManualCopyPlan

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Artifacts** | Pointer to [**[]ManagedArtifactManualCopyArtifact**](ManagedArtifactManualCopyArtifact.md) |  | [optional] 
**DestinationRegion** | Pointer to **string** |  | [optional] 
**DestinationRegistry** | Pointer to **string** |  | [optional] 
**DestinationRepositoryPrefix** | Pointer to **string** |  | [optional] 

## Methods

### NewManagedArtifactManualCopyPlan

`func NewManagedArtifactManualCopyPlan() *ManagedArtifactManualCopyPlan`

NewManagedArtifactManualCopyPlan instantiates a new ManagedArtifactManualCopyPlan object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewManagedArtifactManualCopyPlanWithDefaults

`func NewManagedArtifactManualCopyPlanWithDefaults() *ManagedArtifactManualCopyPlan`

NewManagedArtifactManualCopyPlanWithDefaults instantiates a new ManagedArtifactManualCopyPlan object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetArtifacts

`func (o *ManagedArtifactManualCopyPlan) GetArtifacts() []ManagedArtifactManualCopyArtifact`

GetArtifacts returns the Artifacts field if non-nil, zero value otherwise.

### GetArtifactsOk

`func (o *ManagedArtifactManualCopyPlan) GetArtifactsOk() (*[]ManagedArtifactManualCopyArtifact, bool)`

GetArtifactsOk returns a tuple with the Artifacts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArtifacts

`func (o *ManagedArtifactManualCopyPlan) SetArtifacts(v []ManagedArtifactManualCopyArtifact)`

SetArtifacts sets Artifacts field to given value.

### HasArtifacts

`func (o *ManagedArtifactManualCopyPlan) HasArtifacts() bool`

HasArtifacts returns a boolean if a field has been set.

### GetDestinationRegion

`func (o *ManagedArtifactManualCopyPlan) GetDestinationRegion() string`

GetDestinationRegion returns the DestinationRegion field if non-nil, zero value otherwise.

### GetDestinationRegionOk

`func (o *ManagedArtifactManualCopyPlan) GetDestinationRegionOk() (*string, bool)`

GetDestinationRegionOk returns a tuple with the DestinationRegion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationRegion

`func (o *ManagedArtifactManualCopyPlan) SetDestinationRegion(v string)`

SetDestinationRegion sets DestinationRegion field to given value.

### HasDestinationRegion

`func (o *ManagedArtifactManualCopyPlan) HasDestinationRegion() bool`

HasDestinationRegion returns a boolean if a field has been set.

### GetDestinationRegistry

`func (o *ManagedArtifactManualCopyPlan) GetDestinationRegistry() string`

GetDestinationRegistry returns the DestinationRegistry field if non-nil, zero value otherwise.

### GetDestinationRegistryOk

`func (o *ManagedArtifactManualCopyPlan) GetDestinationRegistryOk() (*string, bool)`

GetDestinationRegistryOk returns a tuple with the DestinationRegistry field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationRegistry

`func (o *ManagedArtifactManualCopyPlan) SetDestinationRegistry(v string)`

SetDestinationRegistry sets DestinationRegistry field to given value.

### HasDestinationRegistry

`func (o *ManagedArtifactManualCopyPlan) HasDestinationRegistry() bool`

HasDestinationRegistry returns a boolean if a field has been set.

### GetDestinationRepositoryPrefix

`func (o *ManagedArtifactManualCopyPlan) GetDestinationRepositoryPrefix() string`

GetDestinationRepositoryPrefix returns the DestinationRepositoryPrefix field if non-nil, zero value otherwise.

### GetDestinationRepositoryPrefixOk

`func (o *ManagedArtifactManualCopyPlan) GetDestinationRepositoryPrefixOk() (*string, bool)`

GetDestinationRepositoryPrefixOk returns a tuple with the DestinationRepositoryPrefix field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationRepositoryPrefix

`func (o *ManagedArtifactManualCopyPlan) SetDestinationRepositoryPrefix(v string)`

SetDestinationRepositoryPrefix sets DestinationRepositoryPrefix field to given value.

### HasDestinationRepositoryPrefix

`func (o *ManagedArtifactManualCopyPlan) HasDestinationRepositoryPrefix() bool`

HasDestinationRepositoryPrefix returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


