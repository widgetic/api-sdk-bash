# CreateABTestRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [default to null]
**description** | **string** |  | [optional] [default to null]
**projectId** | **string** |  | [optional] [default to null]
**workspaceType** | **string** |  | [optional] [default to null]
**variants** | [**array[CreateABTestRequestVariantsInner]**](CreateABTestRequestVariantsInner.md) |  | [default to null]
**successMetrics** | **array[string]** |  | [optional] [default to null]
**primaryMetric** | **string** |  | [default to null]
**confidenceLevel** | **integer** |  | [optional] [default to 0.95]
**minSampleSize** | **integer** |  | [optional] [default to 1000]
**autoGraduate** | **boolean** |  | [optional] [default to true]
**graduationThreshold** | **integer** |  | [optional] [default to 0.95]
**startDate** | **string** |  | [optional] [default to null]
**endDate** | **string** |  | [optional] [default to null]
**durationDays** | **integer** |  | [optional] [default to null]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


