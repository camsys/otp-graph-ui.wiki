The subway patterns in New York are not static. Depending on the time of day, wether a service is local or express, whether scheduled maintenance is causing disruptions to normal service, or a plethora of other reasons, the specific stops that each route visits change.  

This can be confusing for both visitors and veteran users of the MTA.  To help alleviate the confusion, we can show users a simple map of which patterns are being run at specific times.  The map would show which stops are visited by express vs. local service, which stops are run only at certain times of day, and which stops are currently closed or running shuttle service instead of regular service.


## Get Pattern

### Description
Pass a route id, direction,. Return a directed acyclical graph (DAG) representation of that route during that time. 

### Url
    GET otp/routers/{router}/patternGraph?routeId={agency}:{route}&directionId={direction}&date={date}&time={time}

### Request
Request may contain the following parameters, wrapped in a user object:

* **router** _str_ Which OTP graph is being queried? [REQUIRED]
* **agency**_str_ Agency ID. [REQUIRED]
* **route** _str_ Route ID. [REQUIRED] (Potential enhancement: pass in an array of routes to show trunks.)
* **direction** _boolean_  [REQUIRED] Which direction of the route do we want to show?
* **date** _str_ [OPTIONAL] YYYY-MM-DD If a date/time are passed, then only patterns with trips running on that date and time will be shown. If the date/time are not included, all patterns will be returned.
* **time** _str_ [OPTIONAL] HH:MMAM If a date is passed, a time is required.


### Response
The call will return a directed graph of all the patterns currently serving the route?

Each node in the graph represents each stop.

* **id** _string_ The stopId of the stop. The stopId will be the id of the station to which the stop belongs.
* **attributes** _hash_ A customizable hash with details about the stop, e.g., name, coordinates, description, routes that visit the stop, etc.
* **successors** _array_ The successors is a list of stops that a vehicle visiting this stop can potentially visit next as well as the route type that connects the two stops. E.g,`[{id: 1, route_type: 1}, {id: 2, route_type: 1}, {id: 2,route_type: 714}, . . . }`


```
{  
  "nodes":[
    {
      "id":"MTASBWY:127N",
      "attributes":
        {"name":"Times Sq - 42 St", routes: [{route: A, stop: A12}], isTerminal: false, shuttling: false, color: ['#00FF00'],
      "successors":
        [{id: "MTASBWY:126N", route_type: 1}, {id: "MTASBWY:126N", route_type: 714}],
    },
    {
      "id":"MTASBWY:126N",
      "attributes":
          {"name":"50 St", routes: [{route: A, stop: A13}], isTerminal: false, shuttling: false, color: ['#00FF00']
      "successors": 
        [{id: "MTASBWY:125N", route_type: 1}]
    }
  ]
}
```

### Attributes

The attributes object can be used to handle multiple use cases. Here is a sample of some attributes that can be returned.

* **name** _string_ The name of the stop.
* **routes** _decimals_ An array of routes that serve this station and the exact stop ids that those routes serve.  This is  expressed as an array of objects that are formatted as: {route: <route id>, stop: <stop id>}
* **isTerminal** _boolean_ true if this stop is a terminal for at least 1 trip.
* **shuttling** _string_ true if this stop is experiences subway replacement shuttles during the selected date/time.
* **color** _boolean_ is an array of colors that this stop should display.

