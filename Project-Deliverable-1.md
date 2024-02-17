# Requirements model
## Requirements
### Functional Requirements
* FR.1 - The system shall allow for three types of accounts: customer, instructor, and owner.
* FR.2 - The system shall allow customers to register for classes.
* FR.3 - The system shall allow the instructor accounts to propose new classes.
* FR.4 - The system shall allow the owner account to update the schedule of all sessions.
* FR.5 - The system shall allow the instructor accounts to update the schedule of the sessions they supervise.
* FR.6 - The system shall allow the instructor accounts to propose to supervise a session.
* FR.7 - The system shall allow the owner account to approve or disapprove newly proposed classes.
* FR.8 - The system shall allow the owner account to update the opening hours of the sport center.
* FR.9 - The system shall allow the instructor accounts to see the information of the customers registered to their sessions.
* FR.10 - The system shall allow the owner account to create instructor accounts. 

### Non Functional Requirements:
* NR.1 - The system shall be able to handle 3000 users at the same time.
* NR.2 - The system shall be able to handle at least 10000 sessions.
* NR.3 - The system shall allow users to log in to their account in less than 10 seconds.
* NR.4 - The system shall be able to have a screen refresh time of less than 5 seconds.
* NR.5 - The system shall not use more than 300 MB of memory on an end user's computer at any time.

## Use-Case Diagrams
### Use-Case Diagram 1: Customer registers to a session
The diagram below describes the possible interactions a customer can have when registering for a specific session. It also shows the interactions an instructor can have with supervising a session.
![image](https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/25423230/bf2a6598-bf70-4979-b5ac-a56c055f66c8)

### Use-Case Diagram 2: Administrative Management
The diagram below describes the possible interactions an owner can have with all the session's schedules, new class types and updating opening hours. It also shows an instructor's possible interactions with updating their own session's schedules, and proposing new type of classes. 
![image](https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/25423230/bda1b1b4-6e05-41ad-80d6-07f4814e1852)

## Detailed use case specifications
ID: UC1
Title: Login into account
Description: A user login into their account
Actor: A user
Main scenario:
* 1. The user indicates that they want to log in.
* 2. The system displays the login form.
* 3. The user enters their username and password.
* 4. The system displays the homepage of the sport centre application.
Alternative scenarios:
* 4.A The user entered a username that does not exist in the system.
    * 4.A.1) The system informs the user that they entered an invalid username.
    * 4.A.2) The use case continues at step 3.
* 4b) The user entered a password that is not valid for the specified username.
** 4b.1) The system informs the user that they entered an invalid password.
** 4b.2) The use case continues at step 3.
* 4c) The user entered a password that is not valid for the specified username for the 10th time in a row.
** 4c.1) The system informs the user that they entered an invalid password 10 times in a row and that they will have to retry in 2 minutes.
** 4c.2) The system does not allow the user to login for 2 minutes.
** 4c.3) The use case continues at step 3.

## Domain Model
### Class Diagram
![image](https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/114089484/764ec9c5-84eb-4f7a-bc6c-3dc79348849a)

### Key decisions

## Testing documentation
(testing summary, required configs