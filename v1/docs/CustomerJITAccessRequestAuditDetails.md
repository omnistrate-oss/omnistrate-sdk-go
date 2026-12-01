# CustomerJITAccessRequestAuditDetails

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ActualAccessDurationSeconds** | Pointer to **int64** | How long access remained active before revocation, in seconds | [optional] 
**ApprovalMethod** | Pointer to **string** | The approval method, Automatic or Manual | [optional] 
**ClusterName** | Pointer to **string** | The customer-visible Kubernetes cluster name | [optional] 
**ExpiresAt** | Pointer to **string** | The scheduled access expiration time | [optional] 
**GrantStartedAt** | Pointer to **string** | When access started | [optional] 
**GrantedDurationSeconds** | Pointer to **int64** | The granted access duration in seconds | [optional] 
**Reason** | Pointer to **string** | The reason supplied for the access request | [optional] 
**RequestedRole** | Pointer to **string** | The requested Kubernetes access role | [optional] 

## Methods

### NewCustomerJITAccessRequestAuditDetails

`func NewCustomerJITAccessRequestAuditDetails() *CustomerJITAccessRequestAuditDetails`

NewCustomerJITAccessRequestAuditDetails instantiates a new CustomerJITAccessRequestAuditDetails object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCustomerJITAccessRequestAuditDetailsWithDefaults

`func NewCustomerJITAccessRequestAuditDetailsWithDefaults() *CustomerJITAccessRequestAuditDetails`

NewCustomerJITAccessRequestAuditDetailsWithDefaults instantiates a new CustomerJITAccessRequestAuditDetails object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetActualAccessDurationSeconds

`func (o *CustomerJITAccessRequestAuditDetails) GetActualAccessDurationSeconds() int64`

GetActualAccessDurationSeconds returns the ActualAccessDurationSeconds field if non-nil, zero value otherwise.

### GetActualAccessDurationSecondsOk

`func (o *CustomerJITAccessRequestAuditDetails) GetActualAccessDurationSecondsOk() (*int64, bool)`

GetActualAccessDurationSecondsOk returns a tuple with the ActualAccessDurationSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActualAccessDurationSeconds

`func (o *CustomerJITAccessRequestAuditDetails) SetActualAccessDurationSeconds(v int64)`

SetActualAccessDurationSeconds sets ActualAccessDurationSeconds field to given value.

### HasActualAccessDurationSeconds

`func (o *CustomerJITAccessRequestAuditDetails) HasActualAccessDurationSeconds() bool`

HasActualAccessDurationSeconds returns a boolean if a field has been set.

### GetApprovalMethod

`func (o *CustomerJITAccessRequestAuditDetails) GetApprovalMethod() string`

GetApprovalMethod returns the ApprovalMethod field if non-nil, zero value otherwise.

### GetApprovalMethodOk

`func (o *CustomerJITAccessRequestAuditDetails) GetApprovalMethodOk() (*string, bool)`

GetApprovalMethodOk returns a tuple with the ApprovalMethod field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApprovalMethod

`func (o *CustomerJITAccessRequestAuditDetails) SetApprovalMethod(v string)`

SetApprovalMethod sets ApprovalMethod field to given value.

### HasApprovalMethod

`func (o *CustomerJITAccessRequestAuditDetails) HasApprovalMethod() bool`

HasApprovalMethod returns a boolean if a field has been set.

### GetClusterName

`func (o *CustomerJITAccessRequestAuditDetails) GetClusterName() string`

GetClusterName returns the ClusterName field if non-nil, zero value otherwise.

### GetClusterNameOk

`func (o *CustomerJITAccessRequestAuditDetails) GetClusterNameOk() (*string, bool)`

GetClusterNameOk returns a tuple with the ClusterName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClusterName

`func (o *CustomerJITAccessRequestAuditDetails) SetClusterName(v string)`

SetClusterName sets ClusterName field to given value.

### HasClusterName

`func (o *CustomerJITAccessRequestAuditDetails) HasClusterName() bool`

HasClusterName returns a boolean if a field has been set.

### GetExpiresAt

`func (o *CustomerJITAccessRequestAuditDetails) GetExpiresAt() string`

GetExpiresAt returns the ExpiresAt field if non-nil, zero value otherwise.

### GetExpiresAtOk

`func (o *CustomerJITAccessRequestAuditDetails) GetExpiresAtOk() (*string, bool)`

GetExpiresAtOk returns a tuple with the ExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresAt

`func (o *CustomerJITAccessRequestAuditDetails) SetExpiresAt(v string)`

SetExpiresAt sets ExpiresAt field to given value.

### HasExpiresAt

`func (o *CustomerJITAccessRequestAuditDetails) HasExpiresAt() bool`

HasExpiresAt returns a boolean if a field has been set.

### GetGrantStartedAt

`func (o *CustomerJITAccessRequestAuditDetails) GetGrantStartedAt() string`

GetGrantStartedAt returns the GrantStartedAt field if non-nil, zero value otherwise.

### GetGrantStartedAtOk

`func (o *CustomerJITAccessRequestAuditDetails) GetGrantStartedAtOk() (*string, bool)`

GetGrantStartedAtOk returns a tuple with the GrantStartedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGrantStartedAt

`func (o *CustomerJITAccessRequestAuditDetails) SetGrantStartedAt(v string)`

SetGrantStartedAt sets GrantStartedAt field to given value.

### HasGrantStartedAt

`func (o *CustomerJITAccessRequestAuditDetails) HasGrantStartedAt() bool`

HasGrantStartedAt returns a boolean if a field has been set.

### GetGrantedDurationSeconds

`func (o *CustomerJITAccessRequestAuditDetails) GetGrantedDurationSeconds() int64`

GetGrantedDurationSeconds returns the GrantedDurationSeconds field if non-nil, zero value otherwise.

### GetGrantedDurationSecondsOk

`func (o *CustomerJITAccessRequestAuditDetails) GetGrantedDurationSecondsOk() (*int64, bool)`

GetGrantedDurationSecondsOk returns a tuple with the GrantedDurationSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGrantedDurationSeconds

`func (o *CustomerJITAccessRequestAuditDetails) SetGrantedDurationSeconds(v int64)`

SetGrantedDurationSeconds sets GrantedDurationSeconds field to given value.

### HasGrantedDurationSeconds

`func (o *CustomerJITAccessRequestAuditDetails) HasGrantedDurationSeconds() bool`

HasGrantedDurationSeconds returns a boolean if a field has been set.

### GetReason

`func (o *CustomerJITAccessRequestAuditDetails) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *CustomerJITAccessRequestAuditDetails) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *CustomerJITAccessRequestAuditDetails) SetReason(v string)`

SetReason sets Reason field to given value.

### HasReason

`func (o *CustomerJITAccessRequestAuditDetails) HasReason() bool`

HasReason returns a boolean if a field has been set.

### GetRequestedRole

`func (o *CustomerJITAccessRequestAuditDetails) GetRequestedRole() string`

GetRequestedRole returns the RequestedRole field if non-nil, zero value otherwise.

### GetRequestedRoleOk

`func (o *CustomerJITAccessRequestAuditDetails) GetRequestedRoleOk() (*string, bool)`

GetRequestedRoleOk returns a tuple with the RequestedRole field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestedRole

`func (o *CustomerJITAccessRequestAuditDetails) SetRequestedRole(v string)`

SetRequestedRole sets RequestedRole field to given value.

### HasRequestedRole

`func (o *CustomerJITAccessRequestAuditDetails) HasRequestedRole() bool`

HasRequestedRole returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


