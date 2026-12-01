# ControlPlaneAPITXTChallenge

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RecordName** | Pointer to **string** | Exact DNS name where the provider must publish the TXT record. | [optional] 
**RecordType** | Pointer to **string** | DNS record type: TXT. | [optional] 
**RecordValue** | Pointer to **string** | Generated domain-ownership challenge retained across creation retries without expiry or regeneration. This is not an API credential. | [optional] 

## Methods

### NewControlPlaneAPITXTChallenge

`func NewControlPlaneAPITXTChallenge() *ControlPlaneAPITXTChallenge`

NewControlPlaneAPITXTChallenge instantiates a new ControlPlaneAPITXTChallenge object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewControlPlaneAPITXTChallengeWithDefaults

`func NewControlPlaneAPITXTChallengeWithDefaults() *ControlPlaneAPITXTChallenge`

NewControlPlaneAPITXTChallengeWithDefaults instantiates a new ControlPlaneAPITXTChallenge object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRecordName

`func (o *ControlPlaneAPITXTChallenge) GetRecordName() string`

GetRecordName returns the RecordName field if non-nil, zero value otherwise.

### GetRecordNameOk

`func (o *ControlPlaneAPITXTChallenge) GetRecordNameOk() (*string, bool)`

GetRecordNameOk returns a tuple with the RecordName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecordName

`func (o *ControlPlaneAPITXTChallenge) SetRecordName(v string)`

SetRecordName sets RecordName field to given value.

### HasRecordName

`func (o *ControlPlaneAPITXTChallenge) HasRecordName() bool`

HasRecordName returns a boolean if a field has been set.

### GetRecordType

`func (o *ControlPlaneAPITXTChallenge) GetRecordType() string`

GetRecordType returns the RecordType field if non-nil, zero value otherwise.

### GetRecordTypeOk

`func (o *ControlPlaneAPITXTChallenge) GetRecordTypeOk() (*string, bool)`

GetRecordTypeOk returns a tuple with the RecordType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecordType

`func (o *ControlPlaneAPITXTChallenge) SetRecordType(v string)`

SetRecordType sets RecordType field to given value.

### HasRecordType

`func (o *ControlPlaneAPITXTChallenge) HasRecordType() bool`

HasRecordType returns a boolean if a field has been set.

### GetRecordValue

`func (o *ControlPlaneAPITXTChallenge) GetRecordValue() string`

GetRecordValue returns the RecordValue field if non-nil, zero value otherwise.

### GetRecordValueOk

`func (o *ControlPlaneAPITXTChallenge) GetRecordValueOk() (*string, bool)`

GetRecordValueOk returns a tuple with the RecordValue field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecordValue

`func (o *ControlPlaneAPITXTChallenge) SetRecordValue(v string)`

SetRecordValue sets RecordValue field to given value.

### HasRecordValue

`func (o *ControlPlaneAPITXTChallenge) HasRecordValue() bool`

HasRecordValue returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


