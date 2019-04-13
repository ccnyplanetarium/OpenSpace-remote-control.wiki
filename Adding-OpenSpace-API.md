A simple official tutorial can be found in the following link:\
http://wiki.openspaceproject.com/builder/socket-api

The example of this page can be found in:\
https://github.com/ccnyplanetarium/OpenSpace-remote-control/blob/master/example/OpenSpaceAPI.js


## Getting Start
In index.js, you can find the following two lines:

```sh
line 3:  var config = require('./config');
line 80: var openspace = require('./lib/openspace.js')({port: 4682,config:config});
```

Those two lines initialize the OpenSpace remote connection.
port is the ws port, default value is 4682.
config is the config.js file in the root directory.


## How to access OpenSpace API?
First, open the OpenSpace API documentation. Find the API that you want to use. Based on the API type, the following three method can be used:

### set
```sh
Scene.Mars.Scale.Scale
```
> This value is used as a scaling factor for the scene graph node that this transformation is attached to relative to its parent.

```sh
openspace.set('Scene.Mars.Scale.Scale',1.5)
```

### trigger
```sh
RenderEngine.TakeScreenshot
```
> If this property is triggered, a screenshot is taken and stored in the current working directory (which is the same directory where the OpenSpace.exe) is located in most cases. The images are prefixed with 'SGCT' and postfixed with the number of frames. This function will silently overwrite images that are already present in the folder.

```sh
openspace.trigger('RenderEngine.TakeScreenshot')
```

### luaScripting
```sh
goToGeo( number, number, number )
```
> Go to geographic coordinates latitude and longitude

```sh
var lat = 12
var lon = 34
var alti = 100*1000
openspace.lua('openspace.globebrowsing.goToGeo('+lat+', '+lon+', '+alti+')')
```