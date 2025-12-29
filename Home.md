## 📌 Documentation Scope

This Wiki documents **only selected automations** that meet one or more of the following criteria:

- Flows containing **complex logic per block/module**
- Flows that include **custom code modules** written in **Python or JavaScript**

Simple or self-explanatory flows are intentionally excluded from this documentation.

---

## 🧠 Code Module Documentation Standards

For automations that include **Python or JavaScript code modules**, the documentation must clearly describe:

### 🔹 Module Overview
- Purpose of the module within the flow
- Platform where it runs (n8n or Make)

### 🔹 Inputs
- All input parameters received by the module
- Expected data types and formats
- Source of each input (previous node, webhook, API, etc.)

### 🔹 Outputs
- Returned values or objects
- Data structure and format
- How the output is consumed by downstream modules

### 🔹 Internal Logic
Each function inside the module must be documented, including:
- Function name
- Responsibility and business logic
- Input parameters
- Return values
- Edge cases and validation rules

---

## 🔄 Complex Flow Documentation

For flows with **high complexity per module or block**, documentation must include:

- Logical breakdown of each major block
- Data transformations between modules
- Conditional paths and branching logic
- Error handling strategies
- External dependencies and integrations

---

## Documentation Objective

The goal is to ensure that all **non-trivial automations** can be:
- Easily understood by other engineers
- Maintained and modified safely
- Audited when required
- Reused or extended in the future

---

## Out of Scope

The following are not documented in this Wiki:
- Simple linear flows
- Standard connector-only automations
- Automations without custom logic or complexity
