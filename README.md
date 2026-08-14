# 🔌 API Testing Project — Postman

A practical **API testing project using Postman**, focused on validating REST APIs through functional, negative, and data-driven test scenarios.

The project demonstrates my understanding of **API request/response validation, status codes, assertions, authentication, test scripts, and API workflows**.

---

## 🧪 Project Overview

The goal of this project is to test REST APIs and verify that they behave correctly under different conditions.

### Testing Areas

* ✅ API Functional Testing
* ✅ Positive Testing
* ❌ Negative Testing
* 🔢 Status Code Validation
* 📦 Response Body Validation
* 🧾 Response Header Validation
* ⏱️ Response Time Validation
* 🔐 Authentication Testing
* 🔗 Request Chaining
* 🧪 Postman Test Scripts
* 🌍 Environment Variables
* 📊 Test Results & Reporting

---

## 🛠️ Tools & Technologies

<p align="left">

<a href="https://www.postman.com/" target="_blank">
<img src="https://www.vectorlogo.zone/logos/getpostman/getpostman-icon.svg" alt="Postman" width="50" height="50"/>
</a>

<a href="https://www.javascript.com/" target="_blank">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/javascript/javascript-original.svg" alt="JavaScript" width="50" height="50"/>
</a>

</p>

**Tools:**

* Postman
* JavaScript
* REST API
* JSON
* Git
* GitHub

---

## 📋 Test Scenarios

| #  | Test Scenario                  | Type        |
| -- | ------------------------------ | ----------- |
| 01 | Verify successful GET request  | Positive    |
| 02 | Verify successful POST request | Positive    |
| 03 | Verify PUT/PATCH request       | Positive    |
| 04 | Verify DELETE request          | Positive    |
| 05 | Verify invalid endpoint        | Negative    |
| 06 | Verify invalid request data    | Negative    |
| 07 | Verify missing required fields | Negative    |
| 08 | Verify invalid authentication  | Negative    |
| 09 | Verify response status codes   | Functional  |
| 10 | Verify response body structure | Functional  |
| 11 | Verify response headers        | Functional  |
| 12 | Verify response time           | Performance |

---

## 🔍 Example Assertions

Postman test scripts are used to validate API responses.

```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Response is JSON", function () {
    pm.response.to.be.json;
});

pm.test("Response time is acceptable", function () {
    pm.expect(pm.response.responseTime).to.be.below(2000);
});
```

---

## 🔗 API Workflow

The project follows a typical API workflow:

```text
Request
   ↓
API Endpoint
   ↓
Server Processing
   ↓
Response
   ↓
Status Code
   ↓
Response Body
   ↓
Assertions
   ↓
Test Result
```

---

## 📊 Validation

For each request, I validate:

### Status Code

Examples:

```text
200 OK
201 Created
204 No Content
400 Bad Request
401 Unauthorized
403 Forbidden
404 Not Found
500 Internal Server Error
```

### Response Body

* Required fields
* Data types
* Expected values
* JSON structure
* Error messages

### Response Headers

* Content-Type
* Authorization-related headers
* Cache headers
* Other required headers

---

## 🌍 Environment Variables

Postman environment variables are used to avoid hardcoding values.

Example:

```text
{{base_url}}
{{user_id}}
{{token}}
{{username}}
{{password}}
```

This makes the collection easier to maintain across different environments.

---

## 📁 Project Structure

```text
API-Testing-Postman/
│
├── README.md
│
├── Collections/
│   └── API-Testing-Collection.json
│
├── Environments/
│   └── QA-Environment.json
│
├── Test-Data/
│   └── test-data.json
│
└── Reports/
    └── test-results/
```

---

## 📸 Test Evidence

The project includes screenshots/evidence of:

* Postman requests
* Successful responses
* Failed test cases
* Test assertions
* Response validation
* Collection execution

---

## 🎯 What I Practiced

Through this project, I practiced:

* Understanding API requirements
* Creating API test cases
* Sending HTTP requests
* Working with JSON
* Validating HTTP status codes
* Writing Postman assertions
* Creating positive and negative test scenarios
* Using variables and environments
* Testing authentication
* Analyzing API responses
* Organizing API test collections

---

## 🚀 Future Improvements

* [ ] Add more negative test scenarios
* [ ] Add data-driven testing
* [ ] Add Newman CLI execution
* [ ] Generate automated API test reports
* [ ] Integrate API tests with CI/CD
* [ ] Add API performance testing

---

## 👨‍💻 Author

### Badruddoza Dhrubo

**Software QA Engineer | UI/UX Designer | CSE Graduate**

📧 **Email:** [bdhrubo15@gmail.com](mailto:bdhrubo15@gmail.com)

🔗 **GitHub:** https://github.com/bdhrubo15

🔗 **LinkedIn:** https://linkedin.com/in/badruddoza-dhrubo15

🎨 **Portfolio:** https://badruddoza-dhrubo15.framer.website/

---

<div align="center">

### 🧪 Test. Validate. Improve. 🚀

</div>
