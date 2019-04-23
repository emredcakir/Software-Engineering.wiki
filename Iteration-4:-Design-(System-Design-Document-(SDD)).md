# 1. Introduction
### i. Purpose of the system

Purpose of our project is for people to look at the car company.Check Previous work, look at what discounts are available, Mail the company , and all sort of communication.

### ii. Design goals

**Usability**

Our implementation will be on Android Studio. There will be a simple and intelligible interface in the design side of the project. 

**Interface**

People can easily access everything in the interface.It will be a button of everything needed.People can choose what they want to do.

**Performance**

The system's performance on the design side is stable and well-functioning.

**Supportability**

The system will be supported by every Android Operating Systems

**Implementation**

We use Andorid Studio for the interface.


### iii. Definitions, acronyms, and abbreviations

_**Sign Up**_

Customers become members of the system by using their names, surnames and car license plates.

_**Login**_

Customers login to the application.

_**Guest**_

People only see the program in order to examine.

_**Main Page**_

To access the start page of the application.

_**Contact**_

To access contact page about the company.

_**Mechanic**_

Users Check previous work on mechanic

_**Paint Job**_

Users Check previous work on Paint jobs.

_**Electronic**_

Users Check previous work on electonics

_**Parts**_

Users can look for parts they want

### IV. References

1.https://developer.android.com/studio/intro/?gclid=Cj0KCQjwnKHlBRDLARIsAMtMHDFkAs12ovUhasHo1x5HqcisPIbE2GSu0d7bw1769dTw7uYCmgyfcyYaAi0rEALw_wcB

2.https://www.codementor.io/android-studio-experts

3.https://www.androidauthority.com/android-studio-tutorial-beginners-637572/

4.https://www.javaworld.com/blog/android-studio-for-beginners/

### V. Overview

This document has 5 sections. First one is introduction section which includes purpose , overview of document and motivation of the project. The second one is design goals. The third one is that abbreviations. The fourth section is our references.

# 2. Current software architecture
   Our Application is going to work on Android Devices.It is being built on Android Studio and uses Databases.
# 3. Proposed software architecture
### i. Overview
We are using Android Studio with a database of SQLite. We have shown the subsystems below.
### ii. Subsystem decomposition
![](https://cdn.discordapp.com/attachments/384330057616719872/570201421044252692/ab.png)
### iii. Hardware/software mapping
Our application will take all info from server.When the User connects they will also connect to the server for the right up-to-date information.
### iv. Persistent data management
The Application will use Android SQLite Database.So every registered User will be put into the Database.The Pictures will also be stored in the database.
### v. Access control and security
Every use will have different username and password to access the system which will be held in a secure SQLite database.The App will check if every username and password is unique when registering for the system.The system will also guide you to make up a more secure password.
### vi. Global software control

### vii. Boundary conditions
Every User will be able to check his/her own car if the work is finished or not. So users cant see each others information.
# 4. Subsystem services
# Glossary
Application: an executable program (which can be either compiled or scripted) that interacts with the project interface.

admin: waiting for the user action.

user: user is a selective.

Fact:A fact is associated with a specific job and has an name and an associated choosen.

Job:A job is associated with a specific project and is a collection of data associated with a run of an application.