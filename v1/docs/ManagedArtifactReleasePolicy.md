# ManagedArtifactReleasePolicy

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AutoUpgrade** | **bool** | Whether the template automatically follows the newest managed artifact release READY for the organization. While no release is READY, the template uses the newest published release from public managed artifacts. Defaults to true when no policy has been stored. | 
**CloudProvider** | **string** | Name of the Infra Provider | 
**EffectiveBundleVersion** | Pointer to **string** | Release host clusters restart onto; show this as the template&#39;s release. Read-only: set a pin with preferredBundleVersion in the update request. With a pin, it is the pinned release, whether or not that release is still READY for the organization. Without a pin, with autoUpgrade or with manualSync, it is the newest release READY for the organization and moves to newer releases as they become READY; while no release is READY, it is the newest published release, pulled from Omnistrate&#39;s public managed artifact repositories, and usesPublicArtifacts is true. Omitted only when no release has been published. | [optional] 
**EnvironmentType** | **string** | The type of service environment | 
**ManualSync** | **bool** | Whether private managed artifact syncs for this template&#39;s provisioner targets are MANUAL: the platform does not copy artifacts and the customer populates the destination from the manual copy plan. This is the only setting that makes a sync MANUAL. When false, a sync whose target account disables automatic private artifact publication, or whose copy is denied access, is FAILED. manualSync and autoUpgrade are never both true. With manualSync and no pinned release, the template behaves like any unpinned template: until a release is READY, effectiveBundleVersion is the newest published release, pulled from public managed artifacts, and usesPublicArtifacts is true; after that it is the newest release READY for the organization. A MANUAL sync becomes READY only once the customer copies and verifies it. Defaults to false. | 
**PreferredBundleVersion** | Pointer to **string** | Deprecated: use effectiveBundleVersion, which reports the pinned release of a pinned template. Set only while a release is pinned, and then equal to effectiveBundleVersion; omitted while the template is unpinned. Pins are still set and cleared with preferredBundleVersion and autoUpgrade in the update request. | [optional] 
**UsesPublicArtifacts** | **bool** | True when the template pins no release and no managed artifact release is READY for the organization, so host clusters pull effectiveBundleVersion, the newest published release, from Omnistrate&#39;s public managed artifact repositories until a release becomes READY. With manualSync, a release becomes READY once the customer copies and verifies it. False while a release is pinned. | 

## Methods

### NewManagedArtifactReleasePolicy

`func NewManagedArtifactReleasePolicy(autoUpgrade bool, cloudProvider string, environmentType string, manualSync bool, usesPublicArtifacts bool, ) *ManagedArtifactReleasePolicy`

NewManagedArtifactReleasePolicy instantiates a new ManagedArtifactReleasePolicy object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewManagedArtifactReleasePolicyWithDefaults

`func NewManagedArtifactReleasePolicyWithDefaults() *ManagedArtifactReleasePolicy`

NewManagedArtifactReleasePolicyWithDefaults instantiates a new ManagedArtifactReleasePolicy object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAutoUpgrade

`func (o *ManagedArtifactReleasePolicy) GetAutoUpgrade() bool`

GetAutoUpgrade returns the AutoUpgrade field if non-nil, zero value otherwise.

### GetAutoUpgradeOk

`func (o *ManagedArtifactReleasePolicy) GetAutoUpgradeOk() (*bool, bool)`

GetAutoUpgradeOk returns a tuple with the AutoUpgrade field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoUpgrade

`func (o *ManagedArtifactReleasePolicy) SetAutoUpgrade(v bool)`

SetAutoUpgrade sets AutoUpgrade field to given value.


### GetCloudProvider

`func (o *ManagedArtifactReleasePolicy) GetCloudProvider() string`

GetCloudProvider returns the CloudProvider field if non-nil, zero value otherwise.

### GetCloudProviderOk

`func (o *ManagedArtifactReleasePolicy) GetCloudProviderOk() (*string, bool)`

GetCloudProviderOk returns a tuple with the CloudProvider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCloudProvider

`func (o *ManagedArtifactReleasePolicy) SetCloudProvider(v string)`

SetCloudProvider sets CloudProvider field to given value.


### GetEffectiveBundleVersion

`func (o *ManagedArtifactReleasePolicy) GetEffectiveBundleVersion() string`

GetEffectiveBundleVersion returns the EffectiveBundleVersion field if non-nil, zero value otherwise.

### GetEffectiveBundleVersionOk

`func (o *ManagedArtifactReleasePolicy) GetEffectiveBundleVersionOk() (*string, bool)`

GetEffectiveBundleVersionOk returns a tuple with the EffectiveBundleVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEffectiveBundleVersion

`func (o *ManagedArtifactReleasePolicy) SetEffectiveBundleVersion(v string)`

SetEffectiveBundleVersion sets EffectiveBundleVersion field to given value.

### HasEffectiveBundleVersion

`func (o *ManagedArtifactReleasePolicy) HasEffectiveBundleVersion() bool`

HasEffectiveBundleVersion returns a boolean if a field has been set.

### GetEnvironmentType

`func (o *ManagedArtifactReleasePolicy) GetEnvironmentType() string`

GetEnvironmentType returns the EnvironmentType field if non-nil, zero value otherwise.

### GetEnvironmentTypeOk

`func (o *ManagedArtifactReleasePolicy) GetEnvironmentTypeOk() (*string, bool)`

GetEnvironmentTypeOk returns a tuple with the EnvironmentType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironmentType

`func (o *ManagedArtifactReleasePolicy) SetEnvironmentType(v string)`

SetEnvironmentType sets EnvironmentType field to given value.


### GetManualSync

`func (o *ManagedArtifactReleasePolicy) GetManualSync() bool`

GetManualSync returns the ManualSync field if non-nil, zero value otherwise.

### GetManualSyncOk

`func (o *ManagedArtifactReleasePolicy) GetManualSyncOk() (*bool, bool)`

GetManualSyncOk returns a tuple with the ManualSync field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManualSync

`func (o *ManagedArtifactReleasePolicy) SetManualSync(v bool)`

SetManualSync sets ManualSync field to given value.


### GetPreferredBundleVersion

`func (o *ManagedArtifactReleasePolicy) GetPreferredBundleVersion() string`

GetPreferredBundleVersion returns the PreferredBundleVersion field if non-nil, zero value otherwise.

### GetPreferredBundleVersionOk

`func (o *ManagedArtifactReleasePolicy) GetPreferredBundleVersionOk() (*string, bool)`

GetPreferredBundleVersionOk returns a tuple with the PreferredBundleVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreferredBundleVersion

`func (o *ManagedArtifactReleasePolicy) SetPreferredBundleVersion(v string)`

SetPreferredBundleVersion sets PreferredBundleVersion field to given value.

### HasPreferredBundleVersion

`func (o *ManagedArtifactReleasePolicy) HasPreferredBundleVersion() bool`

HasPreferredBundleVersion returns a boolean if a field has been set.

### GetUsesPublicArtifacts

`func (o *ManagedArtifactReleasePolicy) GetUsesPublicArtifacts() bool`

GetUsesPublicArtifacts returns the UsesPublicArtifacts field if non-nil, zero value otherwise.

### GetUsesPublicArtifactsOk

`func (o *ManagedArtifactReleasePolicy) GetUsesPublicArtifactsOk() (*bool, bool)`

GetUsesPublicArtifactsOk returns a tuple with the UsesPublicArtifacts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsesPublicArtifacts

`func (o *ManagedArtifactReleasePolicy) SetUsesPublicArtifacts(v bool)`

SetUsesPublicArtifacts sets UsesPublicArtifacts field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


