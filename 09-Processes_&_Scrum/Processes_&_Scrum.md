# Week 9 - Processes & Scrum

## 1. User Stories & Acceptance Criteria
### User Stories
1. US-01 (FR-01, CFR-01): As a student, I want to be able to filter support services by the department, service type and staff member / student mentor, and to be able to view the available time slots for a selected date, so that I am able to find the correct support service I require without fearing of booking the wrong support service.
2. US-02 (FR-02, FR-03, FR-04, CFR-02): As a student, I want to be able to book an appointment that is available using a valid date and to receive confirmation, so that I am assured that my booking has been successfully made without any conflicts.
3. US-03 (CFR-05, CFR-06, CFR-07): As a student, I want to be able to either reschedule or cancel an existing booking I have made from my booking list, so that I can adjust my schedule and free up vacant time slots for other students to book.
4. US-04 (CFR-08): As a support staff member or a student mentor, I want to able to set and update my available working hours and dates, so that students can only view and book appointments where I am actually available.

### Acceptance Criteria
1. US-01 AC: Given that a student would be on the "Browse Support Services" screen (SCREEN 1), when they select the department, service type, and staff / mentor, only the matching support service based on the information they selected/entered would be displayed.
2. US-02 AC: Given that a student would be on the "Booking Appointment" screen (SCREEN 2), when they select a valid expected date and available time slot and confirm their booking, they would be able to receive a booking receipt that displays the appointment details they have booked on the "Booking Confirmed" screen (SCREEN 3), along with receiving a confirmation notification for them and their email that their booking has been successfully created and saved.
3. US-03 AC: Given that a student would be on the "My Bookings" screen (SCREEN 4), when they select an existing booking they want to update on the "Update Booking" screen (SCREEN 5) or cancel it on the "Cancel Booking" screen (SCREEN 6), the booking would either be updated, saved and frees the previously booked slot, or the booking would be cancelled and frees the cancelled booking slot.
4. US-04 AC: Given that a support member or a student mentor is logged into the system into the section where they could manage their schedule, when they set and save the valid working hours and date without conflicts, those updated time slots would then become available for students to be able to view and book on the "Book Appointment" screen (SCREEN 2).

## 2. Unresolved Rule (as an Open Question)
* Cancellation Reasoning (Mandatory VS Optional): When the authorised user is on the "Cancel Appointment" screen (SCREEN 6), would it be mandatory to have the user fill out a reason for their cancellation for clarification purposes or is it a completely optional field they don't need to enter a reason for? Who could answer? Administrative Staff

## 3. Prioritised Product Backlog
### Order | Item | Supported / Candidate | Reason
* 1 | US-01 and US-02: Filter support services, view available slots, book appointments and receive confirmation notifications. | Supported | It is the core student booking workflow without conflicts or double-booking.
* 2 | US-03: Update and cancel existing bookings. | Supported | Frees up old or cancelled slots for other students to book.
* 3 | US-04: Staff member and student mentor sets availability. | Supported | Allows staff members and student mentors to update and set their available working hours so that students can see the valid slots they can book.
* 4 | External Contractor Restrictions | Candidate | Protects student data privacy before an external contractor accesses the system.
* 5 | Automatic Notifications | Supported | Reduces the cases of missed appointments by keeping the students notified of their bookings, updates and cancellations.

## 4. Reflection
Upon the completion of the Processes and Scrum phase, translating functional and candidate specifications into structured user stories made each user goal testable within an iterative Scrum workflow. However, without a live stakeholder review to confirm the story priorities and policies around cancellation/rescheduling window and mandatory booking fields, any unconfirmed assumptions must remain and tagged as provisional.

