# DeleteServiceProviderControlPlaneAPIRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ControlPlaneApiId** | **string** |  | 
**Token** | **string** | JWT token used to perform authorization | 

## Methods

### NewDeleteServiceProviderControlPlaneAPIRequest

`func NewDeleteServiceProviderControlPlaneAPIRequest(controlPlaneApiId string, token string, ) *DeleteServiceProviderControlPlaneAPIRequest`

NewDeleteServiceProviderControlPlaneAPIRequest instantiates a new DeleteServiceProviderControlPlaneAPIRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDeleteServiceProviderControlPlaneAPIRequestWithDefaults

`func NewDeleteServiceProviderControlPlaneAPIRequestWithDefaults() *DeleteServiceProviderControlPlaneAPIRequest`

NewDeleteServiceProviderControlPlaneAPIRequestWithDefaults instantiates a new DeleteServiceProviderControlPlaneAPIRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetControlPlaneApiId

`func (o *DeleteServiceProviderControlPlaneAPIRequest) GetControlPlaneApiId() string`

GetControlPlaneApiId returns the ControlPlaneApiId field if non-nil, zero value otherwise.

### GetControlPlaneApiIdOk

`func (o *DeleteServiceProviderControlPlaneAPIRequest) GetControlPlaneApiIdOk() (*string, bool)`

GetControlPlaneApiIdOk returns a tuple with the ControlPlaneApiId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetControlPlaneApiId

`func (o *DeleteServiceProviderControlPlaneAPIRequest) SetControlPlaneApiId(v string)`

SetControlPlaneApiId sets ControlPlaneApiId field to given value.


### GetToken

`func (o *DeleteServiceProviderControlPlaneAPIRequest) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *DeleteServiceProviderControlPlaneAPIRequest) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *DeleteServiceProviderControlPlaneAPIRequest) SetToken(v string)`

SetToken sets Token field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


