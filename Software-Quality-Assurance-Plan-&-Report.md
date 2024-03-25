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
After implementing all our tests, we were able to reach a test coverage of 73%, which is close to our goal of 70% that we had set beforehand. The remaining 30% of code that was not covered was mainly due to the limited time we had, so we had to manage our time and focus on the most important parts of the testing. As it is realistically challenging to cover every branch condition (e.g. in if/else statements) in all of our methods, we decided to better use our time on more important test cases that would ensure that the application works as intended instead of creating some tests that wouldn't be very useful. Despite the limited coverage, we still managed to cover a significant part of our methods.

<img width="1110" alt="image" src="https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/124177064/0e2d519a-f3e1-4cac-b89e-11c3d7f3511a">

As shown above, we were able to reach our target code coverage of 70%.

## Integration Testing of REST Controller
For detailed results of the integration testing, see [REST Controller Integration Test](https://github.com/McGill-ECSE321-Winter2024/project-group-12/wiki/REST-Controller-Integration-Test).