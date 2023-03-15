# RESTful API implementation

## List of implemented resources


---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*

|  Resource name       | Resource url | Resource description | Supported Methods    | Implemented |
|:-------------------: |:------------:|:--------------------:|:--------------------:|:-----------:|
|  UploadFile  |       /api/uploaddocument/uploadfile/       |        User uploading the document              |                POST      |      Yes       |
|GenSumm       |     /api/generatesummary/GenSumm/         |       Summery generation of the log file               |         POST             |       Yes      |
|GenTag     |         /api/generatetag/GenTag/     |      Tag generation (Anomaly detected/ No Anomaly)                |         POST             |       Yes      |
|DelDoc      |       /api/deletedocall/DelDoc/       |     Delete the document                 |            DELETE          |   Yes          |
|DelSumm    |     /api/generatesummary/GenSumm/         |           Delete the Summary           |          DELETE            |          Yes   |
|DelTag       |    /api/generatetag/GenTag/          |          Delete the tag            |             DELETE         |      Yes       |
|SignUp      |      /api/authentication/signup/        |       Create profile               |            POST          |        Yes     |
|Login       |        /api/authentication/login/      |            For users who have already logged in, the system will allow access to chat history that includes the most recent 15 queries and responses. Additionally, users will be able to load all the historical files, including the summary and tag information associated with each document.          |            GET          |       Yes      |
|ReloadDoc       |       /api/reloaddocchat/ReloadDoc/       |         Reload a document and access its chat history             |              GET|     Yes        |
|UpdateSum      |       /api/updatesum/UpdateSum/       |              Update the summary data        |         PATCH             |        Yes     |
|UpdateTag       |       /api/updatetag/UpdateTag/       |              Update the tag        |         PATCH             |        Yes     |
|QueriesRes       |       /api/chatwindowQ/QueriesRes/       |               queries and responses      |   POST            |      Yes     |

---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

</details>

---
:pencil2: *Most important part of this section is completing the implementation. Write down here a short reflection on which are the main errors you have solved thanks to the functional tests.*

---

## REST conformance

This section provides a detailed description of how our API adheres to the REST principles of Addressability, Uniform interface, and Statelessness.
1. Addressability : The addressability principle in REST mandates that every resource should have a unique and addressable URI. This means that each resource in the above table, such as "UploadFile," "GenSumm," "DelDoc," and so on, has a specific and unique identifier that can be accessed using a URL. When a client needs to interact with a particular resource, it can send an HTTP request to the corresponding URI associated with that resource. For instance, if a client wants to upload a document, it can send an HTTP GET request to the "UploadFile" URI "/api/uploaddocument/uploadfile/".

   The addressability principle ensures that each resource in the API can be uniquely identified and accessed by clients, making it easier to retrieve, modify, or delete resources. Furthermore, because each resource has a unique URI, clients can cache the response, allowing for faster and more efficient retrieval of resources in the future.

2. Uniform Interface : In REST, the uniform interface principle mandates the use of a standardized set of methods for interacting with web resources. It requires that the actions taken on resources in a RESTful API must be based on standard HTTP methods. These methods are defined by the HTTP protocol and include GET, PUT, POST, and DELETE. By adhering to these standard methods, RESTful APIs ensure that actions on resources work consistently across different APIs.
   
   The resources we have defined adhere to the standard usage of HTTP methods, where GET retrieves the resource (or a list of resources for a collection), DELETE removes the resource, PUT replaces the existing resource, and POST adds a new resource to the collection it is called on. As an illustration, the HTTP method allowed for the "DelDoc" resource is DELETE.


3. Statelessness : In this project, JWT is used to achieve statelessness by eliminating the need for server-side management. In contract with traditional applications, with JWT, all necessary user data is contained within the token itself, which is sent with each request from client to server. JWT eliminates the need for server-side session data storage as it contains all required information for authentication and authorization. This approach results in a stateless implementation, which eliminates the need for session management and server-side state data storage. 

    This makes the system stateless, which simplifies scaling and reduces the chances of session-related bugs. Since the server does not need to maintain any session data, it becomes easier to scale the application horizontally by adding more servers to the system. Furthermore, by eliminating the need for session data, session-related bugs such as session hijacking, timing attacks, and race conditions are also eliminated.
---


### URL Converters

---

:pencil2: *Write your text here*

---

### Schema Validation

---

:pencil2: *Write your text here*

---

### Caching

---

Caching is to be used in the UserItem resources only because those are the resources that wouldn't need to be changed or updated regularly once they are added. We used a SimpleCache type of cache because it uses a local Python dictionary for caching

---

### Authentication
For our API, We have used JWT-based authentication. JWT stands for JSON Web Token, and it is a compact, URL-safe means of representing claims to be transferred between two parties. JWTs are often used as a means of authentication and authorization in web applications.

When a user log in, the server generates a JWT token containing the information about the user (In our case User ID). The token is sent back t the client where it is stored in a cookie or in local storage. For each subsequent request user makes, the JWT token is sent back to the server side as part of the request header. The server then verifies the authenticity of the token and, if valid grants the user access. 

Benefits of JWT-based authentication: Stateless, Scalable, Secure, and Portable due to containing all necessary information for authentication and authorization, simplifying scaling and reducing session-related bugs, being signed and optionally encrypted with a secret key, and being self-contained for easy transfer between systems.



---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Group Meetings|All|4 Hours| 
|Coding & Implementation | Talha_Zeeshan |  6 Hours | 
|Coding & Implementation |Prasasthy_Balasubramanian|  6 Hours | 
|Testing and documentation |justin_seby|  5 Hours | 
|Documentation|Kazi_Haque |  2 Hours | 
|||| 


