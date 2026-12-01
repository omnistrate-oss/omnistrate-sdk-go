# ControlPlaneAPITrafficDNS

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RecordType** | Pointer to **string** | DNS record type: CNAME for a hostname, A for IPv4 or AAAA for IPv6. Preserve unknown future values. | [optional] 
**TrafficDnsTarget** | Pointer to **string** | Public routing target: a DNS hostname, IPv4 address or IPv6 address. | [optional] 

## Methods

### NewControlPlaneAPITrafficDNS

`func NewControlPlaneAPITrafficDNS() *ControlPlaneAPITrafficDNS`

NewControlPlaneAPITrafficDNS instantiates a new ControlPlaneAPITrafficDNS object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewControlPlaneAPITrafficDNSWithDefaults

`func NewControlPlaneAPITrafficDNSWithDefaults() *ControlPlaneAPITrafficDNS`

NewControlPlaneAPITrafficDNSWithDefaults instantiates a new ControlPlaneAPITrafficDNS object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRecordType

`func (o *ControlPlaneAPITrafficDNS) GetRecordType() string`

GetRecordType returns the RecordType field if non-nil, zero value otherwise.

### GetRecordTypeOk

`func (o *ControlPlaneAPITrafficDNS) GetRecordTypeOk() (*string, bool)`

GetRecordTypeOk returns a tuple with the RecordType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecordType

`func (o *ControlPlaneAPITrafficDNS) SetRecordType(v string)`

SetRecordType sets RecordType field to given value.

### HasRecordType

`func (o *ControlPlaneAPITrafficDNS) HasRecordType() bool`

HasRecordType returns a boolean if a field has been set.

### GetTrafficDnsTarget

`func (o *ControlPlaneAPITrafficDNS) GetTrafficDnsTarget() string`

GetTrafficDnsTarget returns the TrafficDnsTarget field if non-nil, zero value otherwise.

### GetTrafficDnsTargetOk

`func (o *ControlPlaneAPITrafficDNS) GetTrafficDnsTargetOk() (*string, bool)`

GetTrafficDnsTargetOk returns a tuple with the TrafficDnsTarget field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrafficDnsTarget

`func (o *ControlPlaneAPITrafficDNS) SetTrafficDnsTarget(v string)`

SetTrafficDnsTarget sets TrafficDnsTarget field to given value.

### HasTrafficDnsTarget

`func (o *ControlPlaneAPITrafficDNS) HasTrafficDnsTarget() bool`

HasTrafficDnsTarget returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


