This section provides brief documentation for each of our RESTful service endpoints.

# Sport Center Controller
| Type | URL | Description | Parameters | Operation |
| --- | --- | --- | --- | --- |
| POST   | /sport-center  | Creates a new<br>sport center | @RequestBody<br>SportCenterDTO sportCenterDTO | Success:<br>CREATED + SportCenterDTO<br><br>Failure:<br>BAD_REQUEST |
| PUT    | /sport-center  | Changes the opening<br>time, closing time and<br>address of the sport<br>center | @RequestBody<br>SportCenterDTO sportCenterDTO | Success:<br>CREATED + SportCenterDTO<br><br>Failure:<br>BAD_REQUEST |
| DELETE | /sport-center  | Deletes a sport center | @RequestBody<br>SportCenterDTO sportCenterDTO | Success:<br>NO_CONTENT<br><br>Failure:<br>BAD_REQUEST |

# Account Controller
| Type | URL | Description | Parameters | Operation |
| --- | --- | --- | --- | --- |
| GET | /accounts | Get all accounts | - | Success:<br>OK + AccountListDTO or NO_CONTENT + AccountListDTO<br><br>Failure:<br>BAD_REQUEST|
| GET | /customers | Get all customers | - | OK + AccountListDTO or NO_CONTENT + AccountListDTO<br><br>Failure:<br>BAD_REQUEST|
| GET | /customers/{id} | Get a specific customer | @PathVariable Integer id | Success:<br>FOUND + AccountResponseDTO<br><br>Failure:<br>BAD_REQUEST|
| POST | /customers | Create a new customer | @RequestBody AccountRequestDTO | Success:<br>CREATED + AccountResponseDTO<br><br>Failure:<br>BAD_REQUEST|
| PUT | /customers/{id} | Update a specific customer | @PathVariable Integer id, @RequestBody AccountRequestDTO | Success:<br>CREATED + AccountResponseDTO<br><br>Failure:<br>BAD_REQUEST|
| DELETE | /customers/{id} | Delete a specific customer | @PathVariable Integer id | Success:<br>NO_CONTENT<br><br>Failure:<br>NOT_FOUND|
| GET | /instructors | Get all instructors | - | OK + AccountListDTO or NO_CONTENT + AccountListDTO<br><br>Failure:<br>BAD_REQUEST|
| GET | /instructors/{id} | Get a specific instructor | @PathVariable Integer id | Success:<br>FOUND + AccountResponseDTO<br><br>Failure:<br>BAD_REQUEST|
| POST | /instructors | Create a new instructor | @RequestBody AccountRequestDTO | Success:<br>CREATED + AccountResponseDTO<br><br>Failure:<br>BAD_REQUEST|
| PUT | /instructors/{id} | Update a specific instructor | @PathVariable Integer id, @RequestBody AccountRequestDTO | Success:<br>CREATED + AccountResponseDTO<br><br>Failure:<br>BAD_REQUEST|
| DELETE | /instructors/{id} | Delete a specific instructor | @PathVariable Integer id | Success:<br>NO_CONTENT<br><br>Failure:<br>NOT_FOUND|
| GET | /owners | Get all owners | - | OK + AccountListDTO or NO_CONTENT + AccountListDTO<br><br>Failure:<br>BAD_REQUEST|
| GET | /owners/{id} | Get a specific owner | @PathVariable Integer id | Success:<br>FOUND + AccountResponseDTO<br><br>Failure:<br>BAD_REQUEST|
| POST | /owners | Create a new owner | @RequestBody AccountRequestDTO | Success:<br>CREATED + AccountResponseDTO<br><br>Failure:<br>BAD_REQUEST|
| PUT | /owners/{id} | Update a specific owner | @PathVariable Integer id, @RequestBody AccountRequestDTO | Success:<br>CREATED + AccountResponseDTO<br><br>Failure:<br>BAD_REQUEST|
| DELETE | /owners/{id} | Delete a specific owner | @PathVariable Integer id | Success:<br>NO_CONTENT<br><br>Failure:<br>NOT_FOUND|

# Session Controller
| Type | URL | Description | Parameters | Operation |
| --- | --- | --- | --- | --- |
| GET | /sessions/{sid} | Find a session with given Id | @PathVariable int sid | Success:<br>FOUND + SessionResponseDTO<br><br>Failure:<br>BAD_REQUEST + error message |
| GET | /sessions | Find all sessions | - | Success:<br>OK + SessionListDTO<br><br>Failure:<br>BAD_REQUEST + error message |
| GET | /sessions/instructors/{iId} | Find all sessions supervised by an instructor | @PathVariable int iId | Success:<br>OK + SessionListDTO<br><br>Failure:<br>BAD_REQUEST + error message |
| GET | /sessions/courses/{cId} | Find all sessions linked to a specified course | @PathVariable int cId | Success:<br>OK + SessionListDTO<br><br>Failure:<br>BAD_REQUEST + error message |
| POST | /sessions/{iId}/{cId}/{lId} | Create a session | @RequestBody SessionRequestDTO session, @PathVariable int iId, @PathVariable int cId, @PathVariable int lId | Success:<br>CREATED + SessionResponseDTO<br><br>Failure:<br>BAD_REQUEST + error message |
| PUT | /sessions/{id}/attributes | Update fields of a Session | @RequestBody SessionRequestDTO newSession, @PathVariable int id | Success:<br>ACCEPTED + SessionResponseDTO<br><br>Failure:<br>BAD_REQUEST + error message |
| PUT | /sessions/{sId}/locations/{lId} | Update the location of a session | @PathVariable int sId, @PathVariable int lId | Success:<br>ACCEPTED + SessionResponseDTO<br><br>Failure:<br>BAD_REQUEST + error message |
| PUT | /sessions/{sId}/instructors/{iId} | Update the supervisor of a session | @PathVariable int iId, @PathVariable int lId | Success:<br>ACCEPTED + SessionResponseDTO<br><br>Failure:<br>BAD_REQUEST + error message |
| DELETE | /sessions/{id} | Cancel a session | @PathVariable int id | Success:<br>204 NO_CONTENT <br><br>Failure:<br>BAD_REQUEST + error message |


# Course Controller
| Type | URL | Description | Parameters | Operation |
| --- | --- | --- | --- | --- |
| GET | /courses/ | Find a course/courses based on an id, name, difficulty or status| @RequestParam | Success:<br>FOUND + CourseResponseDTO or OK + CourseListDTO <br><br>Failure:<br>NO_CONTENT |
| PUT | /course-approval/{id}| Approve a course | PathVariable int id | Success:<br>ACCEPTED + CourseResponseDTO<br><br>Failure:<br>BAD_REQUEST |
| PUT | /course-disapproval/{id}| Disapprove a course | PathVariable int id | Success:<br>ACCEPTED + CourseResponseDTO<br><br>Failure:<br>BAD_REQUEST |
| PUT | /course-closing/{id}| Close a course | PathVariable int id | Success:<br>ACCEPTED + CourseResponseDTO<br><br>Failure:<br>BAD_REQUEST |
| POST| /courses/ | Create a course | @RequestBody<br> CourseResponseDTO courseResponse| Success:<br>CREATED + CourseResponseDTO<br><br>Failure:<br>BAD_REQUEST |
| DELETE | /course/{id} | Delete a course | @PathVariable int id | Success:<br>204 NO_CONTENT <br><br>Failure:<br>NOT_FOUND 

# Location Controller
| Type | URL | Description | Parameters | Operation |
| --- | --- | --- | --- | --- |
| POST | /locations/ | Create a location | @RequestBody LocationRequestDTO location | Success:<br>CREATED + LocationResponseDTO <br><br>Failure:<br>BAD_REQUEST |
| PUT | /locations/ | Update a location | @RequestBody LocationRequestDTO location | Success:<br>ACCEPTED + LocationResponseDTO <br><br>Failure:<br>BAD_REQUEST
| GET | /locations/{id} | Find a location | @PathVariable Integer id | Success:<br>FOUND + LocationResponseDTO<br><br>Failure:<br>BAD_REQUEST |
| GET | /locations/ | Find all locations | - | Success:<br>OK + LocationListDTO<br><br>Failure:<br>NO_CONTENT |
| DELETE | /locations/{id} / Delete a location | @PathVariable Integer id | - | Success:<br>NO_CONTENT<br><br>Failure:<br>NOT_FOUND or BAD_REQUEST |

# Registration Controller
| Type | URL | Description | Parameters | Operation |
| --- | --- | --- | --- | --- |
| GET | /registrations/{id} | Find a registration based on a key| @PathVariable Registration.Key key | Success:<br>FOUND + RegistrationResponseDTO <br><br>Failure:<br>BAD_REQUEST |
| GET | /sessions/{sessionId}/customers/ | Find all customers registered to a specific session | @PathVariable Integer sessionId | Success:<br>FOUND + AccountListDTO <br><br>Failure: If list empty + NO_CONTENT, otherwise + BAD_REQUEST |
| GET | /customers/{customerId}/sessions | Find all sessions registered to a specific customer | @PathVariable Integer customerId | Success:<br>FOUND + SessionListDTO <br><br>Failure: If list empty + NO_CONTENT, otherwise + BAD_REQUEST |
| GET | /registrations/| Find all registrations | - | Success:<br>FOUND + RegistrationListDTO<br><br>Failure:<br>BAD_REQUEST |
| PUT | /registrations/| Update a registration | @RequestParam Integer customerId,<br>@RequestParam Integer sessionId | Success:<br>ACCEPTED + RegistrationResponseDTO<br><br>Failure:<br>BAD_REQUEST |
| POST | /registrations/ | Create a registration | @RequestParam Integer customerId,<br>@RequestParam Integer sessionId| Success:<br>CREATED + RegistrationResponseDTO<br><br>Failure:<br>BAD_REQUEST |
| DELETE | /registrations/ | Cancel a registration | @RequestParam Integer customerId,<br>@RequestParam Integer sessionId | Success:<br>NO_CONTENT <br><br>Failure:<br>NOT_FOUND |

# Billing Account Controller
| Type | URL | Description | Parameters | Operation |
| --- | --- | --- | --- | --- |
| GET | /billing-accounts/{id} | Find a billing account with given Id | @PathVariable int id | Success:<br>FOUND + BillingAccountResponseDTO<br><br>Failure:<br>BAD_REQUEST |
| GET | /billing-accounts | Find all billing accounts | - | Success:<br>OK + BillingAccountListDTO or NO_CONTENT + BillingAccountListDTO<br><br>Failure:<br>BAD_REQUEST |
| GET | /customers/{cId}/billing-accounts | Find all billing accounts of a customer | @PathVariable int cId | Success:<br>OK + BillingAccountListDTO or NO_CONTENT + Billling AccountListDTO<br><br>Failure:<br>BAD_REQUEST |
| GET | /customers/{cId}/billing-account | Find the default billing account of a customer | @PathVariable int cId | Success:<br>OK + BillingAccountResponseDTO or NO_CONTENT + BillingAccountResponseDTO<br><br>Failure:<br>BAD_REQUEST | 
| POST   | /customers/{cId}/billing-accounts | Creates a new<br>billing account | @RequestBody BillingAccountRequestDTO account, @PathVariable int cId| Success:<br>CREATED + BillingAccountResponseDTO<br><br>Failure:<br>BAD_REQUEST |
| PUT | /customers/{cId}/billing-accounts/{id} | Update fields of a billing account | @RequestBody BillingAccountRequestDTO account, @PathVariable int cId, @PathVariable int id | Success:<br>ACCEPTED + BillingAccountResponseDTO<br><br>Failure:<br>BAD_REQUEST |
| DELETE | /customers/{cId}/billing-accounts/{id} |Delete a billing account | @PathVariable int cId, @PathVariable int id | Success:<br>204 NO_CONTENT <br><br>Failure:<br> 404 NOT_FOUND |