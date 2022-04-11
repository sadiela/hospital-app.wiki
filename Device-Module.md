## Device Interface Documentation
ASSUMPTIONS:
* Each device only associated with a single patient

Third party devices will push data to the system via HTTP POST requests. The data must be pushed in JSON format and have the following syntax/fields:

```css
{  
   'key': DEVICE_KEY,
   'name': USER_NAME,
   'data_type': DATA_TYPE,
   'values': [VALUE1, .... VALUEN]
   'timestamps': [DATETIME_STRING1, .... DATETIME_STRINGN]
}
```

* `DEVICE_KEY`: The device must have a key and that key must match the list of authorized keys in the **device database**
* `USER_NAME`: Provide unique identifier for device user which must match the user assigned to the device in the device database
* `DATA_TYPE`: The type of data the following values correspond to
* `VALUE`: Measurement value at the given time
* `DATETIME_STRING`: Date/time when measurement was taken must be in the following format: "2020-03-27T19:46:21" --> `%Y-%m-%dT%H:%M:%S`. Assumed to be EST.

Possible values for `DATA_TYPE`:
* temperature
* weight
* blood_pressure
* pulse
* oximeter
* glucometer

### Functions
##### POST ROOT_URL/device/add-device

Add a new device to the device database. Device must be passed in JSON format and have the following fields: 
```css
deviceid: String
```

##### POST ROOT_URL/device/add-data

Add new data to the database. Data must be in json format and follow the specifications detailed above. 

##### GET ROOT_URL/device/patients/\<patientid\>/\<datatype\>

Get patient's data for a specific datatype. 

##### POST ROOT_URL/device/delete-data/\<deviceid\>

Delete all data from health database provided by the given device. 

##### POST ROOT_URL/device/delete-device/\<deviceid\>

Delete the device from the device database. 

### Test Results
**Test Cases**
1. Add data from devices
    1. Valid data
        ```css
        {
        'key': 'abc',
        'patientid': 'JohnDoe',
        'data_type': 'weight',
        'values': [170, 175, 172],
        'timestamps': ['2020-03-27T19:46:21', '2020-03-28T19:46:21', '2020-03-28T19:56:21']
        }
        ```
    2. Missing field
        ```css
        {
        'key': 'def',
        'patientid': 'JaneDoe',
        'values': [180, 175, 179],
        'timestamps': ['2020-03-27T19:46:21', '2020-03-28T19:46:21', '2020-03-28T19:56:21']
        }
        ```    
    3. Invalid device key
        ```css
        {
        'key': 'ghi',
        'patientid': 'JaneDoe',
        'data_type': 'weight',
        'values': [170, 175, 172],
        'timestamps': ['2020-03-27T19:46:21', '2020-03-28T19:46:21', '2020-03-28T19:56:21']
        }
        ```
2. Get user data
    1. Valid request `http://127.0.0.1:5000/device/patients/JohnDoe/weight`
    2. Invalid user `http://127.0.0.1:5000/device/patients/JanetDoe/pulse`
    3. Invalid data type `http://127.0.0.1:5000/device/patients/JaneDoe/blood_press`
3. Delete data provided by a certain device `http://127.0.0.1:5000/device/delete-data/def`
4. Delete a device `http://127.0.0.1:5000/device/delete-device/def`

See [device_module/device_api_tests.py](https://github.com/sadiela/hospital-app/blob/main/device_module/device_api_tests.py) for full test code. See results of tests below:


![device_api_tests](https://user-images.githubusercontent.com/18174572/162814401-0a9a1ea8-6ec0-444d-8b37-37d53407ca37.PNG)

