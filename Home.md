# OpenSpace WebSocket Note

The [stable version](https://www.openspaceproject.com/beta-version-0130)  on the offical website use the websocket method in the following link:
http://wiki.openspaceproject.com/builder/socket-api

In a [recent change](https://github.com/OpenSpace/OpenSpace-WebGuiBackend/commit/ae08c72a79dea8bfac33f57e415b0a1d749206f6), they change the WebSocket connection method, which mean the method provided in the wiki page is no longer working.

The newest method can be found in one of the [frontend](https://github.com/OpenSpace/OpenSpace-WebGuiFrontend/blob/master/src/api/DataManager.js) file
