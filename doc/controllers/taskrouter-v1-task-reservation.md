# Taskrouter V1 Task Reservation

```ts
const taskrouterV1TaskReservationApi = new TaskrouterV1TaskReservationApi(client);
```

## Class Name

`TaskrouterV1TaskReservationApi`

## Methods

* [List Task Reservation](../../doc/controllers/taskrouter-v1-task-reservation.md#list-task-reservation)
* [Fetch Task Reservation](../../doc/controllers/taskrouter-v1-task-reservation.md#fetch-task-reservation)
* [Update Task Reservation](../../doc/controllers/taskrouter-v1-task-reservation.md#update-task-reservation)


# List Task Reservation

Tasks reserved for workers

```ts
async listTaskReservation(
  workspaceSid: string,
  taskSid: string,
  reservationStatus?: TaskReservationStatus,
  workerSid?: string,
  pageSize?: bigint,
  page?: number,
  pageToken?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ListTaskReservationResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `string` | Template, Required | The SID of the Workspace with the TaskReservation resources to read.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `taskSid` | `string` | Template, Required | The SID of the reserved Task resource with the TaskReservation resources to read.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WT[0-9a-fA-F]{32}$` |
| `reservationStatus` | [`TaskReservationStatus \| undefined`](../../doc/models/task-reservation-status.md) | Query, Optional | Returns the list of reservations for a task with a specified ReservationStatus.  Can be: `pending`, `accepted`, `rejected`, or `timeout`. |
| `workerSid` | `string \| undefined` | Query, Optional | The SID of the reserved Worker resource to read.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WK[0-9a-fA-F]{32}$` |
| `pageSize` | `bigint \| undefined` | Query, Optional | How many resources to return in each list page. The default is 50, and the maximum is 1000.<br><br>**Constraints**: `>= 1`, `<= 1000` |
| `page` | `number \| undefined` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `string \| undefined` | Query, Optional | The page token. This is provided by the API. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ListTaskReservationResponse`](../../doc/models/list-task-reservation-response.md).

## Example Usage

```ts
const workspaceSid = 'WorkspaceSid0';

const taskSid = 'TaskSid8';

try {
  const response = await taskrouterV1TaskReservationApi.listTaskReservation(
    workspaceSid,
    taskSid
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

## Example Response *(as JSON)*

```json
{
  "meta": {
    "first_page_url": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Tasks/WTaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Reservations?PageSize=50&Page=0",
    "key": "reservations",
    "next_page_url": null,
    "page": 0,
    "page_size": 50,
    "previous_page_url": null,
    "url": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Tasks/WTaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Reservations?PageSize=50&Page=0"
  },
  "reservations": [
    {
      "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "date_created": "2014-05-14T10:50:02Z",
      "date_updated": "2014-05-15T16:03:42Z",
      "links": {
        "task": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Tasks/WTaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
        "worker": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Workers/WKaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
        "workspace": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
      },
      "reservation_status": "accepted",
      "sid": "WRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "task_sid": "WTaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "url": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Tasks/WTaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Reservations/WRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "worker_name": "Doug",
      "worker_sid": "WKaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "workspace_sid": "WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
    }
  ]
}
```


# Fetch Task Reservation

Tasks reserved for workers

```ts
async fetchTaskReservation(
  workspaceSid: string,
  taskSid: string,
  sid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TaskReservation>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `string` | Template, Required | The SID of the Workspace with the TaskReservation resource to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `taskSid` | `string` | Template, Required | The SID of the reserved Task resource with the TaskReservation resource to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WT[0-9a-fA-F]{32}$` |
| `sid` | `string` | Template, Required | The SID of the TaskReservation resource to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WR[0-9a-fA-F]{32}$` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TaskReservation`](../../doc/models/task-reservation.md).

## Example Usage

```ts
const workspaceSid = 'WorkspaceSid0';

const taskSid = 'TaskSid8';

const sid = 'Sid8';

try {
  const response = await taskrouterV1TaskReservationApi.fetchTaskReservation(
    workspaceSid,
    taskSid,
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

## Example Response *(as JSON)*

```json
{
  "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "date_created": "2014-05-14T10:50:02Z",
  "date_updated": "2014-05-15T16:03:42Z",
  "links": {
    "task": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Tasks/WTaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
    "worker": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Workers/WKaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
    "workspace": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
  },
  "reservation_status": "accepted",
  "sid": "WRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "task_sid": "WTaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "url": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Tasks/WTaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Reservations/WRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "worker_name": "Doug",
  "worker_sid": "WKaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "workspace_sid": "WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
}
```


# Update Task Reservation

Tasks reserved for workers

```ts
async updateTaskReservation(
  workspaceSid: string,
  taskSid: string,
  sid: string,
  ifMatch?: string,
  reservationStatus?: TaskReservationStatus,
  workerActivitySid?: string,
  instruction?: string,
  dequeuePostWorkActivitySid?: string,
  dequeueFrom?: string,
  dequeueRecord?: string,
  dequeueTimeout?: number,
  dequeueTo?: string,
  dequeueStatusCallbackUrl?: string,
  callFrom?: string,
  callRecord?: string,
  callTimeout?: number,
  callTo?: string,
  callUrl?: string,
  callStatusCallbackUrl?: string,
  callAccept?: boolean,
  redirectCallSid?: string,
  redirectAccept?: boolean,
  redirectUrl?: string,
  to?: string,
  from?: string,
  statusCallback?: string,
  statusCallbackMethod?: ConfigurationWebhookMethod,
  statusCallbackEvent?: TaskReservationCallStatus[],
  timeout?: number,
  record?: boolean,
  muted?: boolean,
  beep?: string,
  startConferenceOnEnter?: boolean,
  endConferenceOnExit?: boolean,
  waitUrl?: string,
  waitMethod?: ConfigurationWebhookMethod,
  earlyMedia?: boolean,
  maxParticipants?: number,
  conferenceStatusCallback?: string,
  conferenceStatusCallbackMethod?: ConfigurationWebhookMethod,
  conferenceStatusCallbackEvent?: TaskReservationConferenceEvent[],
  conferenceRecord?: string,
  conferenceTrim?: string,
  recordingChannels?: string,
  recordingStatusCallback?: string,
  recordingStatusCallbackMethod?: ConfigurationWebhookMethod,
  conferenceRecordingStatusCallback?: string,
  conferenceRecordingStatusCallbackMethod?: ConfigurationWebhookMethod,
  region?: string,
  sipAuthUsername?: string,
  sipAuthPassword?: string,
  dequeueStatusCallbackEvent?: string[],
  postWorkActivitySid?: string,
  supervisorMode?: TaskReservationSupervisorMode,
  supervisor?: string,
  endConferenceOnCustomerExit?: boolean,
  beepOnCustomerEntrance?: boolean,
  jitterBufferSize?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TaskReservation>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `string` | Template, Required | The SID of the Workspace with the TaskReservation resources to update.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `taskSid` | `string` | Template, Required | The SID of the reserved Task resource with the TaskReservation resources to update.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WT[0-9a-fA-F]{32}$` |
| `sid` | `string` | Template, Required | The SID of the TaskReservation resource to update.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WR[0-9a-fA-F]{32}$` |
| `ifMatch` | `string \| undefined` | Header, Optional | The If-Match HTTP request header |
| `reservationStatus` | [`TaskReservationStatus \| undefined`](../../doc/models/task-reservation-status.md) | Form, Optional | The current status of the reservation. Can be: `pending`, `accepted`, `rejected`, or `timeout`. |
| `workerActivitySid` | `string \| undefined` | Form, Optional | The new worker activity SID if rejecting a reservation.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WA[0-9a-fA-F]{32}$` |
| `instruction` | `string \| undefined` | Form, Optional | The assignment instruction for reservation. |
| `dequeuePostWorkActivitySid` | `string \| undefined` | Form, Optional | The SID of the Activity resource to start after executing a Dequeue instruction.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WA[0-9a-fA-F]{32}$` |
| `dequeueFrom` | `string \| undefined` | Form, Optional | The Caller ID of the call to the worker when executing a Dequeue instruction. |
| `dequeueRecord` | `string \| undefined` | Form, Optional | Whether to record both legs of a call when executing a Dequeue instruction or which leg to record. |
| `dequeueTimeout` | `number \| undefined` | Form, Optional | Timeout for call when executing a Dequeue instruction. |
| `dequeueTo` | `string \| undefined` | Form, Optional | The Contact URI of the worker when executing a Dequeue instruction. Can be the URI of the Twilio Client, the SIP URI for Programmable SIP, or the [E.164](https://www.twilio.com/docs/glossary/what-e164) formatted phone number, depending on the destination. |
| `dequeueStatusCallbackUrl` | `string \| undefined` | Form, Optional | The Callback URL for completed call event when executing a Dequeue instruction. |
| `callFrom` | `string \| undefined` | Form, Optional | The Caller ID of the outbound call when executing a Call instruction. |
| `callRecord` | `string \| undefined` | Form, Optional | Whether to record both legs of a call when executing a Call instruction or which leg to record. |
| `callTimeout` | `number \| undefined` | Form, Optional | Timeout for call when executing a Call instruction. |
| `callTo` | `string \| undefined` | Form, Optional | The Contact URI of the worker when executing a Call instruction.  Can be the URI of the Twilio Client, the SIP URI for Programmable SIP, or the [E.164](https://www.twilio.com/docs/glossary/what-e164) formatted phone number, depending on the destination. |
| `callUrl` | `string \| undefined` | Form, Optional | TwiML URI executed on answering the worker's leg as a result of the Call instruction. |
| `callStatusCallbackUrl` | `string \| undefined` | Form, Optional | The URL to call  for the completed call event when executing a Call instruction. |
| `callAccept` | `boolean \| undefined` | Form, Optional | Whether to accept a reservation when executing a Call instruction. |
| `redirectCallSid` | `string \| undefined` | Form, Optional | The Call SID of the call parked in the queue when executing a Redirect instruction.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^CA[0-9a-fA-F]{32}$` |
| `redirectAccept` | `boolean \| undefined` | Form, Optional | Whether the reservation should be accepted when executing a Redirect instruction. |
| `redirectUrl` | `string \| undefined` | Form, Optional | TwiML URI to redirect the call to when executing the Redirect instruction. |
| `to` | `string \| undefined` | Form, Optional | The Contact URI of the worker when executing a Conference instruction. Can be the URI of the Twilio Client, the SIP URI for Programmable SIP, or the [E.164](https://www.twilio.com/docs/glossary/what-e164) formatted phone number, depending on the destination. |
| `from` | `string \| undefined` | Form, Optional | The Caller ID of the call to the worker when executing a Conference instruction. |
| `statusCallback` | `string \| undefined` | Form, Optional | The URL we should call using the `status_callback_method` to send status information to your application. |
| `statusCallbackMethod` | [`ConfigurationWebhookMethod \| undefined`](../../doc/models/configuration-webhook-method.md) | Form, Optional | The HTTP method we should use to call `status_callback`. Can be: `POST` or `GET` and the default is `POST`. |
| `statusCallbackEvent` | [`TaskReservationCallStatus[] \| undefined`](../../doc/models/task-reservation-call-status.md) | Form, Optional | The call progress events that we will send to `status_callback`. Can be: `initiated`, `ringing`, `answered`, or `completed`. |
| `timeout` | `number \| undefined` | Form, Optional | Timeout for call when executing a Conference instruction. |
| `record` | `boolean \| undefined` | Form, Optional | Whether to record the participant and their conferences, including the time between conferences. The default is `false`. |
| `muted` | `boolean \| undefined` | Form, Optional | Whether the agent is muted in the conference. The default is `false`. |
| `beep` | `string \| undefined` | Form, Optional | Whether to play a notification beep when the participant joins or when to play a beep. Can be: `true`, `false`, `onEnter`, or `onExit`. The default value is `true`. |
| `startConferenceOnEnter` | `boolean \| undefined` | Form, Optional | Whether to start the conference when the participant joins, if it has not already started. The default is `true`. If `false` and the conference has not started, the participant is muted and hears background music until another participant starts the conference. |
| `endConferenceOnExit` | `boolean \| undefined` | Form, Optional | Whether to end the conference when the agent leaves. |
| `waitUrl` | `string \| undefined` | Form, Optional | The URL we should call using the `wait_method` for the music to play while participants are waiting for the conference to start. The default value is the URL of our standard hold music. [Learn more about hold music](https://www.twilio.com/labs/twimlets/holdmusic). |
| `waitMethod` | [`ConfigurationWebhookMethod \| undefined`](../../doc/models/configuration-webhook-method.md) | Form, Optional | The HTTP method we should use to call `wait_url`. Can be `GET` or `POST` and the default is `POST`. When using a static audio file, this should be `GET` so that we can cache the file. |
| `earlyMedia` | `boolean \| undefined` | Form, Optional | Whether to allow an agent to hear the state of the outbound call, including ringing or disconnect messages. The default is `true`. |
| `maxParticipants` | `number \| undefined` | Form, Optional | The maximum number of participants in the conference. Can be a positive integer from `2` to `250`. The default value is `250`. |
| `conferenceStatusCallback` | `string \| undefined` | Form, Optional | The URL we should call using the `conference_status_callback_method` when the conference events in `conference_status_callback_event` occur. Only the value set by the first participant to join the conference is used. Subsequent `conference_status_callback` values are ignored. |
| `conferenceStatusCallbackMethod` | [`ConfigurationWebhookMethod \| undefined`](../../doc/models/configuration-webhook-method.md) | Form, Optional | The HTTP method we should use to call `conference_status_callback`. Can be: `GET` or `POST` and defaults to `POST`. |
| `conferenceStatusCallbackEvent` | [`TaskReservationConferenceEvent[] \| undefined`](../../doc/models/task-reservation-conference-event.md) | Form, Optional | The conference status events that we will send to `conference_status_callback`. Can be: `start`, `end`, `join`, `leave`, `mute`, `hold`, `speaker`. |
| `conferenceRecord` | `string \| undefined` | Form, Optional | Whether to record the conference the participant is joining or when to record the conference. Can be: `true`, `false`, `record-from-start`, and `do-not-record`. The default value is `false`. |
| `conferenceTrim` | `string \| undefined` | Form, Optional | How to trim the leading and trailing silence from your recorded conference audio files. Can be: `trim-silence` or `do-not-trim` and defaults to `trim-silence`. |
| `recordingChannels` | `string \| undefined` | Form, Optional | The recording channels for the final recording. Can be: `mono` or `dual` and the default is `mono`. |
| `recordingStatusCallback` | `string \| undefined` | Form, Optional | The URL that we should call using the `recording_status_callback_method` when the recording status changes. |
| `recordingStatusCallbackMethod` | [`ConfigurationWebhookMethod \| undefined`](../../doc/models/configuration-webhook-method.md) | Form, Optional | The HTTP method we should use when we call `recording_status_callback`. Can be: `GET` or `POST` and defaults to `POST`. |
| `conferenceRecordingStatusCallback` | `string \| undefined` | Form, Optional | The URL we should call using the `conference_recording_status_callback_method` when the conference recording is available. |
| `conferenceRecordingStatusCallbackMethod` | [`ConfigurationWebhookMethod \| undefined`](../../doc/models/configuration-webhook-method.md) | Form, Optional | The HTTP method we should use to call `conference_recording_status_callback`. Can be: `GET` or `POST` and defaults to `POST`. |
| `region` | `string \| undefined` | Form, Optional | The [region](https://support.twilio.com/hc/en-us/articles/223132167-How-global-low-latency-routing-and-region-selection-work-for-conferences-and-Client-calls) where we should mix the recorded audio. Can be:`us1`, `us2`, `ie1`, `de1`, `sg1`, `br1`, `au1`, or `jp1`. |
| `sipAuthUsername` | `string \| undefined` | Form, Optional | The SIP username used for authentication. |
| `sipAuthPassword` | `string \| undefined` | Form, Optional | The SIP password for authentication. |
| `dequeueStatusCallbackEvent` | `string[] \| undefined` | Form, Optional | The Call progress events sent via webhooks as a result of a Dequeue instruction. |
| `postWorkActivitySid` | `string \| undefined` | Form, Optional | The new worker activity SID after executing a Conference instruction.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WA[0-9a-fA-F]{32}$` |
| `supervisorMode` | [`TaskReservationSupervisorMode \| undefined`](../../doc/models/task-reservation-supervisor-mode.md) | Form, Optional | - |
| `supervisor` | `string \| undefined` | Form, Optional | The Supervisor SID/URI when executing the Supervise instruction. |
| `endConferenceOnCustomerExit` | `boolean \| undefined` | Form, Optional | Whether to end the conference when the customer leaves. |
| `beepOnCustomerEntrance` | `boolean \| undefined` | Form, Optional | Whether to play a notification beep when the customer joins. |
| `jitterBufferSize` | `string \| undefined` | Form, Optional | The jitter buffer size for conference. Can be: `small`, `medium`, `large`, `off`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TaskReservation`](../../doc/models/task-reservation.md).

## Example Usage

```ts
const workspaceSid = 'WorkspaceSid0';

const taskSid = 'TaskSid8';

const sid = 'Sid8';

const reservationStatus = TaskReservationStatus.Accepted;

const instruction = 'supervise';

const supervisorMode = TaskReservationSupervisorMode.Monitor;

const supervisor = 'WKaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';

try {
  const response = await taskrouterV1TaskReservationApi.updateTaskReservation(
    workspaceSid,
    taskSid,
    sid,
    undefined,
    reservationStatus,
    undefined,
    instruction,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    supervisorMode,
    supervisor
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

## Example Response *(as JSON)*

```json
{
  "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "date_created": "2014-05-14T10:50:02Z",
  "date_updated": "2014-05-15T16:03:42Z",
  "links": {
    "task": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Tasks/WTaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
    "worker": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Workers/WKaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
    "workspace": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
  },
  "reservation_status": "accepted",
  "sid": "WRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "task_sid": "WTaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "url": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Tasks/WTaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Reservations/WRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "worker_name": "Doug",
  "worker_sid": "WKaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "workspace_sid": "WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
}
```

