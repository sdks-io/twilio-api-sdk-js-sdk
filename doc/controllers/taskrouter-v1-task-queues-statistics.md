# Taskrouter V1 Task Queues Statistics

```ts
const taskrouterV1TaskQueuesStatisticsApi = new TaskrouterV1TaskQueuesStatisticsApi(client);
```

## Class Name

`TaskrouterV1TaskQueuesStatisticsApi`


# List Task Queues Statistics

```ts
async listTaskQueuesStatistics(
  workspaceSid: string,
  endDate?: string,
  friendlyName?: string,
  minutes?: number,
  startDate?: string,
  taskChannel?: string,
  splitByWaitTime?: string,
  pageSize?: bigint,
  page?: number,
  pageToken?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ListTaskQueuesStatisticsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `string` | Template, Required | The SID of the Workspace with the TaskQueues to read.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `endDate` | `string \| undefined` | Query, Optional | Only calculate statistics from this date and time and earlier, specified in GMT as an [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date-time. |
| `friendlyName` | `string \| undefined` | Query, Optional | The `friendly_name` of the TaskQueue statistics to read. |
| `minutes` | `number \| undefined` | Query, Optional | Only calculate statistics since this many minutes in the past. The default is 15 minutes. |
| `startDate` | `string \| undefined` | Query, Optional | Only calculate statistics from this date and time and later, specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. |
| `taskChannel` | `string \| undefined` | Query, Optional | Only calculate statistics on this TaskChannel. Can be the TaskChannel's SID or its `unique_name`, such as `voice`, `sms`, or `default`. |
| `splitByWaitTime` | `string \| undefined` | Query, Optional | A comma separated list of values that describes the thresholds, in seconds, to calculate statistics on. For each threshold specified, the number of Tasks canceled and reservations accepted above and below the specified thresholds in seconds are computed. |
| `pageSize` | `bigint \| undefined` | Query, Optional | How many resources to return in each list page. The default is 50, and the maximum is 1000.<br><br>**Constraints**: `>= 1`, `<= 1000` |
| `page` | `number \| undefined` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `string \| undefined` | Query, Optional | The page token. This is provided by the API. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ListTaskQueuesStatisticsResponse`](../../doc/models/list-task-queues-statistics-response.md).

## Example Usage

```ts
const workspaceSid = 'WorkspaceSid0';

const endDate = '01/02/2008 00:00:00';

const friendlyName = 'friendly_name';

const minutes = 1;

const startDate = '01/02/2008 00:00:00';

try {
  const response = await taskrouterV1TaskQueuesStatisticsApi.listTaskQueuesStatistics(
    workspaceSid,
    endDate,
    friendlyName,
    minutes,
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

