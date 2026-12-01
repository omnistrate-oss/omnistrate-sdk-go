# ComputeInstanceTypeConfigOverride

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AcceleratorConfiguration** | Pointer to [**AcceleratorConfiguration**](AcceleratorConfiguration.md) |  | [optional] 
**DiskType** | Pointer to **string** | Boot disk type for the GCP application node pool. Changing this value creates a new node pool. | [optional] 
**EphemeralStorageLocalSsdConfig** | Pointer to [**EphemeralStorageLocalSsdConfig**](EphemeralStorageLocalSsdConfig.md) |  | [optional] 
**GpuClusterID** | Pointer to **string** | GPU cluster attachment identifier for providers that support explicit GPU cluster placement (for example Nebius) | [optional] 
**InstanceLifeCycleType** | Pointer to **string** | The instance life cycle type for this compute instance type config | [optional] 
**Labels** | Pointer to **map[string]string** | Labels for the compute instance type config | [optional] 
**LocalNvmeSsdBlockConfig** | Pointer to [**LocalNvmeSsdBlockConfig**](LocalNvmeSsdBlockConfig.md) |  | [optional] 
**MaxNumberOfNodes** | Pointer to **int64** | Maximum number of nodes in the node pool. Supported for AWS, GCP, and Azure. Must be greater than minNumberOfNodes, at most 450, and cannot be combined with warmPoolConfiguration. | [optional] 
**MigProfile** | Pointer to **string** | MIG profile to apply to this compute instance type config for providers that support per-node-pool GPU partitioning | [optional] 
**MinNumberOfNodes** | Pointer to **int64** | Minimum number of nodes in the node pool. Supported for AWS, GCP, and Azure. Use this instead of the deprecated warmPoolConfiguration field. Must be less than maxNumberOfNodes and cannot be combined with warmPoolConfiguration. | [optional] 
**OsFamily** | Pointer to **string** | Operating system family for AWS instance type override (supported only for AWS) | [optional] 
**Platform** | Pointer to **string** | First-class platform selector for cloud providers that require more than a single instance type string (for example Nebius) | [optional] 
**RootVolumeSizeGi** | Pointer to **int64** | Size of the root volume in Gi | [optional] 
**RootVolumeSizeGiAPIParam** | Pointer to **string** | Size of the root volume in Gi as a string | [optional] 
**Taints** | Pointer to [**[]TaintConfiguration**](TaintConfiguration.md) | Taints for the compute instance type config | [optional] 
**TimeSlicingReplicas** | Pointer to **int64** | Number of time-sliced GPU replicas to expose from each physical GPU for providers that support per-node-pool GPU time slicing | [optional] 
**TimeSlicingReplicasAPIParam** | Pointer to **string** | Input parameter reference for the number of time-sliced GPU replicas per physical GPU. Mutually exclusive with timeSlicingReplicas. The resolved value must be an unsigned integer greater than or equal to 2. | [optional] 
**WarmPoolConfiguration** | Pointer to [**WarmPoolConfiguration**](WarmPoolConfiguration.md) |  | [optional] 
**ZonePlacementPolicy** | Pointer to **string** | Policy for node-pool creation within the Resource&#39;s selected availability zones. strict requires this instance type in every selected zone. strictGroup requires every selected zone to contain at least one instance type with the same labels. atLeastOneZone requires this instance type in at least one selected zone. atLeastOneZoneGroup requires at least one instance type with the same labels in at least one selected zone. anyZone and anyZoneGroup create pools wherever the type or group is available and permit zero pools. Group policies use identical labels as the group key; empty labels identify the default group. The legacy bestEffort value remains supported: AZ selection treats it as anyZone, while provisioning requires success in at least one selected zone. The policy does not select fallback zones outside the Resource&#39;s selected zones. An omitted policy or response value means strict. | [optional] 

## Methods

### NewComputeInstanceTypeConfigOverride

`func NewComputeInstanceTypeConfigOverride() *ComputeInstanceTypeConfigOverride`

NewComputeInstanceTypeConfigOverride instantiates a new ComputeInstanceTypeConfigOverride object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewComputeInstanceTypeConfigOverrideWithDefaults

`func NewComputeInstanceTypeConfigOverrideWithDefaults() *ComputeInstanceTypeConfigOverride`

NewComputeInstanceTypeConfigOverrideWithDefaults instantiates a new ComputeInstanceTypeConfigOverride object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAcceleratorConfiguration

`func (o *ComputeInstanceTypeConfigOverride) GetAcceleratorConfiguration() AcceleratorConfiguration`

GetAcceleratorConfiguration returns the AcceleratorConfiguration field if non-nil, zero value otherwise.

### GetAcceleratorConfigurationOk

`func (o *ComputeInstanceTypeConfigOverride) GetAcceleratorConfigurationOk() (*AcceleratorConfiguration, bool)`

GetAcceleratorConfigurationOk returns a tuple with the AcceleratorConfiguration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcceleratorConfiguration

`func (o *ComputeInstanceTypeConfigOverride) SetAcceleratorConfiguration(v AcceleratorConfiguration)`

SetAcceleratorConfiguration sets AcceleratorConfiguration field to given value.

### HasAcceleratorConfiguration

`func (o *ComputeInstanceTypeConfigOverride) HasAcceleratorConfiguration() bool`

HasAcceleratorConfiguration returns a boolean if a field has been set.

### GetDiskType

`func (o *ComputeInstanceTypeConfigOverride) GetDiskType() string`

GetDiskType returns the DiskType field if non-nil, zero value otherwise.

### GetDiskTypeOk

`func (o *ComputeInstanceTypeConfigOverride) GetDiskTypeOk() (*string, bool)`

GetDiskTypeOk returns a tuple with the DiskType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDiskType

`func (o *ComputeInstanceTypeConfigOverride) SetDiskType(v string)`

SetDiskType sets DiskType field to given value.

### HasDiskType

`func (o *ComputeInstanceTypeConfigOverride) HasDiskType() bool`

HasDiskType returns a boolean if a field has been set.

### GetEphemeralStorageLocalSsdConfig

`func (o *ComputeInstanceTypeConfigOverride) GetEphemeralStorageLocalSsdConfig() EphemeralStorageLocalSsdConfig`

GetEphemeralStorageLocalSsdConfig returns the EphemeralStorageLocalSsdConfig field if non-nil, zero value otherwise.

### GetEphemeralStorageLocalSsdConfigOk

`func (o *ComputeInstanceTypeConfigOverride) GetEphemeralStorageLocalSsdConfigOk() (*EphemeralStorageLocalSsdConfig, bool)`

GetEphemeralStorageLocalSsdConfigOk returns a tuple with the EphemeralStorageLocalSsdConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEphemeralStorageLocalSsdConfig

`func (o *ComputeInstanceTypeConfigOverride) SetEphemeralStorageLocalSsdConfig(v EphemeralStorageLocalSsdConfig)`

SetEphemeralStorageLocalSsdConfig sets EphemeralStorageLocalSsdConfig field to given value.

### HasEphemeralStorageLocalSsdConfig

`func (o *ComputeInstanceTypeConfigOverride) HasEphemeralStorageLocalSsdConfig() bool`

HasEphemeralStorageLocalSsdConfig returns a boolean if a field has been set.

### GetGpuClusterID

`func (o *ComputeInstanceTypeConfigOverride) GetGpuClusterID() string`

GetGpuClusterID returns the GpuClusterID field if non-nil, zero value otherwise.

### GetGpuClusterIDOk

`func (o *ComputeInstanceTypeConfigOverride) GetGpuClusterIDOk() (*string, bool)`

GetGpuClusterIDOk returns a tuple with the GpuClusterID field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGpuClusterID

`func (o *ComputeInstanceTypeConfigOverride) SetGpuClusterID(v string)`

SetGpuClusterID sets GpuClusterID field to given value.

### HasGpuClusterID

`func (o *ComputeInstanceTypeConfigOverride) HasGpuClusterID() bool`

HasGpuClusterID returns a boolean if a field has been set.

### GetInstanceLifeCycleType

`func (o *ComputeInstanceTypeConfigOverride) GetInstanceLifeCycleType() string`

GetInstanceLifeCycleType returns the InstanceLifeCycleType field if non-nil, zero value otherwise.

### GetInstanceLifeCycleTypeOk

`func (o *ComputeInstanceTypeConfigOverride) GetInstanceLifeCycleTypeOk() (*string, bool)`

GetInstanceLifeCycleTypeOk returns a tuple with the InstanceLifeCycleType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstanceLifeCycleType

`func (o *ComputeInstanceTypeConfigOverride) SetInstanceLifeCycleType(v string)`

SetInstanceLifeCycleType sets InstanceLifeCycleType field to given value.

### HasInstanceLifeCycleType

`func (o *ComputeInstanceTypeConfigOverride) HasInstanceLifeCycleType() bool`

HasInstanceLifeCycleType returns a boolean if a field has been set.

### GetLabels

`func (o *ComputeInstanceTypeConfigOverride) GetLabels() map[string]string`

GetLabels returns the Labels field if non-nil, zero value otherwise.

### GetLabelsOk

`func (o *ComputeInstanceTypeConfigOverride) GetLabelsOk() (*map[string]string, bool)`

GetLabelsOk returns a tuple with the Labels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabels

`func (o *ComputeInstanceTypeConfigOverride) SetLabels(v map[string]string)`

SetLabels sets Labels field to given value.

### HasLabels

`func (o *ComputeInstanceTypeConfigOverride) HasLabels() bool`

HasLabels returns a boolean if a field has been set.

### GetLocalNvmeSsdBlockConfig

`func (o *ComputeInstanceTypeConfigOverride) GetLocalNvmeSsdBlockConfig() LocalNvmeSsdBlockConfig`

GetLocalNvmeSsdBlockConfig returns the LocalNvmeSsdBlockConfig field if non-nil, zero value otherwise.

### GetLocalNvmeSsdBlockConfigOk

`func (o *ComputeInstanceTypeConfigOverride) GetLocalNvmeSsdBlockConfigOk() (*LocalNvmeSsdBlockConfig, bool)`

GetLocalNvmeSsdBlockConfigOk returns a tuple with the LocalNvmeSsdBlockConfig field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocalNvmeSsdBlockConfig

`func (o *ComputeInstanceTypeConfigOverride) SetLocalNvmeSsdBlockConfig(v LocalNvmeSsdBlockConfig)`

SetLocalNvmeSsdBlockConfig sets LocalNvmeSsdBlockConfig field to given value.

### HasLocalNvmeSsdBlockConfig

`func (o *ComputeInstanceTypeConfigOverride) HasLocalNvmeSsdBlockConfig() bool`

HasLocalNvmeSsdBlockConfig returns a boolean if a field has been set.

### GetMaxNumberOfNodes

`func (o *ComputeInstanceTypeConfigOverride) GetMaxNumberOfNodes() int64`

GetMaxNumberOfNodes returns the MaxNumberOfNodes field if non-nil, zero value otherwise.

### GetMaxNumberOfNodesOk

`func (o *ComputeInstanceTypeConfigOverride) GetMaxNumberOfNodesOk() (*int64, bool)`

GetMaxNumberOfNodesOk returns a tuple with the MaxNumberOfNodes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxNumberOfNodes

`func (o *ComputeInstanceTypeConfigOverride) SetMaxNumberOfNodes(v int64)`

SetMaxNumberOfNodes sets MaxNumberOfNodes field to given value.

### HasMaxNumberOfNodes

`func (o *ComputeInstanceTypeConfigOverride) HasMaxNumberOfNodes() bool`

HasMaxNumberOfNodes returns a boolean if a field has been set.

### GetMigProfile

`func (o *ComputeInstanceTypeConfigOverride) GetMigProfile() string`

GetMigProfile returns the MigProfile field if non-nil, zero value otherwise.

### GetMigProfileOk

`func (o *ComputeInstanceTypeConfigOverride) GetMigProfileOk() (*string, bool)`

GetMigProfileOk returns a tuple with the MigProfile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMigProfile

`func (o *ComputeInstanceTypeConfigOverride) SetMigProfile(v string)`

SetMigProfile sets MigProfile field to given value.

### HasMigProfile

`func (o *ComputeInstanceTypeConfigOverride) HasMigProfile() bool`

HasMigProfile returns a boolean if a field has been set.

### GetMinNumberOfNodes

`func (o *ComputeInstanceTypeConfigOverride) GetMinNumberOfNodes() int64`

GetMinNumberOfNodes returns the MinNumberOfNodes field if non-nil, zero value otherwise.

### GetMinNumberOfNodesOk

`func (o *ComputeInstanceTypeConfigOverride) GetMinNumberOfNodesOk() (*int64, bool)`

GetMinNumberOfNodesOk returns a tuple with the MinNumberOfNodes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinNumberOfNodes

`func (o *ComputeInstanceTypeConfigOverride) SetMinNumberOfNodes(v int64)`

SetMinNumberOfNodes sets MinNumberOfNodes field to given value.

### HasMinNumberOfNodes

`func (o *ComputeInstanceTypeConfigOverride) HasMinNumberOfNodes() bool`

HasMinNumberOfNodes returns a boolean if a field has been set.

### GetOsFamily

`func (o *ComputeInstanceTypeConfigOverride) GetOsFamily() string`

GetOsFamily returns the OsFamily field if non-nil, zero value otherwise.

### GetOsFamilyOk

`func (o *ComputeInstanceTypeConfigOverride) GetOsFamilyOk() (*string, bool)`

GetOsFamilyOk returns a tuple with the OsFamily field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOsFamily

`func (o *ComputeInstanceTypeConfigOverride) SetOsFamily(v string)`

SetOsFamily sets OsFamily field to given value.

### HasOsFamily

`func (o *ComputeInstanceTypeConfigOverride) HasOsFamily() bool`

HasOsFamily returns a boolean if a field has been set.

### GetPlatform

`func (o *ComputeInstanceTypeConfigOverride) GetPlatform() string`

GetPlatform returns the Platform field if non-nil, zero value otherwise.

### GetPlatformOk

`func (o *ComputeInstanceTypeConfigOverride) GetPlatformOk() (*string, bool)`

GetPlatformOk returns a tuple with the Platform field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatform

`func (o *ComputeInstanceTypeConfigOverride) SetPlatform(v string)`

SetPlatform sets Platform field to given value.

### HasPlatform

`func (o *ComputeInstanceTypeConfigOverride) HasPlatform() bool`

HasPlatform returns a boolean if a field has been set.

### GetRootVolumeSizeGi

`func (o *ComputeInstanceTypeConfigOverride) GetRootVolumeSizeGi() int64`

GetRootVolumeSizeGi returns the RootVolumeSizeGi field if non-nil, zero value otherwise.

### GetRootVolumeSizeGiOk

`func (o *ComputeInstanceTypeConfigOverride) GetRootVolumeSizeGiOk() (*int64, bool)`

GetRootVolumeSizeGiOk returns a tuple with the RootVolumeSizeGi field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRootVolumeSizeGi

`func (o *ComputeInstanceTypeConfigOverride) SetRootVolumeSizeGi(v int64)`

SetRootVolumeSizeGi sets RootVolumeSizeGi field to given value.

### HasRootVolumeSizeGi

`func (o *ComputeInstanceTypeConfigOverride) HasRootVolumeSizeGi() bool`

HasRootVolumeSizeGi returns a boolean if a field has been set.

### GetRootVolumeSizeGiAPIParam

`func (o *ComputeInstanceTypeConfigOverride) GetRootVolumeSizeGiAPIParam() string`

GetRootVolumeSizeGiAPIParam returns the RootVolumeSizeGiAPIParam field if non-nil, zero value otherwise.

### GetRootVolumeSizeGiAPIParamOk

`func (o *ComputeInstanceTypeConfigOverride) GetRootVolumeSizeGiAPIParamOk() (*string, bool)`

GetRootVolumeSizeGiAPIParamOk returns a tuple with the RootVolumeSizeGiAPIParam field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRootVolumeSizeGiAPIParam

`func (o *ComputeInstanceTypeConfigOverride) SetRootVolumeSizeGiAPIParam(v string)`

SetRootVolumeSizeGiAPIParam sets RootVolumeSizeGiAPIParam field to given value.

### HasRootVolumeSizeGiAPIParam

`func (o *ComputeInstanceTypeConfigOverride) HasRootVolumeSizeGiAPIParam() bool`

HasRootVolumeSizeGiAPIParam returns a boolean if a field has been set.

### GetTaints

`func (o *ComputeInstanceTypeConfigOverride) GetTaints() []TaintConfiguration`

GetTaints returns the Taints field if non-nil, zero value otherwise.

### GetTaintsOk

`func (o *ComputeInstanceTypeConfigOverride) GetTaintsOk() (*[]TaintConfiguration, bool)`

GetTaintsOk returns a tuple with the Taints field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTaints

`func (o *ComputeInstanceTypeConfigOverride) SetTaints(v []TaintConfiguration)`

SetTaints sets Taints field to given value.

### HasTaints

`func (o *ComputeInstanceTypeConfigOverride) HasTaints() bool`

HasTaints returns a boolean if a field has been set.

### GetTimeSlicingReplicas

`func (o *ComputeInstanceTypeConfigOverride) GetTimeSlicingReplicas() int64`

GetTimeSlicingReplicas returns the TimeSlicingReplicas field if non-nil, zero value otherwise.

### GetTimeSlicingReplicasOk

`func (o *ComputeInstanceTypeConfigOverride) GetTimeSlicingReplicasOk() (*int64, bool)`

GetTimeSlicingReplicasOk returns a tuple with the TimeSlicingReplicas field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimeSlicingReplicas

`func (o *ComputeInstanceTypeConfigOverride) SetTimeSlicingReplicas(v int64)`

SetTimeSlicingReplicas sets TimeSlicingReplicas field to given value.

### HasTimeSlicingReplicas

`func (o *ComputeInstanceTypeConfigOverride) HasTimeSlicingReplicas() bool`

HasTimeSlicingReplicas returns a boolean if a field has been set.

### GetTimeSlicingReplicasAPIParam

`func (o *ComputeInstanceTypeConfigOverride) GetTimeSlicingReplicasAPIParam() string`

GetTimeSlicingReplicasAPIParam returns the TimeSlicingReplicasAPIParam field if non-nil, zero value otherwise.

### GetTimeSlicingReplicasAPIParamOk

`func (o *ComputeInstanceTypeConfigOverride) GetTimeSlicingReplicasAPIParamOk() (*string, bool)`

GetTimeSlicingReplicasAPIParamOk returns a tuple with the TimeSlicingReplicasAPIParam field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimeSlicingReplicasAPIParam

`func (o *ComputeInstanceTypeConfigOverride) SetTimeSlicingReplicasAPIParam(v string)`

SetTimeSlicingReplicasAPIParam sets TimeSlicingReplicasAPIParam field to given value.

### HasTimeSlicingReplicasAPIParam

`func (o *ComputeInstanceTypeConfigOverride) HasTimeSlicingReplicasAPIParam() bool`

HasTimeSlicingReplicasAPIParam returns a boolean if a field has been set.

### GetWarmPoolConfiguration

`func (o *ComputeInstanceTypeConfigOverride) GetWarmPoolConfiguration() WarmPoolConfiguration`

GetWarmPoolConfiguration returns the WarmPoolConfiguration field if non-nil, zero value otherwise.

### GetWarmPoolConfigurationOk

`func (o *ComputeInstanceTypeConfigOverride) GetWarmPoolConfigurationOk() (*WarmPoolConfiguration, bool)`

GetWarmPoolConfigurationOk returns a tuple with the WarmPoolConfiguration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarmPoolConfiguration

`func (o *ComputeInstanceTypeConfigOverride) SetWarmPoolConfiguration(v WarmPoolConfiguration)`

SetWarmPoolConfiguration sets WarmPoolConfiguration field to given value.

### HasWarmPoolConfiguration

`func (o *ComputeInstanceTypeConfigOverride) HasWarmPoolConfiguration() bool`

HasWarmPoolConfiguration returns a boolean if a field has been set.

### GetZonePlacementPolicy

`func (o *ComputeInstanceTypeConfigOverride) GetZonePlacementPolicy() string`

GetZonePlacementPolicy returns the ZonePlacementPolicy field if non-nil, zero value otherwise.

### GetZonePlacementPolicyOk

`func (o *ComputeInstanceTypeConfigOverride) GetZonePlacementPolicyOk() (*string, bool)`

GetZonePlacementPolicyOk returns a tuple with the ZonePlacementPolicy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetZonePlacementPolicy

`func (o *ComputeInstanceTypeConfigOverride) SetZonePlacementPolicy(v string)`

SetZonePlacementPolicy sets ZonePlacementPolicy field to given value.

### HasZonePlacementPolicy

`func (o *ComputeInstanceTypeConfigOverride) HasZonePlacementPolicy() bool`

HasZonePlacementPolicy returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


