# D1 data-bindings syntax proposals

[[https://github.com/jfellus/d1-api-draft/blob/master/d1.png]]


## The 10 commitments

1. WebApps shouldn't care of whether the data pass through a WebSocket, an RTC connection, a subcription or a request... this must be handled automatically !
2. Controller code on the server-side must be kept minimal (error prone) and generic (evolutivity). Effort must only be put on Model (via the ORM part) and View (Webcomponents on the client side)
3. Data from the server must be directly bindable to Polymer properties or textnodes.
4. Enforce use of declarative syntax, even for creating graph, chart and interactive components. D3 is just a functional beauty, but reading its imperative code is a real nightmare !
5. Data channels must be type-agnostic whenever possible (we must consider very generic types, such as "image", "user", "video", "n-dimensional vector stream (_e.g._ neurons)", etc... rather than specific and duplicated accessors for every stuff.



## Primitive data-bindings

#### Downstream data-binding

Remote data can be bound downstream using the following syntax
````html
<div>(((service.data)))</div>
````
Whenever the data item _data_ provided by service _service_ changes, the content of the div is automatically updated.
 
> The underlying mechanism uses DiyaNode subscriptions, with a watcher on server side, which is notified when the data item changes.


#### Two-way binding helper element 

The `<d1-data>` custom HTML element is provided to allow binding between server-side data and Polymer properties
````html
<d1-data value={{polymerProperty}}>(((service.data)))</d1-data>
````
Whenever the value of _polymerProperty_ changes (_e.g._ by propagation of the Polymer data-binding from elsewhere in the webcomponent), the server-side value of _service.data_ is immediately updated, and vice-versa.

> The underlying mechanism combines a subscription that is notified when the server-side value changes, and a setter method to send the client-side value to the server

#### Remote Procedure Call (RPC)

Parameter-less events from interaction HTML elements (buttons, inputs, links,...) can be bound upstream to a remote method of some DiyaNode service

````html
<button onclick=(((service.func)))></button>
````

> The underlying mechanism simply uses a DiyaNode request to _service.func_

#### MediaStreams bindings

Media streams are handled using the same syntax as primitive bindings. 

````html
<video src=(((service.channel))></video>
<img src=(((service.image)))></img>
<camera-capture src="someDeviceSpec">(((service.channel)))</camera-capture>
````

> It is the responsibility of the backend, while negociating with the SDK, to initiate a RTC connection, or to simply exploit the WebSocket, or to propose other fallback protocols (rtp, srtp, http,...). This *must* be abstracted to the app's code


#### What about Datachannels ?

> This above recommandation also apply to RTC Datachannels. They are indeed required only when real-time operation and continuous data streaming is involved. This *must* be unknown from the app's perspective, and must be decided (or just proposed) by the server, when negociating with the SDK.



## Data-driven complex elements

### D1 Charts

````html
<d1-plot-chart x-axis="someProps" y-axis="someProps">
    <d1-line data=(((service.object)))></d1-line>
    <d1-bar data=(((service2.object)))></d1-bar>
    <d1-area data=(((service2.object2)))></d1-area>
</d1-plot-chart>

<d1-pie-chart data=(((service.object)))>
</d1-pie-chart>
````

These custom elements define a declarative front-end to D3 charts functionalities. Data is provided by the server from a subcription (either simply through the WebSocket or via a RTC channel)
This allow a purely-declarative description of charts and their connection with data. This is a major difference with D3, where binding and SVG elements are created by hand using imperative javascript code (poor readability).

````html
<d1-graph data=(((service.object)))>
</d1-graph>
````
This element displays a graph, whose node and link sets are obtained from the server's _service.object_ variable. 