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


## Server side

#### Model declaration

Purely declarative syntax 

````js
MyService.Model = {
     Table1: {
          col1: Sequelize.STRING
          ...
     },
     Table2: {
          id: { type: Sequelize.STRING, primaryKey:true}
     }
}

MyService.Controller = {
    Table1: {
        add:true,                  // Table1 items can be added, modified and observed by client bindings (but not removed)
        set:true,
        get:true,
        validator:'fValidateTable1'
    },
    Table2: { get:true }           // Table2 items can only be observed but not modified by client bindings
}

MyService.prototype.fValidateTable1 = function(obj) {
    return true;
}

MyService.prototype.onSomeRequest = function(req) { } // A request callable by clients

````

The *Model* associates an ORM model to the service _MyService_. The *Controller* setup automatic accessors that are directly callable from client-side *D1Binding*s. Thus, accessing and modifying server-side persistent data from client WebApp requires no imperative code on the server side. You can add validation functions and hooks upon modification, addition and removal to allow specific imperative checkup code to be called whenever needed.


#### Volatile data declaration

Besides ORM persisted server-side data, service can involve volatile data (_i.e._, variables) to manage lifecycle, live parameters, states, _etc_. To enable D1 bindings to thes data items, they must be registered as public variables using

````js
function MyService() {
     Service.call(this);


     //// VOLATILE VARIABLES DECLARATION ////
    
    this.register("myVar"); // Register a variable that can be accessed by the client using the path _myService.myVar and can be used by this service as `this.myVar`
    this.observe("myVar", this.onMyVarChange); // Register an observer to the given variable, that is notified when clients modify the value of _myVar_

     ////////////////

}
util.inherits(MyService, Service);


MyService.prototype.onMyVarChange = function(newVal, oldVal) {
  // DO STUFF
}

MyService.prototype.someOperation = function() {
    this.myVar = 13;  // Clients are automatically notified for changes, as long as _myVar_ is registered (using javascript object.observe facilities, or not ???)

    this.notify("myVar"); // Manually notify clients for a change in _myVar_ (useful for complex objects)

}

````
