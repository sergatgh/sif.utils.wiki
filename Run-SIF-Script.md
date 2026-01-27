# Overview

The **Run SIF Script** workflow is focused on **generating and executing a PowerShell script** based on a selected SIF JSON configuration.

Instead of manually crafting a complex PowerShell command, this workflow guides you through all required inputs step by step and produces a clean, readable script that can be executed, copied, or saved for later use.

This workflow can be accessed:

* Directly from the Home screen
* Or from **View JSON File**, by sending an opened configuration to execution

---

## Step 1: Parameters Configuration

The first screen is dedicated to **all parameters required by the SIF configuration**.

### Parameter List

<img width="715" height="367" alt="image" src="https://github.com/user-attachments/assets/8810433e-9385-4725-adbe-a988650351d2" />

Here you can:

* View all required and optional parameters
* Filter parameters by name
* Assign or modify parameter values
* Filter out parameter references

Each parameter can be edited directly in the list.

---

### Modify Button

<img width="715" height="367" alt="image" src="https://github.com/user-attachments/assets/838456ba-0551-471c-826c-430339fd9888" />

For convenience, each parameter provides a **Modify** button that allows you to:

* Insert a **file path** using a file picker
* Insert a **folder path** using a folder picker
* Restore the parameter value to its **original/default** state

This significantly reduces manual typing and prevents common path-related mistakes.

---

### Import / Export Parameters

You can:

* **Export** parameter values to a `*.ini` file
* **Import** parameter values from an existing `*.ini` file

This makes it easy to:

* Reuse parameter sets across environments
* Share configuration values with teammates
* Quickly switch between different setups

---

### Reload Parameters

If the underlying SIF JSON configuration changes, you can **reload the parameter list** to reflect the updated structure without restarting the workflow.

---

### Continue to Execution Settings

Once all parameters are configured, the final action on this screen takes you to the **execution settings and script generation** step.

---

## Step 2: Execution Settings & Script Generation

This screen controls **how the SIF script will be generated and executed**.

<img width="715" height="367" alt="image" src="https://github.com/user-attachments/assets/ba4d5208-1b95-4039-ac9c-96dd8567030a" />

---

### Task Selection

You can choose:

* Which **Tasks** should be executed
* Whether to run in **Uninstall** mode

This allows partial execution of large SIF configurations.

---

### Execution Options

Available execution options include:

* **Uninstall** mode
* **Verbose** output
* **ErrorAction** selection

These settings directly affect the generated PowerShell script.

---

### Script Editor

At the center of the screen is a **large text editor** displaying the generated PowerShell script.

You can:

* Review the script before execution
* Manually adjust or fine-tune the script
* Use it as documentation or for troubleshooting

All changes made in the editor are preserved for subsequent actions.

---

## Top Action Buttons

At the top of the screen, the following actions are available:

<img width="715" height="367" alt="image" src="https://github.com/user-attachments/assets/e5be6ad5-a3b0-43c4-bd3f-86f649c5ad05" />

1. **Home** – return to the workflow selection screen
2. **Run in PowerShell** – execute the script directly *(PowerShell 5 only)*
3. **Copy Script** – copy the script text to the clipboard
4. **Save Script** – save the script to a `*.ps1` file

These options provide full flexibility in how the generated script is used.

---

## Typical Use Cases

* Safely running complex SIF configurations
* Reusing generated scripts across environments
* Debugging or reviewing SIF execution logic
* Creating repeatable and shareable installation scripts

---

## Next Step

After mastering script execution, you can move on to creating configurations from scratch:

👉 **SIF Builder**
