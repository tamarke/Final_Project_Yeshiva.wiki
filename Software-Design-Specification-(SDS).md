##1. Introduction Document Goals & Capabilities
This document serves us as a documentation and a guideline of implementation of our project. Diagrams attached to this document provide analytic design of each part of the whole system and connecting all the diagrams constitutes the architecture of the system. It supplies a snapshot of the intended system from multiple points of view. Finally, it is the “how will we do it” part after we wrote the “what will we do” part, which is the SRS.
###This document includes:
* Capabilities.
* Deployment Diagrams.
* CRC Cards & Class/Object Diagrams.
* Sequence Diagrams.
* Persistence.
* Non-functional Requirements.
* Risks Management.
* User Manual.

| Capability | Capability Description | Risk Level if not implemented |
|---|---|---|
| Add a member-by the member | A member adds himself by inserting his personal details | Critical |
| Remove a member | A member remove himself by clicking on a boutton of "delete me from list members" | Medium |
| Add a member -by the Management|Management adds a member by inserting the member personal details | Critical |
| Remove a member |Management remove a member by clicking on a boutton of "delete member from list members" | Medium |
| Add member to donate list |Management adds a member to donate list by inserting the member bank details or other way to pay| Critical |
| Alert |The Management gets an alert when the "Direct Debit" of any donate ends| Critical |
| Send an Email | A member gets a message when there is an event in the "Yeshiva" | Medium |

##2. UML Diagrams
### Deployment Diagrams
![project deployment diagram (this one for is taken from basecamp - a project management service)](https://github.com/tamarke/Final_Project_Yeshiva/blob/master/DP.png)
the YedidOn is written as a web application, so The user interface is displayed by a browser, Google Chrome particular match-supports most JavaScript functionality etc'. The browser sends HTTP requests and receive responses from the server is stored Bhiroko and written in NODEJS taught in the course. The server performs calculations are required, pulls data from DB and write to it.
### CRC Cards & Class Diagrams
![project logo (this one for is taken from basecamp - a project management service)]
(https://github.com/tamarke/Final_Project_Yeshiva/blob/master/MemberCard.jpg)

![project logo (this one for is taken from basecamp - a project management service)]
(https://github.com/tamarke/Final_Project_Yeshiva/blob/master/secretaryCard.jpg)

**We have a problem with our Class Diagrams, one of our team made it on her own computer but she has a problem with the internet. We will do the best to insert this diagram imediatly when we will be able to. Thank You.**

### Sequence Diagram
Describes the Login and register process
![project logo (this one for is taken from basecamp - a project management service)]
(https://github.com/tamarke/Final_Project_Yeshiva/blob/master/RP.jpg)
<br/>
Describes the conduct of the secretary with the database
![project logo (this one for is taken from basecamp - a project management service)]
(https://github.com/tamarke/Final_Project_Yeshiva/blob/master/secretary.jpg)
<br/>
##3. Persistence
![project logo (this one for is taken from basecamp - a project management service)]
(https://github.com/tamarke/Final_Project_Yeshiva/blob/master/Persistence.jpg)

##4. Non-functional Requirements
###Database:
Using SQL database
###Server:
Exercised in C#
###Provide access to information in the database based on user request:
* Retrieving information from the database
* Insert / update database information
* Filter demand information

###Client:
Exercised in HTML, CSS, JavaScript, angular, JOuery.<br/>
Management information display I/O front of the user.<br/>
Communication with the server.
###Project management:
The project will be conducted in GitHub.
###Project management tasks:
Project tasks will be run on board of the GitHub.

##5. Risk Management
| Risk | Severity (1-3) | Probability (1-3)| Steps taken lowering risk | Alternative option |
|---|---|---|---|---|
|Lack of familiarity and experience of the development team in building interfaces that databases.| 2 | 2 | The project will be done on a language and environment that we know | We'll hire someone who knows the material to learn about what we don"t know |
|The project will not end until the end of the course.| 3 | 2 | Optimum setting of modular units before project commencement and rated| We'll give him the project as it is|
| Lack of Data Security | 3 | 2 | We'll use data security algorithms |We'll check an option to have an advanced protection |

##6. User Manual
###How To Use

**How to use as a member**<br/>
click on "join" button to join the membership.
Fill in your personal details.
Click on "Done" to complete the process.

**How to use as a management**<br/>
click on "join" button to join a membership.
Fill in the member personal details.
Click on "Done" to complete the process.