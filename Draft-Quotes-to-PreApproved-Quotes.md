# Draft Quotes to PreApproved Quotes WorkFLOW
## Overview

This n8n workflow automates the act of moving boards from Quotes Draft to Quote PreApproved. Checking some specific columns to validate the informations each one contain.

## Workflow Architecture


## Node Descriptions

### 1. **Edit Fields**
- **Type**: Set Node
- **Purpose**: Maps Monday.com column IDs to standardized field names
- **Mappings**:
  - `draft_to_preapproved_id`: The pulseId
  - `variable_preapproved_board`: PreApproved board, which is the one we are aiming for
  - `preapproved_group_id`: The group board we are aiming for


### 2. **Variables Validator**
- **Type**: Python Code Node
- **Purpose**: Extract each Column Value according to the 'query_items_result' and verify its value or text
- **Logic**:
  - get_value (function) : Extract the value or text field of each column from the previous query
  - is_invalid (function): Validate each field is different to null, jsnull, None. Additionally, it try to load the json.
- **Output**: Json with a success variable (boolean), In case of success being false, returns the missing fields.

 - **Code**:

 ```python
    import json

    # Get the data from the previous node (GraphQL query result)
    data = _('get_query_items').first().json
    input_data = _input.first().json

    # Extract the first item and its columns
    item = data["data"]["items"][0]
    columns = {c["id"]: c for c in item["column_values"]}

    def get_value(col_id):
        """
        Extracts the value or text for a given column ID.
        Handles different column types (NumbersValue, StatusValue, etc.).
        """
        col = columns.get(col_id)
        if not col:
            return None
        t = col.get("__typename")
        if t == "NumbersValue":
            return col.get("text")
        if t == "StatusValue":
            return col.get("value")
        v = col.get("value")
        if v is None:
            return col.get("text")
        return v

    # Map required fields to their extracted values
    fields = {
        "Person": get_value("person"),
        "Type": get_value("status_1"),
        "Customer": get_value("connect_boards"),
        "Quote Billing Method": get_value("status_19"),
        "Opportunity": get_value("board_relation"),
        "Assessment": get_value("label9"),
        #"Family": get_value("check"),
        #"Technical Support": get_value("check4"),
        #"Tier 1 Involvement": get_value("check1"),
        "Received Date": get_value("date1"),
        "Delivery Target Date": get_value("date32"),
        "Type of Device": get_value("label0"),
        "Gap Analysis": get_value("gap_analysis"),
        "Technical Validation": get_value("text"),
        "Number of Devices": get_value("numbers9"),
        "Number of Countries": get_value("numbers5"),
        "Number of Regions": get_value("numbers57"),
        "Scope of Work": get_value("long_text2"),
        "Customer Request": get_value("customer_request6")
    }

    def is_invalid(v):
        """
        Checks if a value is invalid (None, empty, or a string representing null).
        Handles nested structures and tries to parse JSON strings.
        """
        if v is None:
            return True

        if isinstance(v, str):
            if v.strip() == "":
                return True
            if v.strip().lower() in ("null", "none", "jsonnull"):
                return True
            try:
                parsed = json.loads(v)
                return is_invalid(parsed)
            except:
                return False

        if isinstance(v, dict):
            # Check for specific keys that indicate valid data
            if "index" in v:
                return False
            if "date" in v:
                return not v.get("date")
            if "personsAndTeams" in v:
                return not v.get("personsAndTeams")
            if "text" in v:
                return v.get("text") in ("", None)
            return True

        if isinstance(v, list):
            if len(v) == 0:
                return True
            return all(is_invalid(i) for i in v)

        return False

    # MAIN VALIDATION
    # Iterate over all fields and check if any are invalid
    for k, v in fields.items():
        if is_invalid(v):
            return [{
                "json": {
                    "success": False,
                    "error": f"The field '{k}' is missing.",
                    "value": str(v)
                }
            }]

    # If all fields are valid, return success
    return [{
        "json": {
            "success": True,
            "message": "All required fields are filled."
        }
    }]
```

### 2. **Put "Null" in Approved Sent**
- **Type**: Python Code Node
- **Purpose**: Given an error, change Request column value to 'Null' value

### 3. **Move to Pre Approved**
- **Type**: Python Code Node
- **Purpose**: Create an HTTP Request to move all the board information to the PreApproved board
- **Logic**:
  - Create a mutator to send the board information with a standard monday function. The mutator receives all the 'Edit Fields' values.
