# HealthHub – An Integrated Online Healthcare Management System

# 1. Introduction
## 1.1 Purpose
The purpose of this Software Requirements Specification (SRS) document is to define the functional and non-functional requirements of the HealthHub system. This document serves as a comprehensive reference for the development team, project supervisor, testers, and future maintainers by providing a clear understanding of the system's features, behavior, and constraints.

HealthHub is a web-based healthcare management system designed to simplify access to essential healthcare services. The application enables users to register and log in securely, search hospitals, view doctor profiles, book appointments, manage emergency contacts, search ambulance services, check ICU and CCU availability, locate vaccines and anti-venoms, search blood availability in blood banks, update personal health records, receive hospital recommendations, and complete online payments for healthcare-related services.

The primary objective of this document is to ensure that every stakeholder has a shared understanding of the system requirements before implementation begins, thereby reducing misunderstandings and improving software quality.

## 1.2 Intended Audience
This document is intended for the following stakeholders:

* Project Supervisor: To review and evaluate the project requirements and overall system design.
* Development Team: To understand the system requirements and implement the application accordingly.
* UI/UX Designers: To design interfaces that satisfy the functional requirements.
* Software Testers: To verify that the implemented system meets all specified requirements.
* Project Maintainers: To facilitate future maintenance, enhancements, and troubleshooting.
* End Users: To understand the services and capabilities provided by the HealthHub system.

## 1.3 Intended Use
This SRS document will be used throughout the Software Development Life Cycle (SDLC) as the primary reference for designing, developing, testing, and maintaining the HealthHub application. It provides a structured description of the system's functionality and quality requirements to ensure consistency among all project members.

The document will also assist in project planning, requirement validation, implementation, testing, documentation, and future upgrades.

## 1.4 Product Scope
HealthHub is a web-based healthcare platform that aims to improve accessibility to healthcare information and emergency services through a single, user-friendly application.

The system allows users to:

* Register and securely log into the application.
* Search hospitals by name or location.
* View detailed doctor profiles.
* Book medical appointments online.
* Manage emergency hospital contacts.
* Search ambulance services.
* Check ICU and CCU availability in hospitals.
* Search vaccines and anti-venoms.
* Search blood availability in blood banks.
* Receive hospital recommendations based on user preferences.
* Maintain and update personal health records.
* Complete secure online payments for healthcare services.

The application is designed to reduce the time required to access healthcare information while providing reliable, accurate, and easily accessible medical services through a centralized platform.

## 1.5 Risk Definition
The successful operation of HealthHub depends on several technical and operational factors. The following risks have been identified during the requirement analysis phase:

### 1.5.1 Internet Connectivity
Since HealthHub is a web-based application, users must have a stable internet connection. Poor connectivity may prevent users from accessing healthcare services.

### 1.5.2 Data Accuracy
The accuracy of hospital information, doctor details, ICU/CCU availability, ambulance services, blood bank information, and vaccine availability depends on timely updates from authorized healthcare providers. Outdated information may affect user decisions.

### 1.5.3 Data Security and Privacy
HealthHub stores personal and health-related information. Unauthorized access, data breaches, or improper handling of sensitive information may compromise user privacy. Appropriate authentication, authorization, and encryption mechanisms should be implemented.

### 1.5.4 Payment Security
Online payment transactions must be processed securely. Any payment gateway failure or security vulnerability may interrupt payment processing or expose financial information.

### 1.5.5 System Availability
Unexpected server failures, maintenance, or network issues may temporarily make the application unavailable. Proper backup and recovery mechanisms should be considered.

### 1.5.6 Human Error
Incorrect data entered by users or healthcare administrators may result in inaccurate search results or incorrect medical information.

### 1.5.7 Third-Party Service Dependency
Some functionalities may depend on third-party APIs or external services, such as payment gateways, mapping services, or healthcare databases. Service interruptions from these providers may affect system functionality.

# 2. Overall Description
## 2.1 Product Perspective
HealthHub is an independent web-based healthcare management application developed using modern web technologies. The system serves as a centralized platform where users can easily access healthcare-related information and services without visiting multiple websites or contacting hospitals individually.

The application integrates several healthcare functionalities into a single platform, enabling users to search hospitals, book appointments, contact emergency services, locate ambulances, search ICU and CCU availability, update health records, and perform online payments. The system is designed with a modular architecture so that additional healthcare services can be integrated in future versions.

## 2.2 Product Functions
HealthHub provides the following major functionalities:

* User Registration
* User Login and Authentication
* Hospital Search
* Doctor Profile Management
* Appointment Booking
* Hospital Recommendation
* Manage Emergency Contact
* Ambulance Search
* Search ICU and CCU Availability
* Search Vaccine and Anti-Venoms
* Search Blood in Blood Banks
* Online Payment Integration
* Personal Health Record Management

These features work together to provide users with a convenient and comprehensive healthcare service platform.

## 2.3 User Classes and Characteristics
HealthHub supports multiple categories of users with different responsibilities.

### 2.3.1 General Users (Patients)
General users are individuals seeking healthcare services. They can create accounts, search hospitals, book appointments, manage health records, and access emergency healthcare information.

Characteristics:

* Basic computer and smartphone knowledge
* Internet access
* Registered account

### 2.3.2 Hospital Administrators
Hospital administrators manage hospital information available in the system.

Responsibilities include:

* Updating hospital details
* Updating ICU and CCU availability
* Managing doctor information
* Updating emergency contact numbers
* Managing appointment schedules

### 2.3.3 Blood Bank Administrators
Blood bank administrators maintain blood inventory information.

Responsibilities include:

* Updating blood availability
* Managing donor information
* Maintaining accurate blood stock records

### 2.3.4 System Administrator
The system administrator manages the overall application.

Responsibilities include:
* User management
* Database maintenance
* System security
* Backup and recovery
* Monitoring system performance

## 2.4 User Needs
Users expect HealthHub to provide accurate, reliable, and easily accessible healthcare information.

The system should enable users to:

* Create and manage personal accounts.
* Securely access healthcare services.
* Search nearby hospitals quickly.
* Find doctors and book appointments.
* Contact hospitals during emergencies.
* Check ICU and CCU availability before visiting hospitals.
* Search ambulance services during emergencies.
* Locate blood availability in blood banks.
* Search available vaccines and anti-venoms.
* Maintain personal health records.
* Make secure online payments.
* Receive reliable healthcare recommendations.

The application should minimize the time required to obtain healthcare information while maintaining data accuracy and system reliability.

## 2.5 Operating Environment
The HealthHub system will operate in the following environment:

### 2.5.1 Client Side
* Google Chrome
* Mozilla Firefox
* Microsoft Edge
* Safari
* Mobile browsers

### 2.5.2 Server Side
* Node.js Runtime Environment
* Express.js Framework

### 2.5.3 Database
* MySQL Database Server

### 2.5.4 Operating Systems
* Windows
* Linux
* macOS
* Android
* iOS

### 2.5.5 Network
* Internet connection required

## 2.6 Constraints
The HealthHub system is subject to the following constraints:

* Users must have an active internet connection.
* The application depends on the availability of hospital and healthcare data.
* Payment functionality depends on third-party payment gateway services.
* Healthcare information must comply with applicable privacy and security regulations.
* The system should be optimized for modern web browsers.
* User authentication is required before accessing personalized services.
* Hospital and blood bank information must be updated regularly by authorized personnel.

## 2.7 Assumptions
The following assumptions have been made during system analysis:

* Users have access to the internet.
* Users possess basic knowledge of using web applications.
* Hospitals regularly update their information.
* Blood banks maintain accurate inventory records.
* Payment gateway services remain operational.
* Healthcare providers cooperate by providing accurate and updated information.
* The application database is regularly maintained and backed up.

## 2.8 Dependencies
The functionality of HealthHub depends on several external services and resources, including:

* Stable internet connectivity
* MySQL database server
* Node.js runtime environment
* Secure payment gateway services
* Hospital information database
* Blood bank database
* Ambulance service database
* Healthcare administration updates

These dependencies are essential to ensure the proper functioning and reliability of the HealthHub system.

# 3. Requirements
## 3.1 Functional Requirements
### 3.1.1 Registration
As a new patient, I want to create a HealthHub account by providing my personal information so that I can securely access healthcare services such as hospital search, doctor appointments, emergency contacts, ambulance services, and health record management.

During registration, I will provide my full name, email address, phone number, date of birth, gender, address, password, and confirm password. The system will validate all required information before creating my account.

Success:
* The system validates all required fields.
* The system verifies that the email address follows a valid format.
* The system checks whether the email address is already registered.
* The system confirms that the password and confirm password match.
* The user's password is encrypted before being stored.
* A new patient account is created successfully.
* The system displays the message "Registration Successful."
* The user is redirected to the Login page to access their account.

Failure:
* If any required field is left empty, the system displays "Please fill in all required fields."
* If the email address is already registered, the system displays "Email already exists."
* If the password and confirm password do not match, the system displays "Password and Confirm Password do not match."
* If the email format is invalid, the system asks the user to enter a valid email address.
* If registration cannot be completed due to a system error, the user receives an appropriate error message and is requested to try again later.

### 3.1.2 Login
As a registered user (Patient, Doctor, Hospital Authority, Ambulance Provider, or Administrator), I want to securely log in to the HealthHub system using my registered email address and password so that I can access services and information according to my role.

The system authenticates my credentials and grants access only if they are valid.

Success:
* The system validates the user's email address and password.
* The system authenticates the user securely.
* A secure user session is created.
* The user is redirected to the appropriate dashboard based on their role:
  - Patient Dashboard
  - Doctor Dashboard
  - Hospital Authority Dashboard
  - Ambulance Provider Dashboard
  - Administrator Dashboard

* The user can securely access authorized HealthHub services.
* The user can log out securely when finished.

Failure:
* If the email address or password is incorrect, the system displays **"Invalid email or password."**
* If no account exists with the provided email address, the system displays **"User account not found."**
* If authentication fails repeatedly, the user can use the **Forgot Password** option to reset their password.
* If the session expires, the user is redirected to the Login page and asked to sign in again.

### 3.1.3 Hospital Search
As a user, I want to search for hospitals by hospital name or location so that I can quickly find suitable healthcare facilities and view important information before visiting.

The system allows users to search hospitals based on hospital name, city, or district and provides detailed information, including available departments, contact information, bed availability, ICU availability, and operating hours.

Success:
* The system allows users to search hospitals by hospital name, city, or district.
* The system displays a list of hospitals that match the search criteria.
* The system displays hospital details, including hospital name, address, contact number, available departments, and operating hours.
* The system displays the number of available beds for each hospital.
* The system displays the current ICU bed availability.
* The user can select a hospital to view complete information before making a healthcare decision.
* The search results are presented in a clear and organized format, making it easy for users to compare hospitals.

Failure:
* If no hospitals match the search criteria, the system displays **"No hospitals found for the selected search criteria."**
* If invalid or incomplete search information is entered, the system requests the user to provide valid search criteria.
* If hospital information cannot be retrieved due to a system or network error, the system displays an appropriate error message and asks the user to try again later.
* If hospital availability information is temporarily unavailable, the system informs the user that the information is currently unavailable.
