# Taskrouter V1 Workspace Real Time Statistics

```ts
const taskrouterV1WorkspaceRealTimeStatisticsApi = new TaskrouterV1WorkspaceRealTimeStatisticsApi(client);
```

## Class Name

`TaskrouterV1WorkspaceRealTimeStatisticsApi`


# Fetch Workspace Real Time Statistics

```ts
async fetchWorkspaceRealTimeStatistics(
  workspaceSid: string,
  taskChannel?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<WorkspaceRealTimeStatistics>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `string` | Template, Required | The SID of the Workspace to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `taskChannel` | `string \| undefined` | Query, Optional | Only calculate real-time statistics on this TaskChannel. Can be the TaskChannel's SID or its `unique_name`, such as `voice`, `sms`, or `default`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`WorkspaceRealTimeStatistics`](../../doc/models/workspace-real-time-statistics.md).

## Example Usage

```ts
const workspaceSid = 'WorkspaceSid0';

const taskChannel = 'voice';

try {
  const response = await taskrouterV1WorkspaceRealTimeStatisticsApi.fetchWorkspaceRealTimeStatistics(
    workspaceSid,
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

