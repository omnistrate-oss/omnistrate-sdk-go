# BuildWarning

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Code** | Pointer to **string** | The kind of problem that a build warning reports. New values may be added. UNRESOLVED_REFERENCE: a $sys, $var, $secret or resource reference in a workflow argument does not resolve for the verb. EXPRESSION_TEMPLATE: a value uses an Argo expression template ({{&#x3D; ... }}), which the workflow engine does not evaluate. MISSING_TEMPLATE_INPUT: a template declares an input that the task or workflow does not pass. TASK_OUTPUT_REFERENCE: a task argument reads an output that a completed dependency does not give. UNSUPPORTED_RESOURCE_FLAG: a resource template uses a flag that the dataplane agent rejects for the action. TEMPLATE_RENDER_ERROR: a field of a template does not render with the inputs of the template. | [optional] 
**Field** | Pointer to **string** | The path of the field that has the problem | [optional] 
**Message** | Pointer to **string** | A description of the problem | [optional] 
**ResourceName** | Pointer to **string** | The name of the resource whose workflow has the problem | [optional] 
**Task** | Pointer to **string** | The DAG task that runs the template. It is empty for a problem in the workflow arguments. | [optional] 
**Template** | Pointer to **string** | The template that has the problem | [optional] 
**Verb** | Pointer to **string** | The workflow as the spec names it, such as systemWorkflows.delete or customWorkflows[verb&#x3D;\&quot;switchover\&quot;] | [optional] 

## Methods

### NewBuildWarning

`func NewBuildWarning() *BuildWarning`

NewBuildWarning instantiates a new BuildWarning object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBuildWarningWithDefaults

`func NewBuildWarningWithDefaults() *BuildWarning`

NewBuildWarningWithDefaults instantiates a new BuildWarning object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCode

`func (o *BuildWarning) GetCode() string`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *BuildWarning) GetCodeOk() (*string, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *BuildWarning) SetCode(v string)`

SetCode sets Code field to given value.

### HasCode

`func (o *BuildWarning) HasCode() bool`

HasCode returns a boolean if a field has been set.

### GetField

`func (o *BuildWarning) GetField() string`

GetField returns the Field field if non-nil, zero value otherwise.

### GetFieldOk

`func (o *BuildWarning) GetFieldOk() (*string, bool)`

GetFieldOk returns a tuple with the Field field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetField

`func (o *BuildWarning) SetField(v string)`

SetField sets Field field to given value.

### HasField

`func (o *BuildWarning) HasField() bool`

HasField returns a boolean if a field has been set.

### GetMessage

`func (o *BuildWarning) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *BuildWarning) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *BuildWarning) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *BuildWarning) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### GetResourceName

`func (o *BuildWarning) GetResourceName() string`

GetResourceName returns the ResourceName field if non-nil, zero value otherwise.

### GetResourceNameOk

`func (o *BuildWarning) GetResourceNameOk() (*string, bool)`

GetResourceNameOk returns a tuple with the ResourceName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceName

`func (o *BuildWarning) SetResourceName(v string)`

SetResourceName sets ResourceName field to given value.

### HasResourceName

`func (o *BuildWarning) HasResourceName() bool`

HasResourceName returns a boolean if a field has been set.

### GetTask

`func (o *BuildWarning) GetTask() string`

GetTask returns the Task field if non-nil, zero value otherwise.

### GetTaskOk

`func (o *BuildWarning) GetTaskOk() (*string, bool)`

GetTaskOk returns a tuple with the Task field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTask

`func (o *BuildWarning) SetTask(v string)`

SetTask sets Task field to given value.

### HasTask

`func (o *BuildWarning) HasTask() bool`

HasTask returns a boolean if a field has been set.

### GetTemplate

`func (o *BuildWarning) GetTemplate() string`

GetTemplate returns the Template field if non-nil, zero value otherwise.

### GetTemplateOk

`func (o *BuildWarning) GetTemplateOk() (*string, bool)`

GetTemplateOk returns a tuple with the Template field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTemplate

`func (o *BuildWarning) SetTemplate(v string)`

SetTemplate sets Template field to given value.

### HasTemplate

`func (o *BuildWarning) HasTemplate() bool`

HasTemplate returns a boolean if a field has been set.

### GetVerb

`func (o *BuildWarning) GetVerb() string`

GetVerb returns the Verb field if non-nil, zero value otherwise.

### GetVerbOk

`func (o *BuildWarning) GetVerbOk() (*string, bool)`

GetVerbOk returns a tuple with the Verb field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVerb

`func (o *BuildWarning) SetVerb(v string)`

SetVerb sets Verb field to given value.

### HasVerb

`func (o *BuildWarning) HasVerb() bool`

HasVerb returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


