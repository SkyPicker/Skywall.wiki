Features in **bold** are done.

## Core package

### Client part

* **Commandline setup tool**:
  * **Configure connection**
  * **Configure initial label**
  * Configure authentication key
* Core client daemon:
  * **Prepare a separate python virtualenv for the daemon**
  * **Isolate actions that need to be run under the root from actions that better be run under a separate skywall user**
  * Init.d scripts (or perhaps systemd?) to startup the daemon automatically and respawn it in case it fails
  * Logging
* **Connection to skywall server**:
  * **Connect over https websocket (or maybe just over vanilla ssl/tls socket)**
  * Use configured authentication key
  * **Request client ID from server when connecting for the first time**
  * **Keep the connection to server and reconnect if it breaks**
  * **Periodically collect and send information to server**
  * **Accept and execute commands from server**
* **Core periodically sent information:**
  * ***hostname*: `hostname`**
  * ***uptime*: `uptime -p`**
  * ***interfaces*: `ifconfig -a` or `ip link show`**
  * ***pimaryIp*: ip of primary interface (`route | grep default` to find the primary iface)**
  * ***otherIps*: ips on other online interfaces**
* **Core commands:**
  * ***ping*: Check the client is connected**
  * *update*: Update skywall client installation to make sure skywall client and skywall server use the same skywall version. Updating skywall client installation remotely will be quite tricky. We need to be able to somehow gracefully handle any potential problems that may arise during the remote update and report them to admin.
  * *install* modules: Install new skywall modules (python packages) to the client

### Server part

* **Commandline setup tool**:
  * **Configure server host and port**
  * **Configure DB connection**
* Core server daemon:
  * **Prepare a separate python virtualenv for the daemon**
  * Init.d scripts (or perhaps systemd?) to startup the daemon automatically and respawn it in case it fails
  * Logging
  * **Accept client connections**
  * **Issue client IDs for clients connecting for the first time**
  * **Keep a list of connected clients** (with history perhaps)
  * **Accept and save information periodically sent from clients**
  * **Send commands to clients**
  * **Periodically send pings to all clients to check they are still connected**
* **Backend for react frontend**:
  * **Serve API**
  * **Serve assets for the frontend**
  * Access control API: login, logout
  * Authentication key API: list, issue, revoke
  * **Client API: list, change label, show most recent reports** and show reports history
* Tool to update skywall installation to a new version on both the server and remotely on all clients:
  * Also on clients that are offline right now
  * Also on clients that will register in the future

### Server frontend

* Access control
* **Dashboard / menu**
* List of authentication keys:
  * Show list of valid authentication keys
  * Issue a new authentication key (valid for all clients)
  * Revoke an existing authentication key
* **List of clients**:
  * **Show list of clients: label, ip, connected**
  * **Change client label**
  * **Show information sent by clients** (perhaps with history)

### Framework for modules

* **Mechanism to load modules:**
  * **Defined in a local directory cloned from the repository**
  * **Defined in a python package installed with pip**
* Tool to install/remove a module on both the server and remotely on all clients:
  * Also on clients that are offline right now
  * Also on clients that will register in the future
* **Framework to add new commandline commands**
* **Framework to add new commands for clients**
* **Framework to add new information to periodically sent from clients**
* **Framework to extend client part commandline setup tool**
* **Framework to extend DB**
* **Framework to extend server backend API**
* **Framework to emit signals for other modules to listen to**
* **Framework to extend frontend:**
  * **add new screens**
  * **extend dashboard / menu**
  * **extend existing screens: add columns to tables, add actions**
  * **custom rendering of information periodically sent from clients**
  * **extend reducers**

## Groups

Implemented within the core package.

### Client part

* Extend commandline setup tool to configure initial group

### Server part

* **Extend backend for react frontend:**
  * **Group API: list, create, rename, remove, assign to client**

### Server frontend

* **Extend list of clients:**
  * **Add group label to the list of clients**
  * **Change client group** (allow to create a new client group)
* **List of groups:**
  * **Show list of groups: label**
  * **Show clients in a group**
  * **Show clients with no group (i.e. the default group)**
  * **Create a new group**
  * **Delete a group (and unassign it from all clients in the group)**
  * **Change group label**

## Iptables module

Depends on Groups module.

### Client part

* **Additional commands:**
  * **commands to update iptables**
* **Keep iptables fixed (by polling** or by some kind of force**)**

### Server part

* **Extend backend for react frontend:**
  * Services API: list, edit, add, remove
  * **Iptables API: edit group ruleset**
  * API to get interfaces reported by clients in a group
* **Send commands to clients to update their iptables:**
  * **On daemon start**
  * **On group reassignment**
  * **On group ruleset change**
  * **On new client registration**

### Server frontend

* List of defined services:
  * Show list of defined services: label, port
  * Add, remove, edit service
  * Hardcoded default list of services
* **Extend list of groups:**
  * **Add link to edit group iptables ruleset**
* **Edit iptables ruleset for group:**
  * **Checkbox to totally disable forcing iptables rules for the group**
  * **Inbound + Outbound rules**
  * **Add, remove, reorder rules**
  * **Interface: any** + real interfaces reported by clients in the group
  * **Source: any** + group + **manual IP range**
  * **Service: any** + from list of defined services + **explicit port**
  * **Action: ACCEPT / DROP**
  * ~~Conn State: not implementing for now~~
  * ~~Log: not implementing for now~~

[[images/ruleset_screen.png]]

## Additional modules

* Predefined rules module: TBD
* Dynamic rules module: TBD
 


