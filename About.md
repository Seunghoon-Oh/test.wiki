# ``<Chatting Application>``

# Service overview
A chat application that sends and receives messages between A Client and B Client.



![Chatting Application](http://postfiles16.naver.net/MjAxNzA2MjhfMTc4/MDAxNDk4NjMwODY5MDY2.eSSK8vNm9ypMxMnllQAjkt3zmC77I2uG2rlVlSZWc_og.z8iwC9CaX36nPP7CrCrH430pAwHGRtPirSBnM-RxykYg.JPEG.jjiinn45/app.JPG?type=w3, "Chatting Application")



# Development scope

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
