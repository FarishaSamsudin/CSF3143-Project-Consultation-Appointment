# 1. System Design

## 1.1 Use Case Diagram

![Use case diagram](Use-Case-Diagram.png)

Stakeholder of the system :

1. Student

The student use the system to manage consultation appointments with lecturers.

2. Lecturer

The lecturer uses the system to manage consultation schedules and view appointment requests from students.

Use Case Explanation

A. Student :

Student is the main user who wants to arrange a consultation with a lecturer.

Student activities :

1. Register/Login : The student creates an account or logs in to access the system.

2. View Lecturer Availability : The student checks their lecturer’s available consultation slots

3. Book Appointment : The student select the lecturer’s date and available time to request an appointment.

4. View Appointment : The student checks the appointment details and booking status.

5. Cancel Appointment : The student cancels an appointment if they are unable to attend.

6. Reschedule Appointment : The student requests another available date or time.

B. Lecturer : The lecturer manages consultation schedules and responds to appointment requests.

Lecturer activities :

1. Register/Login : The lecturer logs in using their registered account.

2. Manage Availability : The lecturer sets or updates available consultation dates and times.

3. View Appointment Requests : The lecturer checks appointment requests submitted by students.

4. Approve/Reject Appointment : The lecturer accepts or rejects an appointment request.

5. Manage Appointments : The lecturer views and updates their consultation schedule.

## Use Case Description: Book Appointment

| Item | Description |
|---|---|
| Use Case Name | Book Appointment |
| Actor | Student |
| Description | Allows students to book consultation appointments with lecturer. |
| Pre-condition | Student must be logged into the system. |
| Main Flow | 1. Student selects lecturer.<br>2. System display available consultation slots.<br>3. Student selects a suitable date and time.<br>4. Students submits the appointment requests.<br>5. System records the appointment requests.<br>6. System displays the booking status. |
| Post-condition | Appointment request is successfully recorded in the system. |

## Use Case Description: Approve/Reject Appointment

| Item | Description |
|---|---|
| Use Case Name | Approve/Reject Appointment |
| Actor | Lecturer |
| Description | Allows lecturers to approve students consultation requests. |
| Pre-condition | Lecturer must be logged in and an appointment request must exist. |
| Main Flow | 1. Lecturer views appointments requests.<br>2. Lecturer selects a request.<br>3. Lecturer reviews the appointment details.<br>4. Lecturer approves the request.<br>5. System updates the appointment status. |
| Post-condition | Appointment status is updated to Approved or Rejected. |
