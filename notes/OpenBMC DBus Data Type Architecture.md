# OpenBMC D-Bus Data Types



# Level 1 - ObjectMapper Layer

```text
+--------------------------------------+
| ObjectMapper                         |
+--------------------------------------+

getSubTreePaths()
        │
        ▼

vector<string>

        │
        ▼

/xyz/openbmc_project/example/power_device/0
/xyz/openbmc_project/example/power_device/1
/xyz/openbmc_project/example/power_device/2
```

---

```text
+--------------------------------------+
| ObjectMapper                         |
+--------------------------------------+

getSubTree()
        │
        ▼

MapperGetSubTreeResponse

        │
        ▼

Path
  │
  ▼

Service
  │
  ▼

Interfaces
```

Actual structure:

```text
/xyz/openbmc_project/example/power_device/0
    │
    ▼
xyz.openbmc_project.Example.PowerMonitor
    │
    ▼
com.example.PowerDevice.Information
com.example.PowerDevice.Control
```

---

```text
+--------------------------------------+
| ObjectMapper                         |
+--------------------------------------+

getDbusObject()
        │
        ▼

MapperGetObject

        │
        ▼

Service
    │
    ▼

Interfaces
```

---

# Level 2 - DBus Property Layer

## DBus Property

```text
+--------------------------------------+
| DBus                                 |
+--------------------------------------+

getProperty<T>()

IN
----------------------------------------
service
path
interface
property

OUT
----------------------------------------
T
```

---

Example:

```text
getProperty<bool>()

        │
        ▼

bool

        │
        ▼

true
```

---

```text
getProperty<double>()

        │
        ▼

double

        │
        ▼

4860.5
```

---

```text
getProperty<uint32_t>()

        │
        ▼

uint32_t

        │
        ▼

12000
```


## DBus Property Collection

```text
+--------------------------------------+
| DBus                                 |
+--------------------------------------+

getAllProperties()

        │
        ▼

DBusPropertiesMap
```

---

Actual type:

```text
vector<
  pair<
    string,
    DbusVariantType
  >
>
```

---

Examples of information:

```text
manufacturer
      │
      ▼
   string

model
      │
      ▼
   string

power
      │
      ▼
   uint16_t

powerState
      │
      ▼
   bool
```

- DbusVariantType

```text
+--------------------------------------+
| DbusVariantType                      |
+--------------------------------------+

string

bool

uint8_t

uint16_t

uint32_t

double

vector<string>

object_path
```

---

Example:

```text
manufacturer

      │
      ▼

DbusVariantType

      │
      ▼

string

      │
      ▼

"Example Vendor"
```

---

```text
power

      │
      ▼

DbusVariantType

      │
      ▼

uint16_t

      │
      ▼

5500
```

---

```text
powerState

      │
      ▼

DbusVariantType

      │
      ▼

bool

      │
      ▼

true
```

---


# Level 3 - JSON Layer

```text
+--------------------------------------+
| nlohmann::json                       |
+--------------------------------------+
```

Support:

```text
String
Number
Boolean
Array
Object
```

---

String

```text
std::string

        │
        ▼

JSON String
```

Results:

```json
{
  "Manufacturer":"Example Vendor"
}
```

---

Number

```text
uint16_t

        │
        ▼

JSON Number
```

Results:

```json
{
  "PowerCapacityWatts":5500
}
```

---

Boolean

```text
bool

        │
        ▼

JSON Boolean
```

Results:

```json
{
  "PowerState":true
}
```

---

Array

```text
vector<string>

        │
        ▼

JSON Array
```

Results:

```json
{
  "Members":[
    "ps1",
    "ps2"
  ]
}
```

---

Object

```text
json["Status"]["Health"]

        │
        ▼

JSON Object
```

Results:

```json
{
  "Status":{
    "Health":"OK"
  }
}
```

---

# Flow

```text
ObjectMapper
│
├── getSubTreePaths()
│       │
│       ▼
│   vector<string>
│
├── getSubTree()
│       │
│       ▼
│   Path
│     │
│     ▼
│   Service
│     │
│     ▼
│   Interfaces
│
└── getDbusObject()
        │
        ▼
     Service
        │
        ▼
     Interfaces


DBus
│
├── getProperty<T>()
│       │
│       ▼
│       T
│
└── getAllProperties()
        │
        ▼
    DBusPropertiesMap
        │
        ▼
    DbusVariantType

JSON

```
