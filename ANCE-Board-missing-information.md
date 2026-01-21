# ANCE Board Missing Information Reminder

## Overview

This n8n workflow automates the monitoring of the ANCE board for missing information, specifically checking for void lab references and empty required fields. It identifies items with missing data and prepares reminders for assigned personnel to fill in the necessary information.

## Workflow Architecture

The workflow processes board data through Python nodes to identify incomplete items and extract relevant details.

### Flow Type
- **Query and Check**: Retrieves board data and checks for missing fields.
- **Reminder**: Prepares or sends reminders for incomplete items.

## Node Descriptions

### 1. **Lab Reference is void value**
- **Type**: Python Code Node
- **Purpose**: Checks if the lab reference field is empty for each item in the board.
- **Logic**:
  - Retrieves board items from the data.
  - For each item, checks if the 'lab_reference__1' column is empty or has no text.
  - If empty, adds the item to the result with details.
- **Output**: Array of JSON objects for items with empty lab references.
- **Code**:

```python
# Import necessary module for JSON parsing
import json

# Get the first board data entry
data = _('board data').first().json

# Extract items from the board data
items = data["data"]["boards"][0]["items_page"]["items"]

# Initialize result list
result = []

# Loop through each item
for item in items:
    # Create a dictionary of columns by ID
    columns = {c["id"]: c for c in item["column_values"]}

    # Helper function to get value from column
    def get_value(col_id):
        col = columns.get(col_id)
        if not col:
            return None
        if col.get("__typename") == "NumbersValue":
            return col.get("text")
        if col.get("__typename") == "StatusValue":
            return col.get("text")
        v = col.get("value")
        if v is None:
            return col.get("text")
        return v

    # Check if lab_reference__1 is empty
    lab_ref_col = columns.get("lab_reference__1")
    lab_reference_empty = not lab_ref_col or not lab_ref_col.get("text", "").strip()

    # If lab reference is empty, add to result
    if lab_reference_empty == True:
      result.append({
          "json": {
              "id": item["id"],
              "name": item["name"],
              "lab_reference_empty": lab_reference_empty
          }
      })

# Return the result list
return result
```

### 2. **Extract empty references item id**
- **Type**: Python Code Node
- **Purpose**: Extracts item IDs where required fields are empty, based on edit fields mapping.
- **Logic**:
  - Retrieves board data and edit fields mapping.
  - For each item, checks if the person column has text, then verifies if mapped fields have content.
  - If total length of field texts is zero, marks as empty and adds to result.
- **Output**: Array of objects with item ID and status for empty items.
- **Code**:

```python
# Import necessary module for JSON parsing
import json

# Get the first board data entry
data = _('board data').first().json

# Get the edit fields mapping
fields = _('Edit Fields').first().json

# Extract items from the board data
items = data['data']['boards'][0]['items_page']['items']

# Initialize result list
result = []

# Loop through each item
for item in items:
    # Initialize total length counter
    total_length = 0
    # Find the person column
    person_col = next((c for c in item['column_values'] if c['id'] == "person"), None)
    # If person column exists and has text
    if person_col and person_col['text']:
        # Loop through mapped field IDs
        for column_id in fields.values():
            # Find the column
            col = next((c for c in item['column_values'] if c['id'] == column_id), None)
            # If column exists and has text, add length
            if col and col['text']:
                total_length += len(col['text'])
        # Determine status based on total length
        status = "ok" if total_length > 0 else "empty"
        # If status is empty, add to result
        if status == "empty":
          result.append({
              "item_id": item['id'],
              "status": status,
          })

# Return the result list
return result
```