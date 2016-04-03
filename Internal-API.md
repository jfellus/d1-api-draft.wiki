# Internal API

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


````

````js
d1.bindText(element, selector, serviceFunc, opts) // Bind a server-side data item to the text content of the given element (innerText)

d1.bindHTML(element, selector, serviceFunc, opts) // Bind a server-side data item to the HTML content of the given element (innerHTML)

d1.bindAttr(element, attr, selector, serviceFunc, opts) // Bind a server-side data item to the given attribute of the given element (setAttribute)
````

