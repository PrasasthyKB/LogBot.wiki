## Database design

### User Table
A user is an entity that can upload, edit and delete logfiles in the logbot corresponding to themselves. The user model contains basic details on the user, which can be updated to contain more data required for client applications.

| Name | Type | Restrictions | Description | Link | Characterisitics |
| --- | --- | --- | --- | --- | --- |
| loginid | Int | Not Null | The unique login id attributed to each user | Primary | Unique
| username | String | Not Null | A string representation of the name of the user | none | Default
| userid_email | String | Not Null | A string representation of the email of the user | none | Unique
| timeStamp | TimeStamp | Not Null | The timestamp at which this document was inserted into the collection | none | Default

### Document Table
The table contains details to uniquely identify the log files that are added to the logbot. Each document has a unique id which is mapped to the user id to show ownership of that document and to ensure only the owner has access to it. The table contains its content and summary.

| Name | Type | Restrictions | Description | Link | Characterisitics |
| --- | --- | --- | --- | --- | --- |
| loginid | Int | Not Null | The unique login id attributed to the user that maps to this document showing ownership | Foreign | Unique |
| documentid | Int | Not Null | The unique id of the document inserted into this collection which is mapped to the login id | Primary | Unique |
| documentcontent | String | Not Null |String representation of the content present in this document  | None | Default |
| summaryOfDocument | String | None | String representation of the summary of this document  | None | Default |
| timeStamp | TimeStamp | Not Null | The timestamp at which this document was inserted into the collection | None | Default |

### Chat-History Table
This table contains details related to the chat-history between a user and the logbot. Each chat is uniquely identifiable and is mapped to a single unique user. This table contains the chat history of the user and the logbot, the queries and the responses.

| Name | Type | Restrictions | Description | Link | Characterisitics |
| --- | --- | --- | --- | --- | --- |
| loginid | Int | Not Null | The unique login id attributed to the user that maps to this document showing ownership | Foreign | Unique
| chatid | Int | Not Null | The unique id of the chat done with logbot | Primary | Unique |
| query | String | Not Null | A string representation of query sent to the logbot | None | Default |
| response | String | Not Null | A string representation of the response of the logbot | None | Default |
| documentid | String | Not Null | The unique id of the document inserted into this collection | Foreign | Unique |
| timeStamp | TimeStamp | Not Null | The timestamp at which this document was inserted into the collection | None | Default |

### Small-Talk Table
This table contains the any small-talk that happens between a user and the logbot. It contains the tags which labels the chat, the patter submitted by the user, the response and the context of the conversation. This is a general purpose table and does not need to be mapped to any unique id.

| Name | Type | Restrictions | Description | Link | Characterisitics |
| --- | --- | --- | --- | --- | --- |
| tag | String | Not Null | String representation of the tag attributed to this small talk | Primary | Default |
| patterns | Array<String> | Not Null | An array of string that represents the users small-talk | Foreign | Default |
| responses | Array<String> | Not Null | An array of string that represents the logbots response to a users small-talk | None | Default |
| context | Array<String> | Not Null | An array of string that represents the context of the small-talk between the user and the logbot | None | Default |

![image](https://user-images.githubusercontent.com/42223121/218586032-1654227c-387f-47cf-b16b-a82b4509d952.png)
![image](https://user-images.githubusercontent.com/42223121/218585710-8b825043-7d5a-4cbf-a0f3-9b928bb92eed.png)
![image](https://user-images.githubusercontent.com/42223121/218585900-917de80a-e182-44ef-8473-e8b4179087ae.png)


# Resource Allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Database design and Implementation - Design & documentation | Talha_Zeeshan |  3 Hours | 
|Database design and Implementation - Code & Implementation |Kazi_Haque|  3 Hours | 
|Database design and Implementation - Design & documentation|justin_seby|  3 Hours | 
|Database design and Implementation - Code & Implementations | Prasasthy_Balasubramanian|  3 Hours | 
|||| 
