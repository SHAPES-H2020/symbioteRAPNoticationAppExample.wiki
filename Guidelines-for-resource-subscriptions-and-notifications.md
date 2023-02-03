## **_1 Description of RAPNotifications java application and WebSocketAPI Version 1.0_**

Through RAP WebSocket, applications can subscribe to receive notifications from resources. The following section describes how a Java application subscribes to the RAP component to receive notifications from a resource.
The RAPNotifications application consists of the following java files:

* WebSocketApi.java
* TestWebSocketClient.java
* WebSocketObservation.java
* Uom.java
* SecResponse.java
* Payload.java
* ObsValue.java
* ObsProperty.java
* Location.java
* KeepAliveThread.java

TestWebSocketClients.java is a java client that tests the WebSocketApi API (WebSocketApi.java) and implements the following tasks:
* It establishes a web socket connection to the remote Resource Access Proxy (RAP) component of the IoT platform having platform name **platformID**. The platform is symbIoTe-enabled with L1 or L2 symbIoTe Cloud being deployed to expose its interworking interface. Its url is specified at the **interworkingInterface** parameter.
* After a successful establishment of the web socket connection, the application sends a SUBSCRIPTION COMMAND to the RAP component to receive notifications of an already registered resource having internal id = **internalID**.
* Successful subscription triggers the RAP plugin of the Cloud Platform to start sending periodically notifications to this application.
* The application receives periodically notifications of resource’s observations. It parses the notifications with the help of WebSocketObservation.java, Uom.java, Payload.java, SecResponse.java, ObsValue.java, ObsProperty.java and   Location.java files.
* Before parsing the notification message, the application must call the
   WebScocketApi.checkIfIsObservationMessage(); If false is returned then there is no need to parse the received notification message.

* The application also sends periodically keep alive messages to RAP, with the help of KeepAliveThread Thread. The application also receives periodically keep alive messages from RAP.

* After a specified duration the application sends an UNSUBSCRIBE COMMAND to the RAP component and closes the web socket session.
The user of this testing application should use the correct values for the following java variables:
* **interWorkingInterface**, which is the domain name of the remote L2 Cloud platform to which the resources for notifications belong.
* **platformID**, which is the unique name of the L1/L2 symbiote-enabled Cloud platform with interworking interface = **interWorkingInterface **to which the resources for notifications belong.
* **InternalID**, which is the internal id value of the resource to subscribe to send notifications.

* Email (i.ie, the username) and password, which are the credentials of the user registered to ASAPA to be used in order to interact with symbIoTe.

**Description of methods called in TestWebSocketClient.java**

* **WebSocketApi webSocketApi =**
**new WebSocketApi (String platformID, String interWorkingInterface, String email, String password);**

The constructor of _WebSocketApi _must be called first with the _platformID _and _interWorkingInterface_, email and password arguments. In this step the created WebSocketApi object implements the Web Socket interface offered by the RAP of the cloud platform identified with the platformID parameter. This constructor is called when receiving the NotifyForData request as shown in the following diagram and must not be called again for the same platformID parameter. Note that the created WebSocketApi object is connected to only one cloud platform’s RAP identified by the platformID parameter. In case a NotifyForData request is received for a different platformID then a new WebSocketApi object must be created.

* **String endpointURI = webSocketApi.getWebSocketURL();**
The getWebSocketURL() method returns the URI in the form:
“wss://IIS/rap/notification”, where IIS is a string value depended on interWorkingInterface parameter.
* **String resourceId = webSocketApi.getResourceIdFromInternalID(**
                                                       **String internalID);**
The method _getResourceIdFromInternalID_ returns the resource id value of the resource for which we want to receive notifications. The internalID parameter is the internal id of the resource. 

* **void  addResourceId(String resourceId)**
This method stores the resourceId to a list of resource ids internally created in webSocketApi object. It must be called after the subscription of the resource. 
* **void  removeResourceId(String resourceId)**
This method removes the resourceId from the list of resource ids of webSocketApi object.  It must be called after the unsubscription of the resource.   
* **List<String>   getListOfResourceIds()**
This method returns the list of stored resourceIds. 
* **String getMessage(String command, String resourceId)**
This method returns a Json message used to subscribe a resource to send notifications, or unsubscribe a resource to stop sending notifications. 
The command argument in case of subscription request is equal to **WebSocketApi.SUBSCRIBE_COMMAND** string value. 
In case of unsubscribe request the value of command argument is equal to **WebSocketApi.UNSUBSCRIBE_COMMAND** string value.

The _resourceId_ argument is the resource id of the resource.
* **void sendMessageToRAP(String message)**
This method sends a request to subscribe/unsubscribe to RAP.

The string argument message is the one created from getMessage method.

* **Boolean  WebSocketApi.checkIfIsObservationMessage(String message);**

This method is called on reception of notification message from RAP. The application should check if the received **String message** is a valid Observation message. If this method returns false then no specific handling of message is needed.

If the **checkIfIsObservationMessage ()** method returns true then the **String message** is an observation Json message. In this case the application should parse the **String message** with the help of the following java classes:
* WebSocketObservation.java
* Uom.java
* SecResponse.java
* Payload.java
* ObsValue.java
* ObsProperty.java
* Location.java

The user of the application must create a thread to send keep alive messages periodically to RAP. An example is the following code:
             **KeepAliveThread keepAliveThread = new KeepAliveThread ();**
             **keepAliveThread.start ();**
* **void sendKeepAliveMessage ()** method must be called periodically (<60 seconds) to send keep alive message to RAP. 
This method is called inside KeepAliveThread.
When a WebSocketApi object is created, then the following method must be called:
keepAliveThread.addWebSocketApi(webSocketApi);
*** boolean  restartSession(WebSocketContainer container, LocalSocketClient localSocketClient);**

This method should be called when the web socket communication with the RAP is interrupted. The **restartSession()** method establishes again a new web socket link to the RAP and subscribes all the stored resource ids.
