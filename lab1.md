# SerialKoi 

**SerialKoi** is a lightweight web-based queue tracker designed for private doctor chambers and diagnostic centers in Bangladesh. It replaces the need for you to go to the doctor chamber early and bother assistant consistently to know which number patient the doctor currently seeing.

## Problems and Intended Users
* **The Problem:** Across Bangladesh, patients book a doctor' serial number in advance but have no way of knowing when the doctor actually arrives or how fast the line is moving-forcing sick patients and elderly attendants to sit in overcrowded waiting room for hours.

* **Intended Users:** 
    * **Patients & Attedants:** People with a booked serial number who want to time their arrival from home instead of waiting in a crowded lobby.
    * **Chamber Assistants:** Desk staff who manage the patient list and update the active serial number during evening chambers.
    * **Clinic Admins:** Diagnostic center managers who set up doctor profiles and daily consultation schedules.

## Core Features

* **Live Chamber & Serial Ticker:(Important)** Displays whether the doctor has arrived and updates the active serial number in real time, solving the core uncertainty of chamber wait times.

* **Dynamic Arrival Time Estimator:(Important)** Calculates the average consultation speed to tell a patient with Serial #24 the exact time they should leave home, directly preventing waiting-room overcrowding.

* **Zero Signup needed:** Patients can simply just enter the chamber code and their serial number in the webapp.

* **One-Tap Compounder Console:** Compounder easily notify in the webapp using one tap if the doctor is late or doctor is not coming today.

* **Report-Slot Indicator:** Distinguishes normal consultations from reports to let the patient know.

## User Journey: Evening Doctor Consultation
1. **Get Serial:** Tanvir calls a diagnostic centre in the morning and recieves the serial #9 for a cardiologist for 5.00 PM.
2. **Track from Home:** At 5:30 PM, Tanvir opens **SerialKoi**, enters the chamber code, and sees the doctor arrived at 5:45 PM and is currently seeing serial #3.
3. **Time the Trip:** With an estimated entry time of **7:40 PM**, Tanvir waits comfortably at home with his father instead of sitting in a packed waiting room for two hours.
4. **Enter Chamber:** When the live tracker reaches **Serial #16**, Tanvir receives a browser alert, walks into the clinic, and enters right on time.

## User Roles

| Role | Primary Goal | Key Permissions |
| :--- | :--- | :--- |
| Patient | Arrive at clinic just before serial | View live serial status, check estimated entry time |
|Chamber Assistant | Keep the patient queue move smoothly | Start/Pause chamber, Advance Serials |
|Clinic Admin| Manages Doctors and Daily Schedules | Add doctor chambers, view wait times |

## Development Checklist 
* [x] Define chamber queue status (Waiting, Active, Report-Checkup, Skipped)
* [] Create the compunder one tap dashboard 

## Image

![A scenery](https://images.unsplash.com/photo-1470071459604-3b5ec3a7fe05?q=80&w=3374&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D)



