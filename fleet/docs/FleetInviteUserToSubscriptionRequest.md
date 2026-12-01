# FleetInviteUserToSubscriptionRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Email** | **string** | The email address of the user to invite. | 
**EnvironmentId** | **string** | ID of a Service Environment | 
**Id** | **string** | ID of a Subscription | 
**RoleType** | **string** | The subscription role to assign to an invited user. Supported values are reader and editor; admin additionally requires the subscription admin RBAC feature. | 
**ServiceId** | **string** | ID of a Service | 
**Token** | **string** | JWT token used to perform authorization | 

## Methods

### NewFleetInviteUserToSubscriptionRequest

`func NewFleetInviteUserToSubscriptionRequest(email string, environmentId string, id string, roleType string, serviceId string, token string, ) *FleetInviteUserToSubscriptionRequest`

NewFleetInviteUserToSubscriptionRequest instantiates a new FleetInviteUserToSubscriptionRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFleetInviteUserToSubscriptionRequestWithDefaults

`func NewFleetInviteUserToSubscriptionRequestWithDefaults() *FleetInviteUserToSubscriptionRequest`

NewFleetInviteUserToSubscriptionRequestWithDefaults instantiates a new FleetInviteUserToSubscriptionRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEmail

`func (o *FleetInviteUserToSubscriptionRequest) GetEmail() string`

GetEmail returns the Email field if non-nil, zero value otherwise.

### GetEmailOk

`func (o *FleetInviteUserToSubscriptionRequest) GetEmailOk() (*string, bool)`

GetEmailOk returns a tuple with the Email field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmail

`func (o *FleetInviteUserToSubscriptionRequest) SetEmail(v string)`

SetEmail sets Email field to given value.


### GetEnvironmentId

`func (o *FleetInviteUserToSubscriptionRequest) GetEnvironmentId() string`

GetEnvironmentId returns the EnvironmentId field if non-nil, zero value otherwise.

### GetEnvironmentIdOk

`func (o *FleetInviteUserToSubscriptionRequest) GetEnvironmentIdOk() (*string, bool)`

GetEnvironmentIdOk returns a tuple with the EnvironmentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironmentId

`func (o *FleetInviteUserToSubscriptionRequest) SetEnvironmentId(v string)`

SetEnvironmentId sets EnvironmentId field to given value.


### GetId

`func (o *FleetInviteUserToSubscriptionRequest) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *FleetInviteUserToSubscriptionRequest) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *FleetInviteUserToSubscriptionRequest) SetId(v string)`

SetId sets Id field to given value.


### GetRoleType

`func (o *FleetInviteUserToSubscriptionRequest) GetRoleType() string`

GetRoleType returns the RoleType field if non-nil, zero value otherwise.

### GetRoleTypeOk

`func (o *FleetInviteUserToSubscriptionRequest) GetRoleTypeOk() (*string, bool)`

GetRoleTypeOk returns a tuple with the RoleType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRoleType

`func (o *FleetInviteUserToSubscriptionRequest) SetRoleType(v string)`

SetRoleType sets RoleType field to given value.


### GetServiceId

`func (o *FleetInviteUserToSubscriptionRequest) GetServiceId() string`

GetServiceId returns the ServiceId field if non-nil, zero value otherwise.

### GetServiceIdOk

`func (o *FleetInviteUserToSubscriptionRequest) GetServiceIdOk() (*string, bool)`

GetServiceIdOk returns a tuple with the ServiceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceId

`func (o *FleetInviteUserToSubscriptionRequest) SetServiceId(v string)`

SetServiceId sets ServiceId field to given value.


### GetToken

`func (o *FleetInviteUserToSubscriptionRequest) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *FleetInviteUserToSubscriptionRequest) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *FleetInviteUserToSubscriptionRequest) SetToken(v string)`

SetToken sets Token field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


