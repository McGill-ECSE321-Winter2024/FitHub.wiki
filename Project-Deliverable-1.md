# Requirements model
## Requirements
### Functional Requirements
* FR.1 - The system shall allow for three types of user accounts: customer, instructor, and owner.
* FR.2 - The system shall allow customers to register for courses.
* FR.3 - The system shall allow instructors to propose new courses.
* FR.4 - The system shall allow the owner to update the schedule of all sessions.
* FR.5 - The system shall allow instructors to update the schedule of the sessions they supervise.
* FR.6 - The system shall allow instructors to propose to supervise a session.
* FR.7 - The system shall allow the owner to approve or disapprove newly proposed courses.
* FR.8 - The system shall allow the owner to update the opening hours of the sport center.
* FR.9 - The system shall allow instructors to see the information of the customers registered to their sessions.
* FR.10 - The system shall allow the owner to create instructor accounts. 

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
The diagram below describes the possible interactions an owner can have with all the session's schedules, new course and updating opening hours. It also shows an instructor's possible interactions with updating their own session's schedules, and proposing new courses. 
![image](https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/25423230/bda1b1b4-6e05-41ad-80d6-07f4814e1852)

## Detailed use case specifications
__ID: UC1__<br />
Title: Login into account<br />
Description: A user login into their account<br />
Actor: A user<br />
__Main scenario:__<br />
1. The user indicates that they want to log in.<br />
2. The system displays the login form.<br />
3. The user enters their username and password.<br />
4. The system displays the homepage of the sport centre application.<br />

__Alternative scenarios:__<br />
4.A The user entered a username that does not exist in the system.<br />
* 4.A.1 The system informs the user that they entered an invalid username.
* 4.A.2 The use case continues at step 3.
4.B The user entered a password that is not valid for the specified username.<br />
* 4.B.1 The system informs the user that they entered an invalid password.
* 4.B.2 The use case continues at step 3.
4.C The user entered a password that is not valid for the specified username for the 10th time in a row.<br />
* 4.C.1 The system informs the user that they entered an invalid password 10 times in a row and that they will have to retry in 2 minutes.
* 4.C.2 The system does not allow the user to login for 2 minutes.
* 4.C.3 The use case continues at step 3.

__ID: UC2__<br />
Title: Review a proposed course<br />
Description: The owner needs to approve the newly created course before it can available in the application.<br />
Actor: An owner<br />
__Main scenario:__<br />
1. The owner logs in successfully.<br />
2. The system displays the homepage of the sport center application.<br />
3. The owner navigates to course settings.<br />
4. The system displays all the created courses and their statuses.<br />
5. The owner selects a course that has the status "Pending Approval".<br />
6. The system asks the owner if they want to approve or disapprove the course.<br />
7. The owner approves the selected course.<br />
8. The system updates the status of the course to "Approved".<br />

__Alternative scenarios:__<br />
7.A The owner disapproves the selected course.<br />
* 7.A.1 The system updates the status of the course to "Disapproved".
7.B The owner tries to approve a course that is already in an "Approved" state.<br />
* 7.B.1 The system informs the owner that they cannot approve an already approved course.
* 7.B.2 The use case continues at step 6.

__ID: UC3__<br />
Title: Propose new course<br />
Description: An instructor proposes a new course to teach.<br />
Actor: An instructor<br />
__Main scenario:__<br />
1. The instructor logs in successfully.<br />
2. The system displays the homepage of the sport center application.<br />
3. The instructor navigates to course settings.<br />
4. The system displays all approved courses and their details.<br />
5. The instructor proposes a new course.<br />
6. The system displays the course proposal form.<br />
7. The instructor enters the course name and description.<br />
8. The system confirms that the course was proposed successfully and is waiting for approval.<br />

__Alternative scenarios:__<br />
8.A The instructor entered an empty course name.<br />
* 8.A.1 The system informs the user that the course name is required.
* 8.A.2 The use case continues at step 3.
8.B The instructor entered a course that already exists.<br />
* 8.B.1 The system informs the user that the course already exists.
* 8.B.2 The use case continues at step 3.
8.C The user entered an empty course description.<br />
* 8.C.1 The system informs the user that the course description is required.
* 8.C.2 The use case continues at step 3.

__ID: UC4__<br />
Title: Register for a session<br />
Description: A customer registers for a session<br />
Actor: A customer<br />
__Main scenario:__<br />
1. The customer logs into the application successfully.<br />
2. The system displays the list of courses.<br />
3. The customer selects a specific course.<br />
4. The system displays the list of sessions for the course.<br />
5. The customer registers for a session of the course.<br />
6. The system indicates that the user registered for the session successfully. <br />

__Alternative scenarios:__<br />
* 5.A The customer tries to register for a session that is full.<br />
    * 5.A.1 The system informs the customer that there is no space left in the session.
    * 5.A.2 The use case continues at step 4.
* 5.B The customer tries to register for a session that is cancelled.<br />
    * 5.B.1 The system informs the customer that the session was cancelled.
    * 5.B.2 The use case continues at step 4.
* 5.C The customer tries to register for a session that they are already registered in.<br />
    * 5.C.1 The system informs the customer that they are already registered in that session.
    * 5.C.2 The use case continues at step 4.
* 5.D The customer tries to register for a session without setting their billings details.<br />
    * 5.D.1 The system informs the customer that they cannot register without setting their billing details.
    * 5.D.2 The use case continues at step 4.

__ID: UC5__<br />
Title: Supervise a session<br />
Description: An instructor proposes to supervise a session.<br />
Actor: An instructor<br />
__Main scenario:__<br />
1. The instructor logs into the application successfully.<br />
2. The system displays the list of courses.<br />
3. The instructor selects a specific course.<br />
4. The system displays the list of sessions for that course.<br />
5. The instructor selects a specific session.<br />
6. The instructor proposes to supervise that session.<br />
7. The system indicates that the instructor can successfully supervise the session.<br />

__Alternative scenarios:__<br />
6.A The instructor proposes to supervise a session that is cancelled.
* 6.A.1 The system informs the instructor that the session was cancelled.
* 6.A.2 The use case continues at step 4.
6.B The instructor proposes to supervise a course that they are already an instructor for.
* 6.B.1 The system informs the user that they are already an instructor in that session.
* 6.B.2 The use case continues at step 4.

__ID: UC6__<br />
Title: View course details<br />
Description: A customer views a specific c details<br />
Actor: A customer<br />
__Main scenario:__<br />
1. The customer logs in successfully.<br />
2. The customer navigates to the courses pages.<br />
3. The system displays the list of courses currently offered.<br />
4. The customer selects a specific course.<br />
5. The system displays the overall information of the course and a list of its sessions.<br />
6. The customer clicks on a specific session.<br />
7. The system displays details specific to the selected session.<br />

## Domain Model
### Class Diagram
![image](https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/114089484/764ec9c5-84eb-4f7a-bc6c-3dc79348849a)

### Key decisions
The model includes a few classes representing different entities in the Sport center system, with each class having relevant attributes related to their function. The domain model uses appropriate data types such as integers, strings, enums, dates, and booleans to represent attributes for each class.

#### Inheritance:
The Owner, Instructor, and Customer classes inherit from the Account class, because they all share common attributes, despite having different roles. This allows us to define these attributes only one time instead of doing it for each class, which makes it easier to manage them and improves code readability.

#### Associations and Multiplicities:
* All associations between classes are unidirectional to avoid creating duplicate tables in the database. This will make the design simpler and improve database performance by preventing copies of the same tables from being created.
* The direction of these associations represents the dependency relationship between the two associated classes. Specifically, if class A points to class B, it means that class A depends on class B (A cannot exist or function without B). For example, there is an association from Registration to Customer, because a Registration needs a Customer to exist.
* The SportCenter class has a composition association with the Account, Course and Location classes to indicate their dependency to the SportCenter. This ensures that if a SportCenter instance is destroyed, all Accounts, Courses and Locations associated to it will cease to exist, because they cannot function properly without it.
* The BillingAccount class has a many-to-one association to Customer, because a single Customer may have multiple billing accounts used for paying for their courses.
* The Customer class is associated to the Session class through the Registration class (association class). This was done instead of linking directly Customer to Session to prevent having unconstrained many-to-many associations. We want to avoid them because they make data storage inefficient and is not a good practice for security.
* There is a many-to-one association from the Session class to the Instructor (which acts as a supervisor) and Course classes, because every session class needs an Instructor and a course to be associated with when instantiated.

#### Enumerations:
<img width="558" alt="image" src="https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/114089484/e4ac087a-de49-4b92-8507-9e5e2d28bd0c">

We added a **Difficulty** enumeration to provide predefined options for selecting the level of difficulty when creating a Course instance. A **Status** enumeration was also added to keep track of the approval status of a proposed Course.

## Testing documentation
### Testing Summary
We have developed a test suite in order to verify that our database connections work and that the references between objects will also persist in the database. This was done by verifying the links between each object and its attributes. 

With each object, we very that the ids were saved properly by saving the object to the database and then reading from the database (with the methods "findBy") using same id to verify the object was saved accordingly. 

Additionally, we also verify that any referenced objects also preserve their attributes and their ids within the different database tables.

### Required Configs
The application properties config:

![image](https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/25423230/44a71b8d-927e-4de7-901b-78f15e7664d9)
This configures the project to use the Postgres database "sportcenter" with the default port 5432 and with the password "sportcenter"

In order to check if the project was able to build successfully using Gradle, we ran the following command:
<img width="687" alt="lol" src="https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/78049425/a9409196-2f85-45da-8efd-57326c83eb41">

To run the tests, we used two methods. The first one being to run a command in the terminal.
1) Through the terminal by running ```gradle clean test```.
<img width="1009" alt="Screenshot 2024-02-18 at 9 07 27 PM" src="https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/78049425/7706daad-dba1-477e-92f0-9e61ec6b472f">

2) Through the Visual Studio Code GUI
<img width="328" alt="Screenshot 2024-02-18 at 9 00 49 PM" src="https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/78049425/5b4bc4a7-59ae-42d3-92aa-b267e95c7ebf">

