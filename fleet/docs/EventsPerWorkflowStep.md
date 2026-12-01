# EventsPerWorkflowStep

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CheckpointSummary** | Pointer to [**DeploymentCheckpointSummary**](DeploymentCheckpointSummary.md) |  | [optional] 
**Events** | [**[]WorkflowEvent**](WorkflowEvent.md) | List of events for the step | 
**GroupName** | Pointer to **string** | Name of the workflow group containing the step. Validation system workflow tasks use Validation, custom workflow tasks use Custom workflow, and standard workflow steps use the step name. | [optional] 
**StepName** | **string** | The name of the workflow step. This is an open string: in addition to the built-in deployment steps (Bootstrap, Compute, Network, Storage, Deployment, Monitoring), authored DAG task names (e.g. applykafka) are valid values for custom and operator workflows. | 

## Methods

### NewEventsPerWorkflowStep

`func NewEventsPerWorkflowStep(events []WorkflowEvent, stepName string, ) *EventsPerWorkflowStep`

NewEventsPerWorkflowStep instantiates a new EventsPerWorkflowStep object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEventsPerWorkflowStepWithDefaults

`func NewEventsPerWorkflowStepWithDefaults() *EventsPerWorkflowStep`

NewEventsPerWorkflowStepWithDefaults instantiates a new EventsPerWorkflowStep object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCheckpointSummary

`func (o *EventsPerWorkflowStep) GetCheckpointSummary() DeploymentCheckpointSummary`

GetCheckpointSummary returns the CheckpointSummary field if non-nil, zero value otherwise.

### GetCheckpointSummaryOk

`func (o *EventsPerWorkflowStep) GetCheckpointSummaryOk() (*DeploymentCheckpointSummary, bool)`

GetCheckpointSummaryOk returns a tuple with the CheckpointSummary field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCheckpointSummary

`func (o *EventsPerWorkflowStep) SetCheckpointSummary(v DeploymentCheckpointSummary)`

SetCheckpointSummary sets CheckpointSummary field to given value.

### HasCheckpointSummary

`func (o *EventsPerWorkflowStep) HasCheckpointSummary() bool`

HasCheckpointSummary returns a boolean if a field has been set.

### GetEvents

`func (o *EventsPerWorkflowStep) GetEvents() []WorkflowEvent`

GetEvents returns the Events field if non-nil, zero value otherwise.

### GetEventsOk

`func (o *EventsPerWorkflowStep) GetEventsOk() (*[]WorkflowEvent, bool)`

GetEventsOk returns a tuple with the Events field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvents

`func (o *EventsPerWorkflowStep) SetEvents(v []WorkflowEvent)`

SetEvents sets Events field to given value.


### GetGroupName

`func (o *EventsPerWorkflowStep) GetGroupName() string`

GetGroupName returns the GroupName field if non-nil, zero value otherwise.

### GetGroupNameOk

`func (o *EventsPerWorkflowStep) GetGroupNameOk() (*string, bool)`

GetGroupNameOk returns a tuple with the GroupName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroupName

`func (o *EventsPerWorkflowStep) SetGroupName(v string)`

SetGroupName sets GroupName field to given value.

### HasGroupName

`func (o *EventsPerWorkflowStep) HasGroupName() bool`

HasGroupName returns a boolean if a field has been set.

### GetStepName

`func (o *EventsPerWorkflowStep) GetStepName() string`

GetStepName returns the StepName field if non-nil, zero value otherwise.

### GetStepNameOk

`func (o *EventsPerWorkflowStep) GetStepNameOk() (*string, bool)`

GetStepNameOk returns a tuple with the StepName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStepName

`func (o *EventsPerWorkflowStep) SetStepName(v string)`

SetStepName sets StepName field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


