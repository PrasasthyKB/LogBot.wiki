## Database design

### User Table
| Name | Type | Restrictions | Description | Link |
| --- | --- | --- | --- | --- |
| loginid | Int | Not Null | The unique login id attributed to each user |  |
| username | String | Not Null | A string representation of the name of the user |  |
| userid_email | String | Not Null | A string representation of the email of the user |  |
| timeStamp | TimeStamp | Not Null | The timestamp at which this document was inserted into the collection |  |

### Document Table
| Name | Type | Restrictions | Description | Link |
| --- | --- | --- | --- | --- |
| loginid | Int | Not Null | The unique login id attributed to the user that maps to this document showing ownership |  |
| documentid | Int | Not Null | The unique id of the document inserted into this collection which is mapped to the login id |  |
| documentcontent | String | String representation of the content present in this document  |  | |
| summaryOfDocument | String | String representation of the summary of this document  |  | |
| timeStamp | TimeStamp | Not Null | The timestamp at which this document was inserted into the collection |  |

### Chat-History Table
| Name | Type | Restrictions | Description | Link |
| --- | --- | --- | --- | --- |
| loginid | Int | Not Null | The unique login id attributed to the user that maps to this document showing ownership |  |
| chatid | Int | Not Null | The unique id of the chat done with logbot |  |
| query | String | Not Null | A string representation of query sent to the logbot |  |
| response | String | Not Null | A string representation of the response of the logbot |  |
| documentid | String | Not Null | The unique id of the document inserted into this collection |  |
| timeStamp | TimeStamp | Not Null | The timestamp at which this document was inserted into the collection |  |

### Small-Talk Table
| Name | Type | Restrictions | Description | Link |
| --- | --- | --- | --- | --- |
| tag | String | Not Null | String representation of the tag attributed to this small talk |  |
| patterns | Array<String> | Not Null | An array of string that represents the users small-talk |  |
| responses | Array<String> | Not Null | An array of string that represents the logbots response to a users small-talk |  |
| context | Array<String> | Not Null | An array of string that represents the context of the small-talk between the user and the logbot |  |