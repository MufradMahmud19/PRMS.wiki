# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

:pencil2: *Table 1: User*

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
| user_id | INTEGER | Auto Increment | Unique identifier for a user | Unique, Not Null | Primary Key |
| username | VARCHAR(80) | Not Null | Username for authentication | Unique | |
| password_hash | VARCHAR(128) | Not Null | Encrypted password | | |
| role | VARCHAR(50) | Not Null | User role (doctor, nurse, admin) | | |


*Table 2: Patient*

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
| id | INTEGER | Auto Increment | Unique identifier for a patient | Unique, Not Null | Primary Key |
| name | VARCHAR(100) | Not Null | Patient's full name | | |
| age | INTEGER | Not Null | Patient's age | | |
| contact_info | VARCHAR(100) | Not Null | Contact information | | |
| created_at | DATETIME | | Record creation timestamp | Default: current_timestamp | |
| updated_at | DATETIME | | Record update timestamp | Default: current_timestamp, On Update: current_timestamp | |


*Table 3: Visit*

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
| visit_id | INTEGER | Auto Increment | Unique identifier for visit | Unique, Not Null | Primary Key |
| patient_id | INTEGER | Not Null | Links to patient record | | Foreign Key to Patient(id) |
| doctor_id | INTEGER | Not Null | Doctor handling the visit | | Foreign Key to User(user_id) |
| visit_date | DATETIME | Not Null | Date and time of the visit | Default: current_timestamp | |
| diagnosis | TEXT | | Diagnosis details | | |


*Table 4: Prescription*

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
| prescription_id | INTEGER | Auto Increment | Unique prescription identifier | Unique, Not Null | Primary Key |
| patient_id | INTEGER | Not Null | Patient receiving prescription | | Foreign Key to Patient(id) |
| doctor_id | INTEGER | Not Null | Prescribing doctor | | Foreign Key to User(user_id) |
| visit_id | INTEGER | | Associated visit | | Foreign Key to Visit(visit_id) |
| drug_name | VARCHAR(100) | Not Null | Name of the drug | | |
| dosage | VARCHAR(50) | Not Null | Dosage of the drug | | |
| duration | INTEGER | Not Null | Duration in days | | |


*Table 5: Report*

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
| report_id | INTEGER | Auto Increment | Unique report identifier | Unique, Not Null | Primary Key |
| patient_id | INTEGER | Not Null | Report linked to a patient | | Foreign Key to Patient(id) |
| report_type | VARCHAR(50) | Not Null | Type of report | | |
| report_data | TEXT | Not Null | Data within the report | | |
| created_at | DATETIME | | Report creation timestamp | Default: current_timestamp | |


<div align="center">
  <img src="https://github.com/MufradMahmud19/PRMS/blob/main//images/Database_relationships.png" alt="Relations_among_concepts" height="400">
  <p><i>Figure: Diagram that represents the database relationships. </p>
</div>

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

- **For drawing diagram according to our concept (DiagramGPT AI)**
---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|All tasks (simultaneously)|Md. Noman, Mufrad Mahmud, Siraj Us Salekin|4-5 hours Approx.| 