# Renewals Report
## Overview

This n8n workflow automates the creation of Renewals Report given a customer and specifying timelapse

## Workflow Architecture


## Node Descriptions

### 1. **are subitems none**
- **Type**: If
- **Purpose**: Scan monday subitems columns from the query to validate that exist. Otherwise, send an update notifying it.


### 1. **Set Ids**
- **Type**: Set Node
- **Purpose**: Maps Monday column IDs to standardized field names
- **Mappings**:
  - `board_id`: Other companies board id
  - `zebra_board_id`: Zebra board id
  - `denso_board_id`: Denso board id
  - `hp_board_id`: HP Board ID
  - `amazon_board_id`: Amazon Board ID




### 2. **Extract customer id's**
- **Type**: Python Code Node
- **Purpose**: Extract each column value looking for the subitems id's
- **Logic**:
  - Iterate over 'column_value' to extract all columns. In that way, seach for the subitems id's which belong to 'linked_items'
- **Output**: Json with each subitem id

- **Code**:
 ```python
    #Get the Monday board data from the query made in the HTTP Request
    items = _('get_query_items').first()["json"]
    dataFromQuery = items["data"]["items"]

    customer_ids = []

    # Iterate over the previous query data to extract the colum data values, more specifically the subitems id's
    for item in dataFromQuery:
        for col in item.get("column_values", []):
            if col.get("__typename") == "BoardRelationValue":
                for linked in col.get("linked_items", []):
                    customer_ids.append(int(linked["id"]))

    #Extract the start and end date from the timelapse colum from the previous query
    def extract_timeline_dates(items, timeline_id="timerange_mkyx79t7"):
    for item in items:
        for col in item.get("column_values", []):
            if col.get("id") == timeline_id and col.get("__typename") == "TimelineValue":
                raw_value = col.get("value")
                if not raw_value:
                    return None, None

                value = json.loads(raw_value)
                start = parse_iso_date(value.get("from"))
                end = parse_iso_date(value.get("to"))
                return start, end

    return None, None

    #Parse dates from the query to be handled in Python
    def parse_iso_date(date_str):
    if not date_str:
        return None
    try:
        return datetime.strptime(date_str, "%Y-%m-%d").date().isoformat()
    except Exception:
        return None

    START_DATE, END_DATE = extract_timeline_dates(dataFromQuery)

    customer_ids = list(set(customer_ids))

    return [
        {
            "json": {
                "customer_ids": customer_ids,
                "start_date": START_DATE,
                "end_date": END_DATE
            }
        }
    ]
 ```

> **IMPORTANT:**
> Regardless of the customer, this workflow always follows the same process.


 ### 3. **{{Customer}} processor**
- **Type**: Python Node Code
- **Purpose**: Extract all the customer information from the Monday board, being filtered by timelapse
- **Logic**:
  - Given a customer, iterate over the column board values extracting only the information filtered by timelapse.
- **Output**: Json with all customer data.

- **Code**:
 ```python
    from datetime import date as dt_date, datetime

    #Extract the data from the customer query
    customer_data = _({{customer_query}}).first()
    items = customer_data.json["data"]["boards"][0]["items_page"]["items"]

    def search_by_col(items):
        result = []

        #Extract the main values on the JSON returned previously.
        for item in items:
            row = {
                "Item ID": item.get("id"),
                "Item Name": item.get("name"),
            }

            #Iterate over the 'column_values' looking for the title of each column
            for aux in item.get("column_values", []):
                col_title = aux.get("column", {}).get("title") or aux.get("id")
                col_type = aux.get("__typename")

                #If that column is a Relations/Mirror, extract only the display_value or text value
                if col_type in ("BoardRelationValue", "MirrorValue"):
                    row[col_title] = aux.get("display_value")
                else:
                    row[col_title] = aux.get("text")

            result.append(row)

        return result

    # Parse dates from Monday to be handled in Python
    def parse_iso_date(value):
        if not value:
            return None
        try:
            return datetime.strptime(value, "%Y-%m-%d").date()
        except ValueError:
            return None

    #Filtered only by the timelapse which has start date and end date.
    def dates_between(start_date, end_date, value):
        if value is None:
            return False
        return start_date <= value <= end_date


    rows = search_by_col(items)

    START = parse_iso_date(_('Extract customer Id\'s').first().json.start_date)
    END   = parse_iso_date(_('Extract customer Id\'s').first().json.end_date)
    DATE_FIELD = "Expiration Date"

    filtered = []

    for row in rows:
        parsed_date = parse_iso_date(row.get(DATE_FIELD))
        if dates_between(START, END, parsed_date):
            filtered.append({"json": row})
    return filtered
 ```