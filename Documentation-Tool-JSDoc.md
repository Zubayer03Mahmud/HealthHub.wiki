# Author
**Zubayer Al-Mahmud**, **Dipu Mojumder**, **Al-Amin** 
# Introduction
### What is JSDoc?

JSDoc is the official documentation tool used in the HealthHub project for documenting JavaScript source code. It enables developers to write structured comments that describe the purpose, parameters, return values, exceptions, and usage of functions, classes, objects, and modules.
JSDoc automatically generates professional HTML documentation directly from source code comments, making the project easier to understand, maintain, and extend.
For HealthHub, JSDoc serves as the primary documentation standard for all exported JavaScript modules, APIs, services, and reusable components.

# Purpose
The HealthHub project uses JSDoc to:
- Maintain consistent code documentation.
- Improve code readability.
- Generate API documentation automatically.
- Help new developers understand the project quickly.
- Improve IDE support(VS Code, WebStorm, etc).
- Reduce maintenance effort.
- Support future scalability.

# Scope
JSDoc documentation is required for all major JavaScript modules within HealthHub, including:
- Authentication Module
- Patient Management
- Doctor Management
- Hospital Management
- Appointment System
- Pharmacy Module
- Diagnostic Services
- Ambulance Services
- Medical Records
- Notification Services
- Payment Module
- Admin Dashboard
- Utility Functions
- API Services

# Installation
## Prerequisites
Before installing JSDoc, ensure the following software is installed:
- Node.js
- npm or Yarn
- Git
- Visual Studio Code (Recommended)

## Installation Steps:
1. Navigate to the project directory.
    - cd HealthHub
2. Initialize the project (if not already initialized).
    - npm init -y
3. Install JSDoc as a development dependency.
    - npm install --save-dev jsdoc
4. Verify installation.
    - npx jsdoc --version


## Generating Documentation

Generate documentation for a JavaScript file.
- npx jsdoc src/api/appointment-api.js

Generate documentation for the complete project.
- npx jsdoc src -r

Specify an output directory.
- npx jsdoc src -r -d docs

After generation, open:
- docs/index.html
using any web browser.

## Documentation Standards
Every exported function, class, service, utility, and API should include JSDoc comments.
Documentation should include:
- Description
- Parameters
- Return value
- Exceptions (if applicable)
- Examples (optional)

## Documentation Functions
Documenting Functions JSDoc helps document function parameters, return values, and descriptions, improving code readability.
Example from the Appointment Module.
```js
/**
* Books a doctor's appointment.
*
* @param {number} patientId Patient identifier.
* @param {number} doctorId Doctor identifier.
* @param {string} appointmentDate Appointment date.
* @returns {Promise<Object>} Appointment information.
*/
async function bookAppointment(
    patientId,
    doctorId,
    appointmentDate
) {


}
```

## Documentating Classes
Documenting Classes JSDoc can be used to document class definitions and their methods, including constructors.
Example from Hospital class

```js
class Hospital {


    /**
     * Creates a Hospital object.
     *
     * @param {number} id Hospital ID.
     * @param {string} name Hospital name.
     * @param {string} location Hospital location.
     */
    constructor(
        id,
        name,
        location
    ) {


    }


}
```

## Documenting Objects
Documenting Objects can describe objects with JSDoc annotations.

```js

/**
* Represents a patient.
*
 @typedef {Object} Patient
* @property {number} id Patient ID.
* @property {string} name Patient name.
* @property {string} bloodGroup Blood group.
* @property {string} phone Contact number.
* @property {string} email Email address.
*/

```

## Documenting API Services

```js
/**
* Retrieves all hospitals.
*
* @async
* @returns {Promise<Array>} List of hospitals.
*/
async function getHospitals() {


}

```

## Documenting Asynchronous Functions

```js
/**
* Retrieves appointment history.
*
* @async
* @param {number} patientId Patient ID.
* @returns {Promise<Array>} Appointment history.
*/
async function getAppointmentHistory(
    patientId
) {


}

```

## Documenting Modules
```js

/**
* Hospital Management Module
*
* Provides functions for searching hospitals,
* checking ICU availability,
* and viewing hospital details.
*
* @module HospitalService
*/

```

## Best Practices 

HealthHub developers should follow these documentation practices:
- Document every exported function.
- Document all reusable utility functions.
- Keep descriptions concise and meaningful.
- Update documentation whenever code changes.
- Use proper parameter and return types.
- Keep documentation synchronized with implementation.
- Follow consistent formatting across all modules.

## IDE Support

JSDoc integrates with modern development environments, including:
- Visual Studio Code
- WebStorm
- IntelliJ IDEA
- Eclipse Theia

Benefits include:
- Intelligent auto-completion
- Parameter hints
- Hover documentation
- Better navigation
- Improved code readability

## Generated Documentation

JSDoc generates professional HTML documentation containing:
--Module documentation
- Class hierarchy
- Function descriptions
- API references
- Parameter information
- Return values
- Type information
- Searchable documentation pages

## HealthHub Documentation Policy 

For the HealthHub project, all developers must follow these documentation rules: 

- Every exported function must include a JSDoc comment. 
- All classes, modules, and reusable components must be documented. 
- API services should specify request parameters and return values. 
- Asynchronous functions must use the @async annotation. 
- Custom objects should be documented using @typedef. 
- Documentation must be updated whenever functionality changes. 
- Documentation generation should be verified before every major release. 



## Advantages
Using JSDoc in the HealthHub project provides several benefits:

- Automatically generates professional API documentation.
- Improves code readability and maintainability.
- Enhances collaboration among team members.
- Simplifies onboarding for new developers.
- Provides rich IDE support, including auto-completion and tooltips.
- Encourages consistent documentation practices.
- Reduces development and maintenance time.
- Helps identify incorrect parameter and return types early.
- Supports scalable software development.


## Limitations

Although JSDoc is highly beneficial, it has some limitations:

- Documentation must be updated whenever the source code changes.
- Poorly maintained comments may become outdated.
- Writing documentation requires additional development time.
- Dynamic JavaScript features may not always be fully represented.
- Large projects require disciplined documentation practices.

## Conclusion 

JSDoc is the official JavaScript documentation tool for the HealthHub project. By following a 
consistent documentation standard, the development team can produce high-quality, 
self-explanatory, and maintainable code. Automated documentation generation, improved IDE 
support, and standardized API references make JSDoc an essential component of the 
HealthHub software development process, ensuring long-term maintainability and efficient 
collaboration among team members.



## Reference:

- JSDoc. (n.d.). *Official JSDoc Documentation*. https://jsdoc.app/
- JSDoc. (n.d.). *Getting Started*. https://jsdoc.app/about-getting-started
- JSDoc. (n.d.). *Tags Reference*. https://jsdoc.app/index.html#block-tags
- Mozilla Developer Network (MDN). (n.d.). *JavaScript Guide*. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide
- GitHub Docs. (n.d.). *Basic Writing and Formatting Syntax*. https://docs.github.com/en/get-started/writing-on-github
- Visual Studio Code. (n.d.). *JavaScript in Visual Studio Code*. https://code.visualstudio.com/docs/languages/javascript








