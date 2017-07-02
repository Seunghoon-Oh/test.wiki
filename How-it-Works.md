# Used  technology
* jquery
* Websocket(sockjs + stomp)
* Spring-boot
* kafka(Message Queue)
* Zookeeper


# Architecture 
* The following image shows what happens when you make a request to a service.


![Architecture ](http://postfiles2.naver.net/MjAxNzA2MzBfMjUx/MDAxNDk4ODAzNjQ3Nzky.wCsHuIqmNucj8HkFednyjYTXmvzQmFELjiNiocJywQcg.15ulcx8zNf_7HRXU9bYHAtOkqmj8mpUR8uBhq3YGs74g.PNG.jjiinn45/app2.PNG?type=w3 "Architecture ")

# work flow
* The STOMP message is used between the web browser and the server in this application.
* The server uses the kafka message queue.
1. When a user inputs a message through a web browser and transmits it, it is transmitted as a STOMP message to the servo.
2. When the server receives the STOMP message, it puts it in the kafka broker topic via the kafka producer.
3. kafka Consumer pulls a new message into the topic, and pulls it through websocket.
4. User b checks messages coming in via websocket.

# Message(STOMP)
* The service will accept messages containing a name in a STOMP message whose body is a JSON object. If the message given is "Hi~ Bread!!, How are u?", then the message might look something like this:

```json
{
  "user": "Seunghoon-Oh",
  "message": "Hi~ Bread!!, How are u?"
}
```
## Installation
### Install with Bower
```bash
bower install --save angular-bootstrap-simple-chat
```
### Add the dependencies to your index.html
```html
<!-- Dependencies -->
<link rel="stylesheet" href="bower_components/bootstrap/dist/css/bootstrap.min.css">
<script src="bower_components/angularjs/angular.js"></script>

<!-- Simple Chat -->
<link rel="stylesheet" href="bower_components/angular-bootstrap-simple-chat/src/css/style.css">
<script src="bower_components/angular-bootstrap-simple-chat/src/scripts/index.js"></script>

```

### Load the module in your app
```javascript
angular.module('app', ['irontec.simpleChat']);
```

## Using
```html
/** VIEW **/
<irontec-simple-chat
  messages="vm.messages"
  username="vm.username"
  input-placeholder-text="You can write here"
  submit-button-text="Send your message"
  title="Super Awesome Chat"
  theme="material"
  submit-function="vm.sendMessage"
  visible="vm.visible"
  expand-on-new="vm.expandOnNew">
</irontec-simple-chat>
```

```javascript
/** CONTROLLER **/
angular.module('app').controller('Shell', Shell);

function Shell() {

  var vm = this;

  vm.messages = [
    {
      'username': 'username1',
      'content': 'Hi!'
    },
    {
      'username': 'username2',
      'content': 'Hello!'
    },
    {
      'username': 'username2',
      'content': 'Hello!'
    },
    {
      'username': 'username2',
      'content': 'Hello!'
    },
    {
      'username': 'username2',
      'content': 'Hello!'
    },
    {
      'username': 'username2',
      'content': 'Hello!'
    }
  ];

  vm.username = 'username1';

  vm.sendMessage = function(message, username) {
    if(message && message !== '' && username) {
      vm.messages.push({
        'username': username,
        'content': message
      });
    }
  };
  vm.visible = true;
  vm.expandOnNew = true;
}
```

## Documentation
### Params
* messages: array of messages to show.
Message Format: {username: 'username', content: 'My message'}
* username: username of the user using the app
* input-placeholder-text: String, text in the input placeholder
* title: String, text in the chat top title
* theme: String, theme used for the chat
* submit-function: Function in the controller to be launched on the new message submit. It receives two params: *message & username*
* visible: Boolean, controls visibility on the page (required)

## Using themes
* First, add the themes stylesheet to your index.html

```html
<link rel="stylesheet" href="bower_components/angular-bootstrap-simple-chat/src/css/themes.css">
```
* Define the theme you will use with the theme property
* List of themes:
  * irontec
  * material
