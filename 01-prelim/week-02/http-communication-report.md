# HTTP Communication Report

## A. Student Information

- Student Name: Ivy Katrina C. Agoo
- Course and Section: BSIT-3
- Subject: Web Systems and Technologies
- Activity Title: Hands-On Activity 02 – HTTP Requests and Postman API Testing
- Date Performed: 12/18/2026


## B. Browser HTTP Communication Inspection

| HTTP Information | Actual Observation |
|---|---|
| Request URL | https://jsonplaceholder.typicode.com/todos/1 |
| Request Method | GET |
| HTTP Status Code | 200 OK |
| Content-Type | application/json; charset=utf-8 |
| Request Duration | 234 ms |
| Request Headers | `Accept-Encoding: gzip, deflate, br, zstd`<br>`Accept-Language: en-US,en;q=0.9`<br>`Cache-Control: no-cache`<br>`User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Safari/537.36` |
| Response Headers | `Content-Type: application/json; charset=utf-8`<br>`Server: cloudflare`<br>`Cache-Control: max-age=43200`<br>`Content-Encoding: zstd`<br>`Date: Fri, 18 Dec 2026 02:27:59 GMT` |
| Response Body | `{ "userId": 1, "id": 1, "title": "delectus aut autem", "completed": false }` |

## Response Body Properties

| Property | Data Type | Description |
|---|---|---|
| userId | Number | User associated with the task |
| id | Number | Unique task identifier |
| title | String | Task description or title |
| completed | Boolean | Whether the task is completed |

## C. HTTP API Testing Results

| No. | Method | Endpoint | Purpose | Expected | Actual | Response Description |
|---|---|---|---|---|---|---|
| 1 | GET | /todos | Retrieve all tasks | 200 | 200 OK | Returned a JSON array of task records. |
| 2 | GET | /todos/1 | Retrieve one task | 200 | 200 OK | Returned one task object with id 1, title "delectus aut autem" and completed false. |
| 3 | POST | /todos | Create a task | 201 | 201 Created | Returned the data I submitted plus a new generated id of 201. |
| 4 | PUT | /todos/1 | Replace task information | 200 | 200 OK | Returned the full task with the title "Updated WST Laboratory Task" and completed true. |
| 5 | PATCH | /todos/1 | Update task status | 200 | 200 OK | Returned the task with completed true. The other properties were still there, and the title was the original one. |
| 6 | DELETE | /todos/1 | Delete a task | 200 | 200 OK | Returned an empty object {}. |
| 7 | GET | /todos/99999 | Retrieve nonexistent task | 404 | 404 Not Found | Returned an empty object {} because task 99999 does not exist. |

All actual status codes matched the expected status codes. The 404 for the nonexistent task was expected, so it counts as a successful error-handling test.

## D. Individual Request Documentation

## Request 01 – GET All Tasks

### Request Information
- HTTP Method: GET
- Request URL: https://jsonplaceholder.typicode.com/todos (`{{base_url}}/todos`)
- Purpose: Retrieve all tasks
- Request Headers: Default Postman headers (no custom headers added)
- Expected Status Code: 200 OK
- Actual Status Code: 200 OK
- Response Time: 242 ms
- Response Size: 4.79 KB

### Request Body
Not applicable.

### Response Body
Representative excerpt (the full response is a long list of tasks):
```json
[
  { "userId": 1, "id": 1, "title": "delectus aut autem", "completed": false },
  { "userId": 1, "id": 2, "title": "quis ut nam facilis et officia qui", "completed": false },
  { "userId": 1, "id": 3, "title": "fugiat veniam minus", "completed": false }
]
```

### Response Description
GET is used to ask the server for data without changing anything. The response is a JSON **array** (it starts with `[`). Each task has four properties: `userId`, `id`, `title` and `completed`. I got status 200 OK. A GET request does not need a request body.

### Screenshot
![GET All Tasks](screenshots/04-get-all-tasks.png)

## Request 02 – GET Single Task

### Request Information
- HTTP Method: GET
- Request URL: https://jsonplaceholder.typicode.com/todos/1 (`{{base_url}}/todos/1`)
- Purpose: Retrieve one task
- Request Headers: Default Postman headers (no custom headers added)
- Expected Status Code: 200 OK
- Actual Status Code: 200 OK
- Response Time: 75 ms
- Response Size: 1.14 KB

### Request Body
Not applicable.

### Response Body
```json
{
  "userId": 1,
  "id": 1,
  "title": "delectus aut autem",
  "completed": false
}
```

### Response Description
The server returned one task as a JSON **object**. The values were userId 1, id 1, title "delectus aut autem" and completed false, with status 200 OK. Getting all tasks returns a list of many tasks, but getting a single task returns only the one task whose id is in the URL.

### Screenshot
![GET Single Task](screenshots/05-get-single-task.png)

## Request 03 – POST Create Task

### Request Information
- HTTP Method: POST
- Request URL: https://jsonplaceholder.typicode.com/todos (`{{base_url}}/todos`)
- Purpose: Create a task
- Request Headers: Content-Type: application/json
- Expected Status Code: 201 Created
- Actual Status Code: 201 Created
- Response Time: 471 ms
- Response Size: 1.09 KB

### Request Body
```json
{
  "userId": 1,
  "title": "Complete WST Week 2 Laboratory",
  "completed": false
}
```

### Response Body
```json
{
  "userId": 1,
  "title": "Complete WST Week 2 Laboratory",
  "completed": false,
  "id": 201
}
```

### Response Description
POST is used to send new data to the server so it can create a new resource. I submitted a userId, a title and a completed value. The server sent the same data back with a new property, `id`, with the value 201. I used `application/json` so the server knows the body is JSON. The status 201 Created means a new resource was created. JSONPlaceholder only pretends to save it.

### Screenshot
![POST Create Task](screenshots/06-post-create-task.png)

## Request 04 – PUT Update Task

### Request Information
- HTTP Method: PUT
- Request URL: https://jsonplaceholder.typicode.com/todos/1 (`{{base_url}}/todos/1`)
- Purpose: Replace task information
- Request Headers: Content-Type: application/json
- Expected Status Code: 200 OK
- Actual Status Code: 200 OK
- Response Time: 942 ms
- Response Size: 977 B

### Request Body
```json
{
  "userId": 1,
  "id": 1,
  "title": "Updated WST Laboratory Task",
  "completed": true
}
```

### Response Body
```json
{
  "userId": 1,
  "id": 1,
  "title": "Updated WST Laboratory Task",
  "completed": true
}
```

### Response Description
PUT sends the complete task, so it is used to replace the whole task instead of changing only a part. The `title` changed from "delectus aut autem" to "Updated WST Laboratory Task", and `completed` changed from false to true. The `userId` (1) and `id` (1) stayed the same. The change is only simulated and is not saved.

### Screenshot
![PUT Update Task](screenshots/07-put-update-task.png)

## Request 05 – PATCH Update Task Status

### Request Information
- HTTP Method: PATCH
- Request URL: https://jsonplaceholder.typicode.com/todos/1 (`{{base_url}}/todos/1`)
- Purpose: Update task status
- Request Headers: Content-Type: application/json
- Expected Status Code: 200 OK
- Actual Status Code: 200 OK
- Response Time: 502 ms
- Response Size: 965 B

### Request Body
```json
{
  "completed": true
}
```

### Response Body
```json
{
  "userId": 1,
  "id": 1,
  "title": "delectus aut autem",
  "completed": true
}
```

### Response Description
PATCH is used to change only part of a resource. I submitted only one property, `completed`. The response shows `completed` as true, and the other properties (`userId`, `id` and `title`) are still there. The title is the original one because the earlier PUT was not really saved. PUT sends the whole task, but PATCH sends only the property to change, so PATCH is the right method for changing only the completion status.

### Screenshot
![PATCH Update Task Status](screenshots/08-patch-update-task.png)

## Request 06 – DELETE Task

### Request Information
- HTTP Method: DELETE
- Request URL: https://jsonplaceholder.typicode.com/todos/1 (`{{base_url}}/todos/1`)
- Purpose: Delete a task
- Request Headers: Default Postman headers (no custom headers added)
- Expected Status Code: 200 OK
- Actual Status Code: 200 OK
- Response Time: 804 ms
- Response Size: 898 B

### Request Body
Not applicable.

### Response Body
```json
{}
```

### Response Description
DELETE asks the server to remove a resource. I got status 200 OK and an empty object. After that I sent GET Single Task again, and task 1 was still returned with status 200 OK (275 ms, 1.14 KB). JSONPlaceholder does not permanently remove data. It only pretends to delete it, because it is a shared testing API.

### Screenshot
![DELETE Task](screenshots/09-delete-task.png)

### DELETE Verification
![DELETE Verification](screenshots/10-delete-verification.png)

## Request 07 – GET Nonexistent Task

### Request Information
- HTTP Method: GET
- Request URL: https://jsonplaceholder.typicode.com/todos/99999 (`{{base_url}}/todos/99999`)
- Purpose: Retrieve nonexistent task
- Request Headers: Default Postman headers (no custom headers added)
- Expected Status Code: 404 Not Found
- Actual Status Code: 404 Not Found
- Response Time: 526 ms
- Response Size: 897 B

### Request Body
Not applicable.

### Response Body
```json
{}
```

### Response Description
The server returned 404 because there is no task with the id 99999. A 200 status means the request worked and the data was found, but a 404 status means the server could not find what I asked for. A 404 does not mean the server is offline, because the server still answered. A web application should show a clear message such as "Task not found" instead of crashing or showing a blank page.

### Screenshot
![GET Nonexistent Task](screenshots/11-get-nonexistent-task.png)
## E. HTTP Status Code Interpretation

| Status | Meaning (in my own words) | Requests that returned it |
|---|---|---|
| 200 OK | The server understood my request and processed it successfully. | GET All Tasks, GET Single Task, PUT Update Task, PATCH Update Task Status, DELETE Task (and the GET after DELETE) |
| 201 Created | The request worked and a new resource was created. | POST Create Task |
| 404 Not Found | The server is working, but it could not find the resource I asked for. | GET Nonexistent Task |

## F. HTTP Method Analysis

**1. What is the difference between GET and POST?**
GET is used to get data from the server, and it does not change anything. POST sends data in the request body so the server can create something new. In my test, GET All Tasks returned a list, while POST Create Task returned 201 Created with a new id.

**2. What is the difference between PUT and PATCH?**
PUT sends the complete task and replaces the whole thing. PATCH sends only the property that needs to change. In my tests, PUT sent four properties, but PATCH sent only `completed`.

**3. What happens when a DELETE request is sent?**
A DELETE request asks the server to remove the resource at that URL. I got 200 OK and an empty object `{}`. In JSONPlaceholder nothing was really removed, because GET Single Task still returned task 1 afterward.

**4. What is the purpose of Content-Type?**
Content-Type tells the receiver what kind of data is in the body. For POST, PUT and PATCH I used `application/json` so the server knows the body is JSON. The server's response also had `Content-Type: application/json; charset=utf-8`.

**5. Why is it important to interpret HTTP status codes?**
Status codes tell us quickly whether a request worked, failed, or created something. A developer can use them to decide what the application should do next. For example, I got 200, 201 and 404 in my tests, and each one meant something different.

**6. What is the difference between a JSON array and a JSON object?**
A JSON array is a list of items inside square brackets `[ ]`. A JSON object is a group of key and value pairs inside curly braces `{ }`. GET All Tasks returned an array, and GET Single Task returned an object.

**7. Why are JSONPlaceholder changes not permanently saved?**
JSONPlaceholder is a fake public API made for testing and practice. It only pretends to save changes and sends back a realistic response. If everyone's changes were saved, the data would get messy for all users.

**8. What is the difference between an HTTP request and response?**
A request is what the client sends to the server, and it has a method, a URL, headers and sometimes a body. A response is what the server sends back, with a status code, headers and a body. In my browser test, the request was GET /todos/1 and the response was 200 OK with JSON.

**9. What is the difference between HTTP and HTTPS?**
HTTPS is HTTP with encryption, so the data sent between the client and server is protected. Plain HTTP sends the data without protection, so others could read or change it. All my tests used `https://jsonplaceholder.typicode.com`.

**10. Why is API testing important before integration into a web application?**
Testing shows that the API works and what kind of data it returns before I build the application on top of it. It helps me find mistakes early, like a wrong URL or a wrong method. I also learned what status codes and JSON to expect.

## G. HTTP Communication Process

I used my POST Create Task request to follow the whole process:

1. **Client:** Postman is the client. It sent the request.
2. **HTTP Request:** The method was POST, the URL was `https://jsonplaceholder.typicode.com/todos`, the header was `Content-Type: application/json`, and the body was the JSON with userId, title and completed.
3. **Web Server / REST API:** JSONPlaceholder received the request and processed it. It did not really save the data because it only simulates the operation.
4. **HTTP Response:** The server sent back a status of `201 Created`, response headers, and a JSON body with the same data plus `"id": 201`.
5. **Client receives the response:** Postman showed the status, the response time (471 ms), the size (1.09 KB) and the JSON in the response viewer.