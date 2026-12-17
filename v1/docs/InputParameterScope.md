# InputParameterScope

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Apis** | Pointer to **[]string** | Restricts the input parameter to the listed API surfaces. The only supported value is fleet, which hides the parameter from the consumption API. Omission means available on all APIs. | [optional] 
**CloudProviders** | Pointer to **[]string** | List of cloud providers where the input parameter is applicable | [optional] 

## Methods

### NewInputParameterScope

`func NewInputParameterScope() *InputParameterScope`

NewInputParameterScope instantiates a new InputParameterScope object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInputParameterScopeWithDefaults

`func NewInputParameterScopeWithDefaults() *InputParameterScope`

NewInputParameterScopeWithDefaults instantiates a new InputParameterScope object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetApis

`func (o *InputParameterScope) GetApis() []string`

GetApis returns the Apis field if non-nil, zero value otherwise.

### GetApisOk

`func (o *InputParameterScope) GetApisOk() (*[]string, bool)`

GetApisOk returns a tuple with the Apis field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApis

`func (o *InputParameterScope) SetApis(v []string)`

SetApis sets Apis field to given value.

### HasApis

`func (o *InputParameterScope) HasApis() bool`

HasApis returns a boolean if a field has been set.

### GetCloudProviders

`func (o *InputParameterScope) GetCloudProviders() []string`

GetCloudProviders returns the CloudProviders field if non-nil, zero value otherwise.

### GetCloudProvidersOk

`func (o *InputParameterScope) GetCloudProvidersOk() (*[]string, bool)`

GetCloudProvidersOk returns a tuple with the CloudProviders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCloudProviders

`func (o *InputParameterScope) SetCloudProviders(v []string)`

SetCloudProviders sets CloudProviders field to given value.

### HasCloudProviders

`func (o *InputParameterScope) HasCloudProviders() bool`

HasCloudProviders returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


