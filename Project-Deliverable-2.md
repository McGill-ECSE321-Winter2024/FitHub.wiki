# REST API Documentation
See [REST API](https://github.com/McGill-ECSE321-Winter2024/project-group-12/wiki/REST-API).

# Testing Plan

## Results

AccountService and Controller coverage:
![image](https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/25423230/95f75049-95d4-48aa-951a-4aa3fc813b90)
![image](https://github.com/McGill-ECSE321-Winter2024/project-group-12/assets/25423230/a9fd3781-63ff-47bc-b71d-f80a3db305c6)

# Key Decisions

Link to Issues List of Deliverable 2


# Fix following the Deliverable 1 feedback
- In Deliverable 1, we lost points due to failure to run tests. We were missing some gradle and gradlew files
- This was fixed in this deliverable by regenerating the build files ([Issue](https://github.com/McGill-ECSE321-Winter2024/project-group-12/issues/88))


# Run the unit and integration tests
`cd sportcenter`

`./gradlew clean build --refresh-dependencies`

