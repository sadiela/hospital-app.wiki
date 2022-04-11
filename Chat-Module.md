## CHAT MODULE
API for chat function of hospital application.

In my database I will have a CHAT collection: 
* text: for text messages sent, will have the following fields:
   * unique id
   * session id
   * sender
   * recipient(s)
   * timestamp
   * text_message --> string
* image: for images sent, will have the following fields:
   * unique id
   * session id
   * sender
   * recipient(s)
   * timestamp
   * image_message --> image file
* voice: for voice messages, will have the following fields:
   * unique id
   * session id
   * sender
   * recipient(s)
   * timestamp
   * voice_message --> wav file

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

##### **GET** ROOT_URL/chat/message/\<chatid\>

Return message with given chatid from chat database.

##### **GET** ROOT_URL/chat/session/\<sessionid\>

Return all messages with the given sessionid from chat database. 

##### **GET** ROOT_URL/chat/user/\<userid\>

Return all messages sent by the given userid from chat database. 

##### **GET** ROOT_URL/chat/messages

Return all messages from chat database. 

##### **GET** ROOT_URL/chat/delete/\<chatid\>

Delete the message with the given chatid from the chat database

### Test Results

**Test Cases**
1. Insert valid chat data
```
chat_object = {
    'chatid': 0,
    'sessionid': 1,
    'sender':'JohnDoe', # use id from people database
    'recipients':['DrSmith'], # probably use ids for this
    'timestamp':'2020-03-27T19:46:21',
    'text_message':'Hello!'
}
```
2. Insert invalid chat data
    1. Missing a required field
        ```
        invalid_chat_object = {
            'chatid': 3,
            'sessionid': 1,
            'recipients':['DrSmith'], # probably use ids for this
            'timestamp':'2020-03-27T19:46:21',
            'text_message':'Hello!'
        }
        ```
    2. Has all required fields, but a value is the wrong type
        ```
        invalid_chat_object = {
            'chatid': 4,
            'sessionid': 1,
            'sender': 5,
            'recipients':['DrSmith'], # probably use ids for this
            'timestamp':'2020-03-27T19:46:21',
            'text_message':'Hello!'
        }
        ```
3. Get message by `chatid`
    1. For a chat that exists `'http://127.0.0.1:5000/chat/message/0'`
    2. For chat not present in the collection `'http://127.0.0.1:5000/chat/message/8'`
4. Get message(s) by `sessionid` 
    1. For a session that exists `'http://127.0.0.1:5000/chat/session/1'`
    2. For a session not present in the collection `'http://127.0.0.1:5000/chat/session/5'`
5. Get message(s) by `userid`
    1. For user that exists `'http://127.0.0.1:5000/chat/user/JohnDoe'`
    2. For user not present in the collection `'http://127.0.0.1:5000/chat/user/JackDoe'`
6. Get all messages `'http://127.0.0.1:5000/chat/messages'`
7. Delete a chat by `chatid` 
    1. For message that exists `'http://127.0.0.1:5000/chat/delete/0'`
    2. For message not present in the collection `'http://127.0.0.1:5000/chat/delete/15'`

See [chat_module/chat_api_tests.py](https://github.com/sadiela/hospital-app/blob/main/chat_module/chat_api_tests.py) for full test code. See results of tests below:

<img width="210" alt="Screen Shot 2022-04-10 at 7 35 09 PM" src="https://user-images.githubusercontent.com/18174572/162644790-7c7c741c-5d39-480f-9eda-13a061242b17.png">

