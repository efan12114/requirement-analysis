# Requirement Analysis in Software Development

This repository serves as a structured, documented foundation for a booking management system project. It captures the critical Requirement Analysis phase by documenting, analyzing, and structuring the system's needs, including functional/non-functional requirements and visual representations like Use Case Diagrams. This documentation guides subsequent development and testing phases toward successful project delivery.

---

## What is Requirement Analysis?
**Requirement Analysis** is a crucial phase early in the **Software Development Lifecycle (SDLC)**. It involves systematically understanding, documenting, and validating what stakeholders (users, clients, etc.) need the software system to achieve. The primary goal is to bridge the gap between high-level business needs and detailed technical specifications used for development.  

It focuses on answering:  
- "What must the system do?"  
- "Under what constraints must it operate?"

---

## Why is Requirement Analysis Important?
Errors caught during Requirement Analysis are far cheaper and easier to resolve than those discovered during later phases like coding or testing.  

Key reasons for its importance:  
* **Minimizes Project Risk and Rework:** Establishes a clear scope early, preventing costly changes and scope creep.  
* **Ensures Stakeholder Alignment:** Facilitates early and continuous communication to ensure requirements reflect business goals and user expectations.  
* **Forms the Basis for All Subsequent Phases:** Provides input for design, development, and testing, enabling accurate estimates and structured SDLC progression.

---

## Key Activities in Requirement Analysis
Requirement Analysis transforms raw needs into actionable specifications through these activities:

* **Requirement Gathering:** Collecting information via interviews, surveys, workshops, and document analysis.  
* **Requirement Elicitation:** Collaborating with stakeholders to uncover implicit needs and resolve conflicts.  
* **Requirement Documentation:** Structuring requirements formally using documents, user stories, or specifications.  
* **Requirement Analysis and Modeling:** Reviewing requirements for consistency, completeness, and feasibility; creating models and diagrams to visualize the system.  
* **Requirement Validation:** Ensuring requirements accurately reflect stakeholder needs and are realistic, testable, and unambiguous.

---

## Types of Requirements
Requirements fall into two main categories:

### Functional Requirements (What the System MUST Do)
These describe specific functions or services the system must provide.  

**Examples for the Booking Management System:**  
* **FR1:** Allow a registered user to search for available rooms or resources by date and time.  
* **FR2:** Process payments securely via a credit card gateway upon booking confirmation.  
* **FR3:** Send an automated email confirmation immediately after a successful booking.

### Non-functional Requirements (How the System MUST Be)
These define criteria for judging system operation, such as performance, security, and usability.  

**Examples for the Booking Management System:**  
* **NFR1 (Performance):** Search results must load within 3 seconds for up to 100 concurrent users.  
* **NFR2 (Security):** All user data, especially payment information, must be encrypted in transit (HTTPS/TLS) and at rest.  
* **NFR3 (Usability):** Users must complete the booking process in fewer than 7 steps.

---

## Use Case Diagrams
**Use Case Diagrams** visually represent system functionality, showing actors (entities interacting with the system) and use cases (services or functions).  

### Benefits:
* **Clarity:** Provides a high-level overview of system functionality from the user's perspective.  
* **Scope Definition:** Defines system boundaries and interactions with external entities.

### Use Case Diagram for the Booking Management System
**Actors:** Customer, Administrator  
**Use Cases:** Search Booking, Make Payment, Confirm Booking, Manage Rooms  

![Use Case Diagram](alx-booking<img width="1200" height="800" alt="alx-booking-uc" src="https://github.com/user-attachments/assets/9b014e75-82f4-4b2b-a9be-cb3aecac6707" />
-uc.png)

---

## Acceptance Criteria
**Acceptance Criteria (AC)** are conditions a software product must satisfy to be accepted by users or stakeholders. They ensure features are measurable, testable, and meet stakeholder expectations.

### Importance:
1. **Alignment:** Confirms shared understanding between stakeholders and developers.  
2. **Testing:** Forms the basis for functional tests.  
3. **Validation:** Defines pass/fail conditions for feature acceptance.

### Example Acceptance Criteria for the Checkout Feature
**Feature:** User Checkout and Payment  

| Criterion | Type | Condition |
| :--- | :--- | :--- |
| **AC1: Payment Success** | Functional | GIVEN the user has confirmed booking details AND a valid credit card is provided, WHEN the user clicks "Pay Now," THEN the system must process the payment successfully. |
| **AC2: Confirmation** | Functional | GIVEN a successful payment, WHEN checkout completes, THEN the user is redirected to a confirmation page and receives an automated email within 60 seconds. |
| **AC3: Security** | Non-functional | GIVEN a successful payment, WHEN data is transmitted, THEN it must use TLS 1.2 or higher encryption. |
| **AC4: Failure Handling** | Functional | GIVEN an invalid payment method, WHEN "Pay Now" is clicked, THEN the system must show an error message and allow re-entry of payment information. |

---

## Next Steps
This Requirement Analysis serves as the foundation for:  
* Translating requirements into UML class diagrams and user stories.  
* Development planning and test case creation.  
* Ensuring a structured and successful SDLC progression.
