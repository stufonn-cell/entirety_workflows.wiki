# Regulatory Check Notification Workflow

## Overview

This n8n workflow automates the monitoring of regulatory checks on Monday.com boards. It identifies items where the next regulatory check date is outdated (past the current date) and sends email notifications to the assigned personnel based on country assignments. The workflow processes board data and user information to extract relevant details, match them by item ID, and prepare notifications for outdated regulatory checks.

## Workflow Architecture

The workflow is typically triggered on a schedule (e.g., daily) to check for outdated regulatory dates. It queries Monday.com for board items and user data, then processes the information through Python nodes to extract person IDs, retrieve names and emails, and match data values. A subsequent filter or condition node checks if the `next_regulatory_check_date` is before the current date, and if so, sends an email notification to the assigned persons.

### Flow Type
- **Query and Process**: Retrieves board and user data, extracts and matches relevant fields.
- **Notification**: Sends emails for outdated regulatory checks.

## Node Descriptions

### 1. **extract user id to search email**
- **Type**: Python Code Node
- **Purpose**: Extracts person IDs from the board data to search for corresponding emails.
- **Logic**:
  - Retrieves board items from the 'board data' input.
  - Iterates through each item to find the 'person' column.
  - Parses the JSON value of the person column to extract person IDs of kind 'person'.
  - Collects all unique person IDs.
- **Output**: A dictionary with a list of person IDs.
- **Code**:

```python
# Import necessary module for JSON parsing
import json

# Get all data from the board data input
items = _('board data').all()

# Extract board items from the JSON structure
boards_items = (
    items[0]["json"]
    .get("data", {})
    .get("boards", [])[0]
    .get("items_page", {})
    .get("items", [])
)

# Initialize lists for output and person IDs
output = []
person_ids = []

# Loop through each board item
for item in boards_items:
    # Get item ID
    item_id = item.get("id")

    # Find the person column
    person_col = next(
        (c for c in item.get("column_values", []) if c.get("id") == "person"),
        None
    )

    # If person column exists and has value
    if person_col and person_col.get("value"):
        # Parse the JSON value
        parsed_value = json.loads(person_col["value"])

        # Loop through persons and teams
        for p in parsed_value.get("personsAndTeams", []):
            # If it's a person, add ID to list
            if p.get("kind") == "person":
                person_ids.append(int(p.get("id")))

# Return the list of person IDs
return {"person_ids" : person_ids }
```

### 2. **find name and email by person id**
- **Type**: Python Code Node
- **Purpose**: Finds names and emails of persons by their IDs using user data and associates them with board items.
- **Logic**:
  - Retrieves board items and user data.
  - Creates a lookup dictionary for users by ID, including name, email, and title.
  - For each board item, extracts the item ID, name, next regulatory check date from the 'date__1' column, and person IDs from the 'person' column.
  - Matches each person ID to user details and creates output entries with item and person information.
- **Output**: Array of JSON objects containing item ID, item name, person name, person email, and next regulatory check date.
- **Code**:

```python
# Import necessary modules for JSON parsing and datetime
import json
from datetime import datetime

# Define input date format (not used in this code, but defined)
input_format = '%m/%d/%Y'

# Get all data from the board data input
items = _('board data').all()

# Get all data from the user data input
userData = _('user data').all()

# Extract board items from the JSON structure
boards_items = (
    items[0]["json"]
    .get("data", {})
    .get("boards", [])[0]
    .get("items_page", {})
    .get("items", [])
)

# Extract users from the JSON structure
users = (
    userData[0]["json"]
    .get("data", {})
    .get("users", [])
)

# Create a lookup dictionary for users by ID
user_lookup = {
    str(u["id"]): {
        "name": u.get("name"),
        "email": u.get("email"),
        "title": u.get("title")
    }
    for u in users
}

# Define column IDs
PERSON_COLUMN_ID = "person"
NEXT_REG_COLUMN_ID = "date__1"

# Initialize output list
output = []

# Loop through each board item
for item in boards_items:
    # Get item details
    item_id = item.get("id")
    item_name = item.get("name")
    next_reg_date = None
    person_ids = []

    # Loop through column values
    for col in item.get("column_values", []):
        # If person column, extract person IDs
        if col.get("id") == PERSON_COLUMN_ID and col.get("value"):
            value = json.loads(col["value"])
            for p in value.get("personsAndTeams", []):
                if p.get("kind") == "person":
                    person_ids.append(p.get("id"))

        # If next regulatory date column, extract date
        if col.get("id") == NEXT_REG_COLUMN_ID and col.get("value"):
            value = json.loads(col["value"])
            next_reg_date = value.get("date")

    # For each person ID, create output entry
    for person_id in person_ids:
        # Get user details from lookup
        user = user_lookup.get(str(person_id))

        # Append to output
        output.append({
            "json": {
                "item_id": item_id,
                "item_name": item_name,
                "person_name": user.get("name") if user else None,
                "person_email": user.get("email") if user else None,
                "next_regulatory_check_date": next_reg_date
            }
        })

# Return the output list
return output
```

### 3. **Match data values by id**
- **Type**: Python Code Node
- **Purpose**: Matches and consolidates data values by item ID, including current date, item details, person information, and all column values.
- **Logic**:
  - Retrieves board data and the output from 'find name and email by person id'.
  - Creates a lookup dictionary for person names, emails, and regulatory dates by item ID.
  - For each board item, extracts item ID, name, columns, and person IDs.
  - Adds current date and matched person data to each item.
- **Output**: Array of JSON objects with consolidated item data, including now date, item details, person info, and columns.
- **Code**:

```python
# Import necessary modules for JSON parsing and datetime
import json
from datetime import datetime

# Get all data from the board data input
items = _('board data').all()

# Get all data from the find name and email node
values = _('find name and email by person id').all()

# Initialize output list
output = []

# Get current date in specified format
now = datetime.now().strftime("%m/%d/%Y")

# Create lookup dictionary for person data by item ID
lookup = {}
for v in values:
    data = v["json"]
    lookup[str(data["item_id"])] = {
        "person_name": data.get("person_name"),
        "person_email": data.get("person_email"),
        "next_regulatory_check_date": data.get("next_regulatory_check_date"),
    }

# Extract board items from the JSON structure
boards_items = (
    items[0]["json"]
    .get("data", {})
    .get("boards", [])[0]
    .get("items_page", {})
    .get("items", [])
)

# Loop through each board item
for item in boards_items:
    # Get item ID as string
    item_id = str(item["id"])
    # Initialize columns dictionary and person IDs list
    columns = {}
    person_ids = []

    # Loop through column values
    for col in item.get("column_values", []):
        # Get column details
        col_id = col.get("id")
        col_title = col.get("column", {}).get("title")
        col_text = col.get("text")

        # Add to columns dictionary
        columns[col_id] = {
            "title": col_title,
            "text": col_text
        }

        # If person column, extract person IDs
        if col_id == "person" and col.get("value"):
            parsed = json.loads(col["value"])
            for p in parsed.get("personsAndTeams", []):
                if p.get("kind") == "person":
                    person_ids.append(int(p["id"]))

    # Get extra data from lookup
    extra = lookup.get(item_id, {})

    # Append consolidated item data to output
    output.append({
        "now": now,
        "item_id": item_id,
        "item_name": item["name"],
        "person_name": extra.get("person_name"),
        "person_email": extra.get("person_email"),
        "next_regulatory_check_date": extra.get("next_regulatory_check_date"),
        "columns": columns,
        "person_ids": person_ids
    })

# Return output wrapped in JSON structure
return [{ "json": item } for item in output]
```

### Additional Nodes (Assumed)
- **Schedule Trigger**: Triggers the workflow at regular intervals (e.g., daily).
- **Monday.com Query (Board Data)**: Queries Monday.com for board items, including columns like 'person' and 'date__1'.
- **Monday.com Query (User Data)**: Queries Monday.com for user information.
- **Filter/Condition**: Checks if `next_regulatory_check_date` is before the current date.
- **Send Email**: Sends notification emails to `person_email` for outdated checks, including item details.