# Overview

The **SIF Builder** workflow is a **visual generator for SIF JSON configurations**.

<img width="602" height="367" alt="image" src="https://github.com/user-attachments/assets/3f07f87a-0392-40a5-8124-624bb84479d9" />

Its main purpose is to allow you to create valid SIF configurations **without manually writing large and complex JSON files**. Instead, you work with a structured UI, and the application converts your input into a properly formatted SIF JSON configuration.

This workflow is especially useful for:

* Learning SIF structure
* Rapid prototyping
* Creating repeatable and clean configurations

---

## General Concept

SIF Builder mirrors the logical structure of a SIF configuration.

The UI is divided into multiple tabs, each responsible for a specific section of the final JSON file. As you add or modify items, the configuration is built incrementally and stays valid throughout the process.

---

## Main Tabs

### Tasks

Allows you to add **installation tasks** from a list of available SIF tasks.

Available features:

* Select tasks from predefined task types
* Configure task-specific properties
* Define execution order

---

### Uninstall Tasks

Similar to the Tasks tab, but dedicated to **uninstall logic**.

Here you can define which tasks should be executed when the configuration runs in Uninstall mode.

---

### Parameters

Provides a basic interface for defining **SIF parameters**.

Current capabilities:

* Add parameters by name
* Parameters are created with type `string` by default

This simple approach keeps parameter definitions explicit and predictable.

---

### Variables

Allows you to define **variables** used inside the configuration.

Each variable consists of a name and a value. The value may be:

* A simple string
* A JSON object
* A `double`
* A `bool`
* A config function expression (for example: `[concat('1', '2')]`)

---

### Includes

Enables you to add **included SIF configuration files**.

Available options:

* Specify include file paths
* Choose whether the include should be added as a **relative path**

---

### Registered Tasks

Allows you to register **PowerShell functions as SIF tasks**.

These tasks become available for use inside the Tasks and Uninstall Tasks tabs, extending the capabilities of the configuration.

---

### Registered Functions

Allows you to register **config functions** that can be used inside parameters and variables.

This is useful for dynamic value generation and advanced configuration logic.

---

### Settings

The Settings tab exposes additional configuration-level options, including:

* **InformationAction**
* **WarningAction**
* **ErrorAction**
* **AutoRegisterExtensions**

<img width="602" height="367" alt="image" src="https://github.com/user-attachments/assets/5491439c-a375-4bd6-86e4-f09e060d59fd" />

These settings control how the SIF script behaves during execution.

---

## Top Action Buttons

At the top of the SIF Builder window, two primary actions are available:

<img width="602" height="367" alt="image" src="https://github.com/user-attachments/assets/b6ee1139-9b82-46ee-9cde-a04296c978b3" />

1. **Preview Configuration** – quickly view the generated SIF configuration in JSON format
2. **Save Configuration** – save the generated configuration as a JSON file

These actions allow you to validate the result and seamlessly move to other workflows.

---

## Typical Use Cases

* Creating SIF configurations from scratch
* Learning and experimenting with SIF structure
* Generating clean baseline configurations
* Preparing configurations for execution via **Run SIF Script**

---

## Next Steps

Once the configuration is saved:

* Open it in **View JSON File** for inspection
* Or execute it directly using **Run SIF Script**

Together, these workflows form a complete toolchain for working with SIF configurations.
