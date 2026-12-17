# UpdateAccountConfigRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountRole** | Pointer to **string** | The workloads that an account configuration is permitted to host. CONTROL_PLANE and CONTROL_PLANE_AND_DATA_PLANE are supported only for non-BYOC AWS, GCP, and Azure accounts. BYOC/BYOA accounts and accounts for all other cloud providers support DATA_PLANE only. | [optional] 
**CustomTags** | Pointer to [**[]CustomTag**](CustomTag.md) | Full replacement set of custom tags for the account configuration | [optional] 
**Description** | Pointer to **string** | The updated description for the account | [optional] 
**Id** | **string** | ID of an Account Config | 
**Name** | Pointer to **string** | The updated name of the account | [optional] 
**NebiusBindings** | Pointer to [**[]NebiusAccountBindingInput**](NebiusAccountBindingInput.md) | Full replacement set of Nebius project/service-account bindings for an existing tenant-scoped Nebius account configuration | [optional] 
**Settings** | Pointer to [**AccountConfigSettings**](AccountConfigSettings.md) |  | [optional] 
**Token** | **string** | JWT token used to perform authorization | 

## Methods

### NewUpdateAccountConfigRequest

`func NewUpdateAccountConfigRequest(id string, token string, ) *UpdateAccountConfigRequest`

NewUpdateAccountConfigRequest instantiates a new UpdateAccountConfigRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateAccountConfigRequestWithDefaults

`func NewUpdateAccountConfigRequestWithDefaults() *UpdateAccountConfigRequest`

NewUpdateAccountConfigRequestWithDefaults instantiates a new UpdateAccountConfigRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountRole

`func (o *UpdateAccountConfigRequest) GetAccountRole() string`

GetAccountRole returns the AccountRole field if non-nil, zero value otherwise.

### GetAccountRoleOk

`func (o *UpdateAccountConfigRequest) GetAccountRoleOk() (*string, bool)`

GetAccountRoleOk returns a tuple with the AccountRole field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountRole

`func (o *UpdateAccountConfigRequest) SetAccountRole(v string)`

SetAccountRole sets AccountRole field to given value.

### HasAccountRole

`func (o *UpdateAccountConfigRequest) HasAccountRole() bool`

HasAccountRole returns a boolean if a field has been set.

### GetCustomTags

`func (o *UpdateAccountConfigRequest) GetCustomTags() []CustomTag`

GetCustomTags returns the CustomTags field if non-nil, zero value otherwise.

### GetCustomTagsOk

`func (o *UpdateAccountConfigRequest) GetCustomTagsOk() (*[]CustomTag, bool)`

GetCustomTagsOk returns a tuple with the CustomTags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomTags

`func (o *UpdateAccountConfigRequest) SetCustomTags(v []CustomTag)`

SetCustomTags sets CustomTags field to given value.

### HasCustomTags

`func (o *UpdateAccountConfigRequest) HasCustomTags() bool`

HasCustomTags returns a boolean if a field has been set.

### GetDescription

`func (o *UpdateAccountConfigRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *UpdateAccountConfigRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *UpdateAccountConfigRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *UpdateAccountConfigRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetId

`func (o *UpdateAccountConfigRequest) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *UpdateAccountConfigRequest) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *UpdateAccountConfigRequest) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *UpdateAccountConfigRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *UpdateAccountConfigRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *UpdateAccountConfigRequest) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *UpdateAccountConfigRequest) HasName() bool`

HasName returns a boolean if a field has been set.

### GetNebiusBindings

`func (o *UpdateAccountConfigRequest) GetNebiusBindings() []NebiusAccountBindingInput`

GetNebiusBindings returns the NebiusBindings field if non-nil, zero value otherwise.

### GetNebiusBindingsOk

`func (o *UpdateAccountConfigRequest) GetNebiusBindingsOk() (*[]NebiusAccountBindingInput, bool)`

GetNebiusBindingsOk returns a tuple with the NebiusBindings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNebiusBindings

`func (o *UpdateAccountConfigRequest) SetNebiusBindings(v []NebiusAccountBindingInput)`

SetNebiusBindings sets NebiusBindings field to given value.

### HasNebiusBindings

`func (o *UpdateAccountConfigRequest) HasNebiusBindings() bool`

HasNebiusBindings returns a boolean if a field has been set.

### GetSettings

`func (o *UpdateAccountConfigRequest) GetSettings() AccountConfigSettings`

GetSettings returns the Settings field if non-nil, zero value otherwise.

### GetSettingsOk

`func (o *UpdateAccountConfigRequest) GetSettingsOk() (*AccountConfigSettings, bool)`

GetSettingsOk returns a tuple with the Settings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSettings

`func (o *UpdateAccountConfigRequest) SetSettings(v AccountConfigSettings)`

SetSettings sets Settings field to given value.

### HasSettings

`func (o *UpdateAccountConfigRequest) HasSettings() bool`

HasSettings returns a boolean if a field has been set.

### GetToken

`func (o *UpdateAccountConfigRequest) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *UpdateAccountConfigRequest) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *UpdateAccountConfigRequest) SetToken(v string)`

SetToken sets Token field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


