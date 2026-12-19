# 📘 Assignment 02 — Intermediate Data Processing with Python

## 📌 Overview

This assignment focuses on intermediate Python concepts applied to data processing, organization, and analysis. Developed inside a **Jupyter Notebook** (originally authored for Deepnote), it consists of **16 self-contained exercises** simulating practical scenarios involving business systems, financial operations, academic management, inventory control, urban mobility, human resources, and retail analytics.

## 🎯 Objective

The main goal is to strengthen problem-solving skills and improve the ability to process structured data using Python collections (`list`, `dict`, `tuple`), comprehensions, conditional logic, sorting, error handling, and grouping techniques.

---

## 🛠️ Technologies Used

- **Python 3**
- **Jupyter Notebook**

---

## 🧠 Concepts Used

Throughout these exercises, the following concepts were applied:

- **List manipulation:** nested lists, slicing, indexing, `append()`, `insert()`, `extend()`, `remove()`, `pop()`, `copy()`, and `reversed()`
- **Dictionaries & grouping:** dictionaries with list values, `.get()`, `.items()`, `.values()`, and comparing lists vs. dictionaries for duplicate handling
- **Comprehensions & iteration:** `enumerate()`, list comprehensions with conditionals, nested list comprehensions (flattening), and `while True` command loops
- **Functions & sorting:** custom helper functions (`def`), `sorted()`, `.sort()` with `lambda` keys, and `any()`
- **Validation & error handling:** `isinstance()` type checking, range filtering (`0–10`), and `try/except` blocks for malformed records
- **Analytics & reporting:** `min()`, `max()`, `sum()`, `round()`, averages, percentage rates, rankings, and dynamic threshold calculations

---

## 🧩 Exercises Summary

### 🔹 Collection Manipulation & Categorization
- **Ex 01 (MercaFácil):** Number supermarket products with `enumerate()`, labeling odd/even positions as `[COMUM]` or `[DESTAQUE]` and counting totals per panel.
- **Ex 02 (VidaSaúde):** Manage a clinic patient queue via CLI commands (`ADICIONAR`, `PRIORIDADE`, `GRUPO`, `CHAMAR`, `fim`) using `append()`, `insert()`, `extend()`, and `pop()`.
- **Ex 03 (VoltaMax):** Apply a 10% discount via list comprehension, display numbered promotional tags with `enumerate()`, and summarize cheapest, most expensive, and total savings.
- **Ex 08 (Distribuidora Alfa):** Dynamically split a product catalog into three equal price tiers (`baratos`, `intermediarios`, `caros`), grouping items in a dictionary of lists and displaying numbered reports.
- **Ex 09 (VendaMais):** Filter sales above a target via list comprehension and remove records below a minimum threshold using `remove()`.

### 🔹 Academic & Performance Analysis
- **Ex 04 (Faculdade Horizonte):** Generate approved-student lists and performance classifications (`Ótimo`, `Bom`, `Insuficiente`) using conditional list comprehensions.
- **Ex 05 (Universidade Central):** Process nested student grade lists by index, flag non-numeric entries with `isinstance()`, and compute class average, pass, and fail counts.
- **Ex 10 (EduMetrics):** Flatten nested class grades with a nested list comprehension, discard out-of-range values (`< 0` or `> 10`), and report global/class averages, min, and max.
- **Ex 13 (EduTrack):** Calculate e-learning module completion averages, rank students with `enumerate()`, and flag dropout risk (`< 60%`) using a justified criterion.

### 🔹 Text Processing, Search & Validation
- **Ex 06 (DataWords):** Clean punctuation, ignore words with ≤ 3 characters, count word frequencies in a dictionary using `.get()`, and print a descending ranking via `sorted(..., key=lambda ...)`.
- **Ex 07 (AgendaCorp):** Implement contact lookup by name twice—using a list of lists vs. a dictionary of lists—explicitly handling duplicate names and missing entries, with documented rationale.
- **Ex 12 (FinançasPro):** Parse legacy bank statements (`tipo,descrição,valor`) using `try/except` to isolate malformed lines, separating credits and debits via list comprehension and summarizing balances in a dictionary.

### 🔹 Business Operations & Reporting
- **Ex 11 (LogiStock):** Suggest a dynamic minimum stock threshold based on inventory values, flag low-stock items using list comprehension + `append()`, and print a numbered alert report.
- **Ex 14 (GestãoPeople):** Apply tenure-based salary raises (12% for 3–5 years, 15% for > 5 years), remove employees from a closed department via `reversed()` + `remove()`, and group remaining staff by department.
- **Ex 15 (CidadeConecta):** Calculate average bus occupancy rates from nested lists, group routes by destination in a dictionary of lists, and rank critical lines (`> 90%`) needing fleet reinforcement.
- **Ex 16 (RetailBI):** Consolidate multi-store sales records into dictionaries (revenue by category, units by store, revenue by product), identify top performers, and list products below a user-defined revenue target.

---

## 📂 Folder Structure

```text
assignment-02/
├── README.md
└── Teste de Performance - 2.ipynb
```

---

## 🚀 What I Learned

- How to choose between lists and dictionaries for lookup, duplicate handling, and grouping
- How to transform, filter, and flatten nested structures using list comprehensions
- How to validate messy real-world inputs (`isinstance()`, range checks, `try/except`)
- How to build dynamic analytical reports, rankings, and automated alerts from raw data
- How to document technical decisions (structure choices and business thresholds) clearly

---

## 📌 Notes

This assignment continues the development of Python fundamentals with a stronger focus on structured data processing and practical problem-solving.  
The exercises simulate real-world systems and reinforce logical thinking through increasingly complex scenarios.
