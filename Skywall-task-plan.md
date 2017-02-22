# Core package

## Client part

* Commandline setup tool: configure initial label and authentication key
* Core client daemon:
  * Prepare a separate python virtualenv for the daemon
  * Isolate actions that need to be run under the root from actions that better be run under a separate skywall user
  * Init.d scripts (or perhaps systemd?) to startup the daemon automatically and respawn it in case it fails
  * Logging
* Connection to skywall server:
  * Connect over https websocket (or maybe just over vanilla ssl/tls socket)
  * Use configured authentication key
  * Request client ID from server when connecting for the first time
  * Keep the connection to server and reconnect if it breaks
  * Periodically collect and send information to server
  * Accept and execute commands from server
* Core periodically sent information:
  * 
  * 
  * 
  * 
  * 
  * 
  * 