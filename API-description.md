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

:pencil2: 

The Patient Record Management System (PRMS) exposes a RESTful API designed to facilitate secure and efficient management of patient records, medical visits, prescriptions, and reports. All API endpoints are organized under the /api URL prefix and return JSON responses. Authentication is managed via JWT tokens, ensuring secure access to protected resources.

The API emphasizes on,
- Resource addressability: Each core entity (Patient, Visit, Prescription, Report) is uniquely addressable via its own URL.

- Uniform interface: Standard HTTP methods (GET, POST, PUT, DELETE) are used consistently for CRUD operations.

- Statelessness: The server does not maintain session state between requests. Authentication is token-based.

- Hypermedia support: Some responses include HATEOAS links guiding clients on available next actions.

- Caching: Read-heavy endpoints leverage caching for improved performance, with proper invalidation strategies on data changes.

## Authentication and User Management

### Login (POST /api/login)
Users authenticate by sending their username and password. Upon successful validation, the server responds with a JWT access token and user information. This token must be included in the Authorization header for subsequent protected requests.

### Logout (POST /api/logout)
This endpoint allows users to log out. Since JWT tokens are stateless, this endpoint serves as a client-side signal without invalidating tokens on the server.

### Setup Doctors (POST /api/setup-doctors)
This special endpoint is used for initial data setup in development or testing environments. It creates default doctor user accounts (dr_smith, dr_smith_2, dr_smith_3) with predefined passwords. Existing doctor records with these usernames are first deleted to ensure a clean state.

## Patient Management

The API allows full lifecycle management of patient records,
- Retrieve all patients (GET /api/patients): Returns a list of all patients with basic details. This endpoint is cached for 60 seconds to improve performance.

- Create patient (POST /api/patients): Allows creating a new patient by supplying required fields (name, age, contact_info). On success, the patients list cache is invalidated to keep data consistent.

- Retrieve single patient (GET /api/patients/{patient_id}): Fetches detailed information for a specific patient. Response data is cached per patient ID.

- Update patient (PUT /api/patients/{patient_id}): Updates patient details such as name, age, and contact information. Both the individual patient cache and patients list cache are invalidated on update.

- Delete patient (DELETE /api/patients/{patient_id}): Deletes the patient record and invalidates related caches.

- Related Data Access: For a given patient, related medical data can be accessed via nested routes,
    - Visits: /api/patients/{patient_id}/visits
    - Prescriptions: /api/patients/{patient_id}/prescriptions
    - Reports: /api/patients/{patient_id}/reports
    - Each of these routes returns all associated records, cached to optimize repeated requests.

## Visit Management

Visits represent encounters between patients and healthcare providers. The API supports,
- List all visits (GET /api/visits): Returns all visits in the system with associated patient and doctor details. Cached to improve response times.

- Create a visit (POST /api/visits): Records a new visit, automatically setting the current date/time as the visit timestamp. Requires patient and doctor IDs along with a diagnosis. On creation, relevant caches are invalidated.

- Retrieve visit details (GET /api/visits/{visit_id}): Returns details of a specific visit along with HATEOAS links for possible next actions such as adding prescriptions or reports.

## Prescription Management

Prescriptions track medication orders linked to visits,
- List all prescriptions (GET /api/prescriptions): Returns all prescription records. Cached for performance.

- Create prescription (POST /api/prescriptions): Creates a new prescription and automatically generates an associated visit record. Validates patient and doctor existence before creation. Cache invalidation occurs for prescriptions and visits.

- Update prescription (PUT /api/prescriptions/{prescription_id}): Allows partial updates to prescription fields such as drug name, dosage, and duration, followed by cache invalidation.

## Medical Report Management

Reports store medical findings and test results,

- Retrieve all reports (GET /api/reports): Returns all medical reports, cached for 60 seconds.

- Create report (POST /api/reports): Creates a new medical report tied to a patient. Validates input and invalidates related caches.

- Retrieve single report (GET /api/reports/{report_id}): Gets detailed information about a specific report.

- Delete report (DELETE /api/reports/{report_id}): Deletes a report and invalidates caches.

## Some additional notes on implementation

- Caching Strategy: Frequently accessed GET endpoints use server-side caching to reduce database load and improve response speed. When resources change (via POST, PUT, DELETE), relevant caches are invalidated promptly to maintain data consistency.

- Authentication and Authorization: Access to all sensitive endpoints requires a valid JWT token sent in the HTTP Authorization header. This ensures that only authenticated medical staff can access or modify data.

- Error Handling: The API consistently uses HTTP status codes to indicate success or failure states, including 400 for client errors (like missing fields), 401 for unauthorized access, 404 for missing resources, and 500 for server errors. Error messages are clear and informative.

- Data Formats and Validation: JSON is the standard data format for request and response bodies. Input validation ensures required fields are present and correctly typed before processing.

- Hypermedia Controls: Some responses embed HATEOAS links that guide clients on available operations for that resource, supporting dynamic and discoverable client interactions.

- Statelessness: The API design follows REST principles by ensuring each request contains all necessary information (especially the JWT token). The server does not rely on session state, which facilitates horizontal scaling and stateless client-server communication.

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

:pencil2:

The Patient Record Management System (PRMS) revolves around several core concepts that model real-world healthcare entities and their interactions. These concepts form the backbone of the API design and guide the implementation of resources.

# Main Concepts

## Core Entities
1. **Patient**
   - Represents an individual receiving healthcare services.
   - Holds personal details such as name, age, and contact information.
   - Serves as the central reference point linking all medical data associated with the individual.
   - Each patient may have multiple visits, prescriptions, and reports.

2. **Visit**
   - Represents a medical encounter between a patient and a healthcare provider (doctor).
   - Contains details such as visit date, diagnosis, and attending doctor.
   - Acts as a container linking related medical activities such as prescriptions issued and reports generated during or after the visit.
   - Visits maintain a chronological medical history for each patient.

3. **Prescription**
   - Represents medication or treatment orders given to a patient during a visit.
   - Tracks specific drugs prescribed, dosage, and treatment duration.
   - Linked directly to both a patient and a specific visit to maintain clear context of care.

4. **Report**
   - Contains medical test results, imaging findings, or other clinical assessments.
   - Associated with a patient and often linked to a particular visit or clinical episode.
   - Provides a chronological record of medical evaluations and supports longitudinal care.

5. **User**
   - Represents healthcare providers and administrative staff using the system.
   - Includes doctors, nurses, and administrators, each with defined roles and permissions.
   - Responsible for managing patient data, issuing visits, prescriptions, and reports.
   - Handles authentication and access control to ensure secure and compliant data management.

<div align="center">
  <img src="https://github.com/MufradMahmud19/PRMS/blob/main//images/Relations_among_concepts.jpg" alt="Relations_among_concepts" height="400">
  <p><i>Figure 1: Relations among concepts diagram.</i></p>
</div>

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

# API Uses

## Human-Usable Client
### Client: Doctor's Dashboard
- **Purpose**: This enables doctors to efficiently manage patient care, including viewing patient records, recording visits, and managing prescriptions. It provides a user-friendly interface tailored for healthcare professionals to streamline daily workflows.

- **API Usage**:
  - Authentication: Doctors authenticate via `POST /api/login` to obtain an access token for authorized requests.
  - Patient Management: Retrieves patient lists and details using `GET /api/patients` and `GET /api/patients/<patient_id>`.
  - Visit Creation: Doctors record new patient visits through `POST /api/visits`, submitting relevant visit details such as diagnosis and associated patient/doctor IDs.
  - Prescription Management: Doctors create and update prescriptions with `POST /api/prescriptions` and `PUT /api/prescriptions/<prescription_id>`.

## Machine-to-Machine Service

### Service: Hospital Management System (HMS) Integration
- **Purpose**: This service integrates the hospital’s existing management systems with the Patient Record Management System (PRMS) to facilitate automated data synchronization and reporting, ensuring consistent and up-to-date patient information across platforms.

- **API Usage**:
  - Data Synchronization: Retrieves up-to-date patient data via `GET /api/patients` to synchronize HMS records.
  - Report Generation: Accesses patient reports using `GET /api/reports` for analytical and administrative purposes.
  - Visit Tracking: Monitors patient visits by calling `GET /api/visits` to track patient interactions and clinical history.


---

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

:pencil2: 

## Health API (FHIR - Fast Healthcare Interoperability Resources)

**API Overview:**  
FHIR is a standardized API designed to facilitate healthcare data exchange and interoperability across health systems. It provides a RESTful interface that enables clients to manage healthcare data such as patient information, medication records, and clinical encounters.

**Functionality Provided:**

- **Patient Information:**  
  - Retrieve patient records (`GET /Patient/{id}`)
  - Create new records (`POST /Patient`)
  - Update records (`PUT /Patient/{id}`)
  - Delete records (`DELETE /Patient/{id}`)
  
- **Clinical Data:**  
  - Retrieve and manage encounter, condition, and medication details.

- **Search:**  
  - Search for patients and clinical records based on various criteria (`GET /Patient?name={name}`).

**API Type:**  
FHIR is a CRUD REST API, as it exposes resources through standard HTTP methods (GET, POST, PUT, DELETE) to perform create, read, update, and delete operations on healthcare data. It adheres to RESTful principles with resource-based URLs but does not primarily use RPC or hypermedia-driven interactions, focusing instead on straightforward resource manipulation.

**Example Client:**  

A hospital information management system uses the FHIR API to:
- Create and update patient records via `POST /Patient` and `PUT /Patient/{id}`.
- Retrieve patient information (`GET /Patient/{id}`) and encounter history.
- Search for patients based on name or other attributes.

**Justification for API Type:**  
Using RESTful architecture allows FHIR to handle standard web services because resources maintain distinctive URLs for individual identification alongside matching HTTP verbs for operations. The framework handles create-read-update-delete operations through its HTTP architecture which maintains standard conformity and easy system integration.

---


## Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

- **For formatting according to Github (ChatGPT, Copilot)**
- **For drawing diagram according to our concept (Napkin AI)**
---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|API Management|Md. Noman|1, 45 hours| 
|API Design, Diagram|Siraj Us Salekin|1, 30 hours| 
|Related Work, Wiki Creation, Github Management|Mufrad Mahmud|2, 45 hours| 