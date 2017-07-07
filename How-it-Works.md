# Used  technology
* jquery
* Websocket(sockjs + stomp)
* Spring-boot
* kafka(Message Queue)
* Zookeeper


# Architecture 
* The following image shows what happens when you make a request to a service.


![Architecture ](http://postfiles2.naver.net/MjAxNzA2MzBfMjUx/MDAxNDk4ODAzNjQ3Nzky.wCsHuIqmNucj8HkFednyjYTXmvzQmFELjiNiocJywQcg.15ulcx8zNf_7HRXU9bYHAtOkqmj8mpUR8uBhq3YGs74g.PNG.jjiinn45/app2.PNG?type=w3 "Architecture ")

# Work Flow
* The Websocket(STOMP message) is used between the web browser and the server in this application.
* The server uses the kafka message queue.
1. When user A input a message through a web browser and transmits it as a STOMP message to the server.
2. When the server receives the STOMP message, it puts it in the kafka broker topic via the kafka producer.
3. kafka Consumer pulls a new message into the topic, and send it through websocket.
4. User B receive messages coming via websocket.


# Message(STOMP)
* The service will accept messages containing a name in a STOMP message whose body is a JSON object. If the message given is "Hi~ Bread!!, How are u?", then the message might look something like this:

```json
{
    "user": "Seunghoon Oh",
    "message": "Hi~ Bread!!, How are u?"
}
```
# Source
### index.html
```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Chatting App</title>
    <link rel="stylesheet" href="css/normalize.min.css">
    <link rel='stylesheet prefetch' href='https://fonts.googleapis.com/css?family=Open+Sans'>
    <link rel='stylesheet prefetch' href='css/jquery.mCustomScrollbar.min.css'>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
<div class="chat">
    <div class="chat-title">
        <h1 id="full-name"></h1>
        <h2 id="nick-name"></h2>
        <figure class="avatar">
            <img id="user-img" src=""/></figure>
    </div>
    <div class="messages">
        <div class="messages-content"></div>
    </div>
    <div class="message-box">
        <textarea type="text" class="message-input" placeholder="Type message..."></textarea>
        <button type="submit" class="message-submit">Send</button>
        <button type="submit" class="message-file" onclick="getFile();">file</button>
    </div>
    <div style='height: 0px;width: 0px; overflow:hidden;'><input id="upfile" type="file" onchange="sub()"/></div>
</div>
<div class="bg"></div>
<script src='js/jquery.min.js'></script>
<script src='js/jquery.mCustomScrollbar.concat.min.js'></script>
<script src="js/index.js"></script>
<script src="/webjars/sockjs-client/sockjs.min.js"></script>
<script src="/webjars/stomp-websocket/stomp.min.js"></script>
</body>
</html>
```

