# ManagedArtifactTargetStatusSummary

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DeprecatedTargetCount** | Pointer to **int64** | Number of targets on which the release is deprecated: its artifacts were removed from the target&#39;s private registry. It must be synchronized again before it can be used. | [optional] 
**FailedTargetCount** | **int64** |  | 
**InProgressTargetCount** | **int64** |  | 
**ManualTargetCount** | Pointer to **int64** | Number of targets waiting for customer-managed artifact copy. | [optional] 
**PendingTargetCount** | **int64** |  | 
**ReadyTargetCount** | **int64** |  | 
**SkippedTargetCount** | **int64** |  | 
**TotalTargetCount** | **int64** |  | 

## Methods

### NewManagedArtifactTargetStatusSummary

`func NewManagedArtifactTargetStatusSummary(failedTargetCount int64, inProgressTargetCount int64, pendingTargetCount int64, readyTargetCount int64, skippedTargetCount int64, totalTargetCount int64, ) *ManagedArtifactTargetStatusSummary`

NewManagedArtifactTargetStatusSummary instantiates a new ManagedArtifactTargetStatusSummary object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewManagedArtifactTargetStatusSummaryWithDefaults

`func NewManagedArtifactTargetStatusSummaryWithDefaults() *ManagedArtifactTargetStatusSummary`

NewManagedArtifactTargetStatusSummaryWithDefaults instantiates a new ManagedArtifactTargetStatusSummary object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDeprecatedTargetCount

`func (o *ManagedArtifactTargetStatusSummary) GetDeprecatedTargetCount() int64`

GetDeprecatedTargetCount returns the DeprecatedTargetCount field if non-nil, zero value otherwise.

### GetDeprecatedTargetCountOk

`func (o *ManagedArtifactTargetStatusSummary) GetDeprecatedTargetCountOk() (*int64, bool)`

GetDeprecatedTargetCountOk returns a tuple with the DeprecatedTargetCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeprecatedTargetCount

`func (o *ManagedArtifactTargetStatusSummary) SetDeprecatedTargetCount(v int64)`

SetDeprecatedTargetCount sets DeprecatedTargetCount field to given value.

### HasDeprecatedTargetCount

`func (o *ManagedArtifactTargetStatusSummary) HasDeprecatedTargetCount() bool`

HasDeprecatedTargetCount returns a boolean if a field has been set.

### GetFailedTargetCount

`func (o *ManagedArtifactTargetStatusSummary) GetFailedTargetCount() int64`

GetFailedTargetCount returns the FailedTargetCount field if non-nil, zero value otherwise.

### GetFailedTargetCountOk

`func (o *ManagedArtifactTargetStatusSummary) GetFailedTargetCountOk() (*int64, bool)`

GetFailedTargetCountOk returns a tuple with the FailedTargetCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailedTargetCount

`func (o *ManagedArtifactTargetStatusSummary) SetFailedTargetCount(v int64)`

SetFailedTargetCount sets FailedTargetCount field to given value.


### GetInProgressTargetCount

`func (o *ManagedArtifactTargetStatusSummary) GetInProgressTargetCount() int64`

GetInProgressTargetCount returns the InProgressTargetCount field if non-nil, zero value otherwise.

### GetInProgressTargetCountOk

`func (o *ManagedArtifactTargetStatusSummary) GetInProgressTargetCountOk() (*int64, bool)`

GetInProgressTargetCountOk returns a tuple with the InProgressTargetCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInProgressTargetCount

`func (o *ManagedArtifactTargetStatusSummary) SetInProgressTargetCount(v int64)`

SetInProgressTargetCount sets InProgressTargetCount field to given value.


### GetManualTargetCount

`func (o *ManagedArtifactTargetStatusSummary) GetManualTargetCount() int64`

GetManualTargetCount returns the ManualTargetCount field if non-nil, zero value otherwise.

### GetManualTargetCountOk

`func (o *ManagedArtifactTargetStatusSummary) GetManualTargetCountOk() (*int64, bool)`

GetManualTargetCountOk returns a tuple with the ManualTargetCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManualTargetCount

`func (o *ManagedArtifactTargetStatusSummary) SetManualTargetCount(v int64)`

SetManualTargetCount sets ManualTargetCount field to given value.

### HasManualTargetCount

`func (o *ManagedArtifactTargetStatusSummary) HasManualTargetCount() bool`

HasManualTargetCount returns a boolean if a field has been set.

### GetPendingTargetCount

`func (o *ManagedArtifactTargetStatusSummary) GetPendingTargetCount() int64`

GetPendingTargetCount returns the PendingTargetCount field if non-nil, zero value otherwise.

### GetPendingTargetCountOk

`func (o *ManagedArtifactTargetStatusSummary) GetPendingTargetCountOk() (*int64, bool)`

GetPendingTargetCountOk returns a tuple with the PendingTargetCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPendingTargetCount

`func (o *ManagedArtifactTargetStatusSummary) SetPendingTargetCount(v int64)`

SetPendingTargetCount sets PendingTargetCount field to given value.


### GetReadyTargetCount

`func (o *ManagedArtifactTargetStatusSummary) GetReadyTargetCount() int64`

GetReadyTargetCount returns the ReadyTargetCount field if non-nil, zero value otherwise.

### GetReadyTargetCountOk

`func (o *ManagedArtifactTargetStatusSummary) GetReadyTargetCountOk() (*int64, bool)`

GetReadyTargetCountOk returns a tuple with the ReadyTargetCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReadyTargetCount

`func (o *ManagedArtifactTargetStatusSummary) SetReadyTargetCount(v int64)`

SetReadyTargetCount sets ReadyTargetCount field to given value.


### GetSkippedTargetCount

`func (o *ManagedArtifactTargetStatusSummary) GetSkippedTargetCount() int64`

GetSkippedTargetCount returns the SkippedTargetCount field if non-nil, zero value otherwise.

### GetSkippedTargetCountOk

`func (o *ManagedArtifactTargetStatusSummary) GetSkippedTargetCountOk() (*int64, bool)`

GetSkippedTargetCountOk returns a tuple with the SkippedTargetCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSkippedTargetCount

`func (o *ManagedArtifactTargetStatusSummary) SetSkippedTargetCount(v int64)`

SetSkippedTargetCount sets SkippedTargetCount field to given value.


### GetTotalTargetCount

`func (o *ManagedArtifactTargetStatusSummary) GetTotalTargetCount() int64`

GetTotalTargetCount returns the TotalTargetCount field if non-nil, zero value otherwise.

### GetTotalTargetCountOk

`func (o *ManagedArtifactTargetStatusSummary) GetTotalTargetCountOk() (*int64, bool)`

GetTotalTargetCountOk returns a tuple with the TotalTargetCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalTargetCount

`func (o *ManagedArtifactTargetStatusSummary) SetTotalTargetCount(v int64)`

SetTotalTargetCount sets TotalTargetCount field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


