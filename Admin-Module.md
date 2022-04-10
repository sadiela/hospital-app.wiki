API for the admin module. This module handles administrative tasks, primarily the management of users of the system.

This module interacts with the user collection and the device collection. Entries in the user database will have the following fields: 
* User ID (required)
* User name (required)
* User role (required) 
* Devices associated with user
* Doctors associated with user
* Patients associated with user

Entries in the device database will have the following fields: 
* Device ID (required)

There are three potential user roles and we assume each user can only have one role. The roles and their IDs are: 
* patient : 1
* doctor : 2
* administrator : 3

Each user will have different permissions for API use, etc. 

### Functions
##### **POST** ROOT_URL/chat/add

Insert new chat document into the MongoDB's chat collection. Data must be passed in JSON format and have the following fields/datatypes to be accepted: 

```
chatid: Int
sessionid: Int
sender: String
recipients: List(String)
timestamp: DateTime
text_message: String (OPTIONAL)
voice_message: Raw (OPTIONAL)
video_message: Raw (OPTIONAL)
```

##### **GET** ROOT_URL/admin/devices

Return list of all valid device IDs.

##### **GET** ROOT_URL/admin/doctors/<patientid>

Return IDs of all doctors assigned to the given patient.  

##### **GET** ROOT_URL/admin/patients/<doctorid>

Return IDs of all patients assigned to the given doctor.  

##### **GET** ROOT_URL/admin/people/<roleid>

Return data for all users of the provided role.

##### **POST** ROOT_URL/admin/add_user

Add user to user database. Can only add one user at a time. Data must be in JSON format and have the following fields/datatypes to be accepted: 

```
userid: Int
username: String
role: Int
devices: List(String)
doctors: List(Int)
patients: List(Int)
```

##### **POST** ROOT_URL/admin/remove_user/<userid>

Remove specified user from the user database (ADMINS ONLY)

### UNIT TEST RESULTS