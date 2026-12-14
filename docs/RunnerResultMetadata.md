# RunnerResultMetadata

Metadata for a runner result file

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | the result filename | 
**size** | **int** | the result file size in bytes | 
**updated_date** | **str** | The update timestamp in milliseconds since epoch, represented as a string | 

## Example

```python
from cosmotech_api.models.runner_result_metadata import RunnerResultMetadata

# TODO update the JSON string below
json = "{}"
# create an instance of RunnerResultMetadata from a JSON string
runner_result_metadata_instance = RunnerResultMetadata.from_json(json)
# print the JSON string representation of the object
print(RunnerResultMetadata.to_json())

# convert the object into a dict
runner_result_metadata_dict = runner_result_metadata_instance.to_dict()
# create an instance of RunnerResultMetadata from a dict
runner_result_metadata_from_dict = RunnerResultMetadata.from_dict(runner_result_metadata_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


