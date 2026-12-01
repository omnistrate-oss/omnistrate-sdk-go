# GetControlPlaneAPIOperationRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ControlPlaneApiId** | **string** |  | 
**OperationId** | **string** |  | 
**Token** | **string** | JWT token used to perform authorization | 

## Methods

### NewGetControlPlaneAPIOperationRequest

`func NewGetControlPlaneAPIOperationRequest(controlPlaneApiId string, operationId string, token string, ) *GetControlPlaneAPIOperationRequest`

NewGetControlPlaneAPIOperationRequest instantiates a new GetControlPlaneAPIOperationRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetControlPlaneAPIOperationRequestWithDefaults

`func NewGetControlPlaneAPIOperationRequestWithDefaults() *GetControlPlaneAPIOperationRequest`

NewGetControlPlaneAPIOperationRequestWithDefaults instantiates a new GetControlPlaneAPIOperationRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetControlPlaneApiId

`func (o *GetControlPlaneAPIOperationRequest) GetControlPlaneApiId() string`

GetControlPlaneApiId returns the ControlPlaneApiId field if non-nil, zero value otherwise.

### GetControlPlaneApiIdOk

`func (o *GetControlPlaneAPIOperationRequest) GetControlPlaneApiIdOk() (*string, bool)`

GetControlPlaneApiIdOk returns a tuple with the ControlPlaneApiId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetControlPlaneApiId

`func (o *GetControlPlaneAPIOperationRequest) SetControlPlaneApiId(v string)`

SetControlPlaneApiId sets ControlPlaneApiId field to given value.


### GetOperationId

`func (o *GetControlPlaneAPIOperationRequest) GetOperationId() string`

GetOperationId returns the OperationId field if non-nil, zero value otherwise.

### GetOperationIdOk

`func (o *GetControlPlaneAPIOperationRequest) GetOperationIdOk() (*string, bool)`

GetOperationIdOk returns a tuple with the OperationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOperationId

`func (o *GetControlPlaneAPIOperationRequest) SetOperationId(v string)`

SetOperationId sets OperationId field to given value.


### GetToken

`func (o *GetControlPlaneAPIOperationRequest) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *GetControlPlaneAPIOperationRequest) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *GetControlPlaneAPIOperationRequest) SetToken(v string)`

SetToken sets Token field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


