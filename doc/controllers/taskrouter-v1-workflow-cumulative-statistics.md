# Taskrouter V1 Workflow Cumulative Statistics

```ts
const taskrouterV1WorkflowCumulativeStatisticsApi = new TaskrouterV1WorkflowCumulativeStatisticsApi(client);
```

## Class Name

`TaskrouterV1WorkflowCumulativeStatisticsApi`


# Fetch Workflow Cumulative Statistics

```ts
async fetchWorkflowCumulativeStatistics(
  workspaceSid: string,
  workflowSid: string,
  endDate?: string,
  minutes?: number,
  startDate?: string,
  taskChannel?: string,
  splitByWaitTime?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<WorkflowCumulativeStatistics>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `string` | Template, Required | The SID of the Workspace with the resource to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `workflowSid` | `string` | Template, Required | Returns the list of Tasks that are being controlled by the Workflow with the specified Sid value.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WW[0-9a-fA-F]{32}$` |
| `endDate` | `string \| undefined` | Query, Optional | Only include usage that occurred on or before this date, specified in GMT as an [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date-time. |
| `minutes` | `number \| undefined` | Query, Optional | Only calculate statistics since this many minutes in the past. The default 15 minutes. This is helpful for displaying statistics for the last 15 minutes, 240 minutes (4 hours), and 480 minutes (8 hours) to see trends. |
| `startDate` | `string \| undefined` | Query, Optional | Only calculate statistics from this date and time and later, specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. |
| `taskChannel` | `string \| undefined` | Query, Optional | Only calculate cumulative statistics on this TaskChannel. Can be the TaskChannel's SID or its `unique_name`, such as `voice`, `sms`, or `default`. |
| `splitByWaitTime` | `string \| undefined` | Query, Optional | A comma separated list of values that describes the thresholds, in seconds, to calculate statistics on. For each threshold specified, the number of Tasks canceled and reservations accepted above and below the specified thresholds in seconds are computed. For example, `5,30` would show splits of Tasks that were canceled or accepted before and after 5 seconds and before and after 30 seconds. This can be used to show short abandoned Tasks or Tasks that failed to meet an SLA. TaskRouter will calculate statistics on up to 10,000 Tasks for any given threshold. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`WorkflowCumulativeStatistics`](../../doc/models/workflow-cumulative-statistics.md).

## Example Usage

```ts
const workspaceSid = 'WorkspaceSid0';

const workflowSid = 'WorkflowSid4';

const endDate = '07/30/2015 20:00:00';

const startDate = '07/30/2015 20:00:00';

try {
  const response = await taskrouterV1WorkflowCumulativeStatisticsApi.fetchWorkflowCumulativeStatistics(
    workspaceSid,
    workflowSid,
    endDate,
    undefined,
    startDate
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

