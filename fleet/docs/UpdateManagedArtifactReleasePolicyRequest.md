# UpdateManagedArtifactReleasePolicyRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AutoUpgrade** | **bool** | Enable automatic adoption of the newest READY release. When true, preferredBundleVersion must be omitted and any stored pin is cleared. Newly published releases are selected once they are READY for the organization. | 
**CloudProvider** | **string** | Name of the Infra Provider | 
**EnvironmentType** | **string** | The type of service environment | 
**ManualSync** | Pointer to **bool** | Make private managed artifact syncs for this template&#39;s provisioner targets MANUAL instead of platform-copied. This is the only setting that makes a sync MANUAL; when false, an account that disables automatic private artifact publication or a denied copy results in FAILED. Omission preserves the stored value, which defaults to false. Requires autoUpgrade false: a request whose resulting manualSync (requested, else stored) is true with autoUpgrade true is rejected as a bad request. With autoUpgrade false and no READY release to pin, manual sync leaves the selection unpinned instead of failing. Applies to syncs claimed or created after the update; existing MANUAL syncs stay MANUAL until reconciled. | [optional] 
**PreferredBundleVersion** | Pointer to **string** | Release to pin the template to. Allowed only with autoUpgrade false; an update with autoUpgrade true must omit it. The release must be published and READY for the organization, otherwise the request fails with invalid_state. When omitted with autoUpgrade false, the stored pin is kept and must still be READY; with no stored pin, the newest READY release is pinned. If no release is READY to pin, the request fails with invalid_state, except with manualSync, which leaves the template unpinned. The response reports the pin as effectiveBundleVersion. | [optional] 
**Token** | **string** | JWT token used to perform authorization | 

## Methods

### NewUpdateManagedArtifactReleasePolicyRequest

`func NewUpdateManagedArtifactReleasePolicyRequest(autoUpgrade bool, cloudProvider string, environmentType string, token string, ) *UpdateManagedArtifactReleasePolicyRequest`

NewUpdateManagedArtifactReleasePolicyRequest instantiates a new UpdateManagedArtifactReleasePolicyRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateManagedArtifactReleasePolicyRequestWithDefaults

`func NewUpdateManagedArtifactReleasePolicyRequestWithDefaults() *UpdateManagedArtifactReleasePolicyRequest`

NewUpdateManagedArtifactReleasePolicyRequestWithDefaults instantiates a new UpdateManagedArtifactReleasePolicyRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAutoUpgrade

`func (o *UpdateManagedArtifactReleasePolicyRequest) GetAutoUpgrade() bool`

GetAutoUpgrade returns the AutoUpgrade field if non-nil, zero value otherwise.

### GetAutoUpgradeOk

`func (o *UpdateManagedArtifactReleasePolicyRequest) GetAutoUpgradeOk() (*bool, bool)`

GetAutoUpgradeOk returns a tuple with the AutoUpgrade field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoUpgrade

`func (o *UpdateManagedArtifactReleasePolicyRequest) SetAutoUpgrade(v bool)`

SetAutoUpgrade sets AutoUpgrade field to given value.


### GetCloudProvider

`func (o *UpdateManagedArtifactReleasePolicyRequest) GetCloudProvider() string`

GetCloudProvider returns the CloudProvider field if non-nil, zero value otherwise.

### GetCloudProviderOk

`func (o *UpdateManagedArtifactReleasePolicyRequest) GetCloudProviderOk() (*string, bool)`

GetCloudProviderOk returns a tuple with the CloudProvider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCloudProvider

`func (o *UpdateManagedArtifactReleasePolicyRequest) SetCloudProvider(v string)`

SetCloudProvider sets CloudProvider field to given value.


### GetEnvironmentType

`func (o *UpdateManagedArtifactReleasePolicyRequest) GetEnvironmentType() string`

GetEnvironmentType returns the EnvironmentType field if non-nil, zero value otherwise.

### GetEnvironmentTypeOk

`func (o *UpdateManagedArtifactReleasePolicyRequest) GetEnvironmentTypeOk() (*string, bool)`

GetEnvironmentTypeOk returns a tuple with the EnvironmentType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironmentType

`func (o *UpdateManagedArtifactReleasePolicyRequest) SetEnvironmentType(v string)`

SetEnvironmentType sets EnvironmentType field to given value.


### GetManualSync

`func (o *UpdateManagedArtifactReleasePolicyRequest) GetManualSync() bool`

GetManualSync returns the ManualSync field if non-nil, zero value otherwise.

### GetManualSyncOk

`func (o *UpdateManagedArtifactReleasePolicyRequest) GetManualSyncOk() (*bool, bool)`

GetManualSyncOk returns a tuple with the ManualSync field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManualSync

`func (o *UpdateManagedArtifactReleasePolicyRequest) SetManualSync(v bool)`

SetManualSync sets ManualSync field to given value.

### HasManualSync

`func (o *UpdateManagedArtifactReleasePolicyRequest) HasManualSync() bool`

HasManualSync returns a boolean if a field has been set.

### GetPreferredBundleVersion

`func (o *UpdateManagedArtifactReleasePolicyRequest) GetPreferredBundleVersion() string`

GetPreferredBundleVersion returns the PreferredBundleVersion field if non-nil, zero value otherwise.

### GetPreferredBundleVersionOk

`func (o *UpdateManagedArtifactReleasePolicyRequest) GetPreferredBundleVersionOk() (*string, bool)`

GetPreferredBundleVersionOk returns a tuple with the PreferredBundleVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreferredBundleVersion

`func (o *UpdateManagedArtifactReleasePolicyRequest) SetPreferredBundleVersion(v string)`

SetPreferredBundleVersion sets PreferredBundleVersion field to given value.

### HasPreferredBundleVersion

`func (o *UpdateManagedArtifactReleasePolicyRequest) HasPreferredBundleVersion() bool`

HasPreferredBundleVersion returns a boolean if a field has been set.

### GetToken

`func (o *UpdateManagedArtifactReleasePolicyRequest) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *UpdateManagedArtifactReleasePolicyRequest) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *UpdateManagedArtifactReleasePolicyRequest) SetToken(v string)`

SetToken sets Token field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


