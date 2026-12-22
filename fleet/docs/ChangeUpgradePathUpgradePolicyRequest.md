# ChangeUpgradePathUpgradePolicyRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProductTierId** | **string** | ID of a Product Tier | 
**ServiceId** | **string** | ID of a Service | 
**Token** | **string** | JWT token used to perform authorization | 
**UpgradeFailurePolicy** | Pointer to **string** | What happens to an instance whose upgrade fails. ManualRollForward leaves the instance as the upgrade left it, so it can be fixed by upgrading again. AutoRollback redeploys the instance right away with the source version and the settings it had before the upgrade. Omitted means ManualRollForward. | [optional] 
**UpgradePathId** | **string** | ID of an Upgrade Path | 

## Methods

### NewChangeUpgradePathUpgradePolicyRequest

`func NewChangeUpgradePathUpgradePolicyRequest(productTierId string, serviceId string, token string, upgradePathId string, ) *ChangeUpgradePathUpgradePolicyRequest`

NewChangeUpgradePathUpgradePolicyRequest instantiates a new ChangeUpgradePathUpgradePolicyRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewChangeUpgradePathUpgradePolicyRequestWithDefaults

`func NewChangeUpgradePathUpgradePolicyRequestWithDefaults() *ChangeUpgradePathUpgradePolicyRequest`

NewChangeUpgradePathUpgradePolicyRequestWithDefaults instantiates a new ChangeUpgradePathUpgradePolicyRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProductTierId

`func (o *ChangeUpgradePathUpgradePolicyRequest) GetProductTierId() string`

GetProductTierId returns the ProductTierId field if non-nil, zero value otherwise.

### GetProductTierIdOk

`func (o *ChangeUpgradePathUpgradePolicyRequest) GetProductTierIdOk() (*string, bool)`

GetProductTierIdOk returns a tuple with the ProductTierId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProductTierId

`func (o *ChangeUpgradePathUpgradePolicyRequest) SetProductTierId(v string)`

SetProductTierId sets ProductTierId field to given value.


### GetServiceId

`func (o *ChangeUpgradePathUpgradePolicyRequest) GetServiceId() string`

GetServiceId returns the ServiceId field if non-nil, zero value otherwise.

### GetServiceIdOk

`func (o *ChangeUpgradePathUpgradePolicyRequest) GetServiceIdOk() (*string, bool)`

GetServiceIdOk returns a tuple with the ServiceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceId

`func (o *ChangeUpgradePathUpgradePolicyRequest) SetServiceId(v string)`

SetServiceId sets ServiceId field to given value.


### GetToken

`func (o *ChangeUpgradePathUpgradePolicyRequest) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *ChangeUpgradePathUpgradePolicyRequest) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *ChangeUpgradePathUpgradePolicyRequest) SetToken(v string)`

SetToken sets Token field to given value.


### GetUpgradeFailurePolicy

`func (o *ChangeUpgradePathUpgradePolicyRequest) GetUpgradeFailurePolicy() string`

GetUpgradeFailurePolicy returns the UpgradeFailurePolicy field if non-nil, zero value otherwise.

### GetUpgradeFailurePolicyOk

`func (o *ChangeUpgradePathUpgradePolicyRequest) GetUpgradeFailurePolicyOk() (*string, bool)`

GetUpgradeFailurePolicyOk returns a tuple with the UpgradeFailurePolicy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpgradeFailurePolicy

`func (o *ChangeUpgradePathUpgradePolicyRequest) SetUpgradeFailurePolicy(v string)`

SetUpgradeFailurePolicy sets UpgradeFailurePolicy field to given value.

### HasUpgradeFailurePolicy

`func (o *ChangeUpgradePathUpgradePolicyRequest) HasUpgradeFailurePolicy() bool`

HasUpgradeFailurePolicy returns a boolean if a field has been set.

### GetUpgradePathId

`func (o *ChangeUpgradePathUpgradePolicyRequest) GetUpgradePathId() string`

GetUpgradePathId returns the UpgradePathId field if non-nil, zero value otherwise.

### GetUpgradePathIdOk

`func (o *ChangeUpgradePathUpgradePolicyRequest) GetUpgradePathIdOk() (*string, bool)`

GetUpgradePathIdOk returns a tuple with the UpgradePathId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpgradePathId

`func (o *ChangeUpgradePathUpgradePolicyRequest) SetUpgradePathId(v string)`

SetUpgradePathId sets UpgradePathId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


