# External Interface Architecture

## Web UI request flow
Browser will send *GET/* to bmcweb, then bmcweb response:
```text
index.html
app.js
```
```text
Browser
|    GET /
bmcweb (webassets.hpp)
|    response index.html
Browser
|    Get app.js
bmcweb (webassets.hpp)
|    response app.js 
Browser

view (Overview.vue)
| 
modules (SystemStore.js)
| 
api.get(...)
```

## Redfish API Handler
Webui-vue call bmcweb's Redfish API through api.get(...)
```text
Route
|    
Handler
|    
Process
|    
Populate/Get/After
|    
D-Bus
| 
JSON
| 
HTTP Response
```
## OpenBMC REST Handler
The same as *Redfish API Handler*, the only different is *the format of API*
ex:
```csvpreview {header="true"}
Parameter, Redfish API, OpenBMC REST
URL,GET /redfish/v1/.../... , GET /xyz/openbmc_project/.../...
JSON,{"@data.id": "...","Manufacturer"...,{"data":{"Manufacturer"...}}
```

## WebSocket Event Handler
A module which handle the *run time event*
monitor the D-Bus /Event, and push the event to front-end, don't need to wait for api.get()

```text
webui-vue
|    
create WebSocket connection
|    
bmcweb WebSocket Event Handler
|    
Subscribe D-Bus PropertiesChanged signal
|    
D-Bus State changed
| 
bmcweb recive signal
| 
bmcweb send event to webui-vue throuth WebSocket
|
webui-vue refresh page
```

# end-to-end data
```mermaid
sequenceDiagram

participant Browser
participant Vue as webui-vue
participant BMCWEB as bmcweb
participant Mapper as ObjectMapper
participant DBus

Browser->>BMCWEB: GET /
BMCWEB-->>Browser: HTML + JS + CSS

Browser->>Vue: Load App

Vue->>BMCWEB: GET /redfish/v1/Systems/system

BMCWEB->>BMCWEB: Route Match\nBMCWEB_ROUTE()

BMCWEB->>Mapper: getSubTree()

Mapper-->>BMCWEB: service + path + interface

BMCWEB->>DBus: getAllProperties()

DBus-->>BMCWEB: DBusPropertiesMap

BMCWEB->>BMCWEB: parse variant\npopulate JSON

BMCWEB-->>Vue: Redfish JSON

Vue->>Vue: response.data\nStore Update

Vue->>Vue: Render

Vue-->>Browser: UI Display
```
