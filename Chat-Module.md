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