# DescribeAccountConfigResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountOnboardingDetails** | Pointer to [**AccountOnboardingDetails**](AccountOnboardingDetails.md) |  | [optional] 
**AccountRole** | Pointer to **string** | The workloads that an account configuration is permitted to host. CONTROL_PLANE and CONTROL_PLANE_AND_DATA_PLANE are supported only for non-BYOC AWS, GCP, and Azure accounts. BYOC/BYOA accounts and accounts for all other cloud providers support DATA_PLANE only. | [optional] 
**AppliedSettings** | Pointer to [**AccountConfigSettings**](AccountConfigSettings.md) |  | [optional] 
**AwsAccountID** | Pointer to **string** | The AWS account ID | [optional] 
**AwsBootstrapRoleARN** | Pointer to **string** | The security role ARN or service account ARN that grants access to operate the infra | [optional] 
**AwsBootstrapShellCommand** | Pointer to **string** | The AWS bootstrap shell command | [optional] 
**AwsCloudFormationNoLBTemplateURL** | Pointer to **string** | The URL to the CloudFormation template (no LoadBalancer policy version) | [optional] 
**AwsCloudFormationTemplateURL** | Pointer to **string** | The URL to the CloudFormation template | [optional] 
**AzureBootstrapShellCommand** | Pointer to **string** | The Azure bootstrap shell command | [optional] 
**AzureDisconnectShellCommand** | Pointer to **string** | The Azure disconnect shell command | [optional] 
**AzureOffboardShellCommand** | Pointer to **string** | The Azure offboard shell command | [optional] 
**AzureSubscriptionID** | Pointer to **string** | The Azure subscription ID | [optional] 
**AzureTenantID** | Pointer to **string** | The Azure tenant ID | [optional] 
**ByoaInstanceIDs** | Pointer to **[]string** | The BYOA instance IDs that this account config is tied to | [optional] 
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
**IsDeploymentReady** | Pointer to **bool** | Whether the account configuration can currently be used for host cluster deployments | [optional] 
**Name** | **string** | The name of the account | 
**NebiusBindings** | Pointer to [**[]NebiusAccountBindingResult**](NebiusAccountBindingResult.md) | The safe per-region Nebius bindings configured under this tenant account configuration | [optional] 
**NebiusTenantID** | Pointer to **string** | The Nebius tenant ID for the tenant-scoped Nebius account configuration | [optional] 
**OciBootstrapShellCommand** | Pointer to **string** | The OCI bootstrap shell command | [optional] 
**OciDisconnectShellCommand** | Pointer to **string** | The OCI disconnect shell command | [optional] 
**OciDomainID** | Pointer to **string** | The Domain OCID for Oracle Cloud Infrastructure | [optional] 
**OciOffboardShellCommand** | Pointer to **string** | The OCI offboard shell command | [optional] 
**OciTenancyID** | Pointer to **string** | The Tenancy OCID for Oracle Cloud Infrastructure | [optional] 
**RequestedSettings** | Pointer to [**AccountConfigSettings**](AccountConfigSettings.md) |  | [optional] 
**Status** | **string** | The status of the account configuration. BYOA settings updates remain PENDING_UPDATE until verification finishes, including while waiting for the customer to apply account setup changes. Successful verification sets READY for connected accounts or DISCONNECTED after access is revoked. | 
**StatusMessage** | **string** | The status message of the account | 

## Methods

### NewDescribeAccountConfigResult

`func NewDescribeAccountConfigResult(cloudProviderId string, description string, id string, name string, status string, statusMessage string, ) *DescribeAccountConfigResult`

NewDescribeAccountConfigResult instantiates a new DescribeAccountConfigResult object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDescribeAccountConfigResultWithDefaults

`func NewDescribeAccountConfigResultWithDefaults() *DescribeAccountConfigResult`

NewDescribeAccountConfigResultWithDefaults instantiates a new DescribeAccountConfigResult object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountOnboardingDetails

`func (o *DescribeAccountConfigResult) GetAccountOnboardingDetails() AccountOnboardingDetails`

GetAccountOnboardingDetails returns the AccountOnboardingDetails field if non-nil, zero value otherwise.

### GetAccountOnboardingDetailsOk

`func (o *DescribeAccountConfigResult) GetAccountOnboardingDetailsOk() (*AccountOnboardingDetails, bool)`

GetAccountOnboardingDetailsOk returns a tuple with the AccountOnboardingDetails field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountOnboardingDetails

`func (o *DescribeAccountConfigResult) SetAccountOnboardingDetails(v AccountOnboardingDetails)`

SetAccountOnboardingDetails sets AccountOnboardingDetails field to given value.

### HasAccountOnboardingDetails

`func (o *DescribeAccountConfigResult) HasAccountOnboardingDetails() bool`

HasAccountOnboardingDetails returns a boolean if a field has been set.

### GetAccountRole

`func (o *DescribeAccountConfigResult) GetAccountRole() string`

GetAccountRole returns the AccountRole field if non-nil, zero value otherwise.

### GetAccountRoleOk

`func (o *DescribeAccountConfigResult) GetAccountRoleOk() (*string, bool)`

GetAccountRoleOk returns a tuple with the AccountRole field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountRole

`func (o *DescribeAccountConfigResult) SetAccountRole(v string)`

SetAccountRole sets AccountRole field to given value.

### HasAccountRole

`func (o *DescribeAccountConfigResult) HasAccountRole() bool`

HasAccountRole returns a boolean if a field has been set.

### GetAppliedSettings

`func (o *DescribeAccountConfigResult) GetAppliedSettings() AccountConfigSettings`

GetAppliedSettings returns the AppliedSettings field if non-nil, zero value otherwise.

### GetAppliedSettingsOk

`func (o *DescribeAccountConfigResult) GetAppliedSettingsOk() (*AccountConfigSettings, bool)`

GetAppliedSettingsOk returns a tuple with the AppliedSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAppliedSettings

`func (o *DescribeAccountConfigResult) SetAppliedSettings(v AccountConfigSettings)`

SetAppliedSettings sets AppliedSettings field to given value.

### HasAppliedSettings

`func (o *DescribeAccountConfigResult) HasAppliedSettings() bool`

HasAppliedSettings returns a boolean if a field has been set.

### GetAwsAccountID

`func (o *DescribeAccountConfigResult) GetAwsAccountID() string`

GetAwsAccountID returns the AwsAccountID field if non-nil, zero value otherwise.

### GetAwsAccountIDOk

`func (o *DescribeAccountConfigResult) GetAwsAccountIDOk() (*string, bool)`

GetAwsAccountIDOk returns a tuple with the AwsAccountID field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsAccountID

`func (o *DescribeAccountConfigResult) SetAwsAccountID(v string)`

SetAwsAccountID sets AwsAccountID field to given value.

### HasAwsAccountID

`func (o *DescribeAccountConfigResult) HasAwsAccountID() bool`

HasAwsAccountID returns a boolean if a field has been set.

### GetAwsBootstrapRoleARN

`func (o *DescribeAccountConfigResult) GetAwsBootstrapRoleARN() string`

GetAwsBootstrapRoleARN returns the AwsBootstrapRoleARN field if non-nil, zero value otherwise.

### GetAwsBootstrapRoleARNOk

`func (o *DescribeAccountConfigResult) GetAwsBootstrapRoleARNOk() (*string, bool)`

GetAwsBootstrapRoleARNOk returns a tuple with the AwsBootstrapRoleARN field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsBootstrapRoleARN

`func (o *DescribeAccountConfigResult) SetAwsBootstrapRoleARN(v string)`

SetAwsBootstrapRoleARN sets AwsBootstrapRoleARN field to given value.

### HasAwsBootstrapRoleARN

`func (o *DescribeAccountConfigResult) HasAwsBootstrapRoleARN() bool`

HasAwsBootstrapRoleARN returns a boolean if a field has been set.

### GetAwsBootstrapShellCommand

`func (o *DescribeAccountConfigResult) GetAwsBootstrapShellCommand() string`

GetAwsBootstrapShellCommand returns the AwsBootstrapShellCommand field if non-nil, zero value otherwise.

### GetAwsBootstrapShellCommandOk

`func (o *DescribeAccountConfigResult) GetAwsBootstrapShellCommandOk() (*string, bool)`

GetAwsBootstrapShellCommandOk returns a tuple with the AwsBootstrapShellCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsBootstrapShellCommand

`func (o *DescribeAccountConfigResult) SetAwsBootstrapShellCommand(v string)`

SetAwsBootstrapShellCommand sets AwsBootstrapShellCommand field to given value.

### HasAwsBootstrapShellCommand

`func (o *DescribeAccountConfigResult) HasAwsBootstrapShellCommand() bool`

HasAwsBootstrapShellCommand returns a boolean if a field has been set.

### GetAwsCloudFormationNoLBTemplateURL

`func (o *DescribeAccountConfigResult) GetAwsCloudFormationNoLBTemplateURL() string`

GetAwsCloudFormationNoLBTemplateURL returns the AwsCloudFormationNoLBTemplateURL field if non-nil, zero value otherwise.

### GetAwsCloudFormationNoLBTemplateURLOk

`func (o *DescribeAccountConfigResult) GetAwsCloudFormationNoLBTemplateURLOk() (*string, bool)`

GetAwsCloudFormationNoLBTemplateURLOk returns a tuple with the AwsCloudFormationNoLBTemplateURL field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsCloudFormationNoLBTemplateURL

`func (o *DescribeAccountConfigResult) SetAwsCloudFormationNoLBTemplateURL(v string)`

SetAwsCloudFormationNoLBTemplateURL sets AwsCloudFormationNoLBTemplateURL field to given value.

### HasAwsCloudFormationNoLBTemplateURL

`func (o *DescribeAccountConfigResult) HasAwsCloudFormationNoLBTemplateURL() bool`

HasAwsCloudFormationNoLBTemplateURL returns a boolean if a field has been set.

### GetAwsCloudFormationTemplateURL

`func (o *DescribeAccountConfigResult) GetAwsCloudFormationTemplateURL() string`

GetAwsCloudFormationTemplateURL returns the AwsCloudFormationTemplateURL field if non-nil, zero value otherwise.

### GetAwsCloudFormationTemplateURLOk

`func (o *DescribeAccountConfigResult) GetAwsCloudFormationTemplateURLOk() (*string, bool)`

GetAwsCloudFormationTemplateURLOk returns a tuple with the AwsCloudFormationTemplateURL field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAwsCloudFormationTemplateURL

`func (o *DescribeAccountConfigResult) SetAwsCloudFormationTemplateURL(v string)`

SetAwsCloudFormationTemplateURL sets AwsCloudFormationTemplateURL field to given value.

### HasAwsCloudFormationTemplateURL

`func (o *DescribeAccountConfigResult) HasAwsCloudFormationTemplateURL() bool`

HasAwsCloudFormationTemplateURL returns a boolean if a field has been set.

### GetAzureBootstrapShellCommand

`func (o *DescribeAccountConfigResult) GetAzureBootstrapShellCommand() string`

GetAzureBootstrapShellCommand returns the AzureBootstrapShellCommand field if non-nil, zero value otherwise.

### GetAzureBootstrapShellCommandOk

`func (o *DescribeAccountConfigResult) GetAzureBootstrapShellCommandOk() (*string, bool)`

GetAzureBootstrapShellCommandOk returns a tuple with the AzureBootstrapShellCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAzureBootstrapShellCommand

`func (o *DescribeAccountConfigResult) SetAzureBootstrapShellCommand(v string)`

SetAzureBootstrapShellCommand sets AzureBootstrapShellCommand field to given value.

### HasAzureBootstrapShellCommand

`func (o *DescribeAccountConfigResult) HasAzureBootstrapShellCommand() bool`

HasAzureBootstrapShellCommand returns a boolean if a field has been set.

### GetAzureDisconnectShellCommand

`func (o *DescribeAccountConfigResult) GetAzureDisconnectShellCommand() string`

GetAzureDisconnectShellCommand returns the AzureDisconnectShellCommand field if non-nil, zero value otherwise.

### GetAzureDisconnectShellCommandOk

`func (o *DescribeAccountConfigResult) GetAzureDisconnectShellCommandOk() (*string, bool)`

GetAzureDisconnectShellCommandOk returns a tuple with the AzureDisconnectShellCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAzureDisconnectShellCommand

`func (o *DescribeAccountConfigResult) SetAzureDisconnectShellCommand(v string)`

SetAzureDisconnectShellCommand sets AzureDisconnectShellCommand field to given value.

### HasAzureDisconnectShellCommand

`func (o *DescribeAccountConfigResult) HasAzureDisconnectShellCommand() bool`

HasAzureDisconnectShellCommand returns a boolean if a field has been set.

### GetAzureOffboardShellCommand

`func (o *DescribeAccountConfigResult) GetAzureOffboardShellCommand() string`

GetAzureOffboardShellCommand returns the AzureOffboardShellCommand field if non-nil, zero value otherwise.

### GetAzureOffboardShellCommandOk

`func (o *DescribeAccountConfigResult) GetAzureOffboardShellCommandOk() (*string, bool)`

GetAzureOffboardShellCommandOk returns a tuple with the AzureOffboardShellCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAzureOffboardShellCommand

`func (o *DescribeAccountConfigResult) SetAzureOffboardShellCommand(v string)`

SetAzureOffboardShellCommand sets AzureOffboardShellCommand field to given value.

### HasAzureOffboardShellCommand

`func (o *DescribeAccountConfigResult) HasAzureOffboardShellCommand() bool`

HasAzureOffboardShellCommand returns a boolean if a field has been set.

### GetAzureSubscriptionID

`func (o *DescribeAccountConfigResult) GetAzureSubscriptionID() string`

GetAzureSubscriptionID returns the AzureSubscriptionID field if non-nil, zero value otherwise.

### GetAzureSubscriptionIDOk

`func (o *DescribeAccountConfigResult) GetAzureSubscriptionIDOk() (*string, bool)`

GetAzureSubscriptionIDOk returns a tuple with the AzureSubscriptionID field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAzureSubscriptionID

`func (o *DescribeAccountConfigResult) SetAzureSubscriptionID(v string)`

SetAzureSubscriptionID sets AzureSubscriptionID field to given value.

### HasAzureSubscriptionID

`func (o *DescribeAccountConfigResult) HasAzureSubscriptionID() bool`

HasAzureSubscriptionID returns a boolean if a field has been set.

### GetAzureTenantID

`func (o *DescribeAccountConfigResult) GetAzureTenantID() string`

GetAzureTenantID returns the AzureTenantID field if non-nil, zero value otherwise.

### GetAzureTenantIDOk

`func (o *DescribeAccountConfigResult) GetAzureTenantIDOk() (*string, bool)`

GetAzureTenantIDOk returns a tuple with the AzureTenantID field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAzureTenantID

`func (o *DescribeAccountConfigResult) SetAzureTenantID(v string)`

SetAzureTenantID sets AzureTenantID field to given value.

### HasAzureTenantID

`func (o *DescribeAccountConfigResult) HasAzureTenantID() bool`

HasAzureTenantID returns a boolean if a field has been set.

### GetByoaInstanceIDs

`func (o *DescribeAccountConfigResult) GetByoaInstanceIDs() []string`

GetByoaInstanceIDs returns the ByoaInstanceIDs field if non-nil, zero value otherwise.

### GetByoaInstanceIDsOk

`func (o *DescribeAccountConfigResult) GetByoaInstanceIDsOk() (*[]string, bool)`

GetByoaInstanceIDsOk returns a tuple with the ByoaInstanceIDs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByoaInstanceIDs

`func (o *DescribeAccountConfigResult) SetByoaInstanceIDs(v []string)`

SetByoaInstanceIDs sets ByoaInstanceIDs field to given value.

### HasByoaInstanceIDs

`func (o *DescribeAccountConfigResult) HasByoaInstanceIDs() bool`

HasByoaInstanceIDs returns a boolean if a field has been set.

### GetCloudProviderId

`func (o *DescribeAccountConfigResult) GetCloudProviderId() string`

GetCloudProviderId returns the CloudProviderId field if non-nil, zero value otherwise.

### GetCloudProviderIdOk

`func (o *DescribeAccountConfigResult) GetCloudProviderIdOk() (*string, bool)`

GetCloudProviderIdOk returns a tuple with the CloudProviderId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCloudProviderId

`func (o *DescribeAccountConfigResult) SetCloudProviderId(v string)`

SetCloudProviderId sets CloudProviderId field to given value.


### GetCustomTags

`func (o *DescribeAccountConfigResult) GetCustomTags() []CustomTag`

GetCustomTags returns the CustomTags field if non-nil, zero value otherwise.

### GetCustomTagsOk

`func (o *DescribeAccountConfigResult) GetCustomTagsOk() (*[]CustomTag, bool)`

GetCustomTagsOk returns a tuple with the CustomTags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomTags

`func (o *DescribeAccountConfigResult) SetCustomTags(v []CustomTag)`

SetCustomTags sets CustomTags field to given value.

### HasCustomTags

`func (o *DescribeAccountConfigResult) HasCustomTags() bool`

HasCustomTags returns a boolean if a field has been set.

### GetDescription

`func (o *DescribeAccountConfigResult) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *DescribeAccountConfigResult) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *DescribeAccountConfigResult) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetGcpBootstrapShellCommand

`func (o *DescribeAccountConfigResult) GetGcpBootstrapShellCommand() string`

GetGcpBootstrapShellCommand returns the GcpBootstrapShellCommand field if non-nil, zero value otherwise.

### GetGcpBootstrapShellCommandOk

`func (o *DescribeAccountConfigResult) GetGcpBootstrapShellCommandOk() (*string, bool)`

GetGcpBootstrapShellCommandOk returns a tuple with the GcpBootstrapShellCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGcpBootstrapShellCommand

`func (o *DescribeAccountConfigResult) SetGcpBootstrapShellCommand(v string)`

SetGcpBootstrapShellCommand sets GcpBootstrapShellCommand field to given value.

### HasGcpBootstrapShellCommand

`func (o *DescribeAccountConfigResult) HasGcpBootstrapShellCommand() bool`

HasGcpBootstrapShellCommand returns a boolean if a field has been set.

### GetGcpDisconnectShellCommand

`func (o *DescribeAccountConfigResult) GetGcpDisconnectShellCommand() string`

GetGcpDisconnectShellCommand returns the GcpDisconnectShellCommand field if non-nil, zero value otherwise.

### GetGcpDisconnectShellCommandOk

`func (o *DescribeAccountConfigResult) GetGcpDisconnectShellCommandOk() (*string, bool)`

GetGcpDisconnectShellCommandOk returns a tuple with the GcpDisconnectShellCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGcpDisconnectShellCommand

`func (o *DescribeAccountConfigResult) SetGcpDisconnectShellCommand(v string)`

SetGcpDisconnectShellCommand sets GcpDisconnectShellCommand field to given value.

### HasGcpDisconnectShellCommand

`func (o *DescribeAccountConfigResult) HasGcpDisconnectShellCommand() bool`

HasGcpDisconnectShellCommand returns a boolean if a field has been set.

### GetGcpOffboardShellCommand

`func (o *DescribeAccountConfigResult) GetGcpOffboardShellCommand() string`

GetGcpOffboardShellCommand returns the GcpOffboardShellCommand field if non-nil, zero value otherwise.

### GetGcpOffboardShellCommandOk

`func (o *DescribeAccountConfigResult) GetGcpOffboardShellCommandOk() (*string, bool)`

GetGcpOffboardShellCommandOk returns a tuple with the GcpOffboardShellCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGcpOffboardShellCommand

`func (o *DescribeAccountConfigResult) SetGcpOffboardShellCommand(v string)`

SetGcpOffboardShellCommand sets GcpOffboardShellCommand field to given value.

### HasGcpOffboardShellCommand

`func (o *DescribeAccountConfigResult) HasGcpOffboardShellCommand() bool`

HasGcpOffboardShellCommand returns a boolean if a field has been set.

### GetGcpProjectID

`func (o *DescribeAccountConfigResult) GetGcpProjectID() string`

GetGcpProjectID returns the GcpProjectID field if non-nil, zero value otherwise.

### GetGcpProjectIDOk

`func (o *DescribeAccountConfigResult) GetGcpProjectIDOk() (*string, bool)`

GetGcpProjectIDOk returns a tuple with the GcpProjectID field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGcpProjectID

`func (o *DescribeAccountConfigResult) SetGcpProjectID(v string)`

SetGcpProjectID sets GcpProjectID field to given value.

### HasGcpProjectID

`func (o *DescribeAccountConfigResult) HasGcpProjectID() bool`

HasGcpProjectID returns a boolean if a field has been set.

### GetGcpProjectNumber

`func (o *DescribeAccountConfigResult) GetGcpProjectNumber() string`

GetGcpProjectNumber returns the GcpProjectNumber field if non-nil, zero value otherwise.

### GetGcpProjectNumberOk

`func (o *DescribeAccountConfigResult) GetGcpProjectNumberOk() (*string, bool)`

GetGcpProjectNumberOk returns a tuple with the GcpProjectNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGcpProjectNumber

`func (o *DescribeAccountConfigResult) SetGcpProjectNumber(v string)`

SetGcpProjectNumber sets GcpProjectNumber field to given value.

### HasGcpProjectNumber

`func (o *DescribeAccountConfigResult) HasGcpProjectNumber() bool`

HasGcpProjectNumber returns a boolean if a field has been set.

### GetGcpServiceAccountEmail

`func (o *DescribeAccountConfigResult) GetGcpServiceAccountEmail() string`

GetGcpServiceAccountEmail returns the GcpServiceAccountEmail field if non-nil, zero value otherwise.

### GetGcpServiceAccountEmailOk

`func (o *DescribeAccountConfigResult) GetGcpServiceAccountEmailOk() (*string, bool)`

GetGcpServiceAccountEmailOk returns a tuple with the GcpServiceAccountEmail field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGcpServiceAccountEmail

`func (o *DescribeAccountConfigResult) SetGcpServiceAccountEmail(v string)`

SetGcpServiceAccountEmail sets GcpServiceAccountEmail field to given value.

### HasGcpServiceAccountEmail

`func (o *DescribeAccountConfigResult) HasGcpServiceAccountEmail() bool`

HasGcpServiceAccountEmail returns a boolean if a field has been set.

### GetId

`func (o *DescribeAccountConfigResult) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *DescribeAccountConfigResult) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *DescribeAccountConfigResult) SetId(v string)`

SetId sets Id field to given value.


### GetIsDeploymentReady

`func (o *DescribeAccountConfigResult) GetIsDeploymentReady() bool`

GetIsDeploymentReady returns the IsDeploymentReady field if non-nil, zero value otherwise.

### GetIsDeploymentReadyOk

`func (o *DescribeAccountConfigResult) GetIsDeploymentReadyOk() (*bool, bool)`

GetIsDeploymentReadyOk returns a tuple with the IsDeploymentReady field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsDeploymentReady

`func (o *DescribeAccountConfigResult) SetIsDeploymentReady(v bool)`

SetIsDeploymentReady sets IsDeploymentReady field to given value.

### HasIsDeploymentReady

`func (o *DescribeAccountConfigResult) HasIsDeploymentReady() bool`

HasIsDeploymentReady returns a boolean if a field has been set.

### GetName

`func (o *DescribeAccountConfigResult) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *DescribeAccountConfigResult) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *DescribeAccountConfigResult) SetName(v string)`

SetName sets Name field to given value.


### GetNebiusBindings

`func (o *DescribeAccountConfigResult) GetNebiusBindings() []NebiusAccountBindingResult`

GetNebiusBindings returns the NebiusBindings field if non-nil, zero value otherwise.

### GetNebiusBindingsOk

`func (o *DescribeAccountConfigResult) GetNebiusBindingsOk() (*[]NebiusAccountBindingResult, bool)`

GetNebiusBindingsOk returns a tuple with the NebiusBindings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNebiusBindings

`func (o *DescribeAccountConfigResult) SetNebiusBindings(v []NebiusAccountBindingResult)`

SetNebiusBindings sets NebiusBindings field to given value.

### HasNebiusBindings

`func (o *DescribeAccountConfigResult) HasNebiusBindings() bool`

HasNebiusBindings returns a boolean if a field has been set.

### GetNebiusTenantID

`func (o *DescribeAccountConfigResult) GetNebiusTenantID() string`

GetNebiusTenantID returns the NebiusTenantID field if non-nil, zero value otherwise.

### GetNebiusTenantIDOk

`func (o *DescribeAccountConfigResult) GetNebiusTenantIDOk() (*string, bool)`

GetNebiusTenantIDOk returns a tuple with the NebiusTenantID field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNebiusTenantID

`func (o *DescribeAccountConfigResult) SetNebiusTenantID(v string)`

SetNebiusTenantID sets NebiusTenantID field to given value.

### HasNebiusTenantID

`func (o *DescribeAccountConfigResult) HasNebiusTenantID() bool`

HasNebiusTenantID returns a boolean if a field has been set.

### GetOciBootstrapShellCommand

`func (o *DescribeAccountConfigResult) GetOciBootstrapShellCommand() string`

GetOciBootstrapShellCommand returns the OciBootstrapShellCommand field if non-nil, zero value otherwise.

### GetOciBootstrapShellCommandOk

`func (o *DescribeAccountConfigResult) GetOciBootstrapShellCommandOk() (*string, bool)`

GetOciBootstrapShellCommandOk returns a tuple with the OciBootstrapShellCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOciBootstrapShellCommand

`func (o *DescribeAccountConfigResult) SetOciBootstrapShellCommand(v string)`

SetOciBootstrapShellCommand sets OciBootstrapShellCommand field to given value.

### HasOciBootstrapShellCommand

`func (o *DescribeAccountConfigResult) HasOciBootstrapShellCommand() bool`

HasOciBootstrapShellCommand returns a boolean if a field has been set.

### GetOciDisconnectShellCommand

`func (o *DescribeAccountConfigResult) GetOciDisconnectShellCommand() string`

GetOciDisconnectShellCommand returns the OciDisconnectShellCommand field if non-nil, zero value otherwise.

### GetOciDisconnectShellCommandOk

`func (o *DescribeAccountConfigResult) GetOciDisconnectShellCommandOk() (*string, bool)`

GetOciDisconnectShellCommandOk returns a tuple with the OciDisconnectShellCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOciDisconnectShellCommand

`func (o *DescribeAccountConfigResult) SetOciDisconnectShellCommand(v string)`

SetOciDisconnectShellCommand sets OciDisconnectShellCommand field to given value.

### HasOciDisconnectShellCommand

`func (o *DescribeAccountConfigResult) HasOciDisconnectShellCommand() bool`

HasOciDisconnectShellCommand returns a boolean if a field has been set.

### GetOciDomainID

`func (o *DescribeAccountConfigResult) GetOciDomainID() string`

GetOciDomainID returns the OciDomainID field if non-nil, zero value otherwise.

### GetOciDomainIDOk

`func (o *DescribeAccountConfigResult) GetOciDomainIDOk() (*string, bool)`

GetOciDomainIDOk returns a tuple with the OciDomainID field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOciDomainID

`func (o *DescribeAccountConfigResult) SetOciDomainID(v string)`

SetOciDomainID sets OciDomainID field to given value.

### HasOciDomainID

`func (o *DescribeAccountConfigResult) HasOciDomainID() bool`

HasOciDomainID returns a boolean if a field has been set.

### GetOciOffboardShellCommand

`func (o *DescribeAccountConfigResult) GetOciOffboardShellCommand() string`

GetOciOffboardShellCommand returns the OciOffboardShellCommand field if non-nil, zero value otherwise.

### GetOciOffboardShellCommandOk

`func (o *DescribeAccountConfigResult) GetOciOffboardShellCommandOk() (*string, bool)`

GetOciOffboardShellCommandOk returns a tuple with the OciOffboardShellCommand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOciOffboardShellCommand

`func (o *DescribeAccountConfigResult) SetOciOffboardShellCommand(v string)`

SetOciOffboardShellCommand sets OciOffboardShellCommand field to given value.

### HasOciOffboardShellCommand

`func (o *DescribeAccountConfigResult) HasOciOffboardShellCommand() bool`

HasOciOffboardShellCommand returns a boolean if a field has been set.

### GetOciTenancyID

`func (o *DescribeAccountConfigResult) GetOciTenancyID() string`

GetOciTenancyID returns the OciTenancyID field if non-nil, zero value otherwise.

### GetOciTenancyIDOk

`func (o *DescribeAccountConfigResult) GetOciTenancyIDOk() (*string, bool)`

GetOciTenancyIDOk returns a tuple with the OciTenancyID field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOciTenancyID

`func (o *DescribeAccountConfigResult) SetOciTenancyID(v string)`

SetOciTenancyID sets OciTenancyID field to given value.

### HasOciTenancyID

`func (o *DescribeAccountConfigResult) HasOciTenancyID() bool`

HasOciTenancyID returns a boolean if a field has been set.

### GetRequestedSettings

`func (o *DescribeAccountConfigResult) GetRequestedSettings() AccountConfigSettings`

GetRequestedSettings returns the RequestedSettings field if non-nil, zero value otherwise.

### GetRequestedSettingsOk

`func (o *DescribeAccountConfigResult) GetRequestedSettingsOk() (*AccountConfigSettings, bool)`

GetRequestedSettingsOk returns a tuple with the RequestedSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestedSettings

`func (o *DescribeAccountConfigResult) SetRequestedSettings(v AccountConfigSettings)`

SetRequestedSettings sets RequestedSettings field to given value.

### HasRequestedSettings

`func (o *DescribeAccountConfigResult) HasRequestedSettings() bool`

HasRequestedSettings returns a boolean if a field has been set.

### GetStatus

`func (o *DescribeAccountConfigResult) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *DescribeAccountConfigResult) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *DescribeAccountConfigResult) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetStatusMessage

`func (o *DescribeAccountConfigResult) GetStatusMessage() string`

GetStatusMessage returns the StatusMessage field if non-nil, zero value otherwise.

### GetStatusMessageOk

`func (o *DescribeAccountConfigResult) GetStatusMessageOk() (*string, bool)`

GetStatusMessageOk returns a tuple with the StatusMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusMessage

`func (o *DescribeAccountConfigResult) SetStatusMessage(v string)`

SetStatusMessage sets StatusMessage field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


