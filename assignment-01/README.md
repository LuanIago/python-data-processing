# 📘 Assignment 01 — Python Fundamentals for Data Processing

## 📌 Overview

This assignment focuses on fundamental Python concepts applied to data processing tasks. Developed inside a **Jupyter Notebook** (originally authored for Deepnote), it consists of **16 self-contained exercises** that simulate real-world scenarios such as data cleaning, text normalization, formatting, validation, pattern extraction, and basic automation.

## 🎯 Objective

The main goal is to build a strong foundation in core Python features—especially string manipulation, control flow, and input/output formatting—while solving structured problems related to text processing and data handling.

---

## 🛠️ Technologies Used

- **Python 3**
- **Jupyter Notebook**

---

## 🧠 Concepts Used

Throughout these exercises, the following concepts were applied:

- **String manipulation:** `strip`, `lstrip`, `rstrip`, `split`, `join`, `replace`, `find`, `rfind`, `endswith`, `upper`, `lower`, `isdigit`, indexing, and slicing
- **Output formatting:** `f-strings` (including alignment and decimal precision) and `.format()`
- **Control flow:** conditional statements (`if`, `elif`, `else`) and loops (`for`, `while`, `enumerate`, `continue`)
- **Lists and list comprehensions:** building, slicing, and modifying lists (`append`, `pop`)
- **Data validation:** checking prefixes, file extensions, numeric ranges (`0–255`), and formatting rules
- **Structured pattern parsing:** extracting fields from fixed-format IDs, badges, macros, paths, and IP addresses

---

## 🧩 Exercises Summary

### 🔹 Data Cleaning and Formatting
- **Ex 01 (TecnoInsights):** Remove leading and trailing whitespace from collected email addresses using `strip()`.
- **Ex 02 (Varejo Fácil):** Format customer receipts with `f-strings` and two decimal places.
- **Ex 09 (Universidade Alpha):** Filter inappropriate words from forum messages, replacing them with asterisks of matching length via `for`, `enumerate`, and `replace()`.
- **Ex 10 (Mercadinho da Esquina):** Generate an aligned daily cash-closing statement using `f-strings` (`<20`, `>15.2f`) and positive/negative balance labeling.
- **Ex 15 (AI Research Transcripts):** Clean raw transcription fragments in strict priority order (whitespace, edge punctuation, noise markers `^`/`~`, and section delimiters `[`/`]`).

### 🔹 String Processing & Pattern Extraction
- **Ex 03 (CadastroPro):** Split semicolon-delimited legacy customer records (`nome;cidade;idade`) and display field count and values.
- **Ex 04 (LogiTrack):** Build standardized logistics package identifiers (`CD-CAT-LOTE`) using `join()`.
- **Ex 05 (Corporate Security):** Parse structured employee badges (`CRA-XXXXXX-YYY-Z`) with slicing to extract ID, department, and shift.
- **Ex 06 (TecnoInsight):** Convert semicolon-delimited report lines into slash-separated strings (`/`), stripping whitespace from each field.
- **Ex 08 (Pixel Fighters):** Interpret 8-character command macros by index and slice to identify coordinates, action code, type, defense, and delay flags.
- **Ex 11 (Universidade Genoma Plus):** Locate the first occurrence of a target codon inside a DNA sequence using `find()`.
- **Ex 12 (EventHub):** Convert comma-separated participant lists into slash-separated format (`split` + `join`).

### 🔹 Data Validation & Problem Solving
- **Ex 07 (TechSolutions):** Validate filenames against a mandatory department prefix and allowed extensions (`.py`, `.txt`), reporting reasons when invalid.
- **Ex 13 (Network Operations):** Standardize malformed IPv4 addresses with varied delimiters (`-`, `_`) and optional `_mask` suffixes into 4 valid octets (`0–255`), replacing invalid or missing segments with `0` using `.format()`.
- **Ex 14 (TechSolutions):** Analyze directory paths using `find()` and `rfind()` to locate separators and classify the target as executable (`.exe`, `.bin`, `.sh`) or regular file.
- **Ex 16 (Educational Tech):** Decode legacy encrypted messages where words longer than 3 characters were shifted forward in the alphabet by a key equal to the number of trailing dots (`.`).

---

## 📂 Folder Structure

```text
assignment-01/
├── README.md
└── Teste de Performance - 1.ipynb
```

---

## 🚀 What I Learned

- How to clean, normalize, and standardize noisy raw text inputs
- How to parse structured strings (codes, paths, DNA sequences, and IPv4 addresses) reliably
- How to apply conditional logic and loops to solve multi-step validation problems
- How to format reports and financial outputs cleanly using `f-strings` and `.format()`
- How small Python scripts can automate repetitive data-preparation tasks

---

## 📌 Notes

This assignment is focused on building a strong foundation in Python for data processing.  
The exercises simulate real-world situations, connecting core programming theory with practical data-handling workflows.
