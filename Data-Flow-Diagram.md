# Data Flow Diagram (DFD)

**Authors**

Protik Das

---

## Description

The Data Flow Diagram (DFD) illustrates how data moves through the **Smart Health Emergency System**. It represents the interactions between external entities, system processes, and data stores. Two levels of DFD have been prepared: **Level 0 (Context Diagram)** and **Level 1 (Detailed DFD)**.

**Diagram Design Tool:** All DFD diagrams were created using **Eraser.io**.

---

# DFD Level 0 (Context Diagram)

![Level 0 DFD - hand drawn](images/DFD0.jpeg)

**Finalized diagram:**

![Level 0 DFD - digital](images/DFD0Digital.png)


**Figure 1:** Level 0 Data Flow Diagram (Context Diagram)

### Description

The Level 0 Data Flow Diagram represents the **Smart Health Emergency System** as a single process (**Process 0**) and defines the system boundary. It shows only the interactions between external entities and the system, without revealing any internal processes or data stores.

Six external entities communicate with the system:

### Patient
The Patient is the primary user of the system. The patient sends:

- Registration and login information
- Emergency requests
- Doctor appointment requests
- Ambulance and ICU/bed booking requests
- Blood, vaccine, and anti-venom search requests
- Payment details

The patient receives:

- Login confirmation
- Hospital recommendations
- Appointment confirmation
- Ambulance information
- Blood, vaccine, and anti-venom availability
- Payment status and medical report

### Doctor

The Doctor provides:

- Doctor schedule
- Availability status
- Prescriptions
- Patient diagnosis

The Doctor receives:

- Appointment information
- Patient details

### Hospital Authority

The Hospital Authority provides:

- Hospital information
- Bed and ICU availability
- Blood, vaccine, and anti-venom stock
- Emergency updates

The Hospital Authority receives:

- Emergency alerts
- Patient admission requests
- Stock search requests

### Ambulance Provider

The Ambulance Provider provides:

- Ambulance availability
- Driver information
- Booking confirmation

The Ambulance Provider receives:

- Ambulance booking requests
- Patient pickup location

### Bank

The Bank receives payment requests and returns payment confirmation.

### Admin

The Admin sends:

- User management requests
- System management requests

The Admin receives:

- User reports
- Payment reports
- Medical reports

Every connection in the diagram is represented by a labelled, directed data flow. Only the information entering and leaving the system is shown. Related data flows are grouped together to keep the context diagram simple and readable. These grouped flows are further decomposed in the Level 1 DFD.

---

# DFD Level 1

![Level 1 DFD - hand drawn](images/DFD1.jpeg)

**Finalized diagram:**

![Level 1 DFD - digital](images/DFD1Digital.png)

**Figure 2:** Level 1 Data Flow Diagram

### Description

The Level 1 Data Flow Diagram decomposes Process 0 into five major processes and introduces seven data stores used by the Smart Health Emergency System.

External entities are placed on the left, system processes in the center, and data stores on the right to make the data flow easier to understand. When one external entity communicates with multiple processes, it is repeated in the diagram to reduce line crossings.

## 1. User Management

This process manages user registration and login.

It:

- Receives registration information and login credentials from the Patient.
- Returns login confirmation and user profile.
- Stores and retrieves user information from **D1 – User Database**.
- Receives user-management requests from the Admin.
- Sends user reports to the Admin.

---

## 2. Emergency Management

This process handles emergency healthcare services.

It:

- Receives emergency requests, symptoms, and live location from the Patient.
- Sends emergency alerts to the Hospital Authority.
- Receives hospital availability, bed status, and ICU availability.
- Reads and updates **D2 – Hospital Database**.
- Returns hospital recommendations and emergency responses to the Patient.
- Receives system-management requests from the Admin.
- Sends emergency reports to the Admin.

---

## 3. Blood, Vaccine & Anti-venom Management

This process manages medical stock searches.

It:

- Receives blood, vaccine, and anti-venom search requests from the Patient.
- Receives stock updates from the Hospital Authority.
- Stores and retrieves information from:
  - **D3 – Blood Bank Database**
  - **D4 – Vaccine Database**
  - **D5 – Anti-venom Database**
- Returns availability information to the Patient.

---

## 4. Booking & Appointment Management

This process manages doctor appointments and ambulance bookings.

It:

- Receives appointment and ambulance booking requests from the Patient.
- Receives doctor schedules and appointment approvals from the Doctor.
- Receives ambulance availability from the Ambulance Provider.
- Stores booking information in **D6 – Booking Database**.
- Returns appointment and ambulance confirmations to the Patient.

---

## 5. Payment Management

This process handles online payments.

It:

- Receives payment details from the Patient.
- Sends payment requests to the Bank.
- Receives payment confirmation from the Bank.
- Stores payment records in **D7 – Payment Database**.
- Returns payment status to the Patient.
- Sends payment reports to the Admin.

---

## DFD Balancing

The two DFD levels are balanced. Every external data flow shown in the Level 0 Context Diagram appears again in the Level 1 DFD, where it is connected to the specific internal process responsible for handling that data. Level 1 adds the internal processes and data stores that are intentionally hidden in the Context Diagram, providing a more detailed representation of the system's operation.

---

## Diagram Design Tool

All Data Flow Diagrams presented in this documentation were designed using **Eraser.io**.