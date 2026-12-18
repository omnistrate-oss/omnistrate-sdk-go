# BuildServiceFromComposeSpecResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IsNewServicePlanVersionCreated** | Pointer to **bool** | Indicates if a new service plan version was created | [optional] 
**ProductTierID** | **string** | ID of a Product Tier | 
**ServiceEnvironmentID** | **string** | ID of a Service Environment | 
**ServiceID** | **string** | ID of a Service | 
**UndefinedResources** | Pointer to **map[string]string** | Resources that appear in the service plan but were not defined in the spec. These resources were not processed during the build. | [optional] 
**Warnings** | Pointer to [**[]BuildWarning**](BuildWarning.md) | Problems that the build found and did not fail on. Each one would stop a workflow run. Set strict to fail the build on them. | [optional] 

## Methods

### NewBuildServiceFromComposeSpecResult

`func NewBuildServiceFromComposeSpecResult(productTierID string, serviceEnvironmentID string, serviceID string, ) *BuildServiceFromComposeSpecResult`

NewBuildServiceFromComposeSpecResult instantiates a new BuildServiceFromComposeSpecResult object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBuildServiceFromComposeSpecResultWithDefaults

`func NewBuildServiceFromComposeSpecResultWithDefaults() *BuildServiceFromComposeSpecResult`

NewBuildServiceFromComposeSpecResultWithDefaults instantiates a new BuildServiceFromComposeSpecResult object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetIsNewServicePlanVersionCreated

`func (o *BuildServiceFromComposeSpecResult) GetIsNewServicePlanVersionCreated() bool`

GetIsNewServicePlanVersionCreated returns the IsNewServicePlanVersionCreated field if non-nil, zero value otherwise.

### GetIsNewServicePlanVersionCreatedOk

`func (o *BuildServiceFromComposeSpecResult) GetIsNewServicePlanVersionCreatedOk() (*bool, bool)`

GetIsNewServicePlanVersionCreatedOk returns a tuple with the IsNewServicePlanVersionCreated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsNewServicePlanVersionCreated

`func (o *BuildServiceFromComposeSpecResult) SetIsNewServicePlanVersionCreated(v bool)`

SetIsNewServicePlanVersionCreated sets IsNewServicePlanVersionCreated field to given value.

### HasIsNewServicePlanVersionCreated

`func (o *BuildServiceFromComposeSpecResult) HasIsNewServicePlanVersionCreated() bool`

HasIsNewServicePlanVersionCreated returns a boolean if a field has been set.

### GetProductTierID

`func (o *BuildServiceFromComposeSpecResult) GetProductTierID() string`

GetProductTierID returns the ProductTierID field if non-nil, zero value otherwise.

### GetProductTierIDOk

`func (o *BuildServiceFromComposeSpecResult) GetProductTierIDOk() (*string, bool)`

GetProductTierIDOk returns a tuple with the ProductTierID field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProductTierID

`func (o *BuildServiceFromComposeSpecResult) SetProductTierID(v string)`

SetProductTierID sets ProductTierID field to given value.


### GetServiceEnvironmentID

`func (o *BuildServiceFromComposeSpecResult) GetServiceEnvironmentID() string`

GetServiceEnvironmentID returns the ServiceEnvironmentID field if non-nil, zero value otherwise.

### GetServiceEnvironmentIDOk

`func (o *BuildServiceFromComposeSpecResult) GetServiceEnvironmentIDOk() (*string, bool)`

GetServiceEnvironmentIDOk returns a tuple with the ServiceEnvironmentID field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceEnvironmentID

`func (o *BuildServiceFromComposeSpecResult) SetServiceEnvironmentID(v string)`

SetServiceEnvironmentID sets ServiceEnvironmentID field to given value.


### GetServiceID

`func (o *BuildServiceFromComposeSpecResult) GetServiceID() string`

GetServiceID returns the ServiceID field if non-nil, zero value otherwise.

### GetServiceIDOk

`func (o *BuildServiceFromComposeSpecResult) GetServiceIDOk() (*string, bool)`

GetServiceIDOk returns a tuple with the ServiceID field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceID

`func (o *BuildServiceFromComposeSpecResult) SetServiceID(v string)`

SetServiceID sets ServiceID field to given value.


### GetUndefinedResources

`func (o *BuildServiceFromComposeSpecResult) GetUndefinedResources() map[string]string`

GetUndefinedResources returns the UndefinedResources field if non-nil, zero value otherwise.

### GetUndefinedResourcesOk

`func (o *BuildServiceFromComposeSpecResult) GetUndefinedResourcesOk() (*map[string]string, bool)`

GetUndefinedResourcesOk returns a tuple with the UndefinedResources field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUndefinedResources

`func (o *BuildServiceFromComposeSpecResult) SetUndefinedResources(v map[string]string)`

SetUndefinedResources sets UndefinedResources field to given value.

### HasUndefinedResources

`func (o *BuildServiceFromComposeSpecResult) HasUndefinedResources() bool`

HasUndefinedResources returns a boolean if a field has been set.

### GetWarnings

`func (o *BuildServiceFromComposeSpecResult) GetWarnings() []BuildWarning`

GetWarnings returns the Warnings field if non-nil, zero value otherwise.

### GetWarningsOk

`func (o *BuildServiceFromComposeSpecResult) GetWarningsOk() (*[]BuildWarning, bool)`

GetWarningsOk returns a tuple with the Warnings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarnings

`func (o *BuildServiceFromComposeSpecResult) SetWarnings(v []BuildWarning)`

SetWarnings sets Warnings field to given value.

### HasWarnings

`func (o *BuildServiceFromComposeSpecResult) HasWarnings() bool`

HasWarnings returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


