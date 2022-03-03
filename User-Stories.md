The `hospital-app` project has four potential user types: 

* Patients
* Medical professionals (nurses/doctors)
* Administrators
* Developers
    * Application developers
    * Device integrators
    * ML Scientists

Each different user type has different interactions with the application. These "user stories" are detailed below.

## Patient User Stories
*Patients* interacting with `hospital-app` require the following capabilities: 
* Enter measurements
* Write text/upload video or voice message to *medical professional*
* Book an appointment with a *medical professional*
    * View when their doctor is free
* View measurements

## Medical Professionals
* Browse patients
* Assign a medical device to a patient
* Assign alert and scheduling for medical measurement
* Patient measures blood pressure daily; MP receives alert if not done
* Temperature higher/lower than particular value; MP gets alert if measurement outside acceptable range
* Input data for patient (what kind of data?)
* Chat w/ patients using text, voice, video
* Read transcripts of patient uploaded videos/messages
* Search for keywords in messages/chats
* Calendar to show open time slots for appointments
* See all appointments booked at any time

## Administrators
* Add users to system
* Assign and change user roles (note that one user can have multiple roles)
    * Patient
    * Nurse
    * Doctor
    * Family member
    * Admin
* Provide interfaces to third party medical device makers to have their device feed data to the system
Thermometer
    * Pulse
    * Blood pressure
    * Glucometer
    * Weight
* Disable/enable device makers or app developers