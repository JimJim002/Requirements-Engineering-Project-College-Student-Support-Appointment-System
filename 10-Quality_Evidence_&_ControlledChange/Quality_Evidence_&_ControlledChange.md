# Week 10 - Quality, Evidence & Controlled Change

## 1. Selected Requirements from the Seven-Field Catalogue
### Functional Requirements
* FR-03: The system shall require the user to input an expected appointment date before a new booking can be successfully saved.
* FR-04: The system shall allow an authorised user to book an available appointment slot for a selected date and sends a confirmation notification.

### Non-Functional Requirement
* NFR-01: The system shall display at least 95% of the availability search results under a load of 50 student searches within 2 to 3 seconds of the submission.

### Candidate Requirement
* NFR-C03: The system shall allow the student to complete their booking journey using keyboard only without needing a mouse.

## 2. Genuine Defects
### FR-04
* Before Statement: The system shall allow an authorised user to book an available appointment slot for a selected date and sends a confirmation notification.
* After Statement: The system shall allow an authorised user to book an available appointment slot for a selected date.
* Source: Week 3 (Functional Requirements) and Week 8 (Seven-Field Catalogue): The after statement separates two concerns that were featured in the before statement so it focuses on only one concern, as CFR-02 already covers the concern with the confirmation notification.

### NFR-C03
* Before Statement: The system shall allow the student to complete their booking journey using keyboard only without needing a mouse.
* After Statement: The system shall allow the student to complete the core booking walkthrough (SCREENS 1 to 3) and the booking management walkthrough (SCREENS 4 to 6) using only a keyboard navigation without requiring a mouse.
* Source: Week 7 (Planned User Journey) and Week 8 (Seven-Field Catalogue): The after statement improves on the clarification of the scope of the booking walkthrough that the before statement lacks.

## 3. Traceability Links
### Source | Requirement | Model / Prototype | Planned Check
* Students can update their booked appointments by a new expected date and a new available time slot when needing to adapt to their schedule changes. | CFR-06, US-03 | UC-03 of Use Case Diagram, "UPDATE" route of Activity Diagram, SCREEN 4 ("My Bookings") to SCREEN 5 ("Update Appointment") | Walkthrough on the "Update Appointment" screen (SCREEN 5) - select an expected new date and check its availability, if it's valid select an available time slot then confirm the changes. The system should save and update the updated booking and free the old slot so it can be available again.
* Support staff and student mentors can save and set their available working hours so students can only view the valid time slots. | CFR-08, US-04 | UC-06 of the Use Case Diagram, TimeSlot entity of the Class Diagram | Use the TimeSlot attributes in the Class Diagram to check that the staff member and student mentor available dates and times are stored properly when the students views it in SCREEN 2 ("Book Appointment").

## 4. Walkthrough & Open Question
* Walkthrough Outcome (Self-Reviewed): The requirement inspections and screen checks were self-reviewed for the UML diagrams and the wireframes.
* Open Question: Is it required for the user to enter a reason of cancellation or is it completely optional for the cancellation process (mandatory vs optional).

## 5. Quality Checkpoint
* Demonstrated Correction: FR-04 new after statement separates two concerns so that it only focuses on only one concern. NFR-C03 new after statement provides better clarity for the scope of the booking walkthrough.
* Unresolved Question: Needs confirmation from administrative staff on whether entering a cancellation reason is mandatory or optional.

## 6. Reflection
Upon the completion of the Quality, Evidence and Controlled Change phase, auditing the required catalogue against the quality criteria where FR-04 contained multiple concerns, by refining it into a single, testable requirement for booking creation while keeping the confirmation notification within CFR-02. The challenge now is to maintain a strict traceability across the requirements, the UML diagrams, and the wireframes when a specification is marked as candidate. Also using the "PROPOSED - requires confirmation" ensures that unconfirmed assumptions are not taken as facts.
