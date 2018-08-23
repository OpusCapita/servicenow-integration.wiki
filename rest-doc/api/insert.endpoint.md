# ServiceNow Integration API documentation version 1.0.0

---

## /api/insert

### /api/insert

#### **POST**:

#### servicenow-post (application/json) 

```
{
  "shortdesc": "Kurz",
  "longdesc": "Lang",
  "prio": 2,
  "customer": "OpusCapita",
  "service": "iPost Sweden",
  "assignmentgroup": "plattform"
}
```

##### *servicenow-post*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| shortdesc |  string |  | true |  |
| longdesc |  string |  | true |  |
| prio |  number | priority of the created ticket | true |  |
| customer |  string |  | true |  |
| service |  string |  | true |  |
| assignmentgroup |  string | group that will be mapped to servicenow assignmentgroup | true |  |
| ciid |  string |  | false |  |

### Response code: 200

#### servicenow-response (application/json) 

```
{
  "sys_id": "1106d9120ff54b009368f88ce1050e8f",
  "table": "u_event",
  "display_name": "number",
  "display_value": "EVM1326167",
  "status": "inserted",
  "incident": "OCIN0123456"
}
```

##### *servicenow-response*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| display_name |  string |  | true |  |
| display_value |  string | EVN-numer of the created event-ticket | true |  |
| incident |  string | OCIN-number of the created incident-ticket | true |  |
| status |  string |  | true |  |
| sys_id |  string |  | true |  |
| table |  string |  | true |  |

### Response code: 500

#### errormessage (application/json) 

```
{
  "error": "something went wrong :("
}
```

##### *errormessage*:
| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| error |  string |  | true |  |

---

