# 🛒 CoopMart Inventory Management System

<p align="left">
  <img src="https://img.shields.io/badge/Language-Python_3-D4AF37?style=flat-square&logo=python&logoColor=141414&labelColor=141414" alt="Python" />
  <img src="https://img.shields.io/badge/Platform-Google_Colab_%7C_CLI-D4AF37?style=flat-square&logo=googlecolab&logoColor=141414&labelColor=141414" alt="Google Colab" />
  <img src="https://img.shields.io/badge/Origin-KMJ_Matriculation-D4AF37?style=flat-square&labelColor=141414" alt="KMJ" />
  <img src="https://img.shields.io/badge/Status-Completed-D4AF37?style=flat-square&labelColor=141414" alt="Status" />
</p>

A clean, modular command-line inventory management system built in **Python** during my Matriculation studies at **Kolej Matrikulasi Johor (KMJ)** to streamline daily cooperative store stock operations[cite: 16].

---

## 📌 Project Overview

| Detail | Information |
| :--- | :--- |
| **Project Type** | Interactive CLI Application |
| **Primary File** | `Assignment_TEY_S2.ipynb` |
| **Data Structure** | Synchronized Parallel Lists (`items[]` & `quantity[]`) |
| **Core Algorithm** | Custom In-Place Alphabetical Sorting |

---

## ✨ Key Features & Functions

| Menu | Feature | Function | How It Works |
| :---: | :--- | :--- | :--- |
| **1** | **Add / Update Stock** | `add_function()` | Accepts case-insensitive item names (`.lower()`). Increments quantity if the item exists, otherwise appends a new entry and auto-sorts. |
| **2** | **Delete Item** | `delete_function()` | Safely locates the item index and removes both name and quantity in lockstep to preserve list alignment. |
| **3** | **Search Inventory** | `search_function()` | Performs case-insensitive lookup and prints the exact current stock count. |
| **4** | **Display Inventory** | Loop Block | Outputs a clean formatted snapshot of all stored items and quantities. |
| **5** | **Custom Sorting** | `sort_items()` | Simultaneously swaps `items[i]` and `quantity[i]` alphabetically without breaking index pairing.[cite: 16] |

---

## 🚀 How to Run & Test

Click the badge below to open and run the notebook safely in Google Colab (without modifying the source file):

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ruit023/CoopMart-Inventory-System/blob/main/Assignment_TEY_S2.ipynb)

Or locally in **VS Code / Jupyter**:
1. Open **`Assignment_TEY_S2.ipynb`**.
2. Run all code cells sequentially from top to bottom.
3. Follow the on-screen menu prompts (`1–5`) in the output console.[cite: 16]

---

## 💡 Personal Reflection

> *"Good logic is invisible when it works—synchronized data handling prevents silent bugs before they ever reach the user."*

Building CoopMart sharpened my understanding of modular design, edge-case input handling (such as duplicate names with mixed casing), and maintaining consistency across parallel lists. It served as the foundation for the programming discipline I now apply to my Computer Network & Security studies at UTM.

---

## 👤 Author
- **TEY HAO RUI** (`A26CS0398`) — Year 1 Computer Network & Security @ UTM
