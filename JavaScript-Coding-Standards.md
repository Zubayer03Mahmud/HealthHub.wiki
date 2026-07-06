# Author
****Shahriar Nafiz Joy(SNJ), Konok Chandra Ray(KR), Protik Das(PD)****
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
# Arrays
```js
const hospitals = [
    'City Hospital',
    'Medical College Hospital',
    'National Heart Institute',
];
```

# Functions
Functions should perform one task only.
Good
```js
function getDoctorName( doctor ) {
    return doctor.name;
}
```
Avoid creating long functions responsible for multiple operations.

# Arrow Functions
Use arrow functions for callbacks.
```js
const doctorNames = doctors.map(
    ( doctor ) => doctor.name
);
```
# Comments
Comments should explain why, not what.
Good
```js
// Retry because network requests occasionally timeout.
```
Avoid
```js
// Increment counter.
counter++;
```
# Error Handling
Always handle exceptions.
```js
try {
    await fetchAppointments();
} catch ( error ) {
    console.error( error );
}
```
# Imports
Group imports logically.
```js
import React from 'react';

import api from '../api';

import AppointmentCard from '../components/AppointmentCard';
```
# File Naming
Use lowercase **kebab-case.**
Examples
```js
appointment-service.js

hospital-api.js

doctor-profile.js

patient-dashboard.js
```
# HealthHub Project Rules
Every contributor must follow these rules:

* Follow the JavaScript Coding Standards.
* Use tabs for indentation.
* Use single quotes for strings.
* End every statement with a semicolon.
* Prefer const and let instead of var.
* Use strict equality (===, !==).
* Keep functions small and reusable.
* Avoid global variables.
* Organize code into reusable modules.
* Document exported functions with JSDoc.
* Write meaningful comments that explain the reasoning behind the code.
* Lint all code using the project's ESLint configuration before committing.
* Ensure all pull requests pass linting and code review before merging.

# Conclusion
Following these JavaScript coding standards ensures consistency, maintainability, and scalability across the HealthHub application. By adhering to the WordPress JavaScript Coding Standards and project-specific conventions, developers can produce high-quality code that is easier to understand, test, review, and maintain throughout the project's lifecycle.
# References
* [MDN Web Docs – JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)

* [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)

* [Google JavaScript Style Guide](https://google.github.io/styleguide/jsguide.html)

* [ESLint Documentation](https://eslint.org/docs/latest/)

* [ECMAScript Language Specification](https://tc39.es/ecma262/)

* [JavaScript.info](https://javascript.info/)













