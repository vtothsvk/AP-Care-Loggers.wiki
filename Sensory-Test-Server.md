The Sensory Test is a local network HTTP Node-red backend server with a simple UI to evaluate AP-Nurse Care system sensor capabilities.

## Setup

1. [Node.js](https://nodejs.org/en/)

2. [install](https://nodered.org/docs/getting-started/local#next-steps)

3. [install node-red dashboard](https://flows.nodered.org/node/node-red-dashboard)

## Running the Sensory Test Server

1. run node-red using the `node-red` command

*in terminal:*
```
C:\Users\USERNAME> node-red
```

2. w8 while node-red starts

*in terminal:*
```
C:\Users\epic_>node-red
20 Nov 00:24:59 - [info]

Welcome to Node-RED
===================

20 Nov 00:24:59 - [info] Node-RED version: v1.2.5
20 Nov 00:24:59 - [info] Node.js  version: v12.16.3
20 Nov 00:24:59 - [info] Windows_NT 10.0.18363 x64 LE
20 Nov 00:25:00 - [info] Loading palette nodes
20 Nov 00:25:00 - [info] Dashboard version 2.22.1 started at /ui
20 Nov 00:25:00 - [warn] ------------------------------------------------------
20 Nov 00:25:00 - [warn] [ttb-node-red-counter/counter] Type already registered
20 Nov 00:25:00 - [warn] ------------------------------------------------------
20 Nov 00:25:00 - [info] Settings file  : \Users\epic_\.node-red\settings.js
20 Nov 00:25:00 - [info] Context store  : 'default' [module=memory]
20 Nov 00:25:00 - [info] User directory : \Users\epic_\.node-red
20 Nov 00:25:00 - [warn] Projects disabled : editorTheme.projects.enabled=false
20 Nov 00:25:00 - [info] Flows file     : \Users\epic_\.node-red\flows_LAPTOP-C47V6NM7.json
20 Nov 00:25:00 - [info] Server now running at http://127.0.0.1:1880/
20 Nov 00:25:00 - [warn]

---------------------------------------------------------------------
Your flow credentials file is encrypted using a system-generated key.

If the system-generated key is lost for any reason, your credentials
file will not be recoverable, you will have to delete it and re-enter
your credentials.

You should set your own key using the 'credentialSecret' option in
your settings file. Node-RED will then re-encrypt your credentials
file using your chosen key the next time you deploy a change.
---------------------------------------------------------------------

20 Nov 00:25:00 - [info] Starting flows
20 Nov 00:25:00 - [info] Started flows
```

3. Open node-red in any HTTP 1.1 compatible browser on **local_ip:1880** eg. 192.168.1.105:1880

4. Import the **node-red-server/careSensoryServer.json** flow

![Image of Menu](https://raw.githubusercontent.com/vtothsvk/espPost/main/images/menu.png)

![Image of Import](https://raw.githubusercontent.com/vtothsvk/espPost/main/images/import.png)

![Image of Click select file](https://raw.githubusercontent.com/vtothsvk/espPost/main/images/click_select.png)

![Image of Select file](https://i.ibb.co/hXbCCq5/flowjson.png)

![Image of Import flow](https://raw.githubusercontent.com/vtothsvk/espPost/main/images/import_file.png)

* U should see these nodes

![Image of flow](https://i.ibb.co/wJCCGJD/sensory-Flow.png)

5. Deploy

![Image of Deploy](https://raw.githubusercontent.com/vtothsvk/espPost/main/images/deploy.png)

6. Modify the server ip address in the following directive

```C++
/** Sensory test server URL
 * 
 *  @note update the server IP according to your sensory test server
 *        e.g.: server IP: 192.168.1.105 -> server URL: http://192.168.1.105:1880/careTest
 */
#define SENSORY_TEST_SERVER_URL   "http://192.168.1.105:1880/careTest"
```

7. Open the Node-Red dashboard on **local_ip:1880/ui**

![Image if UI](https://i.ibb.co/dPkVq38/UI.png)
