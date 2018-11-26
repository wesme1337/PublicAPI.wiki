### Get Group Code Participants
`/api/teamgroups/{groupCode}/participants`
#### Supported Query Parameters
|Query Parameter|Description|
|---|---|
|`callback`|The value provided will wrap the payload as a JSONP-formatted response.|
|`version`|The version of the API desired. If no version parameter is provided, the API will default to the oldest supported version.|
#### Path Parameters
|Field|Description|
|---|---|
|`groupcode`| The group code created in the donordrive admin. |
#### Response format
On a successful HTTP Call, `200` OK will be returned with an object whose body will contain a group codes participant list.
#### Participant Group Code Object
