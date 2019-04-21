This tutorial will explain how to interact with OpenSpace with a button on a html page.

A detailed and simple tutorial of Socket.io can be found in [socket.io chat](https://socket.io/get-started/chat/).


## Getting Start
To test the tutorial 
```
cd example
node FrontEnd
```

## Explanation
In https://github.com/ccnyplanetarium/OpenSpace-remote-control/tree/master/example, there are two files related to this tutorial:

**FrontEnd.html** - The html page (front end) that creates button UI and handles button function for users.\
**FrontEnd.js** - The js server side (back end) that deals with the button function triggered by the users.

<br><br>

### FrontEnd.html
```html
  <button onclick="changePlanet('Moon')">Moon</button>
  <script src="/socket.io/socket.io.js"></script>
  <script>
    var socket = io();
    function changePlanet(msg) {
      socket.emit('set planet', msg);
    }
  </script>
```
From above code,\
The button will trigger a changePlanet(msg) function during a onclick event.\
Then, the function changePlanet(msg) will send a **'set planet'** event to the backend side, with a **'Moon'** variable/message(msg).\


### FrontEnd.js
```javascript
// io related events
io.on('connection', function(socket){

  // openspace set planet is the event called from FrontEnd.html
  socket.on('set planet', function(msg){
    console.log(msg)
    openspace.set('NavigationHandler.OrbitalNavigator.Anchor',msg)
    openspace.trigger('NavigationHandler.OrbitalNavigator.RetargetAnchor')
  });

});
```
You can see another **'set planet'** event in the backend side. This means when backend receives the event from the frontend, it will trigger the code inside its **'set planet'** function.

So when the frontend sends the **'set planet'** event to backend with a **'Moon'** variable/message (msg), the backend will trigger
```javascript
    openspace.set('NavigationHandler.OrbitalNavigator.Anchor','Moon')
    openspace.trigger('NavigationHandler.OrbitalNavigator.RetargetAnchor')
```
Which change current anchor planet to moon.