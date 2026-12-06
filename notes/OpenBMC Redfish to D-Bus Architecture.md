# OpenBMC Redfish to D-Bus Architecture
## (Authentication / Authorization / Event Router / ObjectMapper / DBus)

text
┌───────────────────────────────────────────────────────────────┐
│ HTTP Client                                                   │
│---------------------------------------------------------------│
│ Browser                                                       │
│ Redfish Client                                                │
│ WebUI(Vue)                                                    │
└───────────────────────────────────────────────────────────────┘
                               │
                               │ HTTPS
                               ▼

┌───────────────────────────────────────────────────────────────┐
│ bmcweb                                                        │
└───────────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────────┐
│ HTTP Server                                                   │
│---------------------------------------------------------------│
│ Boost.Beast                                                   │
│ Crow                                                          │
└───────────────────────────────────────────────────────────────┘
                               │
                               ▼

┌───────────────────────────────────────────────────────────────┐
│ Authentication Layer                                          │
│---------------------------------------------------------------│
│ Basic Authentication                                          │
│ Session Authentication                                        │
│ Cookie                                                        │
│ LDAP                                                          │
│ XToken                                                        │
└───────────────────────────────────────────────────────────────┘
                               │
                               ▼

┌───────────────────────────────────────────────────────────────┐
│ Authorization Layer   BMCWEB_ROUTE()                          │
│---------------------------------------------------------------│
│ Redfish Privilege Check                                       │
│ Role Mapping                                                  │
│ User Permission Validation                                    │
│ ConfigureComponents                                           │
│ Login                                                         │
│ ConfigureManager                                              │
│ ConfigureUsers                                                │
└───────────────────────────────────────────────────────────────┘
                               │
                               ▼


                              

---

# Flow

text
GET /redfish/v1/Chassis/example_chassis

    │
    ▼

Authentication

    │
    ▼

Authorization

    │
    ▼

Route

    │
    ▼

handleChassisGet()

    │
    ▼

ObjectMapper
(getSubTree/getDbusObject)

    │
    ▼

Property Layer
(getProperty/getAllProperties)

    │
    ▼

Type Conversion

    │
    ▼

nlohmann::json

    │
    ▼

HTTP Response
