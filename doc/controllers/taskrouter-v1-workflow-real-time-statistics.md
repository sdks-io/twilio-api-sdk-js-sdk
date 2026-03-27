# Taskrouter V1 Workflow Real Time Statistics

```ts
const taskrouterV1WorkflowRealTimeStatisticsApi = new TaskrouterV1WorkflowRealTimeStatisticsApi(client);
```

## Class Name

`TaskrouterV1WorkflowRealTimeStatisticsApi`


# Fetch Workflow Real Time Statistics

```ts
async fetchWorkflowRealTimeStatistics(
  workspaceSid: string,
  workflowSid: string,
  taskChannel?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<WorkflowRealTimeStatistics>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `string` | Template, Required | The SID of the Workspace with the Workflow to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `workflowSid` | `string` | Template, Required | Returns the list of Tasks that are being controlled by the Workflow with the specified SID value.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WW[0-9a-fA-F]{32}$` |
| `taskChannel` | `string \| undefined` | Query, Optional | Only calculate real-time statistics on this TaskChannel. Can be the TaskChannel's SID or its `unique_name`, such as `voice`, `sms`, or `default`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`WorkflowRealTimeStatistics`](../../doc/models/workflow-real-time-statistics.md).

## Example Usage

```ts
const workspaceSid = 'WorkspaceSid0';

const workflowSid = 'WorkflowSid4';

const taskChannel = 'voice';

try {
  const response = await taskrouterV1WorkflowRealTimeStatisticsApi.fetchWorkflowRealTimeStatistics(
    workspaceSid,
    workflowSid,
    taskChannel
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```

