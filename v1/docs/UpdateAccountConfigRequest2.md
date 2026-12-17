# UpdateAccountConfigRequest2

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountRole** | Pointer to **string** | The updated workloads this account may host. CONTROL_PLANE and CONTROL_PLANE_AND_DATA_PLANE are accepted only for non-BYOC AWS, GCP, and Azure accounts. BYOC/BYOA accounts and accounts for all other cloud providers accept DATA_PLANE only. Omission preserves the current value. | [optional] 
**CustomTags** | Pointer to [**[]CustomTag**](CustomTag.md) | Full replacement set of custom tags for the account configuration | [optional] 
**Description** | Pointer to **string** | The updated description for the account | [optional] 
**Name** | Pointer to **string** | The updated name of the account | [optional] 
**NebiusBindings** | Pointer to [**[]NebiusAccountBindingInput**](NebiusAccountBindingInput.md) | Full replacement set of Nebius project/service-account bindings for an existing tenant-scoped Nebius account configuration | [optional] 
**Settings** | Pointer to [**AccountConfigSettings**](AccountConfigSettings.md) |  | [optional] 

## Methods

### NewUpdateAccountConfigRequest2

`func NewUpdateAccountConfigRequest2() *UpdateAccountConfigRequest2`

NewUpdateAccountConfigRequest2 instantiates a new UpdateAccountConfigRequest2 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateAccountConfigRequest2WithDefaults

`func NewUpdateAccountConfigRequest2WithDefaults() *UpdateAccountConfigRequest2`

NewUpdateAccountConfigRequest2WithDefaults instantiates a new UpdateAccountConfigRequest2 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountRole

`func (o *UpdateAccountConfigRequest2) GetAccountRole() string`

GetAccountRole returns the AccountRole field if non-nil, zero value otherwise.

### GetAccountRoleOk

`func (o *UpdateAccountConfigRequest2) GetAccountRoleOk() (*string, bool)`

GetAccountRoleOk returns a tuple with the AccountRole field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountRole

`func (o *UpdateAccountConfigRequest2) SetAccountRole(v string)`

SetAccountRole sets AccountRole field to given value.

### HasAccountRole

`func (o *UpdateAccountConfigRequest2) HasAccountRole() bool`

HasAccountRole returns a boolean if a field has been set.

### GetCustomTags

`func (o *UpdateAccountConfigRequest2) GetCustomTags() []CustomTag`

GetCustomTags returns the CustomTags field if non-nil, zero value otherwise.

### GetCustomTagsOk

`func (o *UpdateAccountConfigRequest2) GetCustomTagsOk() (*[]CustomTag, bool)`

GetCustomTagsOk returns a tuple with the CustomTags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomTags

`func (o *UpdateAccountConfigRequest2) SetCustomTags(v []CustomTag)`

SetCustomTags sets CustomTags field to given value.

### HasCustomTags

`func (o *UpdateAccountConfigRequest2) HasCustomTags() bool`

HasCustomTags returns a boolean if a field has been set.

### GetDescription

`func (o *UpdateAccountConfigRequest2) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *UpdateAccountConfigRequest2) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *UpdateAccountConfigRequest2) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *UpdateAccountConfigRequest2) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetName

`func (o *UpdateAccountConfigRequest2) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *UpdateAccountConfigRequest2) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *UpdateAccountConfigRequest2) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *UpdateAccountConfigRequest2) HasName() bool`

HasName returns a boolean if a field has been set.

### GetNebiusBindings

`func (o *UpdateAccountConfigRequest2) GetNebiusBindings() []NebiusAccountBindingInput`

GetNebiusBindings returns the NebiusBindings field if non-nil, zero value otherwise.

### GetNebiusBindingsOk

`func (o *UpdateAccountConfigRequest2) GetNebiusBindingsOk() (*[]NebiusAccountBindingInput, bool)`

GetNebiusBindingsOk returns a tuple with the NebiusBindings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNebiusBindings

`func (o *UpdateAccountConfigRequest2) SetNebiusBindings(v []NebiusAccountBindingInput)`

SetNebiusBindings sets NebiusBindings field to given value.

### HasNebiusBindings

`func (o *UpdateAccountConfigRequest2) HasNebiusBindings() bool`

HasNebiusBindings returns a boolean if a field has been set.

### GetSettings

`func (o *UpdateAccountConfigRequest2) GetSettings() AccountConfigSettings`

GetSettings returns the Settings field if non-nil, zero value otherwise.

### GetSettingsOk

`func (o *UpdateAccountConfigRequest2) GetSettingsOk() (*AccountConfigSettings, bool)`

GetSettingsOk returns a tuple with the Settings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSettings

`func (o *UpdateAccountConfigRequest2) SetSettings(v AccountConfigSettings)`

SetSettings sets Settings field to given value.

### HasSettings

`func (o *UpdateAccountConfigRequest2) HasSettings() bool`

HasSettings returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


