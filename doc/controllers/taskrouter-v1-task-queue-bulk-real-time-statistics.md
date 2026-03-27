# Taskrouter V1 Task Queue Bulk Real Time Statistics

```ts
const taskrouterV1TaskQueueBulkRealTimeStatisticsApi = new TaskrouterV1TaskQueueBulkRealTimeStatisticsApi(client);
```

## Class Name

`TaskrouterV1TaskQueueBulkRealTimeStatisticsApi`


# Create Task Queue Bulk Real Time Statistics

Fetch a Task Queue Real Time Statistics in bulk for the array of TaskQueue SIDs, support upto 50 in a request.

```ts
async createTaskQueueBulkRealTimeStatistics(
  workspaceSid: string,
  body?: unknown,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TaskQueueBulkRealTimeStatistics>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `string` | Template, Required | The unique SID identifier of the Workspace.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `body` | `unknown \| undefined` | Body, Optional | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TaskQueueBulkRealTimeStatistics`](../../doc/models/task-queue-bulk-real-time-statistics.md).

## Example Usage

```ts
const workspaceSid = 'WorkspaceSid0';

try {
  const response = await taskrouterV1TaskQueueBulkRealTimeStatisticsApi.createTaskQueueBulkRealTimeStatistics(workspaceSid);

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

## Example Response *(as JSON)*

```json
{
  "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "workspace_sid": "WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "url": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/TaskQueues/RealTimeStatistics",
  "task_queue_data": [
    {
      "task_queue_sid": "WQaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "longest_task_waiting_age": 100,
      "longest_task_waiting_sid": "WTaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "total_tasks": 100,
      "total_eligible_workers": 100,
      "total_available_workers": 100,
      "tasks_by_status": {
        "reserved": 0,
        "pending": 0,
        "assigned": 0,
        "wrapping": 0
      },
      "tasks_by_priority": {},
      "activity_statistics": [
        {
          "friendly_name": "Idle",
          "workers": 0,
          "sid": "WAaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
        },
        {
          "friendly_name": "Busy",
          "workers": 9,
          "sid": "WAaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
        },
        {
          "friendly_name": "Offline",
          "workers": 6,
          "sid": "WAaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
        },
        {
          "friendly_name": "Reserved",
          "workers": 0,
          "sid": "WAaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
        }
      ]
    }
  ],
  "task_queue_response_count": 100
}
```

