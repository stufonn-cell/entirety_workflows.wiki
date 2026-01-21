# Approved to Draft Quote Reversion Workflow

## Overview

This n8n workflow automates the process of re-do quotes from the Approved status back to Draft. This reversion occurs due to errors or version changes, involving updating the item name with a new version and recreating the item with its subitems in the Draft board.

## Workflow Architecture

The workflow processes a single item from the Approved board, bumps its version in the name, copies all column values and subitem data, and prepares the data for recreation in the Draft board.

### Flow Type
- **Version Update**: Increments the version letter in the item name.
- **Data Copy**: Extracts and formats column values and subitems for the new item.
- **Item Recreation**: Creates the reverted item with updated version and copied data.

## Node Descriptions

### 1. **Assign new version**
- **Type**: Python Code Node
- **Purpose**: Updates the item name by incrementing the version letter (e.g., from -A_ to -B_).
- **Logic**:
  - Retrieves the item data.
  - Uses regex to find the version pattern and bumps the letter to the next in the alphabet.
  - Updates the item name with the new version.
- **Output**: JSON object with the updated item.
- **Code**:

```python
# Import necessary modules for regex and string operations
import re
import string

# Get the query result data
data = _('get_query_items').first().json

# Extract the first item
item = data["data"]["items"][0]

# Function to bump the version letter in the code
def bump_version(code: str) -> str:
    # Search for the pattern -[A-Z]_
    match = re.search(r"-([A-Z])_", code)
    if not match:
        return code

    # Get the current letter
    current = match.group(1)
    # Get the alphabet
    alphabet = string.ascii_uppercase

    # If already Z, return as is
    if current == "Z":
        return code

    # Get the next letter
    next_letter = alphabet[alphabet.index(current) + 1]

    # Replace in the code
    return re.sub(
        r"-[A-Z]_",
        f"-{next_letter}_",
        code,
        count=1
    )

# Get the original name
original_name = item.get("name", "")

# Update the name with bumped version
item["name"] = bump_version(original_name)

# Return the updated item
return [{
    "json": item
}]
```

### 2. **Assign items values**
- **Type**: Python Code Node
- **Purpose**: Copies column values from the original item and prepares data for the new item, including subitems.
- **Logic**:
  - Retrieves the item and its columns.
  - Defines a function to copy values based on column types.
  - Copies main column values and subitem data, formatting them as JSON strings.
  - Sets status to "In Progress" and date to current.
- **Output**: JSON object with board ID, item name, column values, and subitems data.
- **Code**:

```python
# Import necessary modules for JSON and datetime
import json
from datetime import datetime

# Get the item data
item = _('get_query_items').first().json["data"]["items"][0]

# Create a dictionary of columns by ID
columns = {c["id"]: c for c in item["column_values"]}

# Get current date in UTC
current_date = datetime.utcnow().strftime("%Y-%m-%d")

# Function to copy value based on column type
def copy_value(col_id, columns_dict, copy_by_text=False):
    # Get the column
    col = columns_dict.get(col_id)
    if not col:
        return None

    # Get type and raw value
    t = col.get("__typename")
    raw = col.get("value")

    # Handle StatusValue
    if t == "StatusValue":
        if raw:
            parsed = json.loads(raw)
            if copy_by_text:
                text = col.get("text")
                if text:
                    return {"label": text}
                return None
            return parsed
        return None

    # Handle CheckboxValue
    if t == "CheckboxValue":
        if raw:
            return json.loads(raw)
        return {"checked": False}

    # Handle NumbersValue
    if t == "NumbersValue":
        if raw:
            return float(json.loads(raw))
        return None

    # Handle TextValue
    if t == "TextValue":
        if raw:
            return json.loads(raw)
        return col.get("text")

    # Handle LongTextValue
    if t == "LongTextValue":
        if raw:
            return json.loads(raw)
        return None

    # Handle DateValue
    if t == "DateValue":
        if raw:
            return json.loads(raw)
        return None

    # Handle BoardRelationValue
    if t == "BoardRelationValue":
        linked = col.get("linked_items", [])
        if linked:
            return {
                "item_ids": [int(i["id"]) for i in linked]
            }
        return None

    # Default
    return None

# Define column values to copy
column_values = {
    "status_1": copy_value("status_1", columns),
    "connect_boards": copy_value("connect_boards", columns),
    "status_11": copy_value("status_11", columns),
    "board_relation": copy_value("board_relation", columns),
    "check": copy_value("check", columns),
    "boolean": copy_value("boolean", columns),
    "check1": copy_value("check1", columns),
    "status_199": copy_value("status_199", columns),
    "label0": copy_value("label0", columns),
    "customer_request4": copy_value("long_text5", columns),
    "long_text36": copy_value("long_text", columns),
    "gap_analysis": copy_value("gap_analysis", columns),
    "text": copy_value("text", columns),
    "numbers9": copy_value("numbers9", columns),
    "numbers5": copy_value("numbers5", columns),
    "numbers57": copy_value("numbers57", columns),
    "status": {"label": "In Progress"},
    "date1": {
        "date": current_date
    }
}

# Initialize subitems data list
subitems_data = []

# Loop through subitems
for subitem in item.get("subitems", []):
    # Create sub columns dict
    sub_columns = {c["id"]: c for c in subitem["column_values"]}
    
    # Define subitem values to copy
    subitem_values = {
        "numbers9": copy_value("numbers9", sub_columns),
        "status7": copy_value("status", sub_columns, copy_by_text=True),
        "connect_boards": copy_value("connect_boards", sub_columns),
        "connect_boards2": copy_value("connect_boards2", sub_columns),
        "connect_boards8": copy_value("connect_boards8", sub_columns),
        "connect_boards5": copy_value("connect_boards5", sub_columns),
        "connect_boards88": copy_value("connect_boards88", sub_columns),
          "dup__of_total_cost": copy_value("dup__of_total_cost", sub_columns),
          "connect_boards88": copy_value("connect_boards88", sub_columns),
        "dup__of_supplier": 
      copy_value("dup__of_supplier", sub_columns),
        "dup__of_supplier3": 
      copy_value("dup__of_supplier6", sub_columns),
        "long_text_mkrc4f4q": 
      copy_value("comments", sub_columns),
        "numeric": copy_value("numeric", sub_columns),
        "numbers3": copy_value("numbers3", sub_columns),
        "numbers7": copy_value("numbers7", sub_columns),
        "numbers5": copy_value("numbers5", sub_columns),
        "numeric0": copy_value("numeric0", sub_columns),
        "comments": copy_value("comments", sub_columns),
    }
    
    # Clean subitem values (remove None)
    subitem_values_clean = {k: v for k, v in subitem_values.items() if v is not None}
    
    # Append to subitems data
    subitems_data.append({
        "name": subitem["name"],
        "column_values": json.dumps(subitem_values_clean)
    })

# Clean column values (remove None)
column_values_clean = {k: v for k, v in column_values.items() if v is not None}

# Convert to JSON string
column_values_string = json.dumps(json.dumps(column_values_clean))

# Return the prepared data
return [{
    "json": {
        "board_id": 4491065459,
        "item_name": _input.first().json.name,
        "column_values": column_values_string,
        "subitems": subitems_data
    }
}]
```

### 3. **Assign subitems**
- **Type**: Python Code Node
- **Purpose**: Prepares subitem data for creation under the new parent item.
- **Logic**:
  - Retrieves the parent item ID from the created item.
  - Gets subitems data from the previous node.
  - Formats each subitem with parent ID, name, and column values.
- **Output**: Array of JSON objects for subitem creation.
- **Code**:

```python
# Import necessary module for JSON
import json

# Get the parent item ID from the created item
parent_item_id = _('items').first().json["data"]["create_item"]["id"]

# Get input data from Assign item values
input_data = _('Assign item values').first().json

# Get subitems list
subitems = input_data.get("subitems", [])

# If no subitems, return empty
if not subitems:
    return []

# Initialize result list
result = []

# Loop through subitems
for sub in subitems:
    # Convert column values to JSON string
    column_values_str = json.dumps(sub["column_values"])
    
    # Append to result
    result.append({
        "json": {
            "parent_item_id": str(parent_item_id),
            "item_name": sub["name"],
            "column_values": column_values_str
        }
    })

# Return the result
return result
```