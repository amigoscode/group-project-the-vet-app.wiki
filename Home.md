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

Veterinarian: A licensed veterinarian who is responsible for the medical treatment of patients and needs to access patient information quickly and efficiently.

Clinic Manager: A person responsible for the overall management of the clinic, including financial and administrative tasks, who needs to be able to view patient records and track billing information.

Veterinary Technician: A licensed or registered veterinary technician who provides support to the veterinarian, including taking medical histories, collecting samples, and administering medications.

Receptionist: A person responsible for scheduling appointments, answering phone calls, and greeting clients who needs to be able to access patient information to schedule appointments and provide basic information about the patient's history.

Client: A person who is the owner of a pet and needs to be able to access information about their pet's health, view appointment schedules, and receive reminders about appointments and preventive care.

#Functional Requirements

###User Management
As a developer, I want to be able to add a new user by providing the necessary information such as email, password, and name, so that the user can access the system's features.
As a developer, I want to be able to update an existing user's information by providing the user's ID and updated information, so that the user's information is accurate and up-to-date.
As a developer, I want to be able to retrieve a list of all users in the system, so that I can view and manage them.
As a developer, I want to be able to retrieve a single user's information by providing their ID, so that I can view and manage the user's details.
As a developer, I want to be able to login a user by providing their email and password, so that they can access the system's features.
As a developer, I want to be able to logout a user, so that they can no longer access the system's features.
As a developer, I want to be able to request a password reset for a user by providing their email, so that they can regain access to their account.
As a developer, I want to be able to reset a user's password by providing their email, so that they can regain access to their account.

Device Management
As a developer, I want to be able to add a new weather station device to the system by providing its unique identification number and location information, so that I can easily manage the device through the API.
As a developer, I want to be able to retrieve a single weather station device by its unique identification number, so that I can view its current configuration and status.
As a developer, I want to be able to retrieve a list of all weather station devices in the system, so that I can view their current configurations and statuses.
As a developer, I want to be able to update the information of an existing weather station device by providing its unique identification number, so that I can easily manage the device's configuration and status.
As a developer, I want to be able to disable a weather station device by providing its unique identification number, so that I can stop the device from sending data.
As a developer, I want to be able to enable a disabled weather station device by providing its unique identification number, so that I can start the device sending data again.
As a developer, I want to be able to delete a device by providing its ID, so that I can remove it from the system.
As a developer, I want to be able to configure the settings of an existing weather station device by providing its unique identification number, so that I can easily manage the device's measurement settings.
As a developer, I want to be able to update the configuration settings of an existing weather station device by providing its unique identification number, so that I can easily manage the device's measurement settings.

Data Management
As a developer, I want to be able to retrieve the status of an existing weather station device by providing its unique identification number, so that I can view the device's status.
As a developer, I want to be able to retrieve a list of all weather station devices' current measurements in the system, so that I can view their current weather conditions.
As a developer, I want to be able to retrieve a weather station device's current measurement data by providing its unique identification number, so that I can view the device's current weather conditions.
As a developer, I want to be able to retrieve a list of all weather station devices' current measurements in the system, so that I can view their current weather conditions.
As a developer, I want to be able to retrieve a single weather station device's measurement history data by providing its unique identification number, so that I can view the device's past weather conditions.

#Non-Functional Requirements:
The API should be secure and protect against common web attacks
The API should have a response time of less than 500ms
The API should support JSON requests and responses

# Diagrams

### Entity Relationship Diagram

![Screenshot 2023-02-13 at 4 05 28 PM](https://user-images.githubusercontent.com/96601442/218585559-538ae083-f1be-47c8-8d18-ee2df5b27833.png)




