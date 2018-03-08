# MicroServer

MicroServer is a websocket file server developed for [Micro](https://github.com/npnicholson/Micro). With it, Micro can interact with a file server as if there was a file tree in the browser.

[View the message list.](https://github.com/knicholson32/MicroServer/wiki/Message-Interactions)

## Installation
This server requires [npm](https://www.npmjs.com/) (and by extension, [node.js](https://nodejs.org/en/)). Ensure these are installed:
```shell
npm -v
node -v
```
- Clone the repository
```shell
git clone https://github.com/knicholson32/MicroServer.git
```
- Move to inside the created folder
```shell
cd MicroServer
```
- Initialize packages
```shell
npm i
```

## Operation
```shell
node host.js -key [my_password_here]
```

## Logging
MicroServer keeps a log of events in real time, and saves the results to a file configurable in `config.js`. This is defaultly '.log'. All logs to `console.log` are routed to the MicroServer logger for recording. An example output of the logger is shown below:
```
==============================================
Sat Mar 03 2018 02:04:39 GMT-0500 (EST)
==============================================

02:04:39  Websocket active on port: 8081
02:04:39  Interface Hash: '42d14bdbb34346cf8d8004c218ec2c05'
02:04:39  Allowing a max of [2] clients.
02:04:39  Awaiting connections...
02:04:40  Opened Connection: [1] client slots available
02:04:41  -> {"key":"42d14bdbb34346cf8d8004c218ec2c05","request":["tree","./"],"callback":"JuOGQrJalj"}
02:04:41  <- [1] tree: '200 OK'
```
## Configuration
MicroServer uses a javascript `config.js` configuration file to modify settings. Note that all variables mentioned are a subset of the `system` variable. A list of settings is shown below:

| Variable    | Default      | Description                                                               |
| ------------|:------------:| -------------------------------------------------------------------------:|
| port        | 8081         | Port that the websocket will bind to.                                     |
| max_clients | 2            | Maximum number of clients the server will allow to be connected at a time.|
| key         | 'pa88w0r4'   | Default password key if a key is not supplied via `-key` on startup.      |
| directory   | './files'    | Local file directory that the server will host for clients.               |
| log         | './.log'     | Log file name / location that the server will post log updates to.        |
| ssl         | false        | Sets whether the system should init using SSL. Requires further config.   |
| cert        | './cert.pem' | Path to SSL cert.pem file. Used only if SSL is active.                    |
| key         | './key.pem'  | Path to SSL key.pem file. Used only if SSL is active.                     |
