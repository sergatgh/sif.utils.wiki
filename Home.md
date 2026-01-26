# SIF Utils

## Overview

**SIF Utils** is a desktop utility designed to simplify working with **Sitecore Installation Framework (SIF)** configurations. Its main goal is to make SIF scripts easier to **read, understand, validate, modify, and execute** through a visual and structured interface, reducing the amount of manual PowerShell work and lowering the entry barrier for both beginners and experienced Sitecore developers.

At the moment, the application has been tested with:

* **SIF version 2+**
* **Sitecore 10.4+**

Support for additional versions may work but is not officially guaranteed yet.

---

## Goals of the Application

SIF Utils focuses on three core problems commonly faced when working with SIF:

* Understanding complex SIF JSON configurations
* Safely preparing and running SIF scripts with many parameters
* Creating SIF configurations without writing large JSON files by hand

To address these problems, the application is built around **three main workflows**, each targeting a specific stage of working with SIF.

---

## Main Workflows

### 1. View JSON File

<img width="602" height="367" alt="image" src="https://github.com/user-attachments/assets/640cabcb-8703-418e-900d-835824e86d63" />

This workflow is focused on **analyzing and navigating existing SIF JSON configurations**.

It parses a SIF JSON file according to its expected structure and presents it in a clear, structured UI. You can explore tasks, parameters, variables, includes, and other SIF elements, quickly understand how a configuration is built, and detect structural issues early.

👉 See details: **View JSON File** (wiki page)

---

### 2. Run SIF Script

<img width="602" height="367" alt="image" src="https://github.com/user-attachments/assets/bdc517a0-a5de-4101-a50e-f5a7fe088b18" />

This workflow is designed to **generate and execute a PowerShell script** for running a SIF configuration.

It helps you:

* Fill in required parameters
* Control which tasks are executed
* Configure execution options such as Uninstall, Verbose, and ErrorAction
* Generate a clean, readable PowerShell script that can be executed, copied, or saved

👉 See details: **Run SIF Script** (wiki page)

---

### 3. SIF Builder

<img width="602" height="367" alt="image" src="https://github.com/user-attachments/assets/4a551a06-657f-435e-b766-cf14189c5396" />

This workflow allows you to **build SIF JSON configurations from scratch** using a visual interface.

Instead of manually writing JSON, you can add tasks, parameters, variables, includes, registered tasks, and functions step by step. The result can be previewed and saved as a valid SIF JSON configuration.

👉 See details: **SIF Builder** (wiki page)

---

## Typical Usage Flow

A common workflow when using SIF Utils looks like this:

1. Open an existing SIF JSON file using **View JSON File**
2. Inspect and validate its structure
3. Send the configuration to **Run SIF Script**
4. Generate and execute a PowerShell script

<img width="602" height="367" alt="image" src="https://github.com/user-attachments/assets/b78f4f32-78e9-4b5a-9463-ea5347c518d1" />

Alternatively, you can start with **SIF Builder**, generate a new configuration, save it as JSON, and then run it using the same execution workflow.

---

## What’s Next

Each workflow is described in detail on its own wiki page, including available tabs, actions, and advanced features.

Use the links above to dive deeper into a specific part of SIF Utils.
