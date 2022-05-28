***
### Summary
Connecting the Smartcar to the outside world and publishing /subscribing to a topic
***
#### Functional Requirements 
- The app shall connect to the car through an MQTT connection.
- The app and car shall send and receive messages from one another.
***
 #### Non-Functional Requirements 
- If the connectivity is lost, a message will be sent to the user.
- The car stops moving when the MQTT connection disconnects 
- The UI input will be sent to the car through the broker to get a more accurate transport message. 
***