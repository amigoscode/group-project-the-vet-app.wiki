# Introduction
Veterinary clinics face significant challenges when it comes to storing and finding patient data using physical folders. Maintaining accurate and organized records is crucial for providing the best care for patients, but the manual process of filing and retrieving paper records can be time-consuming and prone to errors. Physical folders can also take up valuable space and be vulnerable to damage or loss, making it difficult for clinics to ensure the confidentiality and security of sensitive patient information. Additionally, the manual nature of physical folders makes it challenging to quickly access patient information, especially when multiple staff members are involved in a patient's care. These difficulties can lead to decreased efficiency, longer wait times for patients, and potentially even harm to the animals being treated.

# Objective
The objective of creating a veterinary clinic patient management system is to address the challenges associated with storing and finding patient data using physical folders. This solution aims to automate the process of storing, retrieving, and organizing patient information, making it easier for clinics to provide high-quality care. The system provides a secure and centralized database for storing patient data, allowing staff members to quickly access the information they need from any location. By eliminating the need for manual filing and retrieval of paper records, the system can help clinics reduce errors, improve efficiency, and ensure the confidentiality and security of sensitive patient information. Additionally, the system can be configured to meet the unique needs of each clinic, making it a versatile solution for managing patient records in the veterinary field.

# Scope
Patient Information Management: Store, retrieve, and manage patient information, including medical histories, lab results, and treatment plans.

Appointment Scheduling: Schedule appointments for patients, view available appointment times, and send reminders to clients about upcoming appointments.

Billing and Invoicing: Generate invoices for services provided, track payments, and produce financial reports for the clinic.

Reporting and Analytics: Generate reports and analytics on patient care and clinic performance, including appointment schedules, patient demographics, and billing information.

Electronic Medical Records (EMR): Store and manage electronic medical records, including imaging and lab results, in a secure and centralized database.

User Management: Manage user accounts, including assigning roles and permissions, resetting passwords, and managing user profiles.

# User Personas

`Veterinarian`: A licensed veterinarian who is responsible for the medical treatment of patients and needs to access patient information quickly and efficiently.

`Clinic Manager`: A person responsible for the overall management of the clinic, including financial and administrative tasks, who needs to be able to view patient records and track billing information.

`Veterinary Technician`: A licensed or registered veterinary technician who provides support to the veterinarian, including taking medical histories, collecting samples, and administering medications.

`Receptionist`: A person responsible for scheduling appointments, answering phone calls, and greeting clients who needs to be able to access patient information to schedule appointments and provide basic information about the patient's history.

`Client`: A person who is the owner of a pet and needs to be able to access information about their pet's health, view appointment schedules, and receive reminders about appointments and preventive care.

# Functional Requirements

### User Management
* The admin should be able to add a new user by providing the necessary information such as email, password, and name, so that the user can access the system's features.
* The admin should be able to retrieve a single user by ad or a list of all users to view and manage information
* The user should be able to register and log in and logout a user by providing their email and password, so that they can access the system's features.
* The user should be able to request a password reset for a user by providing their email so that they can regain access to their account.

### Features

#### Doctors
* `Doctors` will be able to create, read, update, and delete owners' information
* `Doctors` will be able to create, read, update, and delete pets' information
* `Doctors` will be able to create, read, update, and delete vaccines information
* `Doctors` will be able to create, read, update, and delete visits information
* `Doctors` will be able to add, see, update, and delete owners' and pets' profile picture
* `Doctors` will be able to create, read, update, and delete relevant documents regarding pets or any of their visits
* `Doctors` will be able to create reports regarding pets' conditions, vaccine history, or specific visits.

#### Owners
* `Owners` will be able to read their information by logging in to their account
* `Owners` will be able to read their pets' information by logging in to their account
* `Owners` will be able to read their pets' vaccination history by logging in to their account
* `Owners` will be able to read and print their pets' reports by logging in to their account
* `Owners` will be able to read their pets' visit history by logging in to their account
* `Owners` will be able to read their pets' pets' diagnostics and treatment history by logging in to their account

# Non-Functional Requirements:
* The API should be secure and protect against common web attacks
* The API should have a response time of less than 500ms
* The API should support JSON requests and responses

# Api Endpoints

### Dashboard

#### GET

* `api/v1/dashboard`: dashboard metrics

### Owner

#### GET

* `api/v1/owners`: get all owners
* `api/v1/owners/{id}`: get an owner by id

#### POST

* `api/v1/owners`: add owner

#### Delete

* `api/v1/owners/{id}`: delete owner

### Pet

#### GET

* `api/v1/pets`: get all pets
* `api/v1/pets/{id}`: get pet by id
* `api/v1/pets/allPetsOfAnOwner/{id}`: get all pets of an owner *********
* `api/v1/pets/{id}/profilePicture/download`: get pet profile pic

#### POST

* `api/v1/pets`: add pet
* `api/v1/pets/{id}/profilePicture/upload`: upload profile picture of a pet

#### DELETE

* `api/v1/pets/{id}`: delete pet by id

### Appointment

#### GET

* `api/v1/appointments`: get all appointments
* `api/v1/appointments/{id}`: get appointment by id

#### POST

* `api/v1/appointments/pet/{petId}`: add appointment to pet *********

#### DELETE

* `api/v1/appointments/{id}`: delete appointment by id

### Vaccine

#### GET

* `api/v1/vaccines`: get all vaccines
* `api/v1/vaccines/{id}`: get vaccines by id

#### POST

Pending add vaccine to visit, if the vaccine has to be created first using a post method and then using a put method the many-to-many relationship is created

the idea here is to create a new vaccine every time or just have a table with all the vaccines and link each to the new visit

### Documents

#### GET

* `api/v1/documents`: get all documents
* `api/v1/documents/pet/{petId}/download/{documentKey}`: get document of a pet by key
* `api/v1/documents/visit/{visitId}/download/{documentKey}`: get document of a visit by key

#### POST

* `api/v1/documents/pet/{petId}/documet/upload`: add document to a pet
* `api/v1/documents/visit/{visitId}/documet/upload`: add document to a visit


# Diagrams

### Architecture Diagram

![Screenshot 2023-02-13 at 4 55 37 PM](https://user-images.githubusercontent.com/96601442/218593067-f9d946bb-402c-4621-b0db-696aa1e32db6.png)

### Entity Relationship Diagram

![Screenshot 2023-02-27 at 7 11 21 AM](https://user-images.githubusercontent.com/96601442/221572495-758a6797-5a1c-4b18-a68c-d3dff65079e4.png)






