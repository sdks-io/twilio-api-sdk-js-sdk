# Taskrouter V1 Task Queue Cumulative Statistics

```ts
const taskrouterV1TaskQueueCumulativeStatisticsApi = new TaskrouterV1TaskQueueCumulativeStatisticsApi(client);
```

## Class Name

`TaskrouterV1TaskQueueCumulativeStatisticsApi`


# Fetch Task Queue Cumulative Statistics

```ts
async fetchTaskQueueCumulativeStatistics(
  workspaceSid: string,
  taskQueueSid: string,
  endDate?: string,
  minutes?: number,
  startDate?: string,
  taskChannel?: string,
  splitByWaitTime?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TaskQueueCumulative>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `string` | Template, Required | The SID of the Workspace with the TaskQueue to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `taskQueueSid` | `string` | Template, Required | The SID of the TaskQueue for which to fetch statistics.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WQ[0-9a-fA-F]{32}$` |
| `endDate` | `string \| undefined` | Query, Optional | Only calculate statistics from this date and time and earlier, specified in GMT as an [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date-time. |
| `minutes` | `number \| undefined` | Query, Optional | Only calculate statistics since this many minutes in the past. The default is 15 minutes. |
| `startDate` | `string \| undefined` | Query, Optional | Only calculate statistics from this date and time and later, specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. |
| `taskChannel` | `string \| undefined` | Query, Optional | Only calculate cumulative statistics on this TaskChannel. Can be the TaskChannel's SID or its `unique_name`, such as `voice`, `sms`, or `default`. |
| `splitByWaitTime` | `string \| undefined` | Query, Optional | A comma separated list of values that describes the thresholds, in seconds, to calculate statistics on. For each threshold specified, the number of Tasks canceled and reservations accepted above and below the specified thresholds in seconds are computed. TaskRouter will calculate statistics on up to 10,000 Tasks/Reservations for any given threshold. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TaskQueueCumulative`](../../doc/models/task-queue-cumulative.md).

## Example Usage

```ts
const workspaceSid = 'WorkspaceSid0';

const taskQueueSid = 'TaskQueueSid8';

const endDate = '07/30/2015 20:00:00';

const startDate = '07/30/2015 20:00:00';

try {
  const response = await taskrouterV1TaskQueueCumulativeStatisticsApi.fetchTaskQueueCumulativeStatistics(
    workspaceSid,
    taskQueueSid,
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

