# Schema

Schema design in etcd kv model.

```
/schema/broadside_sip/v1/id = 1
/schema/broadside_sip/v1/name = "sip" 
/schema/broadside_sip/v1/description = "Schema for Broadside SMTP input config"

/schema/broadside_sip/v1/tags = [
  {
    "key": "owner", 
    "value": "rohit"
  },
  {  
    "key": "app",
    "value": "broadside"
  }
]

/schema/broadside_sip/v1/fields/smtp_host
{
  "name": "smtp_host",
  "type": "string",
  "description": "SMTP server hostname"
}

/schema/broadside_sip/v1/fields/smtp_port  
{
  "name": "smtp_port",
  "type": "int",
  "description": "SMTP server port"
}

/schema/broadside_sip/v1/created_by = "Rohit S"
/schema/broadside_sip/v1/updated_by = "Rohit S" 

/schema/broadside_sip/v1/created_at = "2020-01-01T00:00:00Z"
/schema/broadside_sip/v1/updated_at = "2020-02-01T11:11:11Z"
```

Audit data can be moved to individual field updates, if required.

# Config

There will be multiple configs for a schema. Something like following:

```
/config/broadside_sip/v1/singapore
/config/broadside_sip/v1/india
```

with values:

```
/config/broadside_sip/v1/singapore/smtp_host/value = "smtp.sgp.bsmail.com"
/config/broadside_sip/v1/singapore/smtp_port/value = 587

/config/broadside_sip/v1/india/smtp_host/value = "smtp.ind.bsmail.com"  
/config/broadside_sip/v1/india/smtp_port/value = 465
```

If required, we can have metadata (name, description, tags, etc.) for config instances as well. 