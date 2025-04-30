# Important information for Deadline 4


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 4** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>must modify their API to use hypermedia following REST principles and document their RESTful API. The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. Note that if you do not meet Minimum Requirements this section wont be evaluated.</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Understand connectedness and/or hypermedia</li>
<li>Write API documentation</li>
</ul>

<p>
	You have two options:
		<ol>
			<li>Implement the API using a non-hypermedia format (RESTful CRUD). In this case, it is recommended that all your resources are connected (linking to other resources). <strong>Anyhow, you cannot get full points in this section if you do not design your API using an hypermedia format</strong></li>
			<li>Using an hypermedia format. Lots of examples provided in Exercise 3. You can get full points. In this case you need to clearly include in the documentation a profile with link relations and semantic descriptors.</li>
		</ol>

</p>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 18 points)</strong>
</summary>

<bloquote>
You can get a maximum of 18 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Hypermedia
## Resource relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Include a state diagram of your application, with all the application states. Each resource must be an application state. Describe also the state transitions. To build this diagram you should reuse the diagram created in DL1. You can use online tools such as <a href="https://www.draw.io/">draw.io or <a href="https://www.lucidchart.com/">lucidchart</a> to create the diagrams. You have an example in the following image

<img src="uploads/448d6edbd82d4784e9aff04dcbb1c60c/Forum_state_diagram.png"></img>

</bloquote>

</details>

---

:pencil2: *Draw here your state machine diagram*

<div align="center">
  <img src="https://github.com/MufradMahmud19/PRMS/blob/main//images/API_hypermedia_relationships.png" alt="PRMS State Diagram" height="400">
  <p><i>Figure: API hypermedia relationships diagram that represents the database relationships. </p>
</div>

---
## Hypermedia implementation 

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code of the RESTful API incorporating hypermedia. The source coude should be documented using the same quality criteria in Deliverable 3. Please, remember to include original source if you have not written the code (even if you have used an AI).</li>
	<li>Necessary scripts to run your server</li>
	<li>The README.md file with all the information described in the Deliverable 3. </li>
</ol></bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing using hypermedia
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
:pencil2: *Most important part of this section is completing the implementation. Write down here a short reflection on  the main errors you have solved thanks to the functional tests.*

## 🧪 Functional Testing Insights

Through systematic testing of our hypermedia API, we identified and resolved several critical issues:

---

### 🔗 Broken Link Consistency

- **Issue:** Some `_links` pointed to deprecated endpoints (e.g., `/v1/visits` instead of `/v2/visits`).
- **Fix:** Implemented dynamic URL generation in the `Hateoas` class using `request.host_url`.

---

### 🛠️ Error Recovery Gaps

- **Issue:** `404` responses lacked recovery links (e.g., no search suggestion for missing patients).
- **Fix:** Added standardized error links:

```json
{
  "error": "Patient not found",
  "_links": {
    "hospital:search": {
      "href": "/patients?q={name}",
      "templated": true
    }
  }
}
```

### 🔄 State Transition Failures

- **Issue:** `hospital:prescribe` links appeared before visit completion (invalid workflow).
- **Fix:** Added state validation middleware to check `visit.status` before exposing actions.

### 📚 Documentation Mismatches

- **Issue:** Swagger docs showed `PUT` for prescriptions, but API expected `PATCH`.
- **Fix:** Aligned OpenAPI spec with actual implementation and added automated spec testing.

### Key Lesson

Hypermedia constraints revealed workflow gaps that traditional unit tests missed. By validating link availability and state transitions, we improved both API robustness and client discoverability.

---
## Justification on Hypermedia Implementation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in this section. Fill this section if your API uses hypermedia</strong>
</summary>

<bloquote>
Declare your chosen mediatype, and provide your reasoning for choosing that mediatype. For each custom link relation defined in your API's namespace, explain why it was needed (i.e. why there wasn't a suitable relation in the IANA standard). Explain how Connectedness is achieved in your API.
</bloquote>
</details>

---

:pencil2: <em>Write your text here </em>

## Justification on Hypermedia Implementation

The chosen mediatype was `application/hal+json`. This is because it supports hypermedia navigation with built-in links and embedded resources while maintaining JSON compatibility.

We have used custom linked relations under the namespace `hospital`. These custom relations describe specific medical actions in the API. The custom links are as follows,

### Patient
- `hospital:add-patient`
- `hospital:update-medical-history`
- `hospital:transfer-patient`

### Visit
- `hospital:schedule-visit` 
- `hospital:cancel-visit`
- `hospital:refer-to-specialist`

### Prescription
- `hospital:prescribe-medication`
- `hospital:adjust-dosage` 
- `hospital:renew-prescription`

### Report
- `hospital:upload-report`
- `hospital:share-report`
- `hospital:archive-report`

These custom links were used because there are no standard IANA relations that are suitable for these specific medical workflows. The "self" relation was used to link back to each individual resource where appropriate.

### Connectedness
Links between related resources are implemented through hypermedia controls. For example:

1. A **Patient** resource links to **Visit** and **Report** through:
   - `hospital:schedule-visit`
   - `hospital:upload-report`

2. A **Visit** resource links to **Prescription** through:
   - `hospital:prescribe-medication`
   - `hospital:adjust-dosage`

3. All error responses include recovery links like:
   - `hospital:retry-action`
   - `hospital:contact-support`

Example response with links:
```json
{
  "_links": {
    "self": { "href": "/patients/123" },
    "hospital:schedule-visit": {
      "href": "/visits",
      "method": "POST"
    },
    "hospital:medical-history": {
      "href": "/patients/123/history",
      "method": "GET" 
    }
  }
}
```
---

# RESTful API documentation

## API Documentation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 3 to document the API. 

For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li>
<li><em>If you are using an hypermedia type you must provide the profile utilized, including:</em> 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
</ul>

</bloquote>

</details>

---


:pencil2: <em>Put the link to your API documentation here</em>

The API documentation can be found at: [http://127.0.0.1:5001/api/docs/](http://127.0.0.1:5001/api/docs/)

---

## Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 
- Used AI to correct our coding problems (DeepSeek, ChatGPT)
- Used AI for GitHub formatting (DeepSeek)
- Used AI for visualizing the API hypermedia relationships (DeepSeek)

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Swagger setup + Base spec + Testing|Mufrad Mahmud|8 hours approx.| 
|Endpoint testing + Validation + Caching + Testing|Md. Noman|8 hours approx.| 
|Siraj Us Salekin|Wiki structure + documenting|3 hours approx.| 
|Cross-review all deliverables, solving issues|All|3 hours| 
