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
* **patient**: 0
* **doctor**: 1
* **administrator**: 2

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

##### **POST** ROOT_URL/admin/assign_device/<deviceid>/<patientid>

Assign specified device to specified user. 

Return list of all valid device IDs.

##### **GET** ROOT_URL/admin/doctors/\<patientid\>

Return IDs of all doctors assigned to the given patient.  

##### **GET** ROOT_URL/admin/patients/\<doctorid\>

Return IDs of all patients assigned to the given doctor.  

##### **GET** ROOT_URL/admin/people/\<roleid\>

Return data for all users of the provided role.

##### **POST** ROOT_URL/admin/add_user

Add user to user database (ADMINS ONLY). Can only add one user at a time. Data must be in JSON format and have the following fields/datatypes to be accepted: 

```
userid: Int
username: String
role: Int
devices: List(String)
doctors: List(Int)
patients: List(Int)
```

##### **POST** ROOT_URL/admin/remove_user/\<userid\>

Remove specified user from the user database (ADMINS ONLY)

### TEST RESULTS
** Test Cases **
1. Add user
    1. Add doctor
        ```
        doctor1 = {
            'userid':2,
            'username':'BobSmith',
            'role':1,
            'patients':['JohnDoe', 'JaneDoe']
        }
        ```
    2. Add patient
        ```
        patient1 = {
            'userid':0,
            'username':'JohnDoe',
            'role':0,
            'devices':['abc'],
            'doctors':['BobSmith'],
        }
        ```
    3. Add administrator 
        ```
        admin1 = {
            'userid':3,
            'username':'NancyBrown',
            'role':2
        }
        ```
    4. Try to add invalid user
        ```
        invalid_user = {
            'userid':0,
            'username':4,
            'role':0
        }
        ```
2. List devices `'http://127.0.0.1:5000/admin/devices'`
3. Assign a device to a patient `'http://127.0.0.1:5000/admin/assign_device/def/0'`
4. List all patients `'http://127.0.0.1:5000/admin/people/0'`
5. List all doctors `'http://127.0.0.1:5000/admin/people/1'`
6. List all administrators `'http://127.0.0.1:5000/admin/people/2'`
7. List all doctors for a given patient `'http://127.0.0.1:5000/admin/doctors/0'`
8. List all patients for a given doctor `'http://127.0.0.1:5000/admin/patients/2'`
9. Delete user `'http://127.0.0.1:5000/admin/remove_user/0'`

See [admin_module/admin_api_tests.py](https://github.com/sadiela/hospital-app/blob/main/admin_module/admin_api_tests.py) for test code. Results below: 

![admin_api_tests](https://user-images.githubusercontent.com/18174572/162815195-aad4d64e-9cd4-463c-b54b-4533e45f093a.PNG)

