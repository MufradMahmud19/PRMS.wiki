# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP or JSP).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, you can either

* Include an auxiliary service that interacts with your API (and possibly the client). More information in Exercise 4.
* Deploy your web api in a production environment, as explained in Exercise 3

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Deploy an API in a production environment </li>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 26 points)</strong>
</summary>

<bloquote>
You can get a maximum of 26 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
:pencil2:

The Medical Analytics Dashboard is a web-based client application designed to provide healthcare professionals with real-time insights and analytics about their medical practice. This application serves as a comprehensive visualization tool that helps medical practitioners make data-driven decisions and improve patient care.

### Goals
- Provide real-time analytics and insights into patient demographics, visit patterns, and prescription trends
- Enable healthcare professionals to monitor and optimize their practice's performance
- Facilitate data-driven decision making through interactive visualizations
- Track and analyze prescription patterns and drug usage
- Monitor doctor workload and patient visit trends

### Key Features
1. **Patient Statistics**
   - Total patient count
   - Average patient age
   - Age distribution analysis
   - Demographic insights

2. **Visit Trends Analysis**
   - Daily visit tracking
   - Visit pattern visualization
   - Average daily visits calculation
   - Historical visit data analysis

3. **Prescription Analytics**
   - Total prescription count
   - Unique drug tracking
   - Most prescribed drugs analysis
   - Prescription duration patterns

4. **Doctor Workload Monitoring**
   - Individual doctor performance metrics
   - Visit and prescription counts per doctor
   - Diagnosis tracking
   - Workload distribution analysis

### API Integration
The client application interacts with a RESTful API that provides:
- Patient data management
- Visit records
- Prescription information
- Doctor workload data

The API endpoints used include:
- `/api/patients` - Patient information
- `/api/visits` - Visit records
- `/api/prescriptions` - Prescription data
- `/api/doctors` - Doctor information

### User Benefits
- Real-time access to practice analytics
- Improved decision-making through data visualization
- Better resource allocation based on workload analysis
- Enhanced patient care through prescription pattern analysis
- Efficient practice management through comprehensive analytics

You will find the client implementation part in this repository: https://github.com/mdnoman24/PRMS_REACT

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---


:pencil2:

 ### Use Cases
     1. Hospital Administrator
        - View patient demographics
        - Monitor visit trends
        - Track doctor workload
        - Analyze prescription patterns
     
     2. Medical Staff
        - Check daily visit statistics
        - View prescription analysis
        - Monitor patient age distribution
     
     3. Actors:
        - Hospital Administrator
        - Medical Staff
        - Analytics Service


<div align="center">
  <img src="https://github.com/MufradMahmud19/PRMS/blob/main//images/Use_case_diagram.png" alt="PRMS use case diagram" height="400">
  <p><i>Figure: Use Case Diagram. </p>
</div>
     
---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="https://www.hostinger.com/tutorials/best-wireframing-tools">https://www.hostinger.com/tutorials/best-wireframing-tools</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

:pencil2:

<div align="center">
  <img src="https://github.com/MufradMahmud19/PRMS/blob/main//images/gui.jpg" alt="PRMS GUI" height="400">
  <p><i>Figure: Diagram of the client layout. </p>
</div>

---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (which are the possible screens that you can access from one specific screen?)

</bloquote>

</details>

---

:pencil2:

<div align="center">
  <img src="https://github.com/MufradMahmud19/PRMS/blob/main//images/client_sc_dg.png" alt="PRMS screen workflow" height="400">
  <p><i>Figure: Client screen workflow. </p>
</div>

## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: *Implement your client and include a few screenshots of the final version of the client to show that meets the requirements*

<div align="center">
  <img src="https://github.com/MufradMahmud19/PRMS/blob/main//images/login.png" alt="login" height="400">
  <p><i>Figure: Login </p>
</div>

<div align="center">
  <img src="https://github.com/MufradMahmud19/PRMS/blob/main//images/homepage.png" alt="home" height="400">
  <p><i>Figure: Homepage </p>
</div>

<div align="center">
  <img src="https://github.com/MufradMahmud19/PRMS/blob/main//images/add new patient.png" alt="addnp" height="400">
  <p><i>Figure: Add New Patient </p>
</div>

<div align="center">
  <img src="https://github.com/MufradMahmud19/PRMS/blob/main//images/patients.png" alt="addnp" height="400">
  <p><i>Figure: Patients Page </p>
</div>

<div align="center">
  <img src="https://github.com/MufradMahmud19/PRMS/blob/main//images/edit patient.png" alt="editnp" height="400">
  <p><i>Figure: Edit Patients </p>
</div>

<div align="center">
  <img src="https://github.com/MufradMahmud19/PRMS/blob/main//images/add visit.png" alt="addvs" height="400">
  <p><i>Figure: Add Visit </p>
</div>

<div align="center">
  <img src="https://github.com/MufradMahmud19/PRMS/blob/main//images/visits.png" alt="vs" height="400">
  <p><i>Figure: Visit Page </p>
</div>

<div align="center">
  <img src="https://github.com/MufradMahmud19/PRMS/blob/main//images/view patient with visit.png" alt="vvs" height="400">
  <p><i>Figure: View patient with visit </p>
</div>


<div align="center">
  <img src="https://github.com/MufradMahmud19/PRMS/blob/main//images/add prescription.png" alt="addps" height="400">
  <p><i>Figure: Add prescription </p>
</div>

<div align="center">
  <img src="https://github.com/MufradMahmud19/PRMS/blob/main//images/prescription page.png" alt="ps" height="400">
  <p><i>Figure: Prescription Page </p>
</div>

<div align="center">
  <img src="https://github.com/MufradMahmud19/PRMS/blob/main//images/view patient with prescription .png" alt="aps" height="400">
  <p><i>Figure: View patient with prescription </p>
</div>

<div align="center">
  <img src="https://github.com/MufradMahmud19/PRMS/blob/main//images/add report.png" alt="addrp" height="400">
  <p><i>Figure: Add report </p>
</div>

<div align="center">
  <img src="https://github.com/MufradMahmud19/PRMS/blob/main//images/report page.png" alt="rp" height="400">
  <p><i>Figure: Report Page </p>
</div>

<div align="center">
  <img src="https://github.com/MufradMahmud19/PRMS/blob/main//images/view patient and report.png" alt="vrp" height="400">
  <p><i>Figure: View patient with report </p>
</div>

---


# Auxiliary Service

Please, note that if you are deploying your WEB API as instructed in Exercise 3, you do not need to complete this task. 


## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 


</bloquote>

</details>

---

:pencil2:

The Medical Analytics Service is an autonomous auxiliary service that works in conjunction with the main medical practice API to provide advanced analytics and data processing capabilities. This service operates independently to perform complex calculations and data transformations without impacting the main API's performance.

### Goals
- Process and analyze large datasets from the main API
- Generate comprehensive analytics and statistics
- Provide real-time data visualization
- Perform automated data aggregation and processing
- Support decision-making through advanced analytics

### Service Capabilities
1. **Data Processing**
   - Automated data aggregation from multiple endpoints
   - Real-time data transformation
   - Statistical analysis and calculations
   - Trend identification and pattern recognition

2. **Analytics Generation**
   - Patient statistics computation
   - Visit trend analysis
   - Prescription pattern analysis
   - Doctor workload calculations

3. **API Integration**
   - Seamless communication with the main API
   - Secure data fetching and processing
   - Token-based authentication
   - Error handling and recovery

### Key Features
1. **Patient Analytics**
   - Age distribution analysis
   - Demographic statistics
   - Patient count tracking
   - Average age calculations

2. **Visit Analysis**
   - Daily visit tracking
   - Visit pattern analysis
   - Average visit calculations
   - Historical trend analysis

3. **Prescription Analytics**
   - Drug usage tracking
   - Prescription duration analysis
   - Most prescribed drugs identification
   - Unique drug counting

4. **Doctor Workload Analysis**
   - Visit count per doctor
   - Prescription distribution
   - Diagnosis tracking
   - Performance metrics

### Technical Implementation
- Built with Flask framework
- RESTful API integration
- Secure token-based authentication
- Real-time data processing
- Error handling and logging
- Environment-based configuration

### Benefits
- Reduced load on main API
- Enhanced data processing capabilities
- Real-time analytics generation
- Improved system performance
- Scalable architecture

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

:pencil2:

<div align="center">
  <img src="https://github.com/MufradMahmud19/PRMS/blob/main//images/auxiliary_service_implementation_flowchart.png" alt="PRMS auxilisry service flow" height="400">
  <p><i>Figure: Auxiliary service implementation flowchart.</p>
</div>

<div align="center">
  <img src="https://github.com/MufradMahmud19/PRMS/blob/main//images/Client_design_gui.png" alt="PRMS screen workflow" height="400">
  <p><i>Figure: Auxiliary service screen workflow. </p>
</div>

---
## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: *Do not need to write anything here. Implement your service*

---

# Web API production deployment

**NOTE: This section might have significant changes along the course, please stay tunned to possible modifications. They will be discussed in Discord / Lovelace**

Please, note that if you are creating an auxiliary service, you do not need to complete this task. 


## Deployment architecture
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide an architecture diagram of the system ready for production deployment, including all the different components as well as their connections. 


</bloquote>

</details>

---

:pencil2: *Add your diagram here*

---

### Tools description

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
List all components you are using and a description of the role and functionality that this component has in the system. Explain why this component is necessary for and list alternatives. 

</bloquote>

</details>

---

:pencil2: *Add your text here*

---

## Deployment

<details>
<summary>
:computer: Content that must be included in this section
</summary>

<bloquote>
You must deploy the Wep API in environment similar to the one proposed in Exercise 3 and show that is working
&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
<strong>The code repository must contain: </strong>
<ol>
	<li>Scripts needed to setup the environment and deploy the web apit&nbsp;</li>
	<li>Software needed to create and maintain the certificates </li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>List of components that must be installed</li>
			<li>How to setup the environment</li>
			<li>How to deploy the web api into the environment</li>
			<li>How to run the different tests to check that your environment is properly configure</li>
		</ul>
	</li>
</ol>
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil: *Do not need to write anything here. Deploy your API and include all necessary files in the repository*

---


## Use of AI
Used AI,
- For formatting Github, for sorting and bringing and solving the mistakes of codes. (ChatGPT)
- For making the diagrams visually appealing. (Napkin AI)


---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Main API Development (Flask backend, database models, authentication), API Documentation & Testing, Database Design & Implementation, API Security Implementation, Dashboard UI/UX Design, Frontend Testing & Debugging, Analytics Service Development|Mufrad Mahmud|35 hours|
|Client Application Development (HTML, CSS, JavaScript), Responsive Design Implementation, Code Review and integration, Final Testing|Md. Noman|20 hours|
|Data Analysis & Reporting, Project Documentation & Wiki|Siraj Us Salekin|15 hours|