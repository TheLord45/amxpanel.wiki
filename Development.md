If you're interested in helping to develop this application, you should study the following points.

# The daemon `amxpanel`

As you may alredy have noticed, the daemon is written in C++. It consists of several classes. Most of them are only needed to interpret the original XML files. The result is always a Javascript file containing the contents of the XML files as a JSON structure. To make life easier, the JSON contains sometimes some extra informations (like the dimensions of an image, for example).

## Communication with an AMX controller

The communication with an AMX controller starts at the moment, a browser connects and access was granted.

The class `AMXNet` handles the communication. I will not explain the details of the communication protocol, because you will find it in the source and there is the patent drawings in the internet. Just ask Google for it.

The class `AMXNet` starts a thread (method `run()`) with the help of the `asio` library. This library is also used for all network connections. But the thread will be started after a browser has successfully connected over `websocket`. Because of that, more than one browser can connect at the same time and each of them will act as a panel of its own. The number of maximal parallel panels depends on the number of channels defined in the configuration file.

After the network connection to the controller is established, the controller immediatley sends the type and system informations. There are coming several messages without waiting for an answer. Therefore the _panel_ can start to transmit the type and version informations. Then the controller asks for the capabilities of the panel and the daemon answers. Currently the answer is exactly the same as a _MVP-5200i_ panel would answer.

After the authentication of both devices, the _panel_ is waiting for an event coming from a browser, or a message from the controller. Even if there is no event on the panel and no messages to send, the controller sends a `ping` every view seconds. Then the daemon answers with a `pong`.

### Message from the controller

If the controller sends a messages, it is received by the thread in class `AMXNet`. The method `AMXNet::start_read()` is called. This method reads one whole message. It calls the method `AMXNet::handle_read()` to parse the message. There is a field called `MC` in the structure. This field contains a number representing the type of message. Because of this type the method knows how to interpret the message. When everything was parsed, the method `sendCommand()` is called. This is a callback to the method `TouchPanel::setCommand()`. This method creates a message the _panel_ itself understands and sends it to it over the `websocket`. To do this, it calls the method `WebSocket::send()`.

### Event from the panel

The class `WebSocket` handles the communication with the browser. At the start of the daemon a thread is created. This thread starts a `websocket` listening for a browser. At the moment a browser connects, the browser must send a request for registration. Currently there is a unique ID part of this request. If this ID is found in a table (the path to this table could be defined in the configuration file), access is granted. The problem with this method is, that modern browsers don't allow to permanently store an ID. Therefore the browser would generate a new ID every time the panel application is started. Because of that it is possible to define some IP ranges. If the device with the browser connects and the ID is not found in the table (the table is deprecated and will be removed!) The method `Config::isAllowedNet()` checks whether the IP is in an allowed range or not.

The class `WebSocket` calls the callback function `TouchPanel::webMsg()` for everything it receives. This method handles all the requests from the browser. Depending on the type of event, a particular message is created and send to the controller. It do this by calling the method `AMXNet::sendCommand()`. This messages forms a valid message for the controller and sends it to it.

