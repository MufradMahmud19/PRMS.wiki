# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. </strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 21 points)</strong>
</summary>

<bloquote>
You can get a maximum of 21 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*

|  Resource name       | Resource url | Resource description | Supported Methods    | Implemented |
|:-------------------: |:------------:|:--------------------:|:--------------------:|:-----------:|
| Welcome | /api/ | Welcome page with API information | GET | Yes |
| Login | /api/login | Authenticate user and return access token | POST | Yes |
| Logout | /api/logout | Logout user and invalidate token | POST | Yes |
| Setup Doctors | /api/setup-doctors | Initialize test doctor accounts | POST | Yes |
| PatientCollection | /api/patients | Collection of all patients | GET, POST | Yes |
| PatientItem | /api/patients/<int:patient_id> | Individual patient resource | GET, PUT, DELETE | Yes |
| PatientVisits | /api/patients/<int:patient_id>/visits | Patient's visit history | GET | Yes |
| PatientPrescriptions | /api/patients/<int:patient_id>/prescriptions | Patient's prescriptions | GET | Yes |
| PatientReports | /api/patients/<int:patient_id>/reports | Patient's medical reports | GET | Yes |
| VisitCollection | /api/visits | Collection of all visits | GET, POST | Yes |
| VisitItem | /api/visits/<int:visit_id> | Individual visit resource | GET | Yes |
| PrescriptionCollection | /api/prescriptions | Collection of all prescriptions | GET, POST | Yes |
| ReportCollection | /api/reports | Collection of all reports | GET, POST | Yes |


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

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
:pencil2:

*Reflection on Functional Testing Errors Solved*

Through functional testing, the following issues were identified and resolved:

1. Authentication and Authorization:
   - Fixed JWT token validation in protected routes
   - Implemented proper error handling for expired/invalid tokens
   - Added role-based access control for doctor-specific operations

2. Data Validation:
   - Added validation for required fields in patient creation (name, age, contact_info)
   - Implemented proper validation for visit creation (patient_id, doctor_id, diagnosis)
   - Added validation for prescription creation (drug_name, dosage, duration)
   - Ensured proper validation for report creation (report_type, report_data)

3. Error Handling:
   - Standardized error responses with HATEOAS links
   - Corrected HTTP status codes (400 for bad requests, 404 for not found, 401 for unauthorized)
   - Added proper error handling for database operations
   - Implemented graceful handling of malformed JSON requests

4. Cache Management:
   - Fixed cache invalidation on resource updates
   - Implemented proper cache timeout settings
   - Added cache headers for better client-side caching

5. HATEOAS Implementation:
   - Added proper resource links in responses
   - Implemented consistent link structure across all endpoints
   - Added error links for better error handling


---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in these three principles: <strong>Addressability, Uniform interface, Statelessness</strong>. Provide examples (e.g. how does each HTTP method work in your API). Note that Connectedness will be addressed in more depth in Deadline 4.
</bloquote>

</details>

---

:pencil2:

### 1. Addressability:
Each resource in the API has a unique URL and follows a consistent hierarchy:

- /api/patients/{patient_id} -> Access a specific patient's data
- /api/patients/{patient_id}/visits -> Access patient's visit history
- /api/patients/{patient_id}/prescriptions -> Access patient's prescriptions
- /api/patients/{patient_id}/reports -> Access patient's medical reports

### 2. Uniform Interface:
The API follows standard HTTP methods consistently:

- GET /api/patients/{id} -> Retrieves patient details with HATEOAS links
- POST /api/patients -> Creates a new patient (requires authentication)
- PUT /api/patients/{id} -> Updates patient info (requires authentication)
- DELETE /api/patients/{id} -> Removes a patient record (requires authentication)

All endpoints return structured JSON responses with appropriate HTTP status codes:
- 200: Successful GET request
- 201: Successful POST request
- 400: Bad request (missing/invalid data)
- 401: Unauthorized (missing/invalid token)
- 404: Resource not found
- 500: Internal server error

### 3. Statelessness:
The API is completely stateless:
- Authentication is handled via JWT tokens in the Authorization header
- No server-side sessions are maintained
- All state is stored in the database
- Cache is used for performance but doesn't maintain state
- Each request is independent and contains all required data

### 4. HATEOAS Implementation:
The API implements HATEOAS by including relevant links in responses:
- Patient responses include links to their visits, prescriptions, and reports
- Visit responses include links to related prescriptions and reports
- Error responses include links to relevant resources and documentation


---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each.
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

:pencil2:

The API uses URL converters for resource identification:

- <int:patient_id>: Converts patient IDs to integers
- <int:visit_id>: Converts visit IDs to integers
- <int:prescription_id>: Converts prescription IDs to integers
- <int:report_id>: Converts report IDs to integers

These converters ensure proper type validation and automatic 404 responses for invalid IDs.


---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

:pencil2:

The API implements validation at multiple levels:

1. Route-level validation:
   - Required fields are checked (e.g., name, age, contact_info for patients)
   - Data types are validated (e.g., patient_id must be integer)
   - Empty values are rejected (e.g., diagnosis cannot be empty)

2. Model-level validation:
   - Database constraints ensure data integrity
   - Foreign key relationships are enforced
   - Unique constraints prevent duplicates

3. Authentication validation:
   - JWT tokens are validated for protected routes
   - User roles are checked where necessary


---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

:pencil2:

The API implements caching for GET requests to improve performance:

1. Patient-related endpoints:
   - GET /api/patients: Cached for 1 minute
   - GET /api/patients/{id}: Cached for 1 minute
   - GET /api/patients/{id}/visits: Cached for 1 minute
   - GET /api/patients/{id}/prescriptions: Cached for 1 minute
   - GET /api/patients/{id}/reports: Cached for 1 minute

2. Visit-related endpoints:
   - GET /api/visits: Cached for 1 minute
   - GET /api/visits/{id}: Cached for 1 minute

3. Other endpoints:
   - GET /api/prescriptions: Cached for 1 minute
   - GET /api/reports: Cached for 1 minute
   - GET /api/: Cached for 5 minutes

### Cache invalidation occurs automatically when:
- A patient is created, updated, or deleted
- A visit is created
- A prescription is created
- A report is created


---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

:pencil2:

The API uses JWT-based authentication:

1. Protected Resources:
   - All patient operations (GET, POST, PUT, DELETE)
   - All visit operations (GET, POST)
   - All prescription operations (GET, POST)
   - All report operations (GET, POST)
   - Logout endpoint

2. Public Resources:
   - Welcome page
   - Login endpoint
   - Setup doctors endpoint

3. Authentication Flow:
   - Users login via POST /api/login with username/password
   - Server returns JWT token
   - Token must be included in Authorization header for protected routes
   - Token is validated on each request
   - Logout invalidates the token

4. Test Users:
   - dr_smith (password: password123)
   - dr_smith_2 (password: password1234)
   - dr_smith_3 (password: password12345)

---

## Use of AI

---

:pencil: If you have used any AI tools and how.

- Formatting and some code snippets errors handling (CHATGPT, Copilot)

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|RESTful API implementation, mock implementations|Md. Noman|Approx 8-10 hours| 
|RESTful API Testing, documenting|Mufrad Mahmud| Approx 5-7 hours| 
|Overall proctoring the processes and suggestions|Siraj Us Salekin| Approx 4 hours|


