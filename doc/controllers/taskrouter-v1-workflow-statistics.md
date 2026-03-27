# Taskrouter V1 Workflow Statistics

```ts
const taskrouterV1WorkflowStatisticsApi = new TaskrouterV1WorkflowStatisticsApi(client);
```

## Class Name

`TaskrouterV1WorkflowStatisticsApi`


# Fetch Workflow Statistics

```ts
async fetchWorkflowStatistics(
  workspaceSid: string,
  workflowSid: string,
  minutes?: number,
  startDate?: string,
  endDate?: string,
  taskChannel?: string,
  splitByWaitTime?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<WorkflowStatistics>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `string` | Template, Required | The SID of the Workspace with the Workflow to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `workflowSid` | `string` | Template, Required | Returns the list of Tasks that are being controlled by the Workflow with the specified SID value.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WW[0-9a-fA-F]{32}$` |
| `minutes` | `number \| undefined` | Query, Optional | Only calculate statistics since this many minutes in the past. The default 15 minutes. This is helpful for displaying statistics for the last 15 minutes, 240 minutes (4 hours), and 480 minutes (8 hours) to see trends. |
| `startDate` | `string \| undefined` | Query, Optional | Only calculate statistics from this date and time and later, specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. |
| `endDate` | `string \| undefined` | Query, Optional | Only calculate statistics from this date and time and earlier, specified in GMT as an [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date-time. |
| `taskChannel` | `string \| undefined` | Query, Optional | Only calculate real-time statistics on this TaskChannel. Can be the TaskChannel's SID or its `unique_name`, such as `voice`, `sms`, or `default`. |
| `splitByWaitTime` | `string \| undefined` | Query, Optional | A comma separated list of values that describes the thresholds, in seconds, to calculate statistics on. For each threshold specified, the number of Tasks canceled and reservations accepted above and below the specified thresholds in seconds are computed. For example, `5,30` would show splits of Tasks that were canceled or accepted before and after 5 seconds and before and after 30 seconds. This can be used to show short abandoned Tasks or Tasks that failed to meet an SLA. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`WorkflowStatistics`](../../doc/models/workflow-statistics.md).

## Example Usage

```ts
const workspaceSid = 'WorkspaceSid0';

const workflowSid = 'WorkflowSid4';

const minutes = 1;

const startDate = '01/02/2008 00:00:00';

const endDate = '01/02/2008 00:00:00';

try {
  const response = await taskrouterV1WorkflowStatisticsApi.fetchWorkflowStatistics(
    workspaceSid,
    workflowSid,
    minutes,
    startDate,
    endDate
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

