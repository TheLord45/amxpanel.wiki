If you're interested in helping to develop this application, you should study the following points.

# The daemon `amxpanel`

As you may alredy have noticed, the daemon is written in C++. It consists of several classes. Most of them are only needed to interpret the original XML files. The result is always a Javascript file containing the contents of the XML files as a JSON structure. To make life easier, the JSON contains sometimes some extra informations (like the dimensions of an image, for example).

## Communication with an AMX controller

The communication with an AMX controller starts at the moment, a browser connects and access was granted.

The class `AMXNet` handles the communication. I will not explain the details of the communication protocol, because you will find it in the source and there is the patent drawings in the internet. Just ask Google for it.

The class `AMXNet` starts a thread (method `run()`) with the help of the `asio` library. This library is also used for all network connections. But the thread will be started after a browser has successfully connected over `websocket`. Because of that, more than one browser can connect at the same time and each of them will act as a panel of its own. The number of maximal parallel panels depends on the number of channels defined in the configuration file.

After the network connection to the controller is established, the controller immediately sends the type and system information's. There are several messages coming without waiting for an answer. Therefore the _panel_ can start to transmit the type and version information's. Then the controller asks for the capabilities of the panel and the daemon answers.

After the authentication of both devices, the _panel_ is waiting for an event coming from a browser, or a message from the controller. Even if there is no event on the panel and no messages to send, the controller sends a `ping` every view seconds. Then the daemon answers with a `pong`.

### Message from the controller

If the controller sends a messages, it is received by the thread in class `AMXNet`. The method `AMXNet::start_read()` is called. This method reads one whole message. It calls the method `AMXNet::handle_read()` to parse the message. There is a field called `MC` in the structure. This field contains a number representing the type of message. Because of this type the method knows how to interpret the message. When everything was parsed, the method `TouchPanel::sendCommand()` is called. This is a callback method. This method creates a message the _panel_ itself understands and sends it to it over the `websocket`. To do this, it calls the method `WebSocket::send()`.

### Event from the panel

The class `WebSocket` handles the communication with the browser. At the start of the daemon a thread is created. This thread starts a `websocket` listening for a browser. At the moment a browser connects, the browser must send a request for registration. The browser generates a new ID every time the panel application is started. Because of that it is possible to define some IP ranges. If the device with the browser connects, the method `Config::isAllowedNet()` checks whether the IP is in an allowed range or not. Only if it is in the allowed range, the access is granted. **Be careful to not grant access for publicly range IP addresses! This will be misused from the internet!**

The class `WebSocket` calls the callback function `TouchPanel::webMsg()` for everything it receives. This method handles all the requests from the browser. Depending on the type of event, a particular message is created and send to the controller. It do this by calling the method `AMXNet::sendCommand()`. This messages forms a valid message for the controller and sends it to it.

# The client on the device

The browser contacts the WEB server first and reads the file `index.html`. This file contains the information about the other files. The browser loads all the files including the script containing the commands for the `service worker`. The _service worker_ tells the browser which files are to cache. Beside that exists a file called `manifest.json`. This allows a browser on a phone or tablet (not iPhone or iPad!) to create an icon, like it is a normal application. _Apple_ does currently not support this manifest files, therefore this doesn't fully work on devices from Apple.

After the browser loaded all javascript files, it starts the function `main()`. This function detects some properties of the device. Then it draws the start page and all startup popups, if there any. Also the display of a clock and or date is started.

The second function `connect()` is called than. As the name indicates, this function tries to connect over a `websocket` to the **amxpanel** daemon. As soon as a successful connection was made, a _registration ID_ is generated (function `getRegistrationID()`). This is a randomly created ID consisting of numbers and letters. This ID is sent to the **amxpanel** daemon. If access was granted, the **amxpanel** daemon answers accordingly. At this moment all the buttons and elements are working.