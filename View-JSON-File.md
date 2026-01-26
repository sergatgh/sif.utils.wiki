# Overview

The **View JSON File** workflow is designed to help you **analyze, validate, and understand existing SIF JSON configurations**.

The utility parses the JSON file according to the **expected SIF structure** and represents it in a structured, readable UI. This allows you to quickly explore configuration contents, understand execution logic, and identify potential issues before running the script.

> ⚠️ If the JSON file does **not follow the SIF structure**, the application will display an error and prevent further processing. This ensures that only valid SIF configurations can be analyzed or executed.

---

## Supported Structure Validation

When a file is opened:

* The JSON is validated against SIF-specific structural rules
* Required sections are checked
* Invalid or malformed configurations result in a clear error message

<img width="602" height="367" alt="image" src="https://github.com/user-attachments/assets/5d347aa3-a626-4410-bad4-c472898bb093" />

This validation step protects downstream workflows such as script generation and execution.

---

## Main Tabs

Once a valid SIF JSON file is loaded, the content is organized into the following tabs.

### Tasks

Displays all **installation tasks** defined in the configuration.

<img width="602" height="367" alt="image" src="https://github.com/user-attachments/assets/e906ceab-46d7-43c8-a55c-4549e7765032" />


Available actions:

* View task details
* Open task definition in **JSON Viewer** (double-click)
* Inspect task parameters and dependencies

### JSON Viewer

By **double-clicking a task**, a dedicated **JSON Viewer** opens.

<img width="602" height="367" alt="image" src="https://github.com/user-attachments/assets/2dbaa695-2d35-4de0-8960-46970bf047b5" />

The JSON Viewer:

* Displays the raw JSON representation of the selected task
* Preserves formatting and structure
* Helps with debugging and deep inspection

This is especially useful when a more detailed look at the JSON structure is required.

---

### Uninstall Tasks

Shows tasks that are executed when the configuration runs in **Uninstall** mode.

<img width="602" height="367" alt="image" src="https://github.com/user-attachments/assets/d049253d-34a6-46ef-a140-25074d894f2d" />

Available actions are similar to the Tasks tab, but scoped to uninstall logic.

---

### Parameters

Lists all **parameters** required by the SIF configuration.

Available actions:

* Review parameter names and default values
* Inspect how parameters are referenced across tasks

---

### Variables

Displays all **variables** defined in the configuration.

Variables may contain:

* Simple values
* JSON values
* Expressions or config functions

This tab is tightly integrated with the **Variable Tree**, allowing you to visually explore variable usage and dependencies.

#### Variable Tree

The **Variable Tree** provides a hierarchical visualization of variables and their relationships.

It helps you:

* Understand variable dependencies
* Track where values are coming from
* Identify complex or nested variable structures

---

### Includes

Shows all **included configuration files** referenced by the main SIF JSON.

Available actions:

* Review include paths
* Quickly open included file by double clicking it

---

### Modules

Displays SIF **PowerShell modules** required by the configuration.

This helps verify that all required modules are available before execution.

---

### Registered Tasks

Lists all **registered SIF tasks** available in the configuration.

These tasks are typically backed by PowerShell functions and can be referenced inside the Tasks section.

---

### Registered Functions

Displays **registered config functions** available for use in parameters and variables.

These functions are commonly used for dynamic value generation (for example, `concat`, `join`, or custom functions).

---

### Settings *(Coming Soon)*

This tab will expose SIF execution-related settings directly from the configuration file.

---

### Warnings *(Coming Soon)*

This tab will display detected warnings and potential configuration issues.

---

## File Actions

At any time while viewing a JSON file, you can:

<img width="602" height="270" alt="image" src="https://github.com/user-attachments/assets/6761f987-8b55-4fd3-bcac-6f76d7172a23" />

1. **Change file** to view a different configuration
2. **Open the folder** containing the JSON file
3. **Send the file to execution**, transitioning directly to the **Run SIF Script** workflow

This allows a smooth transition from inspection to execution.

---

## Typical Use Cases

* Understanding an unfamiliar SIF configuration
* Verifying structure before execution
* Debugging task or variable definitions
* Preparing a configuration for execution via **Run SIF Script**

---

## Next Step

Once the configuration has been reviewed and validated, you can seamlessly continue with the next workflow:

👉 **Run SIF Script**
