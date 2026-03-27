# Taskrouter V1 Workers Statistics

```ts
const taskrouterV1WorkersStatisticsApi = new TaskrouterV1WorkersStatisticsApi(client);
```

## Class Name

`TaskrouterV1WorkersStatisticsApi`


# Fetch Worker Statistics

```ts
async fetchWorkerStatistics(
  workspaceSid: string,
  minutes?: number,
  startDate?: string,
  endDate?: string,
  taskQueueSid?: string,
  taskQueueName?: string,
  friendlyName?: string,
  taskChannel?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<WorkerStatistics>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `string` | Template, Required | The SID of the Workspace with the Worker to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `minutes` | `number \| undefined` | Query, Optional | Only calculate statistics since this many minutes in the past. The default 15 minutes. This is helpful for displaying statistics for the last 15 minutes, 240 minutes (4 hours), and 480 minutes (8 hours) to see trends. |
| `startDate` | `string \| undefined` | Query, Optional | Only calculate statistics from this date and time and later, specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. |
| `endDate` | `string \| undefined` | Query, Optional | Only calculate statistics from this date and time and earlier, specified in GMT as an [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date-time. |
| `taskQueueSid` | `string \| undefined` | Query, Optional | The SID of the TaskQueue for which to fetch Worker statistics.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WQ[0-9a-fA-F]{32}$` |
| `taskQueueName` | `string \| undefined` | Query, Optional | The `friendly_name` of the TaskQueue for which to fetch Worker statistics. |
| `friendlyName` | `string \| undefined` | Query, Optional | Only include Workers with `friendly_name` values that match this parameter. |
| `taskChannel` | `string \| undefined` | Query, Optional | Only calculate statistics on this TaskChannel. Can be the TaskChannel's SID or its `unique_name`, such as `voice`, `sms`, or `default`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`WorkerStatistics`](../../doc/models/worker-statistics.md).

## Example Usage

```ts
const workspaceSid = 'WorkspaceSid0';

const minutes = 1;

const startDate = '01/02/2008 00:00:00';

const endDate = '01/02/2008 00:00:00';

try {
  const response = await taskrouterV1WorkersStatisticsApi.fetchWorkerStatistics(
    workspaceSid,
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

