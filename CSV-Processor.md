# CSV [csv]
This processor allows you to extract fields from a string that is in a CSV format.  The CSV can have any separator and works only if the columns are in the same order.  This processor also allows you to convert the fields after they are extracted to different formats. 
* field
* targetField (optional)
* separator (optional)
* quoteChar (optional)
* columns [array] (optional)
* autoGenerateColumnNames [boolean - default = true]
* skipEmptyColumns [boolean - default = false]
* convert [this is a json object with key:values where the key is the field and the value is the type as specified in the Convert processor] (optional) EG

### Example
```hocon
{
  "steps": [
    {
      "csv": {
        "config": {
          "field": "message",
          "separator": ",",
          "columns": [
            "id",
            "account_id",
            "current_account_id",
            "username",
            "full_name",
            "password",
            "created",
            "is_admin",
            "kibana_theme",
            "last_activity_date",
            "salesforce_contact_id",
            "hide_kibana_tool_tip",
            "login_account_by_system_mode"
          ]
        }
      }
    }
  ]
}
```