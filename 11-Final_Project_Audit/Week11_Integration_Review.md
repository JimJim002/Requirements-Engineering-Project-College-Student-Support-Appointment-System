# Week 11 - Final Project Audit

## 1. Checklist
### Defined problem, stakeholders, scope and goals; approximately 15-25 developed requirements with source, rationale, priority and verification approach
* Status: Completed
* Evidence:
    * Week 1 markdown (Facts, Stakeholders, Goals, Scope)
    * Week 2 markdown (Stakeholders, Needs & Concern, CFR-01 to CFR-04)
    * Week 3 markdown (FR-01 to FR-04, NFR-01)
    * Week 8 markdown (Seven-Field Catalogue - 16 Requirements, Prioritisation & Release Boundary)

### Use Case Diagram and narrative
* Status: Completed
* Evidence:
    * Week 4 (Use Case Modelling markdown & Use Case Diagram: 6 Actors with 10 Use Cases, including a step-by-step process for each Use Case)
      
### Activity Diagram
* Status: Completed
* Evidence:
    * Week 5 (Activity Diagram markdown & Activity Diagram: Step-by-step workflow with decisions and guards covering "Book Appointment", "View Appointment", "Update / Cancel Appointment", and "Set Availability")

### Conceptual UML Class Diagram
* Status: Completed
* Evidence:
    * Week 6 (Class Diagram markdown & Class Diagram: 8 Domain Classes - "Student", "Appointment", "ExternalContractor", "SupportService", "TimeSlot", "AdminStaff", "StaffMember", and "StudentMentor", with Candidate Attributes, Associations, and Multiplicities)

### Approximately 4-6 connected low-fidelity screens
* Status: Completed
* Evidence:
    * Week 7 (Wireframes & Requirements markdown & Wireframes: 6 Connected Low-Fidelity Screens - "Browse Support Service", "Book Appointment", "Booking Confirmed", "My Bookings", "Update Booking", and "Cancel Booking")

### Quality requirements; priorities/change; approximately 3-5 linked user stories and acceptance criteria
* Status: Completed
* Evidence:
    * Week 8 markdown (NFR-01, NFR-02 and NFR-C03: Seven-Field Catalogue, Check Measurable NFR Candidates, Review, and Consistency & Traceability, with Prioritisation & Release Boundary)
    * Week 9 markdown (US-01 to US-04 in User Stories, and Prioritised Product Backlog, Acceptance Criteria)

### Representative traceability and final requirements review
* Status: Completed
* Evidence:
    * Week 8 markdown (Review, and Consistency & Traceability - Linking the needs of students to the wireframes, SCREENS 1 to 6)
    * Week 10 markdown (Selected Requirements from the Seven-Field Catalogue, Genuine Defects with Before/After statements, Traceability Links, Walkthrough & Open Question)

### GitHub history and report link
* Status: Completed
* Evidence:
   * Requirements Project Report (9 GitHub: evidence of evolving requirements works)

### AI Use Record
* Status: Completed
* Evidence:
    * Requirements Project Report (10 AI Use Record) - Documented the use of Google Gemini from the 26th to 28th of November to proofread typos and inconsistencies that needed attention.

## 2. Justified Fixes
### FR-04
* Issue: The original Week 3 FR-04 bundles up multiple concerns (booking available appointment slots for a selected date and sends a confirmation notification). A functional requirement should focus only one concern.
* Fix: In Week 10, FR-04 focuses only on a single concern (booking available appointment slots for a selected date), while the concern about the confirmation notification is covered by CFR-02.
* Correction:
     * Before Statement: The system shall allow an authorised user to book an available appointment slot for a selected date and sends a confirmation notification.
     * After Statement: The system shall allow an authorised user to book an available appointment slot for a selected date.

### NFR-C03
* Issue: The original Week 8 NFR-C03 refers to the "booking journey" too vaguely as it doesn't define what the booking workflow entails or what screens were included.
* Fix: In Week 10, NFR-C03 now clarifies the core booking walkthrough (SCREENS 1 to 3) and the booking management walkthrough (SCREENS 4 to 6).
* Correction:
  * Before Statement: The system shall allow the student to complete their booking journey using keyboard only without needing a mouse.
  * After Statement: The system shall allow the student to complete the core booking walkthrough (SCREENS 1 to 3) and the booking management walkthrough (SCREENS 4 to 6) using only a keyboard navigation without requiring a mouse.

## 3. Reflection
Upon the completion of the Final Review phase, cross-checking the requirements specification, the UML diagrams, the low-fidelity prototype, the user stories (with acceptance criteria), and traceability ensures that everything has been completed and included within the report document. Also justifying fixes such as NFR-C03 and FR-04 ensures that they are refined. The last step was to review and check for any inconsistencies that may have been overlooked so that no confirmed requirement contradicts with an unconfirmed candidate assumption or the wireframe flow.
