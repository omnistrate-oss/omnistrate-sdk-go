# CreateServiceProviderControlPlaneAPIRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Hostname** | **string** | The custom hostname for the explicitly requested provider control plane API; the owning service normalizes and validates it. | 
**Token** | **string** | JWT token used to perform authorization | 

## Methods

### NewCreateServiceProviderControlPlaneAPIRequest

`func NewCreateServiceProviderControlPlaneAPIRequest(hostname string, token string, ) *CreateServiceProviderControlPlaneAPIRequest`

NewCreateServiceProviderControlPlaneAPIRequest instantiates a new CreateServiceProviderControlPlaneAPIRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateServiceProviderControlPlaneAPIRequestWithDefaults

`func NewCreateServiceProviderControlPlaneAPIRequestWithDefaults() *CreateServiceProviderControlPlaneAPIRequest`

NewCreateServiceProviderControlPlaneAPIRequestWithDefaults instantiates a new CreateServiceProviderControlPlaneAPIRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetHostname

`func (o *CreateServiceProviderControlPlaneAPIRequest) GetHostname() string`

GetHostname returns the Hostname field if non-nil, zero value otherwise.

### GetHostnameOk

`func (o *CreateServiceProviderControlPlaneAPIRequest) GetHostnameOk() (*string, bool)`

GetHostnameOk returns a tuple with the Hostname field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHostname

`func (o *CreateServiceProviderControlPlaneAPIRequest) SetHostname(v string)`

SetHostname sets Hostname field to given value.


### GetToken

`func (o *CreateServiceProviderControlPlaneAPIRequest) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *CreateServiceProviderControlPlaneAPIRequest) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *CreateServiceProviderControlPlaneAPIRequest) SetToken(v string)`

SetToken sets Token field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


