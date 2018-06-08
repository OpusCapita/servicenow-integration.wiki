# ServiceNow Integration API documentation version 1.0.0

---

## /api/health-checks

### /api/health-checks

#### **GET**:

### Response code: 200

#### application/json (application/json) 

##### List of *servicenow-response*:

| Name | Type | Description | Required | Pattern |
|:-----|:----:|:------------|:--------:|--------:|
| sys_id |  string |  | true |  |
| table |  string |  | true |  |
| display_name |  string |  | true |  |
| display_value |  string | EVN-numer of the created event-ticket | true |  |
| status |  string |  | true |  |
| incident |  string | OCIN-number of the created incident-ticket | true |  |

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

