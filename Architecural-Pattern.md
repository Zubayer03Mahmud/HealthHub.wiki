# Architectural Pattern

## Selected Architectural Pattern: Model–View–Controller (MVC)

### 4.1 Description

The HealthHub system follows the **Model–View–Controller (MVC)** architectural pattern. MVC splits the application into three parts, each with one job, so that the interface, the business rules, and the data never get tangled together.

- **Model** — Manages the application's data, business logic, and database interactions (hospitals, doctors, appointments, blood banks, payments, health records, etc.).
- **View** — The user interface, built with plain HTML, CSS, and JavaScript, through which patients, doctors, hospital authorities, ambulance providers, and administrators interact with the system.
- **Controller** — The middleman between View and Model. It receives requests from the browser, calls the right business logic, and sends the result back to be displayed.

Keeping these three separate means a change in one layer rarely breaks the others — for example, redesigning a page's HTML/CSS doesn't touch the appointment-booking logic, and changing how appointments are stored in the database doesn't require touching the page at all.

---

### 4.2 MVC Architecture in HealthHub


---

### 4.3 Usage / Application

HealthHub's frontend is built with **HTML, CSS, and JavaScript** and is served as static pages by the backend. The backend is built with **Node.js and Express.js**, where **Controllers** handle incoming requests (e.g. searching hospitals, booking an appointment, checking ICU/CCU availability) and **Models** handle reading from and writing to the **MySQL** database. The View communicates with the Controller through simple HTTP requests (fetch/AJAX calls or standard form submissions), keeping the interface completely independent of how data is stored or processed.

---

### 4.4 Project Structure

```
HealthHub/
├── public/                          # View
│   ├── css/
│   ├── js/
│   ├── images/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── hospital-search.html
│   ├── doctor-profile.html
│   ├── appointment.html
│   ├── emergency-contact.html
│   ├── ambulance.html
│   ├── icu-ccu.html
│   ├── vaccine-search.html
│   ├── blood-bank.html
│   ├── recommendation.html
│   ├── payment.html
│   └── health-record.html
│
├── server/
│   ├── controllers/                 # Controllers
│   │   ├── AuthController.js
│   │   ├── HospitalController.js
│   │   ├── DoctorController.js
│   │   ├── AppointmentController.js
│   │   ├── EmergencyContactController.js
│   │   ├── AmbulanceController.js
│   │   ├── ICUCCUController.js
│   │   ├── VaccineController.js
│   │   ├── BloodBankController.js
│   │   ├── RecommendationController.js
│   │   ├── PaymentController.js
│   │   └── HealthRecordController.js
│   │
│   ├── models/                      # Models
│   │   ├── User.js
│   │   ├── Hospital.js
│   │   ├── Doctor.js
│   │   ├── Appointment.js
│   │   ├── EmergencyContact.js
│   │   ├── Ambulance.js
│   │   ├── Vaccine.js
│   │   ├── BloodBank.js
│   │   ├── Payment.js
│   │   └── HealthRecord.js
│   │
│   ├── routes/
│   │   └── index.js
│   │
│   ├── config/
│   │   └── database.js
│   │
│   └── app.js
│
└── database/
    └── migrations/
```

| MVC Component | HealthHub Implementation |
|---|---|
| Model | Sequelize models that manage data and interact with the MySQL database. |
| View | Static HTML pages (with CSS and JavaScript) that provide the user interface. |
| Controller | Express controllers that process API requests, run business logic, and communicate with models. |

---

### 4.5 Practical Example

**Scenario: Patient Books an Appointment**

1. The patient opens the Appointment page (`appointment.html`) and selects a doctor, date, and time.
2. The page's JavaScript sends this request to the `AppointmentController` (Controller).
3. The controller validates the input (e.g. checks the slot isn't already taken) and calls the `Appointment` Model.
4. The `Appointment` Model checks doctor availability in the MySQL database and creates a new appointment record.
5. The controller sends the result back to the View.
6. The patient sees a booking confirmation on the page, and the appointment status is updated to "Booked."

---

### 4.6 Advantages of Using MVC in HealthHub

- **Separation of Concerns** — The interface, business rules, and data handling are kept independent, so each can be worked on without disturbing the others.
- **Maintainability** — Fixing a bug or changing a rule (e.g. how ICU availability is calculated) only touches the relevant Model/Controller, not the whole app.
- **Reusability** — The same Model (e.g. `Hospital`) can be reused by multiple Controllers (Hospital Search, Emergency Contact, ICU & CCU Search).
- **Scalability** — New features from the SRS, such as Hospital Recommendation or Payment Integration, can be added as new Controller/Model pairs without restructuring the existing system.
- **Testability** — Controllers and Models can be tested on their own, without needing the actual browser UI.
- **Parallel Development** — Frontend pages and backend logic can be built at the same time by different people, since they only need to agree on the API contract.

---
