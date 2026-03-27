# Taskrouter V1 Event

```ts
const taskrouterV1EventApi = new TaskrouterV1EventApi(client);
```

## Class Name

`TaskrouterV1EventApi`

## Methods

* [Fetch Event](../../doc/controllers/taskrouter-v1-event.md#fetch-event)
* [List Event](../../doc/controllers/taskrouter-v1-event.md#list-event)


# Fetch Event

```ts
async fetchEvent(
  workspaceSid: string,
  sid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<Event>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `string` | Template, Required | The SID of the Workspace with the Event to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `sid` | `string` | Template, Required | The SID of the Event resource to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^EV[0-9a-fA-F]{32}$` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`Event`](../../doc/models/event.md).

## Example Usage

```ts
const workspaceSid = 'WorkspaceSid0';

const sid = 'Sid8';

try {
  const response = await taskrouterV1EventApi.fetchEvent(
    workspaceSid,
    sid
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


# List Event

```ts
async listEvent(
  workspaceSid: string,
  endDate?: string,
  eventType?: string,
  minutes?: number,
  reservationSid?: string,
  startDate?: string,
  taskQueueSid?: string,
  taskSid?: string,
  workerSid?: string,
  workflowSid?: string,
  taskChannel?: string,
  sid?: string,
  pageSize?: bigint,
  page?: number,
  pageToken?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ListEventResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `string` | Template, Required | The SID of the Workspace with the Events to read. Returns only the Events that pertain to the specified Workspace.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `endDate` | `string \| undefined` | Query, Optional | Only include Events that occurred on or before this date, specified in GMT as an [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date-time. |
| `eventType` | `string \| undefined` | Query, Optional | The type of Events to read. Returns only Events of the type specified. |
| `minutes` | `number \| undefined` | Query, Optional | The period of events to read in minutes. Returns only Events that occurred since this many minutes in the past. The default is `15` minutes. Task Attributes for Events occuring more 43,200 minutes ago will be redacted. |
| `reservationSid` | `string \| undefined` | Query, Optional | The SID of the Reservation with the Events to read. Returns only Events that pertain to the specified Reservation.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WR[0-9a-fA-F]{32}$` |
| `startDate` | `string \| undefined` | Query, Optional | Only include Events from on or after this date and time, specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. Task Attributes for Events older than 30 days will be redacted. |
| `taskQueueSid` | `string \| undefined` | Query, Optional | The SID of the TaskQueue with the Events to read. Returns only the Events that pertain to the specified TaskQueue.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WQ[0-9a-fA-F]{32}$` |
| `taskSid` | `string \| undefined` | Query, Optional | The SID of the Task with the Events to read. Returns only the Events that pertain to the specified Task.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WT[0-9a-fA-F]{32}$` |
| `workerSid` | `string \| undefined` | Query, Optional | The SID of the Worker with the Events to read. Returns only the Events that pertain to the specified Worker.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WK[0-9a-fA-F]{32}$` |
| `workflowSid` | `string \| undefined` | Query, Optional | The SID of the Workflow with the Events to read. Returns only the Events that pertain to the specified Workflow.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WW[0-9a-fA-F]{32}$` |
| `taskChannel` | `string \| undefined` | Query, Optional | The TaskChannel with the Events to read. Returns only the Events that pertain to the specified TaskChannel. |
| `sid` | `string \| undefined` | Query, Optional | The SID of the Event resource to read.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^EV[0-9a-fA-F]{32}$` |
| `pageSize` | `bigint \| undefined` | Query, Optional | How many resources to return in each list page. The default is 50, and the maximum is 1000.<br><br>**Constraints**: `>= 1`, `<= 1000` |
| `page` | `number \| undefined` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `string \| undefined` | Query, Optional | The page token. This is provided by the API. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ListEventResponse`](../../doc/models/list-event-response.md).

## Example Usage

```ts
const workspaceSid = 'WorkspaceSid0';

const endDate = '01/03/2008 00:00:00';

const eventType = 'reservation.created';

const reservationSid = 'WRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';

const startDate = '01/02/2008 00:00:00';

const taskQueueSid = 'WQaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';

const taskSid = 'WTaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';

const workerSid = 'WKaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';

const workflowSid = 'WWaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';

try {
  const response = await taskrouterV1EventApi.listEvent(
    workspaceSid,
    endDate,
    eventType,
    undefined,
    reservationSid,
    startDate,
    taskQueueSid,
    taskSid,
    workerSid,
    workflowSid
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

