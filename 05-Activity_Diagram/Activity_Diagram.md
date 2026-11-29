# Week 5 - Activity Diagram

## 1. Process Modelled
Student Support Service Appointments - Booking & Management

## 2. Purpose
* A step-by-step process that shows what happens within the system during the core features that can be performed in the system, such as booking, viewing, updating, cancelling appointments and setting availability.
* To show the steps in a clearer way using a visual activity diagram to explain how the core system operates.

## 3. Activities
### Logging & Verifying Role
1. Logs into the System: The authorised user logs into the system.
2. Verify User Role & Permissions: The system verifies role and access permission the user has.
3. *Select Action*: The authorised user has the ability to select which action they want to perform. 

### Book Appointment
1. Filter Support Services for Browsing: When the authorised user selects "Book Appointment", they are able to filter out the support services they want to browse based on service type, the specific staff member and specific student mentor.
2. Selects Expected Appointment Date: The authorised user is then prompted to enter an expected appointment date they wish to book.
3. *Inputted the Date?*: The system verifies if the available date is inputted. If "NO" it displays an error message telling the authorised user hasn't entered an expected appointment date and loops back to the previous step ("Displays Error Notification" and loops back to STEP 2). If "YES" the system proceeds to the next step (STEP 4).
4. Select Available Time Slot & Submit: The authorised user is then prompted to enter an available time slot before they submit their request to the system.
5. *Available Time Slot?*: The system verifies if the inputted time slot is available for booking. If "NO" it displays an error message telling the authorised user that the time slot is unavailable and loops back to the previous step for the user to enter another available time slot ("Displays Error Notification" and loops back to STEP 4). If "YES" the system proceeds to the next step (STEP 6).
6. Saves the Booking & Locks Booked Slot as Unavailable: Once the system verifies that the time slot is available, it saves the booking, then locks that booking and marks it as unavailable.
7. Sends Confirmation Notification: The system sends a confirmation notification to the user, stating that their booking has been successfully created and saved.

### View Appointment
1. Filters by Date/Service Type/Staff Member or Student Mentor: When the authorised user selects "View Appointment", they are able to filter out their booked appointments based on the date, service type, specific staff member or specific student mentor.
2. Displays Relevant Permitted Appointment Information: The systems verifies the authorised user's role and access permissions and then displays the relevant appointment information based on the role and access permissions.

### Update / Cancel Appointment
1. Select Existing Booking: When the authorised user selects "Update / Cancel Appointment", they can select an existing booking they have already booked.
2. *Update or Cancel?*: The authorised user can pick between "UPDATE" for updating their booking or "CANCEL" for cancelling their booking. Either of these options would led to the outcomes below.
#### "UPDATE" is selected:
* (i) Select New Date & Available Time Slot: When "UPDATE" is selected, the authorised user can select and update a new date and available time slot for their booking.
* (ii) *Is it Available?*: The system verifies if the new date and time slot are available for booking. If "NO" it displays an error message telling the authorised user that the new date or time slot is already booked is unavailable and loops back for the user to enter another new date and time slot available ("Displays Error Notification" and loops back to STEP (i)). If "YES" the system proceeds to the next step (STEP (iii)).
* (iii) Updates Booking & Frees the Old Slot & Locks New Booked Slot as Unavailable: Once the system verifies that there is a date and time slot available, it saves and updates the booking, frees the old slot and locks the new booked slot and marks it as unavailable.
* (iv) Sends Confirmation Notification: The system sends a confirmation notification to the user, stating that their booking has been successfully updated.
#### "CANCEL" is selected:
* (i) Enter Reason & Confirm the Cancel: When "CANCEL" is selected, the authorised user can enter a reason why they are cancelling their booked appointment and confirm their cancel.
* (ii) Cancels Booking & Frees the Cancelled Slot as Available again: The system would verify the cancellation, removes the cancelled booking and mark the cancelled slot as available again for other authorised user.
* (iii) Sends Confirmation Notification: The system sends a confirmation notification to the user, stating that their booking has been successfully cancelled.

### Set Availability
1. Select Available/Unavailable Hours: When the authorised user selects "Set Availability", they are able to select the hours there are available or unavailable.
2. *Conflicts with Existing Booking?*: The system verifies if the inputted available hours are conflicting with existing bookings. If "YES" the system alerts the user, stating they need to either reschedule or cancel the conflicting booking and loops back for the user to enter a new hours they are available or unavailable ("Alerts for Rescheduling or Cancelling the Conflicting Booking" and loops back to STEP 1). If "NO", the system proceeds to the next step (STEP 3).
3. Saves & Updates Available Slots: Once verified, the system saves and updates the available slots for users to view.
4. Sends Confirmation Notification: The system sends a confirmation notification to the user, stating that their hours have been successfully updated and saved.

## 4. Decision & Guards
### Select Action
* "Book Appointment" - This action allows the authorised user to filter the support services they want to browse before they proceed to create a new booking.
* "View Appointment" - This action allows the authorised user to filter the appointment by date, service type or a specific staff member or student mentor, where the system would then display the relevant appointment information based on the authorised user's role and access permissions.
* "Update / Cancel Appointment" - This action allows the authorised user to select an existing booking they have before they select whether to update or cancel that existing booking.
* "Set Availability" - This action allows the authorised user to select the hours they are available or unavailable at, where it goes through a check on whether there are other bookings that it may conflict with, before saving and updating the available slots they are available/unavailable for.

### Inputted the Date? (Book Appointment)
* "NO" - The system displays an error message to the authorised user, stating no date was entered, and loops them back to select another expected date.
* "YES" - The system proceeds to the next step where the authorised user must select an available time slot and submit it to the system.
### Available Time Slot? (Book Appointment)
* "NO" - The system displays an error message to the authorised user, stating the time slot is unavailable, and loops them back to select another time slot.
* "YES" - The system proceeds to the next step, where it saves the booking, locks and marks that booking as unavailable and sends a confirmation notification to the authorised user, stating that their booking has been successfully created and saved.

### Update or Cancel? (Update / Cancel Appointment)
* "UPDATE" - The system proceeds to the updating step where the authorised user must select a new date and an available time slot.
* "CANCEL" - The system proceeds to the cancelling step where the authorised user must enter their reason for the cancellation and confirms their cancellation, where the system verifies and cancels the booking, freeing the cancelled slot as being available again. It then sends a confirmation notification to the authorised user, stating their booked appointment has been successfully cancelled.
### Is it Available? (UPDATE - Update / Cancel Appointment)
* "NO" - The system displays an error message to the authorised user, stating that the new date or new time slot is unavailable, and loops them back to select another new date and available time slot.
* "YES" - The system proceeds to the next step, where it updates the booking and frees the old slot and locks the new booked slot as unavailable. It sends a confirmation notification to the authorised user, stating that their booking has been successfully updated and saved.

### Conflicts with Existing Booking? (Set Availability)
* "YES" - The system alerts the authorised user that they need to either reschedule or cancel their conflicting booking, and loops them back to enter another hour they are available or unavailable.
* "NO" - The system proceeds to the next step, where it saves and updates the available slots they are available/unavailable for. It then sends a confirmation notification to the authorised user, stating that their hours have been successfully updated and saved.
  
## 5. Unknowns
1. What would happen if, within the odds, that two authorised users both booked the same booking at the same time? Does the system hold the slot while they are submitting or does it check the availability of that slot?
2. How often do external contractors need to synchronize their third-party calendar apps so that the external slots are not appearing as available while booking or updating occurs?
3. When a staff member or a student mentor blocks off hours over an existing booking, would the system automatically notify the students who are affected, or is it up to that staff member or student mentor to manually update or cancel it?
4. The minimum notice that is required before an appointment is booked, updated, or cancelled?

## 6. Stakeholder Question
1. How frequently does the external contractor's calendar sync? Who could answer? IT/Technicians
2. What is the minimum notice that is required before an appointment is booked, updated, or cancelled by the user? Who could ask? Staff & Administrative Staff
3. What happens if two users booked the same booking at the same time? What does the system do? Who to ask? IT/Technicians

## 7. Modelling Decision
* The modelling only includes 6 of the 10 use cases (use cases 1 to 6 - "Book Appointment", "View Appointment", "Update Appointment", "Cancel Appointment", "Browse Support Services", "Set Availability") from the previous section.
* Use cases 7 to 10 ("Monitor Attendance & Metrics", "Assign Guest/Contractor Role", "Sync External Calendars", "Manage System Integration") were excluded within the activity diagram as, unlike use cases 1 to 6, they don't have the direct day-to-day actions that are performed by the regular user. Use cases 7 to 10 are mainly acting as supports within the system's background instead of being able to manage or schedule an appointment. Also, including more use cases would overcrowd the activity diagram, making it hard to follow.
* The standards were utilised for the activity diagram - the initial state as the starting point, the final state as the end point, the activity state for the actions and what they do, the control flow for showing what one action or decision leads to, and decisions/guards to show multiple outcomes that could happen within a single action.

## 8. Reflection
Upon the completion of the Activity Modelling phase, mapping the booking, viewing, updating, cancelling and setting the availability for the system helps in understanding how the system workflow operates. The current challenge is to try to ensure that emergency cancellations by the staff or mentors can handle with existing student bookings without any confusion.
