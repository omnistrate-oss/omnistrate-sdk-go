# ControlPlaneAPIOperation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CompletedAt** | Pointer to **time.Time** |  | [optional] 
**ControlPlaneApiId** | Pointer to **string** |  | [optional] 
**CreatedAt** | Pointer to **time.Time** |  | [optional] 
**Id** | Pointer to **string** |  | [optional] 
**Message** | Pointer to **string** | Sanitized message about the operation; excludes credentials and secret contents. messageLevel says whether it is information or an error. | [optional] 
**MessageLevel** | Pointer to **string** | INFO: what a running operation is waiting for; nothing needs fixing yet. WARNING: something may need the provider&#39;s attention, but the operation keeps waiting. ERROR: something the provider must fix, or why the operation failed. Unknown future values must be preserved. | [optional] 
**Status** | Pointer to **string** | Current operation step or final result. There is no separate phase field. COMPLETED and FAILED are final; a cancelled operation, such as a CREATE superseded by DELETE, reports FAILED with an ERROR message. RUNNING is reported before the first step is recorded. CREATE steps, in order: WAITING_FOR_OWNERSHIP, WAITING_FOR_PLACEMENT (WAITING_FOR_ACCOUNT while the provider has no AWS account that can host a control plane cluster), WAITING_FOR_HOST, DEPLOYING_RUNTIME, WAITING_FOR_DNS, WAITING_FOR_CERTIFICATE, ENDPOINT_READY. DELETE steps, in order: DELETING_RUNTIME, REVOKING_PROVIDER_KEY. UPGRADE reports the step of the underlying host-cluster workflow. Unknown future values must be preserved and must not be interpreted as success. | [optional] 
**Type** | Pointer to **string** | The managed operation type. CREATE tracks explicitly requested deployment with its custom domain, DELETE removes the complete control plane API, and UPGRADE tracks a Bootstrap-managed runtime upgrade. Known types include CREATE, DELETE and UPGRADE. | [optional] 
**UpdatedAt** | Pointer to **time.Time** |  | [optional] 
**Version** | Pointer to **int64** |  | [optional] 

## Methods

### NewControlPlaneAPIOperation

`func NewControlPlaneAPIOperation() *ControlPlaneAPIOperation`

NewControlPlaneAPIOperation instantiates a new ControlPlaneAPIOperation object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewControlPlaneAPIOperationWithDefaults

`func NewControlPlaneAPIOperationWithDefaults() *ControlPlaneAPIOperation`

NewControlPlaneAPIOperationWithDefaults instantiates a new ControlPlaneAPIOperation object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCompletedAt

`func (o *ControlPlaneAPIOperation) GetCompletedAt() time.Time`

GetCompletedAt returns the CompletedAt field if non-nil, zero value otherwise.

### GetCompletedAtOk

`func (o *ControlPlaneAPIOperation) GetCompletedAtOk() (*time.Time, bool)`

GetCompletedAtOk returns a tuple with the CompletedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompletedAt

`func (o *ControlPlaneAPIOperation) SetCompletedAt(v time.Time)`

SetCompletedAt sets CompletedAt field to given value.

### HasCompletedAt

`func (o *ControlPlaneAPIOperation) HasCompletedAt() bool`

HasCompletedAt returns a boolean if a field has been set.

### GetControlPlaneApiId

`func (o *ControlPlaneAPIOperation) GetControlPlaneApiId() string`

GetControlPlaneApiId returns the ControlPlaneApiId field if non-nil, zero value otherwise.

### GetControlPlaneApiIdOk

`func (o *ControlPlaneAPIOperation) GetControlPlaneApiIdOk() (*string, bool)`

GetControlPlaneApiIdOk returns a tuple with the ControlPlaneApiId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetControlPlaneApiId

`func (o *ControlPlaneAPIOperation) SetControlPlaneApiId(v string)`

SetControlPlaneApiId sets ControlPlaneApiId field to given value.

### HasControlPlaneApiId

`func (o *ControlPlaneAPIOperation) HasControlPlaneApiId() bool`

HasControlPlaneApiId returns a boolean if a field has been set.

### GetCreatedAt

`func (o *ControlPlaneAPIOperation) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ControlPlaneAPIOperation) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ControlPlaneAPIOperation) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *ControlPlaneAPIOperation) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetId

`func (o *ControlPlaneAPIOperation) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ControlPlaneAPIOperation) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ControlPlaneAPIOperation) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *ControlPlaneAPIOperation) HasId() bool`

HasId returns a boolean if a field has been set.

### GetMessage

`func (o *ControlPlaneAPIOperation) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *ControlPlaneAPIOperation) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *ControlPlaneAPIOperation) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *ControlPlaneAPIOperation) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### GetMessageLevel

`func (o *ControlPlaneAPIOperation) GetMessageLevel() string`

GetMessageLevel returns the MessageLevel field if non-nil, zero value otherwise.

### GetMessageLevelOk

`func (o *ControlPlaneAPIOperation) GetMessageLevelOk() (*string, bool)`

GetMessageLevelOk returns a tuple with the MessageLevel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessageLevel

`func (o *ControlPlaneAPIOperation) SetMessageLevel(v string)`

SetMessageLevel sets MessageLevel field to given value.

### HasMessageLevel

`func (o *ControlPlaneAPIOperation) HasMessageLevel() bool`

HasMessageLevel returns a boolean if a field has been set.

### GetStatus

`func (o *ControlPlaneAPIOperation) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ControlPlaneAPIOperation) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ControlPlaneAPIOperation) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *ControlPlaneAPIOperation) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetType

`func (o *ControlPlaneAPIOperation) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *ControlPlaneAPIOperation) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *ControlPlaneAPIOperation) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *ControlPlaneAPIOperation) HasType() bool`

HasType returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *ControlPlaneAPIOperation) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *ControlPlaneAPIOperation) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *ControlPlaneAPIOperation) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *ControlPlaneAPIOperation) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetVersion

`func (o *ControlPlaneAPIOperation) GetVersion() int64`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *ControlPlaneAPIOperation) GetVersionOk() (*int64, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *ControlPlaneAPIOperation) SetVersion(v int64)`

SetVersion sets Version field to given value.

### HasVersion

`func (o *ControlPlaneAPIOperation) HasVersion() bool`

HasVersion returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


