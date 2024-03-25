# REST API Documentation
See [REST API](https://github.com/McGill-ECSE321-Winter2024/project-group-12/wiki/REST-API).

# Testing Plan & Results
See [Software Quality Assurance Plan & Report](https://github.com/McGill-ECSE321-Winter2024/project-group-12/wiki/Software-Quality-Assurance-Plan-&-Report).

(images to be moved to QA plan/report)

AccountService and Controller coverage:
![image](https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/25423230/95f75049-95d4-48aa-951a-4aa3fc813b90)
![image](https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/25423230/a9fd3781-63ff-47bc-b71d-f80a3db305c6)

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

