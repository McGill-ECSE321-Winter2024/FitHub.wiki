# REST API Documentation
See [REST API](https://github.com/McGill-ECSE321-Winter2024/project-group-12/wiki/REST-API).

# Testing Plan & Results
See [Software Quality Assurance Plan & Report](https://github.com/McGill-ECSE321-Winter2024/project-group-12/wiki/Software-Quality-Assurance-Plan-&-Report).

(images to be moved to QA plan/report)

## Account Service and Controller coverage:
![image](https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/25423230/95f75049-95d4-48aa-951a-4aa3fc813b90)
![image](https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/25423230/a9fd3781-63ff-47bc-b71d-f80a3db305c6)

## Session Service and Controller coverage:
<img width="1113" alt="Screenshot 2024-03-25 at 12 28 59 AM" src="https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/63174744/a94c2c70-ac2f-4406-aad0-c950ebccbf73">
<img width="1153" alt="Screenshot 2024-03-25 at 12 25 35 AM" src="https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/63174744/c770983a-acc3-48a8-96cd-b48b00d81eb8">

## Location Service and Controller coverage:
<img width="1050" alt="Screenshot 2024-03-25 at 12 29 10 AM" src="https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/63174744/c301a07d-35c5-4c26-9a22-0dfda9708d28">
<img width="1054" alt="Screenshot 2024-03-25 at 12 32 53 AM" src="https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/63174744/f51f4730-aa0a-4386-9637-3477a8547cd3">


## Course Service and Controller coverage:
<img width="1050" alt="Screenshot 2024-03-25 at 12 29 48 AM" src="https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/63174744/97b240d7-10af-4e36-8f9d-f47baaf28a57">
<img width="1050" alt="Screenshot 2024-03-25 at 12 26 21 AM" src="https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/63174744/b099cc51-6e7f-4761-b5f5-852d9bdba170">

## BillingAccount Service and Controller:
<img width="1239" alt="Screenshot 2024-03-25 at 12 30 05 AM" src="https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/63174744/499c0e50-5d7c-45ff-91b8-f58584ad7d7c">

<img width="1111" alt="Screenshot 2024-03-25 at 12 26 48 AM" src="https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/63174744/e0a97733-7304-4af6-bc91-682b88e37991">

## Registration Service and Controller:
<img width="1043" alt="Screenshot 2024-03-25 at 12 30 59 AM" src="https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/63174744/39d0dbb5-f235-44d6-814a-a5d831a75ed5">
<img width="1011" alt="Screenshot 2024-03-25 at 12 27 21 AM" src="https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/63174744/f626a41b-fd3e-443a-94de-554cf272a58c">

## SportCenter Service and Controller:
<img width="1112" alt="Screenshot 2024-03-25 at 12 31 13 AM" src="https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/63174744/3525975d-3f77-4ca7-b24a-e71d1c1092ad">
<img width="980" alt="Screenshot 2024-03-25 at 12 27 47 AM" src="https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/63174744/952f9f6d-f713-4ad3-ba8c-b1da527a216f">

# Key Decisions

- Link to Issues List of Deliverable 2
* Decide business logic to implement.
* Describe use cases which we should be covering with our service classes.
* Decide on a convention to follow when implementing REST controller.
* Decide on a test coverage goal to reach when testing services classes and REST controllers.


# Fix following the Deliverable 1 feedback
- In Deliverable 1, we lost points due to failure to run tests. We were missing some gradle and gradlew files
- This was fixed in this deliverable by regenerating the build files ([Issue](https://github.com/McGill-ECSE321-Winter2024/project-group-12/issues/88))


# Run the unit and integration tests

From the terminal, run the following commands in order, which will then show the total test coverage for each service and controller.

`cd sportcenter`

`./gradlew clean build --refresh-dependencies`

