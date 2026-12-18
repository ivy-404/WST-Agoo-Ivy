# Hands-On Activity 02
## HTTP Requests and Postman API Testing

## Student Information

- **Name:** Ivy Katrina C. Agoo
- **Course:** BSIT (Bachelor of Science in Information Technology)
- **Year Level:** Third Year
- **Section:** BSIT-3
- **Subject:** Web Systems and Technologies
- **Activity Week:** Prelim – Week 02

## Activity Description

In this activity, I studied how HTTP communication works between a client and a server. I used the browser Developer Tools in Google Chrome to inspect a real request and response, including the headers, the status code and the JSON response. Then I used Postman to send seven HTTP requests (GET, POST, PUT, PATCH and DELETE) to the JSONPlaceholder public API. I read the JSON responses and recorded the actual status codes, response times and sizes. This activity taught me the basics of API testing before building a web service.

## Activity Objectives

- Inspect an HTTP request and response using the browser Developer Tools.
- Identify the request URL, method, status code, headers and JSON body of a response.
- Create a Postman collection and use a collection variable (`base_url`).
- Send GET, POST, PUT, PATCH and DELETE requests and explain the difference between them.
- Write JSON request bodies and set the `Content-Type: application/json` header.
- Interpret the HTTP status codes 200 OK, 201 Created and 404 Not Found.
- Document my results and export the Postman collection to GitHub.

## Tools and Technologies Used

- Visual Studio Code
- Google Chrome
- Chrome Developer Tools
- Postman
- Git
- GitHub
- JSON
- Markdown

## Public API Used

| Information | Details |
|---|---|
| API Name | JSONPlaceholder |
| Base URL | https://jsonplaceholder.typicode.com |
| Resource | /todos |
| Data Format | JSON |
| API Type | Public testing REST API |
| Authentication | Not required for this activity |

## Summary of API Testing Results

| Request | Method | Actual Status | Result |
|---|---|---|---|
| GET All Tasks | GET | 200 OK | Matched expected. Returned a JSON array of tasks. |
| GET Single Task | GET | 200 OK | Matched expected. Returned one task object with id 1. |
| POST Create Task | POST | 201 Created | Matched expected. Returned the submitted data with a new id of 201. |
| PUT Update Task | PUT | 200 OK | Matched expected. Returned the full updated task (simulated). |
| PATCH Update Task Status | PATCH | 200 OK | Matched expected. Returned the task with completed set to true (simulated). |
| DELETE Task | DELETE | 200 OK | Matched expected. Returned an empty object. Task 1 was still available afterward because the deletion is simulated. |
| GET Nonexistent Task | GET | 404 Not Found | Matched expected. The 404 is a successful error-handling test. |

All observed responses matched the expected behavior. POST, PUT, PATCH and DELETE are only simulated by JSONPlaceholder, so the changes are not permanently saved.

## Laboratory Screenshots

## Browser HTTP Inspection

### Browser Network tab
![Browser Network tab](screenshots/01-browser-network.png)

### HTTP request and response headers
![HTTP request and response headers](screenshots/02-browser-headers.png)

### Browser JSON response
![Browser JSON response](screenshots/03-browser-response.png)

## Postman API Testing

### GET All Tasks
![GET All Tasks](screenshots/04-get-all-tasks.png)

### GET Single Task
![GET Single Task](screenshots/05-get-single-task.png)

### POST Create Task
![POST Create Task](screenshots/06-post-create-task.png)

### PUT Update Task
![PUT Update Task](screenshots/07-put-update-task.png)

### PATCH Update Task
![PATCH Update Task](screenshots/08-patch-update-task.png)

### DELETE Task
![DELETE Task](screenshots/09-delete-task.png)

### DELETE Verification
![DELETE Verification](screenshots/10-delete-verification.png)

### GET Nonexistent Task
![GET Nonexistent Task](screenshots/11-get-nonexistent-task.png)

## Laboratory Files

- [HTTP Communication Report](http-communication-report.md)
- [Postman Collection](postman/WST_Week02_HTTP_API_Testing.postman_collection.json)

## Learning Reflection

**1. What did you learn about HTTP requests and responses?**
I learned that a request has a method, a URL, headers and sometimes a body, and the server answers with a status code, headers and a body. I saw this in the browser Developer Tools and again in Postman. Now I can read a response and understand what happened.

**2. How does Postman help developers test and troubleshoot web services?**
Postman lets me send requests and see the status code, time, size and JSON response without writing any code. I can save requests in a collection and run them again. It also made it easy to compare different methods like PUT and PATCH.

**3. Why are HTTP status codes important in web application development?**
Status codes tell the application if a request worked, created something, or failed. For example, 200 means success, 201 means created and 404 means not found. A developer uses them to decide what message or page to show the user.

**4. What difficulties did you encounter and how did you resolve them?**
Some of my screenshots had the wrong content or the wrong filename, so I retook them and renamed the files. Some files also had a double extension like `.png.png` and `.json.json`, which I fixed by renaming them. My exported Postman collection had an empty `base_url` value, so I corrected the value in the JSON file and checked it again.

**5. How will API communication knowledge help you develop the Task Management Web Service in succeeding weeks?**
I now know which HTTP methods and status codes to use for creating, reading, updating and deleting tasks. This will help me design my own API endpoints and test them in Postman. It will also help me find errors faster when something does not work.