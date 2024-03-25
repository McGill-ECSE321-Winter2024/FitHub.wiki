The Software Quality Assurance Plan provides an approach to ensure the quality of our app services and REST controllers. The test plan defines specific coverage criteria we aim to achieve for each of our business and controller methods, and outlines the unit testing approaches and QA practices adopted by our team to reach our target code coverage.

# Testing Plan

## Test Coverage Criteria
For each of our business methods implemented in the backend, we aim to reach a total code coverage of 70%. To achieve this goal, we plan on developing many unit tests on all of our service class methods that will cover both successful and unsuccessful scenarios of execution.

## Unit Testing Approach


## Integration Testing of REST Controller
Integration tests were created for each of the controllers to ensure that they work as intended. All POST, PUT, GET and DELETE endpoints were tested for every controller (except for SportCenterController which only has GET and PUT), with test cases including successful and unsuccessful requests. Integration Testing was also done using Swagger, by sending requests to the local host.

## Code Convention and Code of Conduct
A [code of conduct](https://github.com/McGill-ECSE321-Winter2024/project-group-12/wiki/Code-of-Conduct#code-of-conduct) was created to help manage the project and provide a set of rules that should be followed throughout the process of code development, including making issues, starting work on an issue and making/reviewing/merging a pull request. It also includes a code convention to that everyone follows to increase readability and consistency when writing our code.

## Code Reviews
Pull requests were required for every change being pushed to our deliverable branch. After creating a pull request, at least one member of the team needed to review thoroughly the changes added, and would request new changes if necessary or approve the request. No pull request would be merged before all conversations are resolved and the assignee gets the approval to merge. Code reviews were mostly done asynchronously by adding comments in between code and communicating on discord when needed.

# Testing Report

## Code Coverage
After implementing all our tests, we were able to reach a test coverage of 73%, which is exceeds our goal of 70% that we had set beforehand. The remaining 30% of code that was not covered was mainly due to the limited time we had, so we had to manage our time and focus on the most important parts of the testing. As it is realistically challenging to cover every branch condition (e.g. in if/else statements) in all of our methods, we decided to better use our time on more important test cases that would ensure that the application works as intended instead of creating some tests that wouldn't be very useful. Despite the limited coverage, we still managed to cover a significant part of our methods.

<img width="1110" alt="image" src="https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/124177064/0e2d519a-f3e1-4cac-b89e-11c3d7f3511a">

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


As shown above, we were able to reach a total target code coverage of 70%.

## Integration Testing of REST Controller
For detailed results of the integration testing, see [REST Controller Integration Test](https://github.com/McGill-ECSE321-Winter2024/project-group-12/wiki/REST-Controller-Integration-Test).