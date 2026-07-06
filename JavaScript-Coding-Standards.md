# Author
****Shahriar Nafiz Joy(SNJ),Konok Chandra Ray(KR),Protik Das(PD)****
#  Purpose
This document establishes the official JavaScript coding standards for the HealthHub project. The objective is to ensure that every contributor writes consistent, maintainable, readable, and scalable code throughout the application.
All JavaScript source code must comply with these standards before being merged into the main branch.
# Scope
These standards apply to all JavaScript files within the HealthHub project, including:
* User Authentication
* Hospital Management
* Doctor Management
* Appointment System
* Pharmacy Module
* Diagnostic Services
* Ambulance Services
* Medical Records
* Notification System
* Administrative Dashboard
* Shared Utilities and API Services
# Coding Principles
Developers should follow these core principles:
* Write clean and readable code.
* Keep code simple and maintainable.
* Follow the Single Responsibility Principle (SRP).
* Avoid duplicate code.
* Prefer reusable components and utility functions.
* Use meaningful names for variables, functions, classes, and files.
* Ensure consistency across the project.
# Naming Conventions
## Variables
Use **camelCase**.
```js
const patientName = 'Boishakhi Mojumder';
let appointmentDate = '2026-07-05';
let doctorId = 101;
```
## Functions
Function names should use verbs and follow camelCase.
```js
function bookAppointment() {}
function cancelAppointment() {}
function searchHospital() {}
```
# Classes
Use PascalCase.
```js
class AppointmentService {}
class HospitalManager {}
class PatientProfile {}
```
# Constants
Use UPPER_SNAKE_CASE.
```js
const API_BASE_URL = '/api';
const MAX_LOGIN_ATTEMPTS = 5;
const DEFAULT_PAGE_SIZE = 20;
```
# Boolean Variables
Start with:
* is
* has
* can
* should
```js
const isLoggedIn = true;
const hasMedicalHistory = false;
const canBookAppointment = true;
```
# Variable Declaration
Always use:
* const
* let
Avoid:
* var
Example:
```js
const hospitalList = [];
let currentPatient = null;
```
# Indentation
Use tabs for indentation.
```js
if ( isLoggedIn ) {
    loadDashboard();
}
```
# Spacing
Always place spaces
* around operators
* after commas
* inside control statements

Good
```js
const totalCost = consultationFee + serviceCharge;

bookAppointment( patientId, doctorId );
```

Bad
```js
const totalCost=consultationFee+serviceCharge;
bookAppointment(patientId,doctorId);
```
# Semicolons
Every statement must end with a semicolon.
```js
const user = {};
loadDashboard();
```

# Curly Braces
Always use braces.
```js
if ( isAvailable ) {
    bookAppointment();
}
```

Bad
```js
if ( isAvailable )
    bookAppointment();
```

# Equality
Always use strict equality.
```js
if ( patientId === doctor.patientId ) {


}


if ( user !== null ) {


}
```
Never use
```js
==


!=
```



# Strings
Use single quotes.
```js
const hospitalName = 'City Hospital';
Use template literals only when needed.
const message = `Welcome ${ patientName }`;
```
# Objects
Format objects consistently.
```js
const patient = {
    id: 10,
    name: 'John',
    bloodGroup: 'O+',
    email: 'john@example.com',
};
```











