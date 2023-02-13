## Database design

### User Table
A user is an entity that can upload, edit and delete logfiles in the logbot corresponding to themselves. The user model contains basic details on the user, which can be updated to contain more data required for client applications.

| Name | Type | Restrictions | Description | Link |
| --- | --- | --- | --- | --- |
| loginid | Int | Not Null | The unique login id attributed to each user |  |
| username | String | Not Null | A string representation of the name of the user |  |
| userid_email | String | Not Null | A string representation of the email of the user |  |
| timeStamp | TimeStamp | Not Null | The timestamp at which this document was inserted into the collection |  |

### Document Table
The table contains details to uniquely identify the log files that are added to the logbot. Each document has a unique id which is mapped to the user id to show ownership of that document and to ensure only the owner has access to it. The table contains its content and summary.

| Name | Type | Restrictions | Description | Link |
| --- | --- | --- | --- | --- |
| loginid | Int | Not Null | The unique login id attributed to the user that maps to this document showing ownership |  |
| documentid | Int | Not Null | The unique id of the document inserted into this collection which is mapped to the login id |  |
| documentcontent | String | String representation of the content present in this document  |  | |
| summaryOfDocument | String | String representation of the summary of this document  |  | |
| timeStamp | TimeStamp | Not Null | The timestamp at which this document was inserted into the collection |  |

### Chat-History Table
This table contains details related to the chat-history between a user and the logbot. Each chat is uniquely identifiable and is mapped to a single unique user. This table contains the chat history of the user and the logbot, the queries and the responses.

| Name | Type | Restrictions | Description | Link |
| --- | --- | --- | --- | --- |
| loginid | Int | Not Null | The unique login id attributed to the user that maps to this document showing ownership |  |
| chatid | Int | Not Null | The unique id of the chat done with logbot |  |
| query | String | Not Null | A string representation of query sent to the logbot |  |
| response | String | Not Null | A string representation of the response of the logbot |  |
| documentid | String | Not Null | The unique id of the document inserted into this collection |  |
| timeStamp | TimeStamp | Not Null | The timestamp at which this document was inserted into the collection |  |

### Small-Talk Table
This table contains the any small-talk that happens between a user and the logbot. It contains the tags which labels the chat, the patter submitted by the user, the response and the context of the conversation. This is a general purpose table and does not need to be mapped to any unique id.

| Name | Type | Restrictions | Description | Link |
| --- | --- | --- | --- | --- |
| tag | String | Not Null | String representation of the tag attributed to this small talk |  |
| patterns | Array<String> | Not Null | An array of string that represents the users small-talk |  |
| responses | Array<String> | Not Null | An array of string that represents the logbots response to a users small-talk |  |
| context | Array<String> | Not Null | An array of string that represents the context of the small-talk between the user and the logbot |  |


![image](https://user-images.githubusercontent.com/42223121/218582342-63cdb679-154c-4a59-aa54-3f12394ba48f.png)

![image](https://user-images.githubusercontent.com/42223121/218582579-508bc95c-21a6-47c7-aef5-ab35cb06c25e.png)



