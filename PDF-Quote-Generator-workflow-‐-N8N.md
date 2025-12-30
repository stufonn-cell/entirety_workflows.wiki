
## Overview

This n8n workflow automates the generation of quotations in Goole Docs or Google Sheets format based on customer requests from Monday. The workflow is triggered by a "Processing" status value due to the fact of pressing the "Generate PDF" button click. It handles official and unofficial quote types with dynamic template selection based on certification requirements.

## Workflow Architecture

### Flow Type
- **Official Quotes**: Generate Word documents (.docx)
- **Unofficial Quotes**: Generate Google Sheet data

## Node Descriptions

### 1. **Edit Fields**
- **Type**: Set Node
- **Purpose**: Maps Monday.com column IDs to standardized field names
- **Mappings**:
  - `opportunity`: Linked opportunity ID
  - `expiration_date`: Quote expiration date
  - `service_subitem`: Service status
  - `total_price`: Total quote price
  - `customer_request`: Customer request details
  - `scope_of_work`: Detailed scope
  - `is_official`: Official/Unofficial status
  - `payment_conditions`: Payment terms
  - `contact_name`: Contact person
  - `customer_name`: Company name
  - `customer_address`: Billing address

### 2. **Variables filter**
- **Type**: Python Code Node
- **Purpose**: Extract each Column Value according to the Edit Fields values.
- **Logic**:
  - payment_condition_logic (function) : Put a specific text according to the Quote Billing Method value
  - Extract each variable Monday Column Value and assign it
- **Output**: Array of results which contain each variable value

 - **Code**:

```python
	# Load the first query result's JSON payload (expected shape from the workflow)
	entireRaw = _('get_query_items').first()["json"]

	# `items` is expected to be a list of item objects (e.g., from a Monday board query)
	items = entireRaw["data"]["items"]

	# Get the "Edit Fields" mapping that translates our local field keys to Monday column IDs.
	# `mappingSet` is a dict like {"customer_address": "col_id_1", "payment_conditions": "col_id_2", ...}
	setItems = _("Edit Fields").all()
	mappingSet = setItems[0]["json"]

	output = []

	# Helper: turn a raw payment condition string into a friendly invoice description.
	def payment_condition_logic(raw):
	# Guard for empty/None -> return empty string so downstream code sees a consistent type
	if not raw:
		return ""

	txt = str(raw).strip()

	# Common pattern "A/B" (e.g., "20/80") -> split and format two-invoice description
	if txt in ["20/80", "DIAM 30/70", "50/50", "25/75", "80/20", "75/25"]:
		a, b = txt.split("/")
		return (
		f"FIRST INVOICE DUE ON RECEIPT: {a}% after approval to this quote. "
		f"SECOND INVOICE DUE ON RECEIPT: {b}% at completion of the project."
		)

	# Single-invoice special cases mapped to explicit human-friendly phrases
	if txt == "100 Upon receipt":
		return "ONE INVOICE DUE ON RECEIPT: 100% at completion of the project."

	if txt == "100 At the beginning":
		return "ONE INVOICE DUE ON RECEIPT: 100% at the beginning of the project."

	# 3-part deposit example specific to this project
	if txt == "DIAM 30/30/40":
		return (
		"FIRST INVOICE DUE per agreed terms: 30% after approval to this quote. "
		"SECOND INVOICE DUE per agreed terms: 30% at start of project. "
		"THIRD INVOICE DUE per agreed terms: 40% at completion of the project."
		)

	# Fallback: return the raw, trimmed string
	return txt


	# Walk each item and build a result dict using `mappingSet`
	for item in items:
	result = {}

	# Basic item metadata
	result["id"] = item.get("id")
	result["name"] = item.get("name")

	# Normalize column values into a dict keyed by column id for quick lookup
	column_values = item.get("column_values", [])
	columns = {col["id"]: col for col in column_values}

	# For every key in our local mapping, look up the corresponding Monday column value
	for key, monday_id in mappingSet.items():
		col = columns.get(monday_id)

		# If the column is missing, set None so the downstream flow knows the field exists but is empty
		if not col:
		result[key] = None
		continue

		# Special-case: customer_address comes from a linked item relation
		# The `col` will include `linked_items` which are the referenced items; we look for a column with id "text1"
		if key == "customer_address" and col.get("__typename") == "BoardRelationValue":
		address = None
		for linked in col.get("linked_items", []):
		for column in linked.get("column_values", []):
			if column.get("id") == "text1":
			address = column.get("text")
			break
		if address:
			break
		result["customer_address"] = address
		continue

		# For most columns, Monday exposes different fields depending on type:
		# - `text` for text columns
		# - `display_value` for formatted or user-facing values
		# - `value` for raw JSON values (sometimes a JSON string)
		# We pick the first available one.
		value = col.get("text") or col.get("display_value") or col.get("value")

		# Apply payment-specific formatting logic
		if key == "payment_conditions":
		result[key] = payment_condition_logic(value)
		else:
		result[key] = value

	# The flow expects each output item wrapped under a `json` key
	output.append({"json": result})

	# Return the constructed list (standard for many workflow platforms)
	return output
```
###                    ** Official Quotes **                   ###


### 3. **get subitems**
- **Type**: Python Code Node
- **Purpose**: Iterate over the base data source and extract the subitems respectively
- **Logic**:
  - Iterate over the subitems column and extract each one
- **Output**: Array of subitems

- **Code**:
```python
	# Load the first query result's JSON payload (expected shape from the workflow)
	entireRaw = _('get_query_items').first()["json"]
	# Filter the previous query result's to extract only que column_values which is the necessary information.
	items = entireRaw["data"]["items"]


	output = []

	#Extract the id's for each column values to filter only those which contain "subitems" inside.
	for item in items:
		subitem_ids = [
			sub.get("id")
			for sub in item.get("subitems", [])
		]

		#It returns all the previous subitems id's and count them into a JSON structure
		output.append({
			"json": {
				"parent": item.get("id"),
				"subitem_ids": subitem_ids,
				"quantity_subitems": len(subitem_ids)
			}
		})

	return output
```

### 4. **is_certificate**
- **Type**: Python Code Node
- **Purpose**: Identify the service of each subitem. More specifically whether is certified or not. 
- **Logic**:
  - Iterate over each subitem and extract the service (status) value
- **Output**: Array of service status

- **Code**: (annotated for a newbie)

```python
# Collect all outputs from the previous node that queried Monday items
rawItems = _('Get quote items').all()
output = []

for entry in rawItems:
	# Each entry contains the raw JSON response under the key 'json'
	items = entry["json"]["data"]["items"]

	# Iterate each board item and extract the 'status' column's text value
	for item in items:
		cols = item.get("column_values", [])

		# Find the column object whose id is 'status' (returns None if not found)
		status_col = next((c for c in cols if c.get("id") == "status"), None)

		# `status_text` is the human-readable label shown in Monday's UI (or None)
		status_text = status_col.get("text") if status_col else None

		# Each workflow node typically expects an array of objects with a `json` key
		output.append({"json": {"status": status_text}})

return output
```

### 5. **define template and date**
- **Type**: Python Code Node
- **Purpose**: Given the quantity of certificates, calculate the template and the expiration_date
- **Logic**:
  - add_days(date, days) (function): Given a date, add up the amount of days you put there
  - format_date(date) (function): It generates an standard date
  - template = number of certificates / 5 (round that number to the nearest whole number)
- **Output**: selected_template (string), number_template (template dictionary key), expiration_date (string) 

-**Code**:
```python
import math
from datetime import datetime, timedelta

# date helpers: 
# It takes a specific date and add the specified number of days 
def add_days(date, days):
    return date + timedelta(days=days)

# Give a specific formate date.
def format_date(d):
    return d.strftime("%Y-%m-%d")

# get the quotes of the previous query results
quoteItems = _('Variables filter').all()
# get all the diferent 'Certification' quotes
quantity_is_certificate = _('is_certificate').all()

# --- certification counter: Iterate and add by each one 'Certification' on the previous query ---
acum = 0
for item in quantity_is_certificate:
    if item["json"].get("status") == "Certification":
        acum += 1

# round up template calculation
template_to_select = math.ceil(acum / 5)

templates = {
    1: "1Uuf-PviFOKhMKHRrQRqU1HCxPEW_c8zS0rtzmhOpErQ",
    2: "1maHyzm_fY9t78E6jE7SyicLsRCBlKsAm-8vX6QxD0vE",
    3: "1maHyzm_fY9t78E6jE7SyicLsRCBlKsAm-8vX6QxD0vE",
    4: "1BjD3-b6vrWyso7pqsk3qFinFzRC6VeBOnlOOUuWZwCs",
    5: "1ck7N6Z7spWU4lF9s7XMVlnMHPFpQnHS55RYNT2fVSBM",
    6: "1ls3311C9k_2CqGGQab3eUV2JUFz0oiMHtYrY9uKJw1U",
    7: "1WQfBbdScYSvjEjGYZv45YG8HJxEu3OefIz6afz2-zDs",
    8: "1nbS1-7FfEw7xft2eHhVMvPa_cwcmKAYLQAsD4TPzFfE",
    9: "1TEKAFYrnRX4M3abq4Pfud4ntSAFKHaYJGwtRvAzpyMk",
    10: "115UOw3EsHlp_Wlu0bPPl-zFjJ0xnPykAQ3y0bW2hRLQ",
    11: "1LfTclSc2jUkLRxx14h9s4t9c2RIxOI3XKx_fNCWssls",
    12: "1n9jj28Ph1Iuj_7P7N7UuEChf1m13uLHhZYp5uQft-5Q",
    13: "1IkqqE5h-rzgaOv2u92yZXf6kO0VbnCYpLKxoVnOPB_A",
    14: "1GDdqOgab7GayNO6UMVecKqwvhUnZ0E3h9yW-dCu8w2o",
    15: "1yIvIIUAjeuK1pTYDkdm30L1-QfgrTPb5OXEy3ridNm8",
    16: "1hAxscvj8sxpCyoEWhg-tbcIhPqAxgFn1M3DoBT433NA",
    17: "1UK3WD6qKxOSDLqFTOmzfRxVnzublLPHxdZxLO6E1hnM",
    18: "1mKTVWP6i4Gv7gmSI1WuiZU7gykHegLWmof0Hwwvi71c",
    19: "1yz64g4ir23W_cL53H5y8Nh4_z1oWiaXxmx7185Oj980",
    20: "1a3-iEmBUfnjYul6Ns7pcWrIKnGRuOjwnJG9WrKrge6k",
    21: "1YdG-g0VzTWm81N3f61RnVeKylEdzHfrQ7ijKWZTTLIs",
    22: "1iPKKLjB7Bvjif9Nnlws_NtFLf9ehMW6ZN3oSlv30j1Q",
    23: "1vE4Q0Bj_leDUn-ZXU9FTevGGXeTt1mUfTaPpMh40sKI",
    24: "1fA5nzQhK3c7JTlrljNHNkBIPGkHWI9By56TcI_pb0Wk",
    25: "1kt3_1EvdCRXRJ6IT-E9c5REOgoVenPAa-h2tiuuOTEY",
    26: "1jjLbWyFpNaS4LlbuhtGT3on1u6Ba_3kKTuvZxgYX8DI",
    27: "13eiw4BZJT22DDO2A6qyNN0bANhlboeOhsOt-TAbySLE",
    28: "1yDxy0wV1wzRcDCRePbRvZxqS5crdrEoHmItSjpNVc58",
    29: "1o17VnpRVvH1qMjmBfXNLatJ2B72fKuG06vApdD2P1vI",
    30: "1-JaGQxnJ_57cOOW5XrVCJHAbFfEW6BMY4G2fNfoqkpM",
    31: "11iVypqJZ5cyOUqjgCiqkZDIsdD8X2OO1zL4WTkap21Q",
    32: "1ntLFI61pgHvIHEZWh666DO5WHPBx1g969uGZi7bZBtE"
}

template = templates.get(template_to_select)

# --- expiration date logic ---
now = datetime.now()
start = datetime(2024, 11, 15)
end = datetime(2025, 1, 1)

#If the date is inside between the start and end, it gives a specific date.
if start < now < end:
    expiration_date = format_date(datetime(2024, 12, 31))
#Otherwise, the expiration date will be the current date with 45 days in advance
else:
    expiration_date = format_date(add_days(now, 45))

return [{
    "json": {
        "selected_template": template,
        "number_template": template_to_select,
        "expiration_date": expiration_date
    }
}]

```

### 6. **Variable checker**
- **Type**: Python Code Node
- **Purpose**: Validates if the previous mapping variables from Edit Fields are valid and diferent of None or null
- **Logic**:
  - Extract the variables of Official Quotes specifically
  - Validate that the Official Quotes Variabes are filled and that they are diferent of Null and None
- **Output**: Array of Official Quote Variables

- **Code**:
```python
import json

# Load mapped fields (expected to be a dict with our required keys)
data = _('Variables filter').first().json
input_data = _input.first().json

fields = {
	"id": data.get("id"),
	"opportunity": data.get("opportunity"),
	"name": data.get("name"),
	"expiration_date": data.get("expiration_date"),
	"service_subitem": data.get("service_subitem"),
	"total_price": data.get("total_price"),
	"customer_request": data.get("customer_request"),
	"scope_of_work": data.get("scope_of_work"),
	"is_official": data.get("is_official"),
	"payment_conditions": data.get("payment_conditions"),
	"contact_name": data.get("contact_name"),
	"input_expiration_date": input_data.get("expiration_date")
}

def is_invalid(v):
	"""Return True when a value should be treated as missing/invalid.

	Rules (practical for workflow data coming from Monday/API):
	- None -> invalid
	- Empty or whitespace-only strings -> invalid
	- Strings equal to 'null','none','jsonnull' (case-insensitive) -> invalid
	- Strings that are JSON -> parse and validate recursively
	- Empty lists/dicts or any list/dict containing an invalid element -> invalid
	- Objects with class name 'JsonNull' or 'Null' -> invalid (some SDKs use sentinels)
	"""
	# Explicit None
	if v is None:
		return True

	# Strings: trim and check special markers; try parsing JSON inside strings
	if isinstance(v, str):
		s = v.strip()
		if s == "":
			return True
		if s.lower() in ("null", "none", "jsonnull"):
			return True
		try:
			parsed = json.loads(v)
			# If this string contains JSON, validate that parsed result
			return is_invalid(parsed)
		except Exception:
			# Not JSON — treat as a non-empty string (valid)
			return False

	# Lists: empty list is invalid, otherwise invalid if ANY element is invalid
	if isinstance(v, list):
		if len(v) == 0:
			return True
		return any(is_invalid(i) for i in v)

	# Dicts: empty dict is invalid, otherwise invalid if any value is invalid
	if isinstance(v, dict):
		if len(v) == 0:
			return True
		return any(is_invalid(i) for i in v.values())

	# Some SDKs/serializers include sentinel objects with class names like JsonNull
	if v.__class__.__name__.lower() in ("jsonnull", "null"):
		return True

	# Otherwise assume value is valid (numbers, dates, non-empty objects, etc.)
	return False


# MAIN VALIDATION: iterate required fields and return a helpful error for the first
# missing value. Workflow nodes commonly return a list of dicts with a single
# `json` key, so we follow that format for both success and error.
for k, v in fields.items():
	if is_invalid(v):
		return [{
			"json": {
				"success": False,
				"error": f"The field '{k}' is missing.",
				"value": str(v)
			}
		}]

# If we reach here, every required field was present and valid
return [{
	"json": {
		"success": True,
		"message": "All required fields are filled."
	}
}]
```

### 7. **items**
- **Type**: Python Code Node
- **Purpose**: Generates search-replace pairs for base quote fields
- **Fields Replaced**:
  - `quote_name`: Quote identifier
  - `customer_name`: Customer company name
  - `customer_contact`: Contact person
  - `customer_request`: Request description
  - `expiration_date`: Quote validity date
  - `program_number`: First 7 chars of opportunity ID
  - `customer_address`: Delivery address
  - `created_date`: Current date
  - `opportunity`: Full opportunity reference
  - `total_price`: Total quote amount
  - `scope_of_work`: Detailed scope
  - `payment_conditions`: Payment terms
- **Output**: Array of search-replace pairs
- **Code**:
```python
import datetime

pairs_base = []

# Get the item values from the previous query
raw = _('get_query_items').all()
# Get all the checked variables from the Variables Filter module
vars = _('Variables filter').first().json
expiration_date = _('define template and date').first().json

subitems = []

#Iterate over the base query items.
for entry in raw:
	#Filter by only the necessary information
    data = entry["json"].get("data", {})
	#Get only the items information in the JSON query structure
    items = data.get("items", [])
    for item in items:
		#For each subitem on the previous item query structure, add to the subitems list.
        for sub in item.get("subitems", []):
            subitems.append(sub)

#This function iterates over the subitems to filter by col_id text or value
def get_col(item, col_id):
    for col in item.get("column_values", []):
        if col.get("id") == col_id:
            return col.get("text") or ""
    return ""

#Data cleaning process for integer or float values which are returned by monday
def to_number(value):
    if not value:
        return 0
    val = str(value).replace("$", "").replace(",", "").replace(" ", "")
    try:
        return float(val)
    except:
        return 0

total_value = 0

#Process to calculate the total_value by extracting the quantity and price for each subitem
for sub in subitems:
    qty = to_number(get_col(sub, "numbers9"))
    prc = to_number(get_col(sub, "numbers3"))
    if qty and prc:
        total_value += qty * prc

op_name = vars.get("opportunity_name") or ""

replacements = {
    "quote_name": vars.get("name", ""),
    "customer_name": vars.get("customer_name", ""),
    "customer_contact": vars.get("contact_name", ""),
    "customer_request": vars.get("customer_request", ""),
    "expiration_date": expiration_date.get("expiration_date", ""),
    "program_number": vars.get("opportunity", "")[:7],
    "customer_address": vars.get("customer_address"),
    "created_date": datetime.date.today().isoformat(),
    "opportunity": vars.get("opportunity", ""),
    "total_price": total_value,
    "scope_of_work": vars.get("scope_of_work", ""),
    "payment_conditions": vars.get("payment_conditions", "")
}

for k, v in replacements.items():
    pairs_base.append({
        "search": f"{{{k}}}",
        "replace": str(v or "")
    })

return {"json": {"pairs_base": pairs_base}}


```

### 8. **subitems**
- **Type**: Python Code Node
- **Purpose**: Generates line items for quote
- **Logic**:
  - Calculates maximum rows based on template
  - Extracts description, quantity, price, lead time, testing, comments
  - Calculates total per line (quantity × price)
  - Creates search-replace pairs for each line item
- **Output**: Array of line item replacement pairs

- **Code**:
```python
	# Brief, newbie-friendly inline comments for the `subitems` node

	import json

	# Pull all query results (each entry is a previous node output)
	raw = _('get_query_items').all()
	# Template info (selected template and number of templates)
	expiration_date = _('define template and date').first().json

	subitems = []
	blocks = []

	# --- compute max rows ---
	# Flatten all subitems from every item into `subitems` (wrapped as {'json': sub})
	for entry in raw:
		data = entry["json"].get("data", {})
		items = data.get("items", [])
		for item in items:
			for sub in item.get("subitems", []):
				# Downstream nodes expect each item under a 'json' key
				subitems.append({"json": sub})

	# Templates define how many rows we can render.
	# template_number is a small integer; template 1 gets a special multiplier.
	template_number = expiration_date.get("number_template", 1)
	if template_number == 1:
		template_number *= 3
	MAX_ROWS = template_number * 5  # total rows available in the chosen template

	# --- helper to read column values ---
	def get_col(item, col_id):
		"""
		Given a wrapped subitem {'json': ...}, return a human-friendly value for col_id.
		Handles different Monday column types:
		- BoardRelationValue / MirrorValue -> use display_value
		- Otherwise -> prefer text, then display_value
		"""
		for col in item["json"].get("column_values", []):
			if col.get("id") != col_id:
				continue

			typename = col.get("__typename")
			if typename in ("BoardRelationValue", "MirrorValue"):
				return col.get("display_value") or ""
			return col.get("text") or col.get("display_value") or ""
		return ""

	# --- generate blocks of REAL subitems ---
	# Build search/replace pairs for each real subitem up to MAX_ROWS.
	for idx, entry in enumerate(subitems, start=1):
		if idx > MAX_ROWS:
			break  # stop if template capacity is reached

		row = entry["json"]
		product = get_col(entry, "connect_boards")
		description = row.get("name", "")
		quantity = get_col(entry, "numbers9")
		price = get_col(entry, "numbers3")
		lead_time = get_col(entry, "numbers7")
		comments = get_col(entry, "comments")
		is_testing = "Yes" if comments else "No"

		# Compute line total (safe fallback to 0 on parse errors)
		try:
			qty = float(quantity or 0)
			prc = float(price or 0)
			total = prc * qty
		except:
			total = 0

		# Each block is a list of placeholder replacements for one template row
		block = [
			{"search": f"description_{{{idx}}}", "replace": description},
			{"search": f"product_{{{idx}}}", "replace": product},
			{"search": f"sales_price_{{{idx}}}", "replace": price},
			{"search": f"quantity_{{{idx}}}", "replace": quantity},
			{"search": f"total_price_{{{idx}}}", "replace": str(total)},
			{"search": f"testing_{{{idx}}}", "replace": is_testing},
			{"search": f"lead_time_{{{idx}}}", "replace": lead_time},
		]

		# Wrap block under 'json' to match the workflow node output convention
		blocks.append({"json": {"pairs": block}})

	# Return one output item per block (used later to fill the template rows)
	return blocks
```

### 9. **whitespaces**
- **Type**: Python Code Node
- **Purpose**: Generates empty row placeholders for unused lines
- **Logic**:
  - Calculates remaining rows (MAX_ROWS - real_count)
  - Creates blank replacements for empty lines
- **Output**: Array of empty replacement pairs

- **Code**:
```python
	import json

	# Pull all query results (each entry is a previous node output)
	raw = _('get_query_items').all()
	# Extract the expiration date which was calculated previously in the 'define template and date' module
	expiration_date = _('define template and date').first().json

	subitems = []

	# Extract the subitems associated
	for entry in raw:
		data = entry["json"].get("data", {})
		items = data.get("items", [])
		for item in items:
			for sub in item.get("subitems", []):
				subitems.append({"json": sub})
	blocks = []

	# --- compute max rows ---
	template_number = expiration_date.get("number_template", 1)
	if template_number == 1:
		template_number *= 3
	MAX_ROWS = template_number * 5

	# --- how many real subitems were used ---
	real_count = min(len(subitems), MAX_ROWS)

	# --- generate EMPTY subitem blocks ---
	start_index = real_count + 1

	for i in range(start_index, MAX_ROWS + 1):

		block = [
			{"search": f"description_{{{i}}}", "replace": ""},
			{"search": f"product_{{{i}}}", "replace": ""},
			{"search": f"sales_price_{{{i}}}", "replace": ""},
			{"search": f"quantity_{{{i}}}", "replace": ""},
			{"search": f"total_price_{{{i}}}", "replace": ""},
			{"search": f"testing_{{{i}}}", "replace": ""},
			{"search": f"lead_time_{{{i}}}", "replace": ""},
		]

		blocks.append({"json": {"pairs": block}})

	# --- return ONE block per output item ---
	if real_count >= MAX_ROWS:
	return [{"json": {"pairs": []}}]
	return blocks


```
###                    ** Unofficial Quotes **                   ###

### 3. **get subitems**
- **Type**: Python Code Node
- **Purpose**: Iterate over the base data source and extract the subitems respectively
- **Logic**:
  - Iterate over the subitems column and extract each one
- **Output**: Array of subitems

- **Code**:
```python
	items = _('get_query_items').all()
	output = []

	for entry in items:
		data = entry["json"].get("data", {})
		for item in data.get("items", []):

			subitem_ids = [
				sub["id"]
				for sub in item.get("subitems", [])
			]

			output.append({
				"json": {
					"parent_id": item["id"],
					"subitem_ids": subitem_ids,
					"quantity_subitems": len(subitem_ids)
				}
			})

	return output

```

### 4. **get country, product, device**
- **Type**: Python Function
- **Purpose**: Extract text values from Monday Column Data compared only with the required_fields
- **Logic**:
  - Iterate through column_values to find matching column ID. Handling different column types (BoardRelationValue, MirrorValue, etc.)
  - is_testing_required(item) (function) : Validate whether testing is necessary or not according to the Monday Column Value "numeric6"
- **Output**: An array of subitems variable values.

- **Code**:
``` python
	import json

	#Get each one subitem which belongs to the main item
	entries = _('get_subitems_split').all()

	#Iterates over the column values item looking for the text value
	def get_text(item, col_id):
		for col in item.get("column_values", []):
			if col.get("id") != col_id:
				continue

			typename = col.get("__typename")

			if typename in ("BoardRelationValue", "MirrorValue"):
				return col.get("display_value") or ""

			return col.get("text") or col.get("display_value") or ""

		return ""

	#Iterate over the colum values item looking for test column ('numeric6'), if there is not value then is "Not required". Otherwise, is required.
	def is_testing_required(item):
		for col in item.get("column_values", []):
			if col.get("id") == "numeric6":
				return "Not Required" if not col.get("value") else "Required"
		return "Not Required"

	#Those are the required fields to create the quote sheet
	required_fields = [
		"service",
		"device",
		"product",
		"countries",
		"price",
		"quantity",
		"lead_time"
	]

	output = []

	#Create a dictionary for each required field and their respective value
	for entry in entries:
		items = entry.get("json", {}).get("data", {}).get("items", [])

		for item in items:
			subitem_data = {
				"id": item.get("id"),
				"name": item.get("name"),
				"service": get_text(item, "status"),
				"device": get_text(item, "connect_boards2"),
				"product": get_text(item, "connect_boards"),
				"countries": get_text(item, "connect_boards5"),
				"testing": is_testing_required(item),
				"price": get_text(item, "numbers3"),
				"quantity": get_text(item, "numbers9"),
				"lead_time": get_text(item, "numbers7"),
			}

			#If some field is missing, those're gonna be displayed on the automation.
			missing = [
				field for field in required_fields
				if not subitem_data.get(field)
			]

			output.append({
				"json": {
					"valid": not bool(missing),
					"missing_fields": missing,
					**subitem_data
				}
			})

	#If there was something wrong, the json will return error and a valid status too.
	if not output:
		return [{"json": {"valid": False, "error": "No subitems were processed"}}]

	return output
```
