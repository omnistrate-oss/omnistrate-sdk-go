# ReconcileManagedArtifactSyncRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Private MANUAL, FAILED, SKIPPED, or READY managed artifact sync to copy and verify through one explicit platform-managed attempt. Its provisioner target must be eligible and not pending, and automatic private publication must not be explicitly disabled in the target&#39;s applied account settings, and the target&#39;s Base Amenities template must not request manualSync. A failed MANUAL, FAILED, or SKIPPED attempt restores the previous status, artifact results, and error. READY remains READY throughout and is unchanged on failure. | 
**Token** | **string** | JWT token used to perform authorization | 

## Methods

### NewReconcileManagedArtifactSyncRequest

`func NewReconcileManagedArtifactSyncRequest(id string, token string, ) *ReconcileManagedArtifactSyncRequest`

NewReconcileManagedArtifactSyncRequest instantiates a new ReconcileManagedArtifactSyncRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewReconcileManagedArtifactSyncRequestWithDefaults

`func NewReconcileManagedArtifactSyncRequestWithDefaults() *ReconcileManagedArtifactSyncRequest`

NewReconcileManagedArtifactSyncRequestWithDefaults instantiates a new ReconcileManagedArtifactSyncRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ReconcileManagedArtifactSyncRequest) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ReconcileManagedArtifactSyncRequest) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ReconcileManagedArtifactSyncRequest) SetId(v string)`

SetId sets Id field to given value.


### GetToken

`func (o *ReconcileManagedArtifactSyncRequest) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *ReconcileManagedArtifactSyncRequest) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *ReconcileManagedArtifactSyncRequest) SetToken(v string)`

SetToken sets Token field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


