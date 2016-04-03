# Internal API

## Client side

#### Connection to server

````js
d1.connect(url) // Connects to some server node
d1.on("open", f) // Called when connection succeeded
d1.on("close", f) // Called when the connection is closed (by client or server)
d1.on("peer-connected", f) // Called when a server node joins the P2P network
d1.on("peer-disconnected", f) // Called when a server node leaves the P2P network

d1.auth(user, passwd) // Authenticate the user to the server node
d1.on("authenticated") // Called when authentication succeeded
d1.on("denied") // Called when authentication failed

d1.on("error", f) // Called when some error happened in the framework

d1.select(selector) // Select a subset of the server nodes for all subsequent requests (return the (current or previous ??) selector)

````

#### Data-bindings

````js
d1.bindText(element, serviceFunc, opts) // Bind a server-side data item to the text content of the given element (innerText)
d1.bindHTML(element, serviceFunc, opts) // Bind a server-side data item to the HTML content of the given element (innerHTML)
d1.bindAttr(element, attr, serviceFunc, opts) // Bind a server-side data item to the given attribute of the given element (setAttribute)
````

#### Model operation (controller calls)

````js
d1.watch(serviceFunc, cbData, cbError) // cbData gets notified when the service-side data item changes
d1.set(serviceFunc, val) // Sets the value of the given server-side data item with value val (return a Promise)
d1.get(serviceFunc) // Gets the value of the given server-side data item (return a Promise with the value)
d1.add(serviceFunc, val) // Add a data item to the given service's model with value val (return a Promise)
d1.remove(serviceFunc, where) // Remove the given data item from the given service's model
````
