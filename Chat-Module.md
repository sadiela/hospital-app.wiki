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

##### **GET** ROOT_URL/chat/message/<chatid>

Return message with given chatid from chat database.

##### **GET** ROOT_URL/chat/session/<session>

Return all messages with the given sessionid from chat database. 

##### **GET** ROOT_URL/chat/user/<userid>

Return all messages sent by the given userid from chat database. 

##### **GET** ROOT_URL/chat/messages

Return all messages from chat database. 

##### **GET** ROOT_URL/chat/delete/<chatid>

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
    a. Missing a required field
        ```
        invalid_chat_object = {
            'chatid': 3,
            'sessionid': 1,
            'recipients':['DrSmith'], # probably use ids for this
            'timestamp':'2020-03-27T19:46:21',
            'text_message':'Hello!'
        }
        ```
    b. Has all required fields, but a value is the wrong type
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
    a. For a chat that exists
    b. For chat not present in the DB
4. Get message(s) by `sessionid`
    a. For a session that exists
    b. For a session not present in the DB
5. Get message(s) by `userid`
    a. For user that exists
    b. For user not present in the DB
6. Get all messages
7. Delete a chat by `chatid`
