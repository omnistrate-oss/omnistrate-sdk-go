# FleetDescribeAccountConfigResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountRole** | Pointer to **string** | The workloads that an account configuration is permitted to host. CONTROL_PLANE and CONTROL_PLANE_AND_DATA_PLANE are supported only for non-BYOC AWS, GCP, and Azure accounts. BYOC/BYOA accounts and accounts for all other cloud providers support DATA_PLANE only. | [optional] 
**AwsAccountID** | Pointer to **string** | The AWS account ID | [optional] 
**AwsBootstrapRoleARN** | Pointer to **string** | The security role ARN or service account ARN that grants access to operate the infra | [optional] 
**AwsBootstrapShellCommand** | Pointer to **string** | The AWS bootstrap shell command | [optional] 
**AwsCloudFormationNoLBTemplateURL** | Pointer to **string** | The URL to the CloudFormation template (no LoadBalancer policy version) | [optional] 
**AwsCloudFormationTemplateURL** | Pointer to **string** | The URL to the CloudFormation template | [optional] 
**AzureBootstrapShellCommand** | Pointer to **string** | The Azure bootstrap shell command | [optional] 
**AzureBootstrapUserClientID** | Pointer to **string** | The client ID of the Azure bootstrap user | [optional] 
**AzureDisconnectShellCommand** | Pointer to **string** | The Azure disconnect shell command | [optional] 
**AzureOffboardShellCommand** | Pointer to **string** | The Azure offboard shell command | [optional] 
**AzureSubscriptionID** | Pointer to **string** | The Azure subscription ID | [optional] 
**AzureTenantID** | Pointer to **string** | The Azure tenant ID | [optional] 
**ByoaInstanceIDs** | Pointer to **[]string** | The BYOA instance IDs that this account config is tied to | [optional] 
**ByocOnPremInstallCommand** | Pointer to **string** | The BYOC on-prem install command | [optional] 
**ByocOnPremUninstallCommand** | Pointer to **string** | The BYOC on-prem uninstall command | [optional] 
**CloudNativeNetworks** | Pointer to [**[]FleetAccountConfigCloudNativeNetworkResult**](FleetAccountConfigCloudNativeNetworkResult.md) | Registered CloudNativeNetworks for this account configuration | [optional] 
**CloudProviderId** | **string** | ID of an CloudProvider | 
**CustomTags** | Pointer to [**[]CustomTag**](CustomTag.md) | The custom tags for the account configuration | [optional] 
**Description** | **string** | The description for the account | 
**GcpBootstrapShellCommand** | Pointer to **string** | The GCP bootstrap shell command | [optional] 
**GcpDisconnectShellCommand** | Pointer to **string** | The GCP disconnect shell command | [optional] 
**GcpOffboardShellCommand** | Pointer to **string** | The GCP offboard shell command | [optional] 
**GcpProjectID** | Pointer to **string** | The GCP project ID | [optional] 
**GcpProjectNumber** | Pointer to **string** | The GCP project number | [optional] 
**GcpServiceAccountEmail** | Pointer to **string** | The GCP service account email | [optional] 
**Id** | **string** | ID of an Account Config | 
**ManagedWorkloadIdentityStatuses** | Pointer to [**[]ManagedWorkloadIdentityStatus**](ManagedWorkloadIdentityStatus.md) | The apply statuses of managed workload identities on this cloud account | [optional] 
**Name** | **string** | The name of the account | 
**NebiusBindings** | Pointer to [**[]FleetNebiusAccountBindingResult**](FleetNebiusAccountBindingResult.md) | The safe Nebius bindings configured for this account | [optional] 
**NebiusTenantID** | Pointer to **string** | The Nebius tenant ID | [optional] 
**OciBootstrapShellCommand** | Pointer to **string** | The OCI bootstrap shell command | [optional] 
**OciBootstrapUserID** | Pointer to **string** | The OCID of the bootstrap user | [optional] 
**OciDisconnectShellCommand** | Pointer to **string** | The OCI disconnect shell command | [optional] 
**OciDomainID** | Pointer to **string** | The Domain OCID for Oracle Cloud Infrastructure | [optional] 
**OciOffboardShellCommand** | Pointer to **string** | The OCI offboard shell command | [optional] 
**OciTenancyID** | Pointer to **string** | The Tenancy OCID for Oracle Cloud Infrastructure | [optional] 
**Status** | **string** | The status of the account configuration. BYOA settings updates remain PENDING_UPDATE until verification finishes, including while waiting for the customer to apply account setup changes. Successful verification sets READY for connected accounts or DISCONNECTED after access is revoked. | 
**StatusMessage** | **string** | The status message of the account | 

## Methods

### NewFleetDescribeAccountConfigResult

`func NewFleetDescribeAccountConfigResult(cloudProviderId string, description string, id string, name string, status string, statusMessage string, ) *FleetDescribeAccountConfigResult`

NewFleetDescribeAccountConfigResult instantiates a new FleetDescribeAccountConfigResult object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFleetDescribeAccountConfigResultWithDefaults

`func NewFleetDescribeAccountConfigResultWithDefaults() *FleetDescribeAccountConfigResult`

NewFleetDescribeAccountConfigResultWithDefaults instantiates a new FleetDescribeAccountConfigResult object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountRole

`func (o *FleetDescribeAccountConfigResult) GetAccountRole() string`

GetAccountRole returns the AccountRole field if non-nil, zero value otherwise.

### GetAccountRoleOk

`func (o *FleetDescribeAccountConfigResult) GetAccountRoleOk() (*string, bool)`

GetAccountRoleOk returns a tuple with the AccountRole field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountRole

`func (o *FleetDescribeAccountConfigResult) SetAccountRole(v string)`

SetAccountRole sets AccountRole field to given value.

### HasAccountRole

`func (o *FleetDescribeAccountConfigResult) HasAccountRole() bool`

HasAccountRole returns a boolean if a field has been set.

### GetAwsAccountID

`func (o *FleetDescribeAccountConfigResult) GetAwsAccountID() string`

GetAwsAccountID returns the AwsAccountID field if non-nil, zero value otherwise.

### GetAwsAccountIDOk

`func (o *FleetDescribeAccountConfigResult) GetAwsAccountIDOk() (*string, bool)`

GetAwsAccountIDOk returns a tuple with the AwsAccountID field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsAccountID

`func (o *FleetDescribeAccountConfigResult) SetAwsAccountID(v string)`

SetAwsAccountID sets AwsAccountID field to given value.

### HasAwsAccountID

`func (o *FleetDescribeAccountConfigResult) HasAwsAccountID() bool`

HasAwsAccountID returns a boolean if a field has been set.

### GetAwsBootstrapRoleARN

`func (o *FleetDescribeAccountConfigResult) GetAwsBootstrapRoleARN() string`

GetAwsBootstrapRoleARN returns the AwsBootstrapRoleARN field if non-nil, zero value otherwise.

### GetAwsBootstrapRoleARNOk

`func (o *FleetDescribeAccountConfigResult) GetAwsBootstrapRoleARNOk() (*string, bool)`

GetAwsBootstrapRoleARNOk returns a tuple with the AwsBootstrapRoleARN field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsBootstrapRoleARN

`func (o *FleetDescribeAccountConfigResult) SetAwsBootstrapRoleARN(v string)`

SetAwsBootstrapRoleARN sets AwsBootstrapRoleARN field to given value.

### HasAwsBootstrapRoleARN

`func (o *FleetDescribeAccountConfigResult) HasAwsBootstrapRoleARN() bool`

HasAwsBootstrapRoleARN returns a boolean if a field has been set.

### GetAwsBootstrapShellCommand

`func (o *FleetDescribeAccountConfigResult) GetAwsBootstrapShellCommand() string`

GetAwsBootstrapShellCommand returns the AwsBootstrapShellCommand field if non-nil, zero value otherwise.

### GetAwsBootstrapShellCommandOk

`func (o *FleetDescribeAccountConfigResult) GetAwsBootstrapShellCommandOk() (*string, bool)`

GetAwsBootstrapShellCommandOk returns a tuple with the AwsBootstrapShellCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsBootstrapShellCommand

`func (o *FleetDescribeAccountConfigResult) SetAwsBootstrapShellCommand(v string)`

SetAwsBootstrapShellCommand sets AwsBootstrapShellCommand field to given value.

### HasAwsBootstrapShellCommand

`func (o *FleetDescribeAccountConfigResult) HasAwsBootstrapShellCommand() bool`

HasAwsBootstrapShellCommand returns a boolean if a field has been set.

### GetAwsCloudFormationNoLBTemplateURL

`func (o *FleetDescribeAccountConfigResult) GetAwsCloudFormationNoLBTemplateURL() string`

GetAwsCloudFormationNoLBTemplateURL returns the AwsCloudFormationNoLBTemplateURL field if non-nil, zero value otherwise.

### GetAwsCloudFormationNoLBTemplateURLOk

`func (o *FleetDescribeAccountConfigResult) GetAwsCloudFormationNoLBTemplateURLOk() (*string, bool)`

GetAwsCloudFormationNoLBTemplateURLOk returns a tuple with the AwsCloudFormationNoLBTemplateURL field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsCloudFormationNoLBTemplateURL

`func (o *FleetDescribeAccountConfigResult) SetAwsCloudFormationNoLBTemplateURL(v string)`

SetAwsCloudFormationNoLBTemplateURL sets AwsCloudFormationNoLBTemplateURL field to given value.

### HasAwsCloudFormationNoLBTemplateURL

`func (o *FleetDescribeAccountConfigResult) HasAwsCloudFormationNoLBTemplateURL() bool`

HasAwsCloudFormationNoLBTemplateURL returns a boolean if a field has been set.

### GetAwsCloudFormationTemplateURL

`func (o *FleetDescribeAccountConfigResult) GetAwsCloudFormationTemplateURL() string`

GetAwsCloudFormationTemplateURL returns the AwsCloudFormationTemplateURL field if non-nil, zero value otherwise.

### GetAwsCloudFormationTemplateURLOk

`func (o *FleetDescribeAccountConfigResult) GetAwsCloudFormationTemplateURLOk() (*string, bool)`

GetAwsCloudFormationTemplateURLOk returns a tuple with the AwsCloudFormationTemplateURL field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsCloudFormationTemplateURL

`func (o *FleetDescribeAccountConfigResult) SetAwsCloudFormationTemplateURL(v string)`

SetAwsCloudFormationTemplateURL sets AwsCloudFormationTemplateURL field to given value.

### HasAwsCloudFormationTemplateURL

`func (o *FleetDescribeAccountConfigResult) HasAwsCloudFormationTemplateURL() bool`

HasAwsCloudFormationTemplateURL returns a boolean if a field has been set.

### GetAzureBootstrapShellCommand

`func (o *FleetDescribeAccountConfigResult) GetAzureBootstrapShellCommand() string`

GetAzureBootstrapShellCommand returns the AzureBootstrapShellCommand field if non-nil, zero value otherwise.

### GetAzureBootstrapShellCommandOk

`func (o *FleetDescribeAccountConfigResult) GetAzureBootstrapShellCommandOk() (*string, bool)`

GetAzureBootstrapShellCommandOk returns a tuple with the AzureBootstrapShellCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAzureBootstrapShellCommand

`func (o *FleetDescribeAccountConfigResult) SetAzureBootstrapShellCommand(v string)`

SetAzureBootstrapShellCommand sets AzureBootstrapShellCommand field to given value.

### HasAzureBootstrapShellCommand

`func (o *FleetDescribeAccountConfigResult) HasAzureBootstrapShellCommand() bool`

HasAzureBootstrapShellCommand returns a boolean if a field has been set.

### GetAzureBootstrapUserClientID

`func (o *FleetDescribeAccountConfigResult) GetAzureBootstrapUserClientID() string`

GetAzureBootstrapUserClientID returns the AzureBootstrapUserClientID field if non-nil, zero value otherwise.

### GetAzureBootstrapUserClientIDOk

`func (o *FleetDescribeAccountConfigResult) GetAzureBootstrapUserClientIDOk() (*string, bool)`

GetAzureBootstrapUserClientIDOk returns a tuple with the AzureBootstrapUserClientID field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAzureBootstrapUserClientID

`func (o *FleetDescribeAccountConfigResult) SetAzureBootstrapUserClientID(v string)`

SetAzureBootstrapUserClientID sets AzureBootstrapUserClientID field to given value.

### HasAzureBootstrapUserClientID

`func (o *FleetDescribeAccountConfigResult) HasAzureBootstrapUserClientID() bool`

HasAzureBootstrapUserClientID returns a boolean if a field has been set.

### GetAzureDisconnectShellCommand

`func (o *FleetDescribeAccountConfigResult) GetAzureDisconnectShellCommand() string`

GetAzureDisconnectShellCommand returns the AzureDisconnectShellCommand field if non-nil, zero value otherwise.

### GetAzureDisconnectShellCommandOk

`func (o *FleetDescribeAccountConfigResult) GetAzureDisconnectShellCommandOk() (*string, bool)`

GetAzureDisconnectShellCommandOk returns a tuple with the AzureDisconnectShellCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAzureDisconnectShellCommand

`func (o *FleetDescribeAccountConfigResult) SetAzureDisconnectShellCommand(v string)`

SetAzureDisconnectShellCommand sets AzureDisconnectShellCommand field to given value.

### HasAzureDisconnectShellCommand

`func (o *FleetDescribeAccountConfigResult) HasAzureDisconnectShellCommand() bool`

HasAzureDisconnectShellCommand returns a boolean if a field has been set.

### GetAzureOffboardShellCommand

`func (o *FleetDescribeAccountConfigResult) GetAzureOffboardShellCommand() string`

GetAzureOffboardShellCommand returns the AzureOffboardShellCommand field if non-nil, zero value otherwise.

### GetAzureOffboardShellCommandOk

`func (o *FleetDescribeAccountConfigResult) GetAzureOffboardShellCommandOk() (*string, bool)`

GetAzureOffboardShellCommandOk returns a tuple with the AzureOffboardShellCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAzureOffboardShellCommand

`func (o *FleetDescribeAccountConfigResult) SetAzureOffboardShellCommand(v string)`

SetAzureOffboardShellCommand sets AzureOffboardShellCommand field to given value.

### HasAzureOffboardShellCommand

`func (o *FleetDescribeAccountConfigResult) HasAzureOffboardShellCommand() bool`

HasAzureOffboardShellCommand returns a boolean if a field has been set.

### GetAzureSubscriptionID

`func (o *FleetDescribeAccountConfigResult) GetAzureSubscriptionID() string`

GetAzureSubscriptionID returns the AzureSubscriptionID field if non-nil, zero value otherwise.

### GetAzureSubscriptionIDOk

`func (o *FleetDescribeAccountConfigResult) GetAzureSubscriptionIDOk() (*string, bool)`

GetAzureSubscriptionIDOk returns a tuple with the AzureSubscriptionID field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAzureSubscriptionID

`func (o *FleetDescribeAccountConfigResult) SetAzureSubscriptionID(v string)`

SetAzureSubscriptionID sets AzureSubscriptionID field to given value.

### HasAzureSubscriptionID

`func (o *FleetDescribeAccountConfigResult) HasAzureSubscriptionID() bool`

HasAzureSubscriptionID returns a boolean if a field has been set.

### GetAzureTenantID

`func (o *FleetDescribeAccountConfigResult) GetAzureTenantID() string`

GetAzureTenantID returns the AzureTenantID field if non-nil, zero value otherwise.

### GetAzureTenantIDOk

`func (o *FleetDescribeAccountConfigResult) GetAzureTenantIDOk() (*string, bool)`

GetAzureTenantIDOk returns a tuple with the AzureTenantID field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAzureTenantID

`func (o *FleetDescribeAccountConfigResult) SetAzureTenantID(v string)`

SetAzureTenantID sets AzureTenantID field to given value.

### HasAzureTenantID

`func (o *FleetDescribeAccountConfigResult) HasAzureTenantID() bool`

HasAzureTenantID returns a boolean if a field has been set.

### GetByoaInstanceIDs

`func (o *FleetDescribeAccountConfigResult) GetByoaInstanceIDs() []string`

GetByoaInstanceIDs returns the ByoaInstanceIDs field if non-nil, zero value otherwise.

### GetByoaInstanceIDsOk

`func (o *FleetDescribeAccountConfigResult) GetByoaInstanceIDsOk() (*[]string, bool)`

GetByoaInstanceIDsOk returns a tuple with the ByoaInstanceIDs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByoaInstanceIDs

`func (o *FleetDescribeAccountConfigResult) SetByoaInstanceIDs(v []string)`

SetByoaInstanceIDs sets ByoaInstanceIDs field to given value.

### HasByoaInstanceIDs

`func (o *FleetDescribeAccountConfigResult) HasByoaInstanceIDs() bool`

HasByoaInstanceIDs returns a boolean if a field has been set.

### GetByocOnPremInstallCommand

`func (o *FleetDescribeAccountConfigResult) GetByocOnPremInstallCommand() string`

GetByocOnPremInstallCommand returns the ByocOnPremInstallCommand field if non-nil, zero value otherwise.

### GetByocOnPremInstallCommandOk

`func (o *FleetDescribeAccountConfigResult) GetByocOnPremInstallCommandOk() (*string, bool)`

GetByocOnPremInstallCommandOk returns a tuple with the ByocOnPremInstallCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByocOnPremInstallCommand

`func (o *FleetDescribeAccountConfigResult) SetByocOnPremInstallCommand(v string)`

SetByocOnPremInstallCommand sets ByocOnPremInstallCommand field to given value.

### HasByocOnPremInstallCommand

`func (o *FleetDescribeAccountConfigResult) HasByocOnPremInstallCommand() bool`

HasByocOnPremInstallCommand returns a boolean if a field has been set.

### GetByocOnPremUninstallCommand

`func (o *FleetDescribeAccountConfigResult) GetByocOnPremUninstallCommand() string`

GetByocOnPremUninstallCommand returns the ByocOnPremUninstallCommand field if non-nil, zero value otherwise.

### GetByocOnPremUninstallCommandOk

`func (o *FleetDescribeAccountConfigResult) GetByocOnPremUninstallCommandOk() (*string, bool)`

GetByocOnPremUninstallCommandOk returns a tuple with the ByocOnPremUninstallCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByocOnPremUninstallCommand

`func (o *FleetDescribeAccountConfigResult) SetByocOnPremUninstallCommand(v string)`

SetByocOnPremUninstallCommand sets ByocOnPremUninstallCommand field to given value.

### HasByocOnPremUninstallCommand

`func (o *FleetDescribeAccountConfigResult) HasByocOnPremUninstallCommand() bool`

HasByocOnPremUninstallCommand returns a boolean if a field has been set.

### GetCloudNativeNetworks

`func (o *FleetDescribeAccountConfigResult) GetCloudNativeNetworks() []FleetAccountConfigCloudNativeNetworkResult`

GetCloudNativeNetworks returns the CloudNativeNetworks field if non-nil, zero value otherwise.

### GetCloudNativeNetworksOk

`func (o *FleetDescribeAccountConfigResult) GetCloudNativeNetworksOk() (*[]FleetAccountConfigCloudNativeNetworkResult, bool)`

GetCloudNativeNetworksOk returns a tuple with the CloudNativeNetworks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCloudNativeNetworks

`func (o *FleetDescribeAccountConfigResult) SetCloudNativeNetworks(v []FleetAccountConfigCloudNativeNetworkResult)`

SetCloudNativeNetworks sets CloudNativeNetworks field to given value.

### HasCloudNativeNetworks

`func (o *FleetDescribeAccountConfigResult) HasCloudNativeNetworks() bool`

HasCloudNativeNetworks returns a boolean if a field has been set.

### GetCloudProviderId

`func (o *FleetDescribeAccountConfigResult) GetCloudProviderId() string`

GetCloudProviderId returns the CloudProviderId field if non-nil, zero value otherwise.

### GetCloudProviderIdOk

`func (o *FleetDescribeAccountConfigResult) GetCloudProviderIdOk() (*string, bool)`

GetCloudProviderIdOk returns a tuple with the CloudProviderId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCloudProviderId

`func (o *FleetDescribeAccountConfigResult) SetCloudProviderId(v string)`

SetCloudProviderId sets CloudProviderId field to given value.


### GetCustomTags

`func (o *FleetDescribeAccountConfigResult) GetCustomTags() []CustomTag`

GetCustomTags returns the CustomTags field if non-nil, zero value otherwise.

### GetCustomTagsOk

`func (o *FleetDescribeAccountConfigResult) GetCustomTagsOk() (*[]CustomTag, bool)`

GetCustomTagsOk returns a tuple with the CustomTags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomTags

`func (o *FleetDescribeAccountConfigResult) SetCustomTags(v []CustomTag)`

SetCustomTags sets CustomTags field to given value.

### HasCustomTags

`func (o *FleetDescribeAccountConfigResult) HasCustomTags() bool`

HasCustomTags returns a boolean if a field has been set.

### GetDescription

`func (o *FleetDescribeAccountConfigResult) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *FleetDescribeAccountConfigResult) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *FleetDescribeAccountConfigResult) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetGcpBootstrapShellCommand

`func (o *FleetDescribeAccountConfigResult) GetGcpBootstrapShellCommand() string`

GetGcpBootstrapShellCommand returns the GcpBootstrapShellCommand field if non-nil, zero value otherwise.

### GetGcpBootstrapShellCommandOk

`func (o *FleetDescribeAccountConfigResult) GetGcpBootstrapShellCommandOk() (*string, bool)`

GetGcpBootstrapShellCommandOk returns a tuple with the GcpBootstrapShellCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGcpBootstrapShellCommand

`func (o *FleetDescribeAccountConfigResult) SetGcpBootstrapShellCommand(v string)`

SetGcpBootstrapShellCommand sets GcpBootstrapShellCommand field to given value.

### HasGcpBootstrapShellCommand

`func (o *FleetDescribeAccountConfigResult) HasGcpBootstrapShellCommand() bool`

HasGcpBootstrapShellCommand returns a boolean if a field has been set.

### GetGcpDisconnectShellCommand

`func (o *FleetDescribeAccountConfigResult) GetGcpDisconnectShellCommand() string`

GetGcpDisconnectShellCommand returns the GcpDisconnectShellCommand field if non-nil, zero value otherwise.

### GetGcpDisconnectShellCommandOk

`func (o *FleetDescribeAccountConfigResult) GetGcpDisconnectShellCommandOk() (*string, bool)`

GetGcpDisconnectShellCommandOk returns a tuple with the GcpDisconnectShellCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGcpDisconnectShellCommand

`func (o *FleetDescribeAccountConfigResult) SetGcpDisconnectShellCommand(v string)`

SetGcpDisconnectShellCommand sets GcpDisconnectShellCommand field to given value.

### HasGcpDisconnectShellCommand

`func (o *FleetDescribeAccountConfigResult) HasGcpDisconnectShellCommand() bool`

HasGcpDisconnectShellCommand returns a boolean if a field has been set.

### GetGcpOffboardShellCommand

`func (o *FleetDescribeAccountConfigResult) GetGcpOffboardShellCommand() string`

GetGcpOffboardShellCommand returns the GcpOffboardShellCommand field if non-nil, zero value otherwise.

### GetGcpOffboardShellCommandOk

`func (o *FleetDescribeAccountConfigResult) GetGcpOffboardShellCommandOk() (*string, bool)`

GetGcpOffboardShellCommandOk returns a tuple with the GcpOffboardShellCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGcpOffboardShellCommand

`func (o *FleetDescribeAccountConfigResult) SetGcpOffboardShellCommand(v string)`

SetGcpOffboardShellCommand sets GcpOffboardShellCommand field to given value.

### HasGcpOffboardShellCommand

`func (o *FleetDescribeAccountConfigResult) HasGcpOffboardShellCommand() bool`

HasGcpOffboardShellCommand returns a boolean if a field has been set.

### GetGcpProjectID

`func (o *FleetDescribeAccountConfigResult) GetGcpProjectID() string`

GetGcpProjectID returns the GcpProjectID field if non-nil, zero value otherwise.

### GetGcpProjectIDOk

`func (o *FleetDescribeAccountConfigResult) GetGcpProjectIDOk() (*string, bool)`

GetGcpProjectIDOk returns a tuple with the GcpProjectID field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGcpProjectID

`func (o *FleetDescribeAccountConfigResult) SetGcpProjectID(v string)`

SetGcpProjectID sets GcpProjectID field to given value.

### HasGcpProjectID

`func (o *FleetDescribeAccountConfigResult) HasGcpProjectID() bool`

HasGcpProjectID returns a boolean if a field has been set.

### GetGcpProjectNumber

`func (o *FleetDescribeAccountConfigResult) GetGcpProjectNumber() string`

GetGcpProjectNumber returns the GcpProjectNumber field if non-nil, zero value otherwise.

### GetGcpProjectNumberOk

`func (o *FleetDescribeAccountConfigResult) GetGcpProjectNumberOk() (*string, bool)`

GetGcpProjectNumberOk returns a tuple with the GcpProjectNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGcpProjectNumber

`func (o *FleetDescribeAccountConfigResult) SetGcpProjectNumber(v string)`

SetGcpProjectNumber sets GcpProjectNumber field to given value.

### HasGcpProjectNumber

`func (o *FleetDescribeAccountConfigResult) HasGcpProjectNumber() bool`

HasGcpProjectNumber returns a boolean if a field has been set.

### GetGcpServiceAccountEmail

`func (o *FleetDescribeAccountConfigResult) GetGcpServiceAccountEmail() string`

GetGcpServiceAccountEmail returns the GcpServiceAccountEmail field if non-nil, zero value otherwise.

### GetGcpServiceAccountEmailOk

`func (o *FleetDescribeAccountConfigResult) GetGcpServiceAccountEmailOk() (*string, bool)`

GetGcpServiceAccountEmailOk returns a tuple with the GcpServiceAccountEmail field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGcpServiceAccountEmail

`func (o *FleetDescribeAccountConfigResult) SetGcpServiceAccountEmail(v string)`

SetGcpServiceAccountEmail sets GcpServiceAccountEmail field to given value.

### HasGcpServiceAccountEmail

`func (o *FleetDescribeAccountConfigResult) HasGcpServiceAccountEmail() bool`

HasGcpServiceAccountEmail returns a boolean if a field has been set.

### GetId

`func (o *FleetDescribeAccountConfigResult) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *FleetDescribeAccountConfigResult) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *FleetDescribeAccountConfigResult) SetId(v string)`

SetId sets Id field to given value.


### GetManagedWorkloadIdentityStatuses

`func (o *FleetDescribeAccountConfigResult) GetManagedWorkloadIdentityStatuses() []ManagedWorkloadIdentityStatus`

GetManagedWorkloadIdentityStatuses returns the ManagedWorkloadIdentityStatuses field if non-nil, zero value otherwise.

### GetManagedWorkloadIdentityStatusesOk

`func (o *FleetDescribeAccountConfigResult) GetManagedWorkloadIdentityStatusesOk() (*[]ManagedWorkloadIdentityStatus, bool)`

GetManagedWorkloadIdentityStatusesOk returns a tuple with the ManagedWorkloadIdentityStatuses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManagedWorkloadIdentityStatuses

`func (o *FleetDescribeAccountConfigResult) SetManagedWorkloadIdentityStatuses(v []ManagedWorkloadIdentityStatus)`

SetManagedWorkloadIdentityStatuses sets ManagedWorkloadIdentityStatuses field to given value.

### HasManagedWorkloadIdentityStatuses

`func (o *FleetDescribeAccountConfigResult) HasManagedWorkloadIdentityStatuses() bool`

HasManagedWorkloadIdentityStatuses returns a boolean if a field has been set.

### GetName

`func (o *FleetDescribeAccountConfigResult) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *FleetDescribeAccountConfigResult) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *FleetDescribeAccountConfigResult) SetName(v string)`

SetName sets Name field to given value.


### GetNebiusBindings

`func (o *FleetDescribeAccountConfigResult) GetNebiusBindings() []FleetNebiusAccountBindingResult`

GetNebiusBindings returns the NebiusBindings field if non-nil, zero value otherwise.

### GetNebiusBindingsOk

`func (o *FleetDescribeAccountConfigResult) GetNebiusBindingsOk() (*[]FleetNebiusAccountBindingResult, bool)`

GetNebiusBindingsOk returns a tuple with the NebiusBindings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNebiusBindings

`func (o *FleetDescribeAccountConfigResult) SetNebiusBindings(v []FleetNebiusAccountBindingResult)`

SetNebiusBindings sets NebiusBindings field to given value.

### HasNebiusBindings

`func (o *FleetDescribeAccountConfigResult) HasNebiusBindings() bool`

HasNebiusBindings returns a boolean if a field has been set.

### GetNebiusTenantID

`func (o *FleetDescribeAccountConfigResult) GetNebiusTenantID() string`

GetNebiusTenantID returns the NebiusTenantID field if non-nil, zero value otherwise.

### GetNebiusTenantIDOk

`func (o *FleetDescribeAccountConfigResult) GetNebiusTenantIDOk() (*string, bool)`

GetNebiusTenantIDOk returns a tuple with the NebiusTenantID field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNebiusTenantID

`func (o *FleetDescribeAccountConfigResult) SetNebiusTenantID(v string)`

SetNebiusTenantID sets NebiusTenantID field to given value.

### HasNebiusTenantID

`func (o *FleetDescribeAccountConfigResult) HasNebiusTenantID() bool`

HasNebiusTenantID returns a boolean if a field has been set.

### GetOciBootstrapShellCommand

`func (o *FleetDescribeAccountConfigResult) GetOciBootstrapShellCommand() string`

GetOciBootstrapShellCommand returns the OciBootstrapShellCommand field if non-nil, zero value otherwise.

### GetOciBootstrapShellCommandOk

`func (o *FleetDescribeAccountConfigResult) GetOciBootstrapShellCommandOk() (*string, bool)`

GetOciBootstrapShellCommandOk returns a tuple with the OciBootstrapShellCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOciBootstrapShellCommand

`func (o *FleetDescribeAccountConfigResult) SetOciBootstrapShellCommand(v string)`

SetOciBootstrapShellCommand sets OciBootstrapShellCommand field to given value.

### HasOciBootstrapShellCommand

`func (o *FleetDescribeAccountConfigResult) HasOciBootstrapShellCommand() bool`

HasOciBootstrapShellCommand returns a boolean if a field has been set.

### GetOciBootstrapUserID

`func (o *FleetDescribeAccountConfigResult) GetOciBootstrapUserID() string`

GetOciBootstrapUserID returns the OciBootstrapUserID field if non-nil, zero value otherwise.

### GetOciBootstrapUserIDOk

`func (o *FleetDescribeAccountConfigResult) GetOciBootstrapUserIDOk() (*string, bool)`

GetOciBootstrapUserIDOk returns a tuple with the OciBootstrapUserID field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOciBootstrapUserID

`func (o *FleetDescribeAccountConfigResult) SetOciBootstrapUserID(v string)`

SetOciBootstrapUserID sets OciBootstrapUserID field to given value.

### HasOciBootstrapUserID

`func (o *FleetDescribeAccountConfigResult) HasOciBootstrapUserID() bool`

HasOciBootstrapUserID returns a boolean if a field has been set.

### GetOciDisconnectShellCommand

`func (o *FleetDescribeAccountConfigResult) GetOciDisconnectShellCommand() string`

GetOciDisconnectShellCommand returns the OciDisconnectShellCommand field if non-nil, zero value otherwise.

### GetOciDisconnectShellCommandOk

`func (o *FleetDescribeAccountConfigResult) GetOciDisconnectShellCommandOk() (*string, bool)`

GetOciDisconnectShellCommandOk returns a tuple with the OciDisconnectShellCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOciDisconnectShellCommand

`func (o *FleetDescribeAccountConfigResult) SetOciDisconnectShellCommand(v string)`

SetOciDisconnectShellCommand sets OciDisconnectShellCommand field to given value.

### HasOciDisconnectShellCommand

`func (o *FleetDescribeAccountConfigResult) HasOciDisconnectShellCommand() bool`

HasOciDisconnectShellCommand returns a boolean if a field has been set.

### GetOciDomainID

`func (o *FleetDescribeAccountConfigResult) GetOciDomainID() string`

GetOciDomainID returns the OciDomainID field if non-nil, zero value otherwise.

### GetOciDomainIDOk

`func (o *FleetDescribeAccountConfigResult) GetOciDomainIDOk() (*string, bool)`

GetOciDomainIDOk returns a tuple with the OciDomainID field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOciDomainID

`func (o *FleetDescribeAccountConfigResult) SetOciDomainID(v string)`

SetOciDomainID sets OciDomainID field to given value.

### HasOciDomainID

`func (o *FleetDescribeAccountConfigResult) HasOciDomainID() bool`

HasOciDomainID returns a boolean if a field has been set.

### GetOciOffboardShellCommand

`func (o *FleetDescribeAccountConfigResult) GetOciOffboardShellCommand() string`

GetOciOffboardShellCommand returns the OciOffboardShellCommand field if non-nil, zero value otherwise.

### GetOciOffboardShellCommandOk

`func (o *FleetDescribeAccountConfigResult) GetOciOffboardShellCommandOk() (*string, bool)`

GetOciOffboardShellCommandOk returns a tuple with the OciOffboardShellCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOciOffboardShellCommand

`func (o *FleetDescribeAccountConfigResult) SetOciOffboardShellCommand(v string)`

SetOciOffboardShellCommand sets OciOffboardShellCommand field to given value.

### HasOciOffboardShellCommand

`func (o *FleetDescribeAccountConfigResult) HasOciOffboardShellCommand() bool`

HasOciOffboardShellCommand returns a boolean if a field has been set.

### GetOciTenancyID

`func (o *FleetDescribeAccountConfigResult) GetOciTenancyID() string`

GetOciTenancyID returns the OciTenancyID field if non-nil, zero value otherwise.

### GetOciTenancyIDOk

`func (o *FleetDescribeAccountConfigResult) GetOciTenancyIDOk() (*string, bool)`

GetOciTenancyIDOk returns a tuple with the OciTenancyID field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOciTenancyID

`func (o *FleetDescribeAccountConfigResult) SetOciTenancyID(v string)`

SetOciTenancyID sets OciTenancyID field to given value.

### HasOciTenancyID

`func (o *FleetDescribeAccountConfigResult) HasOciTenancyID() bool`

HasOciTenancyID returns a boolean if a field has been set.

### GetStatus

`func (o *FleetDescribeAccountConfigResult) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *FleetDescribeAccountConfigResult) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *FleetDescribeAccountConfigResult) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetStatusMessage

`func (o *FleetDescribeAccountConfigResult) GetStatusMessage() string`

GetStatusMessage returns the StatusMessage field if non-nil, zero value otherwise.

### GetStatusMessageOk

`func (o *FleetDescribeAccountConfigResult) GetStatusMessageOk() (*string, bool)`

GetStatusMessageOk returns a tuple with the StatusMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusMessage

`func (o *FleetDescribeAccountConfigResult) SetStatusMessage(v string)`

SetStatusMessage sets StatusMessage field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


