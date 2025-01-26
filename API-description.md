# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

:pencil2: *API  descriptions are  here*

## Patient APIs

### 1. Create a New Patient
**POST** `/patients`

**Description:** Creates a new patient record .

### 2. Retrieve All Patients
**GET** `/patients`

**Description:** Retrieves a list of all patient records.

### 3. Retrieve a Specific Patient
**GET** `/patients/{pk}`

**Description:** Retrieves a specific patient record by primary key.

**Path Parameter:**
- `pk`: (string) Primary key of the patient.

### 4. Delete a Patient Record
**DELETE** `/patients/{pk}`

**Description:** Deletes a specific patient record by primary key.

**Path Parameter:**
- `pk`: (string) Primary key of the patient.

### 5. Search for Patients
**GET** `/search/{value}`

**Description:** Searches for patient records in Redis using a key:value format.

**Path Parameter:**
- `value`: (string) The key-value pair to search for in the format `key:value`.



## Patient Visit History APIs

### 1. Create a New Patient Visit
**POST** `/patient_visit`

**Description:** Creates a new patient visit history entry.

**Request Body:**
- `id`: Patient ID.
- Additional fields like `gender_code`, `visit_date`, `doctor_id`, `diagnosis`, `prescription_id`, etc will be recived from (/patients/{pk}).

### 2. Get Patient Visit History by Patient ID
**GET** `/patient_visit/{patient_id}`

**Description:** Retrieves all visit history records for a specific patient.

**Path Parameter:**
- `patient_id`: ID of the patient.

### 3. Update a Patient Visit Record
**PUT** `/patient_visit/{pk}`

**Description:** Updates an existing patient visit history record.

**Path Parameter:**
- `pk`: Primary key of the patient visit record.

**Request Body:** Updated patient visit details.

### 4. Delete a Patient Visit Record
**DELETE** `/patient_visit/{pk}`

**Description:** Deletes a specific patient visit history record.

**Path Parameter:**
- `pk`: Primary key of the patient visit record.



## Prescription APIs

### 1. Create a New Prescription
**POST** `/prescription/`

**Description:** Creates a new prescription record.

**Request Body:** Prescription details including `drug_name`, `power`, `duration`, etc.

### 2. Get a Prescription by ID
**GET** `/prescription/{prescription_id}`

**Description:** Retrieves a prescription record by its ID.

**Path Parameter:**
- `prescription_id`: ID of the prescription.

### 3. Update a Prescription
**PUT** `/prescription/{pk}`

**Description:** Updates an existing prescription record.

**Path Parameter:**
- `pk`: Primary key of the prescription.

**Request Body:** Updated prescription details.

### 4. Delete a Prescription
**DELETE** `/prescription/{pk}`

**Description:** Deletes a specific prescription record.

**Path Parameter:**
- `pk`: Primary key of the prescription.


## Report Management API

### Endpoints

### 1. Create a New Report
**POST** `/reports`

**Description:** Creates a new report record.

### 2. Retrieve All Reports
**GET** `/reports`

**Description:** Retrieves a list of all reports.

### 3. Retrieve a Specific Report
**GET** `/reports/{report_id}`

**Description:** Retrieves a specific report by its unique ID.

**Path Parameter:**
- `report_id`: (string) Unique identifier of the report.

### 4. Retrieve All Records for a Specific Patient
**GET** `/reports/patient/{patient_id}`

**Description:** Retrieves all reports associated with a specific patient ID.

**Path Parameter:**
- `patient_id`: (string) Unique identifier of the patient.

### 5. Retrieve All Reports Within a Certain Timeline
**GET** `/reports/timeline`

**Description:** Retrieves all reports created within a specific time range.

**Query Parameters:**
- `start_date` (string, required): Start date in YYYY-MM-DD format.
- `end_date` (string, required): End date in YYYY-MM-DD format.

### 6. Retrieve Reports for a Single Patient Within a Specific Timeline
**GET** `/reports/patient/{patient_id}/timeline`

**Description:** Retrieves reports for a specific patient within a given time range.

**Path Parameter:**
- `patient_id`: (string) Unique identifier of the patient.

**Query Parameters:**
- `start_date` (string, required): Start date in YYYY-MM-DD format.
- `end_date` (string, required): End date in YYYY-MM-DD format.

### 7. Delete a Report
**DELETE** `/reports/{report_id}`

**Description:** Deletes a specific report by its unique ID.

**Path Parameter:**
- `report_id`: (string) Unique identifier of the report to delete.

### 8. Search for Reports
**GET** `/reports/search/{query}`

**Description:** Searches for reports based on specific criteria.

**Path Parameter:**
- `query`: (string) Search query (e.g., `title:Annual` or `status:published`).

## User Management API

### 1. User Sign Up
**POST** `/auth/signup`

**Description:** Registers a new user in the system.

### 2. User Login
**POST** `/auth/login`

**Description:** Authenticates a user and returns an access token.

### 3. Refresh Token
**POST** `/auth/refresh`

**Description:** Refreshes the access token using a valid refresh token.

### 4. Logout
**POST** `/auth/logout`

**Description:** Logs out the user and invalidates the tokens.

### 5. Validate Token
**POST** `/auth/validate`

**Description:** Validates the access token and extracts user details.

### 6. Get User Details
**GET** `/auth/user/{user_id}`

**Description:** Retrieves details of a specific user.

**Path Parameter:**
- `user_id`: (string) Unique identifier of the user.

### 7. Delete User
**DELETE** `/auth/user/{user_id}`

**Description:** Deletes a specific user from the system.

**Path Parameter:**
- `user_id`: (string) Unique identifier of the user.

### 8. Update User Information
**PUT** `/auth/user/{user_id}`

**Description:** Updates user information in the system.

**Path Parameter:**
- `user_id`: (string) Unique identifier of the user.



## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2: *Write your text here and draw the diagram*

---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

:pencil2: 

## Client Part:

**Functionality:**  
The system is used by hospitals and clinics to manage patient data, visit history, prescriptions, and reports. It helps doctors and staff access patient information quickly and manage records effectively.

**How it Uses the API:**

- **Patient Records**:  
  It uses `POST /patients` to add new patients and `GET /patients`/`GET /patients/{pk}` to get patient data.
  
- **Visit History**:  
  New visit history is added using `POST /patient_visit`, and visit details are retrieved using `GET /patient_visit/{patient_id}`.
  
- **Prescriptions**:  
  Prescriptions are added using `POST /prescription/` and updated or retrieved using `PUT /prescription/{pk}`/`GET /prescription/{prescription_id}`.
  
- **Reports**:  
  Reports are created using `POST /reports`, and the system retrieves them using `GET /reports`/`GET /reports/{report_id}`.
  
- **User Management**:  
  New users are registered using `POST /auth/signup`, and login/logout is handled with `POST /auth/login`/`POST /auth/logout`.

---

## Service: Hospital Record and Analytics Service (HRAS)

**Functionality:**  
HRAS collects patient data from various systems and provides analytics and reports to help healthcare providers make better decisions.

**How it Uses the API:**

- **Data Collection**:  
  It uses `GET /patients` and `GET /patients/{pk}` to gather patient data.
  
- **Visit and Report Analysis**:  
  HRAS uses `GET /patient_visit/{patient_id}` and `GET /reports/patient/{patient_id}/timeline` to analyze visit history and reports.
  
- **Report Generation**:  
  HRAS generates reports using `GET /reports` and `GET /reports/timeline` and filters them with `GET /reports/search/{query}`.
  
- **User Access**:  
  It authenticates users with `POST /auth/login` and checks user details with `GET /auth/user/{user_id}`.

---

Both **HMS** and **HRAS** use the PRMS API to manage, access, and analyze patient data to improve healthcare services and decision-making.



## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



:pencil2: We will be using Redis in PRMS.

## API Short-Overview:
Quick data retrieval and caching functions of **Redis** operate through its **in-memory data store system**. The system acts as a temporary data store that enhances performance when accessing patient information. However, it does not store actual records directly.

## Functionality:
- **Fast Access**: Caching patient data for quick retrieval.
- **Session Management**: Managing user sessions securely.
- **Data Expiry**: Processing of an automatic mechanism that expires aged cached data to maintain system freshness.

## API Type:
**REST API** with Redis as a caching layer to optimize data retrieval.

## Example Client:
A healthcare application utilizes Redis to store patient data, resulting in faster system response times when conducting searches. When data is not present in Redis storage, it initiates a main database query to retrieve and persist data for client return. Redis installation into PRMS causes both a decrease in database resource utilization and quicker database responses, though it doesn't eliminate standard clinical record handling through PRMS.

---


## Use of AI

---
- **For formatting according to Github.**

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|Related Work|Mufrad Mahmud|30-40 minutes| 