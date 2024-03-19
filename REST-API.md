This section provides brief documentation for each of our RESTful service endpoints.

# Sport Center Controller
| Type | URL | Description | Parameters | Operation |
| --- | --- | --- | --- | --- |
| POST   | /sportCenter  | Creates a new<br>sport center | @RequestBody<br>SportCenterDTO sportCenterDTO | Success:<br>OK + SportCenterDTO<br><br>Failure:<br>BAD_REQUEST + error message |
| PUT    | /sportCenter  | Changes the opening<br>time, closing time and<br>address of the sport<br>center | @RequestBody<br>SportCenterDTO sportCenterDTO | Success:<br>OK + SportCenterDTO<br><br>Failure:<br>BAD_REQUEST + error message|
| DELETE | /sportCenter  | Deletes a sport center | @RequestBody<br>SportCenterDTO sportCenterDTO | Success:<br>OK<br><br>Failure:<br>BAD_REQUEST |

# Account Controller
| Type | URL | Description | Parameters | Operation |
| --- | --- | --- | --- | --- |
| GET | /sessions/{sid} | Find a session with given Id | @PathVariable int sid | Success:<br>FOUND + SessionResponseDTO<br><br>Failure:<br>BAD_REQUEST + error message |
| GET | /sessions | Find all sessions | void | Success:<br>OK + SessionListDTO<br><br>Failure:<br>BAD_REQUEST + error message |
| GET | /sessions/instructors/{iId} | Find all sessions supervised by an instructor | @PathVariable int iId | Success:<br>OK + SessionListDTO<br><br>Failure:<br>BAD_REQUEST + error message |
| GET | /sessions/courses/{cId} | Find all sessions linked to a specified course | @PathVariable int cId | Success:<br>OK + SessionListDTO<br><br>Failure:<br>BAD_REQUEST + error message |
| POST | /sessions/{iId}/{cId}/{lId} | Create a session | @RequestBody SessionRequestDTO session, @PathVariable int iId, @PathVariable int cId, @PathVariable int lId | Success:<br>CREATED + SessionResponseDTO<br><br>Failure:<br>BAD_REQUEST + error message |
| PUT | /sessions/{id}/attributes | Update fields of a Session | @RequestBody SessionRequestDTO newSession, @PathVariable int id | Success:<br>ACCEPTED + SessionResponseDTO<br><br>Failure:<br>BAD_REQUEST + error message |
| PUT | /sessions/{sId}/locations/{lId} | Update the location of a session | @PathVariable int sId, @PathVariable int lId | Success:<br>ACCEPTED + SessionResponseDTO<br><br>Failure:<br>BAD_REQUEST + error message |
| PUT | /sessions/{sId}/instructors/{iId} | Update the supervisor of a session | @PathVariable int iId, @PathVariable int lId | Success:<br>ACCEPTED + SessionResponseDTO<br><br>Failure:<br>BAD_REQUEST + error message |
| DELETE | /sessions/{id} | Cancel a session | @PathVariable int id | Success:<br>204 NO_CONTENT <br><br>Failure:<br>BAD_REQUEST + error message |


# Session Controller
| Type | URL | Description | Parameters | Operation |
| --- | --- | --- | --- | --- |
| - | - | - | - | - |

# Course Controller
| Type | URL | Description | Parameters | Operation |
| --- | --- | --- | --- | --- |
| - | - | - | - | - |

# Location Controller
| Type | URL | Description | Parameters | Operation |
| --- | --- | --- | --- | --- |
| - | - | - | - | - |

# Registration Controller
| Type | URL | Description | Parameters | Operation |
| --- | --- | --- | --- | --- |
| - | - | - | - | - |

# Billing Account Controller
| Type | URL | Description | Parameters | Operation |
| --- | --- | --- | --- | --- |
| - | - | - | - | - |