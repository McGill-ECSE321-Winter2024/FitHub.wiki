# REST API
This section provides brief documentation for each of our RESTful service endpoints.

## Sport Center Controller
| Type | URL | Description | Parameters | Operation |
| --- | --- | --- | --- | --- |
| POST   | /sportCenter  | Creates a new<br>sport center | @RequestBody<br>SportCenterDTO sportCenterDTO | Success:<br>OK + SportCenterDTO<br><br>Failure:<br>BAD_REQUEST + error message |
| PUT    | /sportCenter  | Changes the opening<br>time, closing time and<br>address of the sport<br>center | @RequestBody<br>SportCenterDTO sportCenterDTO | Success:<br>OK + SportCenterDTO<br><br>Failure:<br>BAD_REQUEST + error message|
| DELETE | /sportCenter  | Deletes a sport center | @RequestBody<br>SportCenterDTO sportCenterDTO | Success:<br>OK<br><br>Failure:<br>BAD_REQUEST |

## Account Controller
| Type | URL | Description | Parameters | Operation |
| --- | --- | --- | --- | --- |
| - | - | - | - | - |

## Session Controller
| Type | URL | Description | Parameters | Operation |
| --- | --- | --- | --- | --- |
| - | - | - | - | - |

## Course Controller
| Type | URL | Description | Parameters | Operation |
| --- | --- | --- | --- | --- |
| - | - | - | - | - |

## Location Controller
| Type | URL | Description | Parameters | Operation |
| --- | --- | --- | --- | --- |
| - | - | - | - | - |

## Registration Controller
| Type | URL | Description | Parameters | Operation |
| --- | --- | --- | --- | --- |
| - | - | - | - | - |

## Billing Account Controller
| Type | URL | Description | Parameters | Operation |
| --- | --- | --- | --- | --- |
| - | - | - | - | - |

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

